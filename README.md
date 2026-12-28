# Investory Backend

투자 기록에서 나의 투자 성향과 원칙을 찾아주는 투자일지 서비스 [Investory](https://github.com/kb-investory)의 핵심 API 서버입니다. 팀 프로젝트로 개발했습니다.

증권사 계좌를 연동해 거래를 수집하고, 투자일지와 함께 분석해 6가지 항목의 성향과 맞춤 투자 원칙을 제공합니다.

## 성능 개선

| 대상 | 조건 | 지표 | 개선 전 | 개선 후 |
|---|---|---|---|---|
| 증권사 계좌 연동 | 동시 100명, GCP | 연동 p95 | 28.15s | **10.87s** |
| | | DB 데드락 | 301건 | **0건** |
| 투자성향 분석 | 동시 1,000명, 로컬 | 요청 에러율 | 15.10% | **0%** |

데드락 301건은 연동 p95를 줄인 1차 수정 후 남아 있던 건수입니다. 테스트 환경과 시나리오는 [investory-loadtest](https://github.com/kb-investory/investory-loadtest)에 있습니다.

- **계좌 연동 데드락:** 삭제 쿼리의 잠금 범위를 계좌 단위로 좁히고, 쓰기 전용 동기화 트랜잭션의 격리 수준을 `READ_COMMITTED`로 낮췄습니다. ([#214](https://github.com/kb-investory/investory-backend/pull/214), [#215](https://github.com/kb-investory/investory-backend/pull/215))
- **성향 분석 요청 실패:** 9~13초 걸리던 동기 처리를 202 응답 + 폴링으로 바꾸고, 작업 큐가 가득 차도 요청이 500으로 실패하지 않게 했습니다. ([#209](https://github.com/kb-investory/investory-backend/pull/209))
- **시세 조회 N+1:** 분석 한 번에 최대 60번 나가던 조회를 배치 조회로 묶었습니다. ([#211](https://github.com/kb-investory/investory-backend/pull/211))

## 주요 설계

### 도메인끼리 직접 의존하지 않는 구조

기능별 패키지를 `presentation` / `domain` / `infra`로 나눴습니다. 다른 도메인의 데이터가 필요하면 자기 `domain`에 선언한 Port로 요청하고, 연결은 `infra`의 구현체가 맡습니다.

| 패키지 | 역할 |
|---|---|
| `auth` | 카카오·네이버·구글 로그인, JWT 발급 |
| `broker` | 증권사 연결, 계좌 동기화 |
| `ledger` | 거래 내역, 매수·매도 매칭, 보유 종목 |
| `market` | 종목 정보, 일별 시세 |
| `journal` | 투자일지, 거래별 매매 근거 |
| `tendency` | 투자성향 분석 |
| `principle` | 투자 원칙 추천과 저장 |
| `notification` | 알림과 수신 설정 |

### 부가 작업의 실패가 본 작업에 번지지 않는 이벤트 처리

성향 분석이 끝나면 이벤트를 발행하고, 원칙 추천과 알림은 각자의 스레드풀에서 비동기로 처리합니다. 거래 수집 알림은 롤백된 거래에 나가지 않도록 커밋된 뒤에만 만듭니다.

### 서비스 간 비밀키 공유가 없는 인증

JWT를 RS256으로 서명하고 공개키를 JWKS(`/.well-known/jwks.json`)로 제공합니다. 시뮬레이션 서버는 서명 키를 갖지 않고도 토큰을 검증할 수 있습니다.

## 실행

JDK 17이 필요합니다. 테스트는 DB나 외부 API 키 없이 실행됩니다.

```bash
./gradlew test
```

서버는 WAR로 빌드해 Tomcat 9 이미지로 실행합니다.

```bash
./gradlew clean build
docker build -t investory-backend .
```

실행하려면 [investory-db-migrations](https://github.com/kb-investory/investory-db-migrations)로 스키마를 만든 MySQL과 [`application.properties`](src/main/resources/application.properties)에 정의된 환경변수가 필요합니다. `KIS_ENABLED=false`, `LLM_ENABLED=false`로 두면 시세와 LLM은 가짜 구현체로 동작합니다.

## 기술 스택

Java 17, Spring MVC 5.3, Spring Security 5.8, MyBatis, MySQL, Gradle, JUnit 5, Docker, GitHub Actions
