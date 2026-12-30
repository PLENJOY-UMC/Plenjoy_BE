# Plenjoy_BE
## 백엔드 로컬 실행

Java 21을 사용합니다. 저장소에 포함된 Gradle Wrapper를 사용하므로 Gradle을 별도로 설치할 필요는 없습니다.

Windows PowerShell에서 `Plenjoy_BE` 폴더를 열고 실행합니다.

```powershell
.\gradlew.bat build
.\gradlew.bat bootRun
```

- `build`: 프로젝트를 빌드하고 테스트를 실행합니다.
- `bootRun`: Spring Boot 애플리케이션을 실행합니다. 종료하려면 `Ctrl+C`를 누릅니다.

## 백엔드 프로젝트 구조

기본 패키지는 `com.umc.plenjoy`입니다. 아래는 **팀 컨벤션에 따른 패키지 구조**입니다. `global`과 `domain` 하위 패키지는 현재 모두 생성된 상태가 아니라, 실제 코드가 추가될 때 아래 구조에 맞춰 생성합니다. `user`는 도메인 패키지의 예시입니다.

```text
src/
└── main/
    └── java/
        └── com/umc/plenjoy/
            ├── global/
            │   ├── config/
            │   ├── exception/
            │   ├── security/
            │   ├── util/
            │   └── common/
            ├── domain/
            │   └── user/
            │       ├── controller/
            │       ├── service/
            │       ├── repository/
            │       ├── entity/
            │       ├── exception/
            │       └── dto/
            │           ├── request/
            │           └── response/
            └── PlenjoyApplication.java
```

- `global`: 여러 도메인에서 공통으로 사용하는 설정과 코드를 관리합니다.
- `domain`: 기능별 코드를 관리합니다. 도메인 패키지명은 `user`, `room`처럼 소문자 단수형을 사용합니다.
