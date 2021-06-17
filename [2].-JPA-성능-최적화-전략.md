## 1. 모든 엔티티의 기본 Fetch 전략을 LAZY 전략을 사용하라.
- JPA에서 ManyToOne, OneToOne 의 기본전략은 EAGER 전략이다.
- EAGER은 데이터를 조회할 때 모든 연관된 엔티티를 가져오므로 필요없는 데이터까지 가져올 시 데이터 낭비가 발생한다.
- 데이터 낭비를 줄이기 위해서 모든 기본 전략을 LAZY로 변경한다.
- 하지만 LAZY를 사용하여 연관된 데이터를 조회하려 하면 **N+1 문제**가 발생한다. 
- 그래서 연괸된 데이터는 **@EntityGraph이나 Fetch 조인**을 통해서 가져온다.

### 1.1. @EntityGraph

 - 기본적으로 **Outer Join** 을 사용한다.
 - 간편하지만 쿼리 메소드에 종속적이므로 복잡한 쿼리를 만드는데 한계가 있다.

### 1.2. Fetch 조인
 - 기본적으로 **Inner Join** 을 사용하나, Outer Join을 명시적으로 지정하여 사용할 수 있다.
 - JPQL을 사용하여 복잡한 쿼리를 짤 수 있다.

> 간단한 쿼리는 @EntityGraph 을 사용하나 @EntityGraph 으로 해결이 안될 시 Fetch 조인을 사용한다.


## 2. 컬랙션을 조회 할때 페이징이 필요하면 Fetch 조인 대신 @BatchSize 를 사용하라.
- 페이징이 필요하지 않는 컬랙션은 Fetch 조인을 사용해도 된다. 
  - 단, 컬랙션 조인의 경우 카테시안 곱(Cartesian Product)으로 인해 데이터 중복이 발생하므로 JPQL에 distinct를 붙여 중복값을 제거한다.
- 페이징이 필요하면 Fetch 조인 대신 @BatchSize, hibernate.default_batch_fetch_size를 사용하라.

### 2.1. Fetch 조인을 사용하여 페이징을 할때 문제점

> 예를 들어 페이징을 적용하여 모든 게시글을 조회 할 때 연관된 이미지도 같이 조회하고자 한다면

```java
@Entity
public class Post {

	@Id @GeneratedValue
	private Long id;

	private String content;

	@OneToMany(mappedBy = "post")
	private List<Image> images = new ArrayList<>();
}

@Entity
public class Image {

	@Id @GeneratedValue
	private Long id;

	private String name;
    
	private String path;

	@ManyToOne(fetch = LAZY)
	@JoinColumn(name = "post_id")
	private Post post;
}

```

- 이미지를 Fetch 조인을 사용하여 한번의 쿼리로 모든 데이터를 가져오고자 한다면
- 아래와 같은 경고가 발생한다.
> HHH000104: firstResult/maxResults specified with collection fetch; applying in memory!
- 왜냐하면 JPA는 내부적으로 모든 포스트와 이미지를 가져온 뒤 **메모리에서 페이징**을 적용한다.
- 다수의 데이터를 조회하고자한다면 **모든 데이터를 메모리에 올려야 하기 때문에** 메모리 부하가 발생하여 서버에 문제가 생긴다.
- 그러면 이미지를 Fetch 조인을 하지 않고 게시글을 모두 가져온 다음 이미지를 가져오면?
  
    - 메모리 부하가 발생하지는 않지만 **N+1** 문제가 발생한다.
    
### 2.2. 해결방안

- Fetch 조인을 사용하지 않고 @BatchSize, hibernate.default_batch_fetch_size 를 설정을 적용한다.
- 모든 Post 가져온 다음(쿼리 1번) IN 절을 사용하여 연관된 이미지를 가져온다.(쿼리 1번) 결과적으로 2번로 모든데이터를 가져온다.

> 실제 쿼리
```sql
   select
        post0_.post_id as post_id1_6_0_,
        post0_.content as content4_6_0_,

    from
        post post0_ 
    order by
        post0_.post_id desc limit ?
```
```sql
select
  images0_.post_id as post_id5_4_1_,
  images0_.image_id as image_id1_4_1_,
  images0_.image_id as image_id1_4_0_,
  images0_.name as name2_4_0_,
  images0_.path as path3_4_0_,
  images0_.post_id as post_id5_4_0_
from
  image images0_
where
    images0_.post_id in (
                         ?, ?, ?, ?, ?, ?
    )
```

## 3. 대량의 데이터를 수정하거나 삭제할 때 벌크 연산을 사용하라.
> 예를 들어 댓글을 삭제 할 때 모든 대댓글을 삭제 하고자 한다면 
```java
@Entity
public class Comment extends BaseTimeEntity {

  @Id
  @GeneratedValue
  @Column(name = "comment_id")
  private Long id;

  private String content;

  @ManyToOne(fetch = LAZY)
  @JoinColumn(name = "parent_id")
  private Comment parent;

  @OneToMany(mappedBy = "parent", cascade = CascadeType.ALL, orphanRemoval = true)
  private List<Comment> child = new ArrayList<>();
}

```
- 대댓글의 경우 댓글과 생명주기가 같다.(즉, 대댓글은 댓글과만 연관되어 있다.)
- cascade = CascadeType.ALL 을 사용하면 기본적으로 댓글을 삭제하면 연관된 모든 대댓글이 삭제된다.
- 하지만 쿼리를 보면, 댓글(1번) + 대댓글의 수(N번) 총 **N+1번**의 쿼리가 발생한다.
- 벌크 연산으로 대댓글을 한번의 연산으로 삭제 할 수 있다.
- 즉 댓글 삭제(1번), 모든 대댓글 삭제(1번)으로 쿼리수를 줄일 수 있다.

> 대댓글 삭제 벌크 연산
```java
@Modifying(flushAutomatically = true, clearAutomatically = true)
@Query("delete" +
            " from Comment c" +
            " where c.parent.id = :id")
void deleteByParentId(@Param("id") Long id);
```
### 벌크연산 주의점
- **영속성 컨택스트를 무시**하고 데이터 베이스에 직접 쿼리를 보낸다.
- 벌크 연산을 한 후 반드시 **영속성 컨텍스트를 초기화**한다.
