<br>

# Week 12 - Day 03. 회고

<br>

## 오늘 배운 것
- MSA에서 로그를 한 곳에 모아야 하는 이유와 Elastic Stack(Beats, Kafka, Logstash, Elasticsearch, Kibana)의 역할을 배웠다.
- Logstash가 input → 큐 → filter → output 순서로 이벤트를 처리하고, Persistent Queue와 DLQ로 유실을 막는다는 것을 배웠다.
- At-most-once, At-least-once, Exactly-once의 차이와, 실무에서는 At-least-once + 중복 제거를 쓴다는 것을 배웠다.
- grok, date, mutate, 조건문, `@metadata`로 이벤트를 가공하는 법을 배웠다.
- Docker Compose로 ELK + Kafka를 띄우고, TCP와 Kafka 두 경로로 로그를 받아 경로별 인덱스에 넣는 구성을 봤다.
- Spring Boot에서 logstash-logback-encoder로 JSON 로그를 남기고, MDC로 request_id를 붙이고, `kv()`로 비즈니스 값을 필드로 남기는 법을 배웠다.
- file input과 sincedb의 동작, 날짜별 인덱스·인덱스 템플릿·ILM으로 로그를 관리하는 법을 배웠다.

<br>

## 헷갈렸던 점

### `@timestamp`는 언제의 시각인가
처음엔 `@timestamp`가 당연히 로그가 찍힌 시간이라고 생각했다. 실제로는 **Logstash가 이벤트를 받은 시각**이 기본값이다. 평소에는 몇 초 차이라 티가 안 나지만, Kafka에 로그가 몇 시간 밀려 있다가 처리되면 Kibana 그래프에 처리한 시간으로 찍힌다. 그래서 이벤트 안의 `timestamp`를 `date` 필터로 `@timestamp`로 옮겨야 한다. 여기에 시간대 문제가 두 번 겹친다.

- 로그 문자열에 시간대가 없으면 `date`가 UTC로 읽는다. → `timezone => "Asia/Seoul" 필요`
- 인덱스 이름의 `${+YYYY.MM.dd}`는 UTC 날짜다. → 한국 시간 오전 9시 전 로그는 전날 인덱스

이제 date_histogram의 `time_zone`과 같은 종류의 문제라서, **시간 저장은 UTC, 해석과 표시에서 시간대를 맞춘다**는 원칙으로 묶어서 기억하기로 했다.

### 컨테이너 안에서 `localhost:9092`가 왜 안 되나
내 PC에서 Python 으로는 `localhost:9092`로 잘 붙는데, Logstash 설정에 같은 주소를 넣으면 연결이 안 된다. 컨테이너 안에서 `localhost`는 **그 컨테이너 자신**이기 때문이다. 게다가 Kafka는 처음 접속한 주소가 아니라 브로커가 알려주는 `ADVERTISED_LISTENERS` 주소로 다시 붙기 때문에, 호스트용(`localhost:9092`)과 컨테이너용(`kafka:29092`) 리스너를 따로 광고해야 한다. 

### conf 파일을 두 개 두면 알아서 나뉘는 줄 알았다.
`applog.conf`와 `logstash.conf`가 따로 있으니 파이프라인도 따로 도는 줄 알았다. 하나의 파이프라인이 폴더의 conf를 읽으면 **전부 이어 붙여서 하나로** 만들기 때문에, TCP 로그가 service-logs 인덱스로 가게 된다. 서로 다른 흐름은 `pipelines.yml`에 `pipeline.id`를 나눠 등록해야 한다.

### sincedb와 start_position의 관계
`start_position => "beginning"` 이면 매번 처음부터 읽는 줄 알았다. 이 옵션은 **처음 보는 파일**에만 적용되고, 한 번 읽은 파일은 sincedb에 적힌 위치부터 이어 읽는다. 실습에서 재시작할 때마다 처음부터 다시 읽힌 건 `sincedb_path`를 `/dev/null`로 둬서 책갈피를 버렸기 때문이다. 결국 **중복 여부는 sincedb가 결정**한다.

<br>

## 새롭게 알게 된 것

- **Persistent Queue를 켜야 At-least-once가 된다.** 기본 메모리 큐는 Logstash가 죽으면 큐 안의 이벤트를 잃는다.
- **At-least-once의 중복은 "처리는 됐는데 ACK만 사라진" 경우**에 생긴다. 그래서 받는 쪽에서 `event_id`를 `_id`로 써서 막는다.
- **`[@metadata]` 는 Elasticsearch에 저장되지 않는다.** 인덱스 이름처럼 중간 계산용 값을 두는 곳이다.
- **ES 8은 `logs-*-*` 이름을 데이터 스트림으로 만든다.** 일반 인덱스로 쓰려면 다른 접두사를 쓴다.
- **Kafka에 user_id를 key로 보내면 사용자별 순서가 보장된다.** 같은 key는 같은 파티션으로 가기 때문이다.
- **MDC는 스레드에 붙는다.** 톰캣 스레드는 재사용되므로 `afterCompletion`에 `MDC.clear()`를 안 하면 다른 요청 로그에 값이 섞인다.
- **`log.error("...", e)` 처럼 예외를 마지막 인자로 넘겨야** JSON에 `stack_trace` 필드가 남는다.
- **`kv()`를 쓰면 값이 메시지 문자열이 아니라 독립 필드**가 되어 검색과 합계가 가능하다.
- **Spring Boot 3.4부터는 `logging.structured.format.file: logstash` 만으로 JSON 로그**를 남길 수 있다.
- **ES 8은 와일드카드 삭제를 기본으로 막는다.** 조회는 와일드카드, 삭제는 정확한 이름이다.
- **인덱스 템플릿은 이후에 생기는 인덱스에만 적용**된다. 이미 만들어진 인덱스의 매핑은 그대로다.
- **`ip` 타입이면 CIDR 대역으로 검색**할 수 있다.

<br>

로그는 **처음부터 JSON으로, request_id를 붙여서** 남기는 게 절반이고, 나머지 절반은 Logstash에서 **시간을 실제 발생 시각으로 맞추고,** Elasticsearch에서 **날짜별로 나눠 정책대로 지우는 것**이라는 게 오늘 가장 크게 남았다.

<br>

