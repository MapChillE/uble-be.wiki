### **[ PACKAGE STRUCTURE ]**

```
📁 domain
 ├─ 📁 admin
 ├─ 📁 auth
 ├─ 📁 bookmark
 │   ├─ 📁 controller
 │   ├─ 📁 dto
 │   │   ├─ 📁 request
 │   │   └─ 📁 response
 │   ├─ 📁 exception
 │   ├─ 📁 repository
 │   └─ 📁 service
 ├─ 📁 brand
 ├─ 📁 category
 ├─ 📁 common
 ├─ 📁 feedback
 ├─ 📁 pin
 ├─ 📁 search
 ├─ 📁 store
 └─ 📁 users

📁 entity
 ├─ 📁 document
 └─ 📁 enums

📁 global
 ├─ 📁 config
 ├─ 📁 exception
 ├─ 📁 logging
 ├─ 📁 schedule
 └─ 📁 security

```
<br><br>

### **[ GIT ]**

**기초 규칙**

- 모든 변경은 이슈 및 브랜치 생성 후 develop 브랜치으로 병합
- main 브랜치로의 PR은 develop 브랜치에서만 생성 가능
- 생성된 PR은 최소 1명의 리뷰어의 확인 이후 병합 가능

<br>

**PR 제목 컨벤션**

| **컨벤션**      | **예시 및 설명**              |
| --------------- | ----------------------------- |
| [태그명] 제목   | [Feat] 즐겨찾기 추가 API 구현 |
| develop -> main | main 브랜치로의 PR            |

<br>

**브랜치 네이밍 컨벤션**

| **브랜치명**          | **설명**              | **예시**             |
| --------------------- | --------------------- | -------------------- |
| `main`                | 배포용 브랜치         | main                 |
| `develop`             | 개발용 브랜치         | develop              |
| `태그/UBLE-xx-도메인` | 이슈 기반 기능 브랜치 | fix/UBLE-12-bookmark |
| `태그/도메인`         | 일반 작업용 브랜치    | fix/bookmark         |

<br>

**커밋 컨벤션**

[UBLE-티켓넘버] 태그: 내용

Ex. [UBLE-12] fix: 즐겨찾기 DTO 수정

| 태그       | 설명                                             |
| ---------- | ------------------------------------------------ |
| `feat`     | 새로운 기능 추가                                 |
| `fix`      | 버그 수정                                        |
| `docs`     | 문서 변경                                        |
| `style`    | 코드 스타일 변경 (포매팅 수정, 세미콜론 추가 등) |
| `refactor` | 코드 리팩토링                                    |
| `test`     | 테스트 코드 추가 및 수정                         |
| `chore`    | 빌드 프로세스, 도구 설정 변경 등 기타 작업       |
| `comment`  | 필요한 주석 추가 및 변경                         |
| `rename`   | 파일 또는 폴더 명을 수정하거나 옮기는 작업       |
| `remove`   | 파일을 삭제하는 작업                             |

<br><br>

### **[ CODE ]**

**기초 규칙**

- Entity 및 DTO를 생성하는 경우, Builder 패턴을 사용한다.

<br>

**네이밍 컨벤션**

| 항목                   | 규칙                   | 예시                                  |
| ---------------------- | ---------------------- | ------------------------------------- |
| **클래스, 인터페이스** | PascalCase             | UserController, AuthService           |
| **컨트롤러 메소드**    | 메소드+내용            | (리스트) getUsers(), (단일) getUser() |
| **서비스 메소드**      | 컨트롤러 메소드와 동일 | (리스트) getUsers(), (단일) getUser() |
| **변수**               | camelCase              | userList, savedUser, isActive         |
| **상수**               | SNAKE_CASE             | MAX_RETRY_COUNT                       |
| **DTO**                | 파일명 + Res/Req       | GetStoreRes                           |

<br>

**예외처리 컨벤션**

- 커스텀 예외는 도메인 별로 관리되며, 아래와 같은 구조를 가진다.

```java
    // 필드
    private final HttpStatus status;
    private final int code;
    private final String message;

    // 예시
    STORE_NOT_FOUND(HttpStatus.NOT_FOUND, 5000, "매장 정보를 찾을 수 없습니다.")
```

- 각 도메인에 대해 시작 번호를 부여하여 고유한 에러 코드를 가질 수 있도록 한다.

| 도메인 | 에러 코드 |
| ------ | --------- |
| 인증   | `1000`    |
| 사용자 | `2000`    |
| 어드민 | `3000`    |
| 브랜드 | `4000`    |
| 스토어 | `5000`    |
| 북마크 | `6000`    |
| 피드백 | `7000`    |
| 핀 | `8000`    |
| 공통 | `9000`    |

---
