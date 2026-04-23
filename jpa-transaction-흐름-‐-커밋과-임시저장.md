## JPA 기준 (Spring Data JPA)
 
```java
@Repository
public interface UserRepository extends JpaRepository<User, Long> {}
```
 
JPA는 **영속성 컨텍스트(Persistence Context)** 라는 1차 캐시를 가진다.
 
```
save() / find() 호출
      ↓
영속성 컨텍스트 (메모리)에 엔티티 보관
      ↓
트랜잭션 종료 시 → 변경 감지(Dirty Checking) → 자동으로 DB에 SQL 실행
      ↓
COMMIT
```
 
### 핵심 동작
 
| 동작 | 설명 |
|------|------|
| `save()` | INSERT or UPDATE SQL 예약 |
| `findById()` | 1차 캐시 먼저 확인, 없으면 SELECT |
| `delete()` | DELETE SQL 예약 |
| flush | 예약된 SQL을 실제 DB로 전송 |
| commit | 트랜잭션 최종 확정 |
 
---
 
## @Transactional이 핵심
 
```java
@Service
public class UserService {
 
    @Transactional
    public void updateUser(Long id, String name) {
        User user = userRepository.findById(id).get();
        user.setName(name);  // save() 호출 안 해도 됨!
        // 메서드 끝나면 자동으로 Dirty Checking → UPDATE SQL → COMMIT
    }
}
```
 
- `@Transactional` **없으면** → 각 Repository 메서드마다 개별 트랜잭션 (Auto Commit)
- `@Transactional` **있으면** → 메서드 전체가 하나의 트랜잭션, 끝날 때 한 번에 COMMIT
- **예외 발생 시** → 자동 ROLLBACK
---
 
## 전체 흐름 요약
 
```
@Transactional 메서드 시작 → 트랜잭션 열림
        ↓
Repository.save() 호출 → 영속성 컨텍스트에 저장
        ↓
메서드 정상 종료 → flush → commit → DB 영구 저장
        ↓
예외 발생 → rollback → DB 변경 없음
```
 
---
 
## MyBatis와의 차이
 
| | JPA | MyBatis |
|--|-----|---------|
| 영속성 컨텍스트 | 있음 | 없음 |
| SQL 실행 방식 | 자동 생성 | 직접 작성 |
| Dirty Checking | 지원 | 미지원 |
| `@Transactional` | 동일하게 동작 | 동일하게 동작 |