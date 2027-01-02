# Plenjoy_BE

## 프로젝트 소개

PLENJOY는 **행사 기획부터 참가 신청과 참석까지 하나의 계정으로** 이용하는 서비스입니다. 개인 공간에서 바로 행사를 준비하거나, 조직을 만들어 팀원들과 함께 기획할 수 있습니다. 이 저장소는 PLENJOY의 백엔드입니다.

## 주요 기능

| 구분 | 기능 |
| --- | --- |
| 계정 | 회원가입, 로그인, 소셜 로그인, 마이페이지 |
| 조직 | 조직 홈, 조직원 관리, 초대 링크, 조직장 권한 이전 |
| 행사 | 행사 생성, 생성 요청과 승인, 행사 상세와 종료 |
| 운영 | AI 기획 가이드, 체크리스트, 운영진 관리, 운영 일정 |
| 자료실 | 조직·개인 자료실, 행사 자료실 |
| 참가 | 참가 신청과 모집, 신청자 관리, 출석·입장 |
| 알림 | 초대 등 서비스 알림 |

## 기술 스택

| 구분 | 기술 |
| --- | --- |
| Language | Java 21 |
| Framework | Spring Boot 4.2.1 (Web MVC, Validation) |
| Build | Gradle 9.9.4 (Wrapper) |
| Library | Lombok |
| Test | JUnit (Spring Boot Test) |

## 실행 방법

Java 21이 필요합니다. 저장소에 포함된 Gradle Wrapper를 사용하므로 Gradle을 별도로 설치할 필요는 없습니다.

Windows PowerShell에서 `Plenjoy_BE` 폴더를 열고 실행합니다.

```powershell
.\gradlew.bat build
.\gradlew.bat bootRun
```

macOS·Linux에서는 `.\gradlew.bat` 대신 `./gradlew`를 사용합니다.

- `build`: 프로젝트를 빌드하고 테스트를 실행합니다.
- `bootRun`: Spring Boot 애플리케이션을 실행합니다. 기본 주소는 `http://localhost:8080`이며, 종료하려면 `Ctrl+C`를 누릅니다.

## 환경 변수

현재는 설정해야 하는 환경 변수가 없습니다.

환경 변수가 추가되면 이 항목에 이름과 용도를 적습니다. 실제 값은 `.env` 파일에 두고 커밋하지 않습니다(`.gitignore`에 등록되어 있습니다).

## 폴더 구조

기본 패키지는 `com.umc.plenjoy`입니다.

```text
src/main/java/com/umc/plenjoy/
├── global/                  # 여러 도메인에서 공통으로 사용하는 코드
│   ├── common/
│   ├── config/
│   ├── exception/
│   ├── security/
│   └── util/
├── domain/                  # 기능별 코드
│   ├── ai/
│   ├── auth/
│   ├── event/
│   ├── material/
│   ├── notification/
│   ├── organization/
│   ├── participation/
│   └── user/
└── PlenjoyApplication.java
```

각 도메인 패키지는 같은 구조를 따릅니다.

```text
domain/{도메인}/
├── controller/
├── service/
├── repository/
├── entity/
├── exception/
└── dto/
    ├── request/
    └── response/
```

패키지명은 소문자 단수형을 사용합니다.

## 협업 규칙

아래는 요약입니다. 전체 규칙은 노션을 확인합니다.

- [협업 규칙](https://app.notion.com/p/4408f466885d801fbdd3f8255b2b5ab7)
- [Git Convention](https://app.notion.com/p/Git-Convention-4408f466885d8094b97df3a8f7672d3f)
- [Backend Code Convention](https://app.notion.com/p/Backend-Code-Convention-4408f466885d8087ad3dc225acb859ad)

### 브랜치

- 작업 브랜치는 최신 `dev`에서 `타입/#이슈번호-작업내용` 형식으로 만듭니다. 예: `feat/#12-login-api`
- 작업내용은 영어 소문자와 하이픈으로 쓰고, 브랜치 하나에는 이슈 하나만 담습니다.
- `main`, `dev`에는 직접 push, 강제 push, 삭제를 하지 않습니다.

### 커밋

`타입: 제목 (#이슈번호)` 형식을 사용합니다. 예: `feat: 로그인 API 구현 (#12)`

| 타입 | 설명 |
| --- | --- |
| `feat` | 새로운 기능 |
| `fix` | 버그 수정 |
| `refactor` | 동작 변경 없는 코드 개선 |
| `style` | 코드 서식 (기능 변화 없음) |
| `chore` | 설정·의존성·배포·데이터 |
| `docs` | 문서 |
| `test` | 테스트 |
| `revert` | 커밋 되돌리기 |

제목은 한국어로 구체적으로 쓰고, 커밋 하나에는 관련 변경만 담습니다.

### 이슈와 PR

- 작업 전에 이슈를 만들고 담당자와 GitHub Project를 지정합니다.
- 이슈 제목은 `[FEAT] 기능명`, `[BUG] 버그명`, 그 외에는 `[타입] 작업명`으로 씁니다.
- Project 상태는 `Todo → In Progress → Done` 순서로 관리합니다.
- 하나의 이슈는 예외 처리와 검증까지 끝난 하나의 완성된 작업물을 목표로 합니다.
- PR 제목은 커밋 컨벤션과 같은 형식을 사용하고, 관련 이슈를 반드시 연결합니다.

### 소통

- 개발 전에 정책서, 기능 명세서, 피그마 화면을 직접 확인합니다.
- 정책서에 없어 결정이 필요한 사항은 PM에게, 기술적인 이슈는 팀장에게 문의합니다.
- 모르는 내용은 디스코드에 질문하고, 논의가 필요하면 스레드를 만듭니다.
- 일정이 지연될 것 같으면 팀장에게 미리 공유합니다.

## 팀원별 담당 역할

도메인별로 나누어 풀스택으로 개발합니다.

- Tech Lead: 설하
- FE Lead: 길동
- BE Lead: 재이
- 인프라: 설하, 커피

### Domain A · 계정 / 조직 / 참가자

| 팀원 | 담당 기능 | 화면 |
| --- | --- | --- |
| 설하 | 로그인·회원가입, 알림 | 01 로그인/회원가입, 02 운영진/홈(개인 홈 ~ 알림) |
| 재이 | 조직 홈, 마이페이지, 초대 링크 만료 관리 | 02 운영진/홈(조직 관련 화면), 05 운영진/마이페이지 |
| 태민 | 참가 신청, 참석, 출석 인증 | 06 참가자/신청, 07 참가자/참석, 08 참가자/마이페이지 |

### Domain B · 행사 기획 / 운영 / 자료실

| 팀원 | 담당 기능 | 화면 |
| --- | --- | --- |
| 여니 | 행사 생성과 승인 | 03 운영진/행사(행사 목록·생성·내 요청) |
| 쎄미 | 운영 도구 | 03 운영진/행사(AI 기획, 체크리스트, 운영진 관리, 운영 일정) |
| 커피 | 행사 상세, 참가자 모집, 출석 | 03 운영진/행사(상세·종료, 참가 신청·모집, 신청자 관리, 출석·입장) |
| 길동 | 자료실 | 03 운영진/행사(행사 자료실), 04 운영진/자료실 |
