<br>

# Week 12. 회고

<br>
<hr>

## 이번주에 배운 것

- Elasticsearch가 Lucene 위에 분산 저장, 복제, REST API를 얹은 검색·분석 엔진이고, 저장 후 refresh가 지나야 검색되는 **준실시간** 엔진이라는 것을 배웠다.
- 전문 검색이 LIKE보다 빠른 이유가 **역색인**이고, 분석기 (Character Filter → Tokenizer → Token Filter)가 저장 시점과 검색 시점에 똑같이 쓰인다는 것을 배웠다.
- text와 keyword, 동적 매핑과 정적 매핑의 차이, 그리고 match/term, bool 쿼리, wildcard, match_phrase와 BM25 점수 계산을 배웠다.
- 샤드와 레클리카의 배치에 따라 클러스터 색(green/yellow/red)이 정해지고, `_cat/shards`와 `allocation/explain`으로 원인을 찾는 순서를 익혔다.
- Bucket, Metric, Pipeline, Matrix 집계로 그룹별 통계, 고유 사용자 수, 백분위수, 이동 평균, 전월 대비 증감을 구하는 법과 집계 성능 원칙(`size: 0`, filter, 색인 시점 계산)을 배웠다.
- Logstash의 input → 큐 → filter → output 구조, Persistent Queue와 DLQ, 메시지 전달 보장 방식, 그리고 Docker Compose로 ELK + Kafka를 띄워 TCP와 Kafka 두 경로로 로그를 받는 구성을 배웠다.
- Spring Boot에서 JSON 구조화 로그를 남기고, MDC로 request_id를 붙이고, `kv()`로 비즈니스 값을 필드로 넘기는 법과 날짜별 인덱스·인덱스 템플릿·ILM으로 로그를 관리하는 법을 배웠다.
- User Activity 로그를 세 겹 필드로 설계하고, `dynamic: strict`와 `event_id`로 품질을 강제하며, `filters` + `cardinality`와 EQL `sequence`로 퍼널을 분석하는 법을 배웠다.

<br>

## 헷갈렸던 점

### 전문 검색은 왜 LIKE보다 빠르고, term은 왜 0건이 나오나

처음엔 둘 다 결국 글자를 찾는 일인데 왜 다른지 몰랐다. 차이는 **언제 일을 하느냐**였다. LIKE는 검색할 때마다 모든 행을 읽고, 전문 검색은 저장할 때 미리 문장을 쪼개 "단어" → "문서" 사전을 만들어 둔다. 그리고 그 사전을 만들 때와 검색어를 처리할 때 **같은 분석기**를 쓰기 때문에 `RUNNING`으로 찾아도 `running` 문서가 나온다.

이 원리를 알고 나니 text 필드에 `term`을 쓰면 0건이 나오는 이유도 같이 풀렸다. 저장된 값은 이미 `john`으로 바뀌었는데 term은 검색어를 분석하지 않고 `John` 그대로 찾는다. **저장된 모양과 검색어 모양이 같아야 맞는다**는 한 문장으로 역색인, 분석기, match/term이 모두 이어졌다.

### Yellow는 왜 고장인가

노란색이라 잘못된 줄 알았는데, Primary는 모두 배치되어 읽기·쓰기는 정상이고 Replica만 갈 곳이 없는 상태였다. 특히 **노드가 1대인데 Replica를 1 이상 두면 항상 Yellow**다. Replica는 Primary와 같은 노드에 둘 수 없기 때문이다. 예비 타이어 없이 달리는 차처럼 당장은 괜찮지만, 그 노드가 죽으면 사본이 없다. 반대로 Red는 Primary가 빠져 그 샤드를 아예 못 읽는 상태이고, 클러스터 색은 가장 나쁜 인덱스를 따를 뿐이라 다른 인덱스는 정상일 수 있다는 점도 같이 기억했다.

### filter가 있을 때 should는 왜 조건이 안 되나

`filter`로 전자제품을 거르고 `should`에 서울, 부산을 넣었는데 대구 주문도 나와서 이상했다. bool에 `must`나 `filter`가 하나라도 있으면 `should`는 **맞으면 점수를 더 주는 역할**로만 바뀐다. "둘 중 하나는 반드시"로 쓰려면 `minimum_should_match: 1`을 붙여야 한다. 같은 매락에서 "맞다/아니다"만 가르는 조건은 점수가 필요 없으니 `must`가 아니라 `filter`에 두는 편이 캐시까지 되어 빠르다는 것도 이해했다.

### `@timestamp`와 시간대가 왜 계속 어긋나나

이번 주에 가장 여러 번 걸린 문제였다. date_histogram에서 한국 시간 3월 1일 아침 주문이 2월 버킷에 들어갔고, Logstash에서는 `@timestamp`가 로그가 찍힌 시간이 아니라 **Logstash가 받은 시각**이었고, 일별·월별 인덱스 이름 `%{+YYYY.MM.dd}`는 UTC 날짜라서 오전 9시 전 로그가 전날 인덱스로 갔다.

처음엔 각각 다른 버그처럼 보였지만, 모두 **저장은 UTC, 해석과 표시에 시간대를 맞춘다**는 원칙 하나로 설명됐다. 그래서 발생 시각은 date 필터로 `@timestamp`에 옮기고, 시간대 없는 문자열은 `timezone`을 주고, 집계에는 `time_zone`을 주고, 인덱스 경계가 UTC인 것은 그대로 두되 조회를 와일드카드로 하면 된다.

### strict면 이상한 값도 다 막아주는 줄 알았다.
`dynamic: strict`를 걸면 약속 밖의 데이터는 전부 거부되는 줄 알았다. 실제로 strict가 보는 것은 **필드 이름**이고, `event_type`이 keyword라 `purchase_complete`같은 사전 밖 값은 그대로 들어간다. **구조는 strict가, 값은 코드(enum)나 Logstash가** 지켜야 했다. 게다가 원래는 아무 문제 없었던 Logstash 자동 필드 (`@version`, `tags`, `event.original`)가 strict에서는 **내가 보낸 적 없는 필드 때문에 문서가 거부되는** 원인이 됐다. 이걸 `remove_field`로 지울 때도 `@timestamp`를 지우기 전에 월 이름을 [`@metadata`]에 먼저 계산해 둬야 해서, filter의 순서까지 신경 써야 한다는 것을 알게 됐다.

<br>

## 새롭게 알게 된 것

- 문서를 넣고 바로 검색하면 안 나올 수 있다. 기본 1초 refresh가 지나야 하고, 테스트에서는 `?refresh=true`를 붙인다.
- 동적 매핑은 문자열 `text`와 `.keyword` 두 개로 만든다. 첫 문서의 값이 타입을 굳히므로 `"age": "30"`을 먼저 넣으면 범위 검색이 안 된다.
- 어간 추출 결과는 실제 단어가 아니어도 된다. `engine` → `engin` 은 같은 뿌리끼리 묶는 표식일 뿐이다. 한국어는 Nori 형태소 분석기가 필요하다.
- Primary 샤드 수는 `hash(_id) % Primary 수` 위치를 정하기 때문에 못 바꾸고, Replica 수는 언제든 바꿀 수 있다.
- 노드가 죽으면 Replica가 Primary로 승격된다. 그래서 2대 중 1대가 죽어도 Red가 아니라 Yellow다.
- 없는 필드로 집계하면 오류 없이 빈 버킷이 나온다. 결과가 비면 `_mapping`부터 본다.
- cardinality는 HyperLogLog++로 메모리를 고정하고 추정하는 근사값이고, 응답 시간은 평균보다 p95, p99가 체감을 잘 보여준다.
- moving_fn은 기본으로 현재 버킷을 빼고 계산한다. 현재 달까지 포함하려면 `shift: 1`이다.
- Persistent Queue를 켜야 At-least-once가 되고, 그 중복은 "처리는 됐는데 ACK만 사라진" 경우에 생긴다.
- conf 파일을 여러 개 두어야 한 파이프라인이면 하나로 합친다. 흐름을 나누려면 `pipelines.yml`이 필요하다.
- 컨테이너 안의 `localhost`는 자기 자신이고, Kafka는 처음 접속한 주소가 아니라 `ADVERTISED_LISTENERS` 주소로 다시 붙는다.
- MDC는 스레드에 붙는다. 톰캣 스레드는 재사용되므로 `afterCompletion`에서 `MDC.clear()`를 하지 않으면 다른 요청 로그에 값이 섞인다.
- `log.error("...", e)`처럼 예외를 마지막 인자로 넘겨야 `stack_trace`가 남는다.
- `start_position → "beginning"`은 처음 보는 파일에만 적용되고, 중복 여부는 sincedb가 결정한다.
- ES 8은 와일드카드 삭제를 기본적으로 막고, `logs-*-*` 이름은 데이터 스트링으로 만든다.
- 인덱스 템플릿은 이후에도 생기는 인덱스에만 적용된다. `ip`타입이면 CIDR 대역으로 검색할 수 있다.
- object 배열은 필드별로 납작헤가 저장되어 객체 안의 짝이 사라진다. 짝이 중요하면 `nested`다.
- `_id = event_id`면 재전송이 덮어쓰기 (`result: updated, _version: 2`)로 끝나고, "있으면 실패"가 필요하면 `_created`로 본다.
- 퍼널은 이벤트 수가 아니라 고유 사용자 수로 보고, `filters` 집계는 수서를 모르므로 순서와 기간은 **EQL `sequence`** 로 본다.

<br>

## 마무리

Week 11에서도 Pod는 일회용이라 지워지면 그 안의 로그도 함께 사라진다는 것을 배웠는데, 이번 주가 그 답이었다. 로그를 컨테이너 밖 한 곳에 모으고, Kafka를 버퍼로 두고, Docker Compose의 `depends_on` 과 healthcheck로 띄우는 순서를 맞췄다. 새로 배운 도구가 많았지만 **지난 주들의 개념이 "로그"라는 하나의 흐름 위에서 다시 만난 것**이라고 보니 훨씬 덜 낯설었다.

이번 주에 가장 크게 남은 것은 **검색도 로그도 "나중"이 아니라 "저장할 때" 결정된다는** 점이다. 전문 검색은 저장할 때 미리 쪼개 둔 역색인 덕분에 빠르고, 집계는 색인 시점에 계산해 둔 필드 덕분에 빠르며, 로그는 그때 남기지 않은 필드를 나중에 만들 수 없다. 그래서 앞으로 검색이나 로그를 다룰 때는 쿼리부터 고치기보다 **매핑과 필드 설계가 질문에 맞는지부터 확인하고, 그 약속을 사람의 주의가 아니라 템플릿(strict), event_id, ILM 같은 장치로 강제하는 습관**을 들여야겠다는 결론을 얻었다.

<br>
