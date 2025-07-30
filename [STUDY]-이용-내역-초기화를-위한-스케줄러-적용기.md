✏️ 작성자: [@Yyang-YE](https://github.com/Yyang-YE)

<br>


## 1. 기능 설명

- 대부분의 제휴처에서는 월 1회, 일 1회와 같이 기간에 따른 사용 횟수 제한이 존재한다. 특히 사용자로부터 사용 내역을 등록 받고 있기 때문에, 유저가 현재 특정 매장에서 멤버십 혜택을 사용할 수 있는 지 여부를 확인하는 로직이 필요해졌다.

- 제휴처 별 이용 가능 최대 횟수를 관리하기 위해 brand 테이블에 주기/횟수 필드를 새롭게 추가하였으며, 각 유저별 제휴처 이용 횟수를 관리하기 위해 테이블을 새롭게 생성하였다. 또한, 전체 제휴처를 통틀어 vip콕은 월 1회, 우리 동네 멤버십은 일 1회 사용 가능하다는 특수 제한이 존재했기 때문에 해당 내역은 users 테이블 내부에 boolean 필드 2개를 추가하여 관리하기로 하였다.

- 그러나 다시 사용이 가능해진 제휴처들을 처리하기 위해 주기적으로 경우 해당 정보들을 초기화할 필요성이 생겼다. 이를 위해 스케줄러를 통해 Spring batch의 Job을 실행시켜, DB 정보를 초기화하는 로직을 구현하게 되었다.

<br>

## 2. 문제 상황

- 현재 원활한 개발을 위해 develop 브랜치와 연결된 개발 서버, main 브랜치와 연결된 배포 서버 각각을 사용하고 있으며, 두 EC2는 동일한 RDS에서 데이터를 가져오고 있음
- 그러나 main의 코드는 기본적으로 develop의 코드를 받는 구조이기 때문에, 동일한 시간에 각 서버의 스케줄러가 동작하여 하나의 DB에 대해 총 2개의 동일한 작업이 발생하게 됨
- 통신사라는 특성 상 사용자가 매우 많은 경우를 가정해야 하기 때문에, 수백~수천만건의 작업이 중복으로 발생한다면 서버의 자원을 심하게 소모할 위험이 존재
- 1차 업데이트 → 유저의 멤버십 사용 → 2차 업데이트와 같이 각 작업의 사이에 혜택을 사용한 경우, 유저가 사용 가능 횟수를 초과해버릴 위험이 존재

<br>

## 3. 해결 방법

위의 문제를 해결하기 위해 크게 3가지 방법을 고려하였다.

### 📌 DB락 (비관적 락/ 낙관적 락)
- DB의 데이터(row) 자체에 락을 걸어 동시 작업을 막는 방법
- Batch 작업 자체는 2번 발생하되 row 변경은 1번만 발생
- 문제점
    - row에 락을 걸면 다른 작업에서 해당 row에 접근할 수 없어 서비스에 지장이 발생할 위험 존재

### 📌 Redisson 분산락
- DB를 수정하는 작업 자체를 막는 방법으로, 작업 자체가 1번만 발생하도록 제한
- 장점
    - row에 락을 걸지 않기 때문에 타 기능에 영향을 주지 않음
- 문제점
    - 실제로 구현 후 테스트 해 본 결과, 임시 데이터가 너무 적어서 `먼저 락을 잡은 서버의 작업 수행 시간 < 타서버가 락 요청하기까지의 딜레이 시간`이 되는 경우 락이 적용되지 않아 스케줄러 작업이 2번 실행되기도 함

### 📌 application.yml을 dev/main용으로 분리

- 두 서버의 코드를 서로 다르게 수정하여 나머지 서버에서는 스케줄러 자체가 실행되지 않도록 함
- 장점
    - 반드시 하나의 서버에서만 작업이 발생하는 것을 보장
- 문제점
    - 코드 혹은 CI/CD 스크립트를 수정하는 경우, 각 경우에 맞는 스크립트를 따로 작헝해야 하는 번거로움 존재
    - 스케줄러 작업 시간에 RDS와 연결되어 있는 로컬 서버가 실행되고 있다면, 실수로 작업 동시 실행이 발생할 위험 존재 (매번 신경을 써줘야 함)

<br>

## 4. 최종 선택 - 2번

- 미선택
    - (1번) row 자체에 락을 걸 경우 서비스 자체에 지장이 갈 것으로 판단
    - (3번) 구현 당시에는 개발 초기 단계여서 큰 기능 구현 및 인프라 연결 등 많은 변화가 발생할 예정이었기 때문에 각 서버의 코드를 매번 수정해서 적용하다 실수가 발생할 위험이 크다고 판단 (관리 어려움)
- 2번 문제 해결 방법
    - lock 보유 시간을 1분으로 늘려 타서버의 락 요청을 확실하게 제재
    - 스케줄러가 최소 24시간 단위로 작동되기 때문에 락을 조금 길게 보유하더라도 타 기능에 지장을 주지 않음
    - DB row 자체의 제한이 아닌, 작업 제한이기 때문에  타 서비스에 영향을 주지 않음
    - 이후 사용자 데이터가 늘어나면 자연스럽게 배치 작업 시간이 늘어나므로, 보유 시간을 따로 설정해주지 않더라도 락이 적용될 것이라 판단

<br>

## 5. 구현

### 📌RedisLockUtil

- 지정된 키를 통해 락 획득을 시도한다.
- 만약 획득에 실패한다면, 실패 로그를 띄우고 작업을 수행하지 않는다
- 만약 획득에 성공한다면 지정된 작업을 수행한다. 수행 중 오류가 발생할 경우, 최대 3회 재시도를 수행한다.
- 작업 시간이 매우 짧은 경우를 고려하여 1분간 Thread.sleep()를 통해 락 보유 시간을 임의로 늘려준 후, 최종적으로 락을 해제한다.

```java
@Slf4j
@Component
@RequiredArgsConstructor
public class RedisLockUtil {

    private final RedissonClient redissonClient;

    private static final int MAX_RETRY_COUNT = 3;
    private static final int RETRY_DELAY_MS = 1000;

    public <T> void executeWithLockWithRetry(String lockKey, long waitTime, long leaseTime, Supplier<T> task) {
        RLock lock = redissonClient.getLock(lockKey);
        boolean isLocked = false;

        try {
            isLocked = lock.tryLock(waitTime, leaseTime, TimeUnit.SECONDS);
            if (!isLocked) {
                log.info("락 획득 실패: 다른 서버에서 실행 중이므로 종료");
                return;
            }

            for (int atmp = 1; atmp <= MAX_RETRY_COUNT; atmp++) {
                try {
                    task.get();
                    return;
                } catch (Exception e) {
                    log.warn("재시도 : ({}/{})", atmp, MAX_RETRY_COUNT, e);
                    if (atmp == MAX_RETRY_COUNT) {
                        log.error("최대 재시도 횟수 초과, 종료합니다.");
                        throw e;
                    }
                    Thread.sleep(RETRY_DELAY_MS);
                }
            }
        } catch (InterruptedException e) {
            Thread.currentThread().interrupt();
        } finally {
            // 항상 락 해제
            if (isLocked && lock.isHeldByCurrentThread()) {
                try {
                    Thread.sleep(60000);
                } catch (InterruptedException e) {
                    throw new RuntimeException(e);
                }
                lock.unlock();
            }
        }
    }
}

```

<br>

### 📌UsageScheduler

- 스케줄러 작업에 redisLockUtil 메소드 적용

```java
@Slf4j
@Component
@RequiredArgsConstructor
public class UsageScheduler {

    private final UsageBatchRunner batchRunner;
    private final RedisLockUtil redisLockUtil;

    // 하루에 한 번 (매일 자정)
    @Scheduled(cron = "0 0 0 * * *")
    public void updateDaily() {
        redisLockUtil.executeWithLockWithRetry("normal-daily-lock", 1, 300, () -> {
            log.info("[NORMAL] DAILY 초기화 작업 시작: {}", LocalDateTime.now());
            batchRunner.runNormalBatch(Period.DAILY);
            return null;
        });
    }
}
```

<br>

## 6. 적용 결과

- 임시로 1분 마다 작업을 실행하도록 크론식을 수정한 후 배포하여 테스트
- 동시간에 실행된 동일 작업의 경우, 하나의 서버에서만 실행되는 모습 확인 가능
<img width="1903" height="316" alt="KakaoTalk_20250710_230831568" src="https://github.com/user-attachments/assets/b1aae143-bf69-4747-b6cd-6d714d9e0510" />


<br>

## 7. 최종
- (멘토링) 실무에서는 DB 자체를 분리하여, 각 DB가 역할에 적합한 작업만을 수행할 수 있도록 하는 경우가 대다수임
- 현재 프로젝트에서는 dev와 release 환경을 분리하고 있으며, 자유로운 테스트 및 운영 환경에 대한 영향 최소화를 위해 dev 서버에 연결되는 별도의 DB를 도입함