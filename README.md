# CallOps Commerce · TASK-01

주문과 결제 장애를 실험할 로컬 백엔드입니다. 지금은 앱, DB, 외부 API 대역의 연결만 확인합니다. 상품과 주문 코드는 다음 과제에서 작성합니다.

## 처음 실행하기

이 폴더에서 Docker Desktop이 실행 중인지 확인합니다. 이 Mac에서는 상위 작업 공간의 work에 준비한 Corretto 21을 ./dev가 찾습니다. 다른 곳으로 옮기면 JDK 21을 설치하고 JAVA_HOME을 지정하세요. 전역 Gradle 설치는 필요 없습니다.

```sh
./dev test
./dev run
```

첫 명령은 임시 DB로 테스트한 뒤 종료됩니다. 두 번째 명령은 PostgreSQL과 WireMock을 시작하고 Spring Boot를 포그라운드에서 실행합니다. 처음에는 의존성과 컨테이너 이미지를 내려받습니다. Started CommerceApplication이 보이면 다른 터미널에서 확인하세요.

```sh
curl -fsS http://127.0.0.1:8080/actuator/health
curl -fsS http://127.0.0.1:18089/ping
```

각각 UP과 ok가 정상입니다. 첫 응답은 앱과 DB의 상태를, 두 번째 응답은 WireMock의 독립적인 동작을 확인합니다. 아직 앱에서 결제 요청을 보내지는 않습니다.

앱은 Ctrl+C로 종료합니다. 이어서 이 폴더에서 ./dev down을 실행하면 두 컨테이너가 내려가고 개발 데이터는 볼륨에 남습니다. ./dev up은 인프라만 시작하고 ./dev build는 테스트와 실행 JAR 생성을 수행합니다.

## 요청이 처리되는 과정

1. [dev](dev)가 처음 실행할 때 로컬 전용 DB 암호를 .env에 만듭니다. [Compose](infra/docker-compose.yml)가 이 암호로 PostgreSQL을 초기화합니다. .env는 Git에서 제외되며 기존 볼륨의 암호는 파일만 바꿔도 변경되지 않습니다.
2. Compose는 호스트 15432를 DB 컨테이너 5432로 연결합니다. 앱은 Mac에서 실행하므로 127.0.0.1:15432를 사용합니다. 컨테이너 내부에서 localhost는 그 컨테이너 자신입니다.
3. [Gradle Wrapper](commerce/gradle/wrapper/gradle-wrapper.properties)가 Gradle 버전과 배포 파일 체크섬을 고정합니다. [build.gradle](commerce/build.gradle)은 Java 21을 지정하고 Spring Boot의 의존성 관리로 라이브러리 버전을 맞춥니다. Web은 HTTP, Validation은 요청값 검증, JPA는 객체와 테이블 매핑, JDBC 드라이버는 실제 DB 통신을 담당합니다.
4. [local 설정](commerce/src/main/resources/application-local.yml)은 개발 DB와 결제 서버 대역의 주소를 정합니다. 앱과 컨테이너 포트는 이 컴퓨터에서만 접근하도록 바인딩했습니다.
5. Flyway가 [V1](commerce/src/main/resources/db/migration/V1__create_commerce_schema.sql)을 적용해 commerce 스키마를 만듭니다. 다음 과제에서 V2__create_products.sql로 commerce.products를 추가하세요. 적용된 V1을 수정하면 체크섬이 달라집니다.
6. [공통 설정](commerce/src/main/resources/application.yml)의 ddl-auto가 validate이므로 Hibernate는 엔티티와 테이블의 일치 여부를 검사합니다. 지금은 엔티티가 없어서 매핑 검증은 다음 과제부터 의미가 있습니다. open-in-view를 끄면 응답 직렬화 중 지연 로딩에 의존하지 않도록 서비스에서 필요한 데이터를 명시적으로 준비하게 됩니다.
7. Actuator는 health만 웹에 노출합니다. WireMock의 [ping 응답](infra/wiremock/mappings/ping.json)은 외부 결제사 없이 HTTP 연동을 연습하기 위한 시작점입니다.

## 직접 검증할 실험

앱과 개발 컨테이너를 종료한 상태에서 ./dev test를 실행해 보세요. Docker 엔진 자체는 켜 두세요. [테스트](commerce/src/test/java/dev/callops/commerce/CommerceApplicationTests.java)의 @ActiveProfiles("test")가 local 설정을 제외하고 @ServiceConnection이 임시 PostgreSQL의 접속 정보를 제공합니다. 매번 빈 DB에서 마이그레이션을 확인하므로 개발 데이터를 건드리지 않습니다.

개발 DB의 마이그레이션 이력을 보려면 ./dev up 후 다음 명령을 실행하세요. 첫 마이그레이션은 앱을 한 번 실행해야 적용됩니다.

```sh
docker compose --env-file .env -f infra/docker-compose.yml exec postgres psql -U callops -d commerce -c 'SELECT version, description, success FROM public.flyway_schema_history;'
```

**복습 질문**  
앱을 두 번 실행해도 V1이 한 번만 기록되는 이유는 무엇일까요? DB 컨테이너가 정상인데 앱에서 접속할 수 없다면 호스트 포트, DB 암호, 활성 프로필 중 무엇부터 확인하겠어요?
