# Backend 코드 컨벤션

Spring Boot 프로젝트의 코드 작성·리뷰 기준입니다.

## 프로젝트 구조

- `global`: `config`, `exception`, `security`, `util`, `common`
- `domain/{도메인}`: `controller`, `service`, `repository`, `entity`, `exception`, `dto/request`, `dto/response`
- 패키지명은 소문자 단수형입니다 (`user`, `room`, `userinfo`).

## 네이밍

- 클래스: PascalCase (`UserController`, `RoomService`, `RoomRepository`)
- Request DTO: `...ReqDto` (`CreateRoomReqDto`)
- Response DTO: `...ResDto` (`CreateRoomResDto`)
- Enum: `PenaltyType`, `RoomStatus`
- 변수: camelCase
- 상수: `static final` + UPPER_SNAKE_CASE

## 계층별 책임

- Controller: 요청 받기, `@Valid` 검증, Service 호출, 응답 반환만 담당합니다.
- Controller는 `BaseResponse`로 응답합니다.
- Service: 비즈니스 로직, DTO 변환, 예외 처리를 담당합니다.
- 조회는 `@Transactional(readOnly = true)`, 변경은 `@Transactional`을 사용합니다.
- Repository: DB 접근만 담당합니다.
- Entity: 자신의 상태를 바꾸는 최소한의 로직만 둡니다. Repository 호출, DTO 변환, 외부 API 호출은 Service에서 합니다.

## Entity

- 연관관계는 `FetchType.LAZY`를 사용합니다.
- Enum 필드는 `@Enumerated(EnumType.STRING)`을 사용합니다.
- `@NoArgsConstructor(access = AccessLevel.PROTECTED)`를 사용합니다.
- `@Builder`는 클래스가 아닌 생성자에 선언합니다.
- 생성자에는 생성할 때 받아야 하는 값만 둡니다. `id`, `createdAt` 같은 자동 값은 제외합니다.
- 초기값이 정해진 필드는 필드에서 초기화합니다.
- 필수값은 생성자에서 검증합니다.
- 값 변경은 `@Setter`나 빌더가 아닌 의도가 드러나는 메서드로 합니다.

## DTO

- `record`를 사용하고 ReqDto·ResDto 모두 `@Builder`를 선언합니다.
- ReqDto 필수값은 Validation 어노테이션으로 검증합니다.
- 숫자는 `int`보다 `Integer`를 사용합니다.
- Entity → ResDto 변환은 ResDto의 `from()`에서 빌더로 합니다.
- 빌더는 값을 빠뜨려도 컴파일 에러가 없으므로 리뷰에서 필드 누락을 확인합니다.

## 예외 처리

- 에러 코드는 `domain.{도메인}.exception`에서 관리합니다 (`UserErrorStatus`).
- `ErrorStatus`, `RestApiException`, `GlobalExceptionHandler`는 `global.exception`에 둡니다.
- 에러 코드는 `USER001`, `ROOM001`처럼 도메인 접두어를 붙입니다.
- `RuntimeException`을 직접 던지지 않고 `RestApiException`을 사용합니다.

## 기타

- 날짜는 Java Time API를 사용합니다. `Date`, `Calendar`는 쓰지 않습니다.
- `Optional`은 Repository 반환 타입에만 사용하고 Service에서 바로 처리합니다.
- Lombok은 `@Getter`, `@Builder`, `@RequiredArgsConstructor`를 권장하고 `@Data`, `@Setter`는 지양합니다.
- 중첩을 줄이고 early return을 사용합니다.
- wildcard import와 사용하지 않는 import는 제거합니다.
- 메서드는 하나의 역할만 하고, 의미 없는 변수명(`a`, `temp`)은 쓰지 않습니다.
- 주석은 "왜"를 설명할 때만 작성합니다.
