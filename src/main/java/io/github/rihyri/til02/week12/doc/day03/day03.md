<br>

# Week 12 - Day 03. Logstash와 ELK 파이프라인

<br>

이번 수업은 **로그를 왜 한 곳에 모으나 → Logstash 파이프라인 구조 → ELK + Kafka 구성 → Spring Boot 구조화 로그 → 로그 인덱스 관리 → 튜닝과 트러블슈팅** 순서로 진행됐다. 핵심은 **로그를 처음부터 JSON으로 남기고(구조화), Logstash는 받아서 시간과 인덱스 이름만 정리해 넘기며, 쌓이는 인덱스는 템플릿과 ILM으로 관리한다**는 흐름이다.

> 명령은 Windows PowerShell 기준으로 `curl.exe`로 적었다. PowerShell의 `curl`은 `Invoke-WebRequest`의 별칭이라 옵션이라 다르게 동작한다. Elasticsearch 요청은 Kibana Dev Tools(`localhost:5601` → Management → Dev Tools)에 그대로 붙여 넣어도 된다.

<br>

## 1. 로그를 한 곳에 모으는 이유
- MSA에서는 요청 하나가 여러 서비스, 여러 컨테이너를 거친다. 서버에 하나씩 들어가 파일을 열어 보는 방식으로는 추적이 안 된다.
- 컨테이너나 Pod가 지워지면 그 안의 로그도 같이 사라진다.
- 그래서 모든 서비스의 로그를 **실시간으로 모아 저장하고, 검색·분석하는 곳**을 따로 둔다.

<br>

### 1.1 Elastic Stack 구성

<table>
    <thead>
        <tr>
			<th>구성 요소</th>
			<th>하는 일</th>
		</tr>
    </thead>
    <tbody>
        <tr>
            <td>Beats (Filebeat 등)</td>
            <td>각 서버에서 로그를 읽어 보내는 가벼운 수집기</td>
        </tr>
        <tr>
            <td>Kafka (선택)</td>
            <td>수집기와 Logstash 사이의 버퍼</td>
        </tr>
        <tr>
            <td>Logstash</td>
            <td>받아서(input) 가공하고(filter) 내보낸다. (output)</td>
        </tr>
        <tr>
            <td>Elasticsearch</td>
            <td>저장, 검색, 집계</td>
        </tr>
        <tr>
            <td>Kibana</td>
            <td>검색 화면, 차트, 대시보드</td>
        </tr>
    </tbody>
</table>

**Kafka를 사이에 두면** 좋은 점은 세 가지다.

- 트래픽이 몰리거나 Elasticsearch가 느려져도 로그가 Kafka에 쌓여 있다가 처리되므로 **잃어버리지 않는다.**
- 로그를 보내는 앱은 Logstash, Elasticsearch 상태를 신경 쓰지 않아도 된다.
- 같은 토픽을 여러 컨슈머가 읽을 수 있고, 오프셋을 되돌려 **다시 처리**할 수 있다.

<br>
<hr>

## 2. Logstash 파이프라인

<br>

### 2.1 구조 

```text
input { }    # 어디서 받나: tcp, kafka, file, beats, http, jdbc ...
filter { }   # 어떻게 바꾸나: json, grok, date, mutate ... (생략 가능)
output { }   # 어디로 보내나: elasticsearch, kafka, file, stdout ...
```

- **이벤트 :** Logstash가 다루는 데이터 한 건. 보통 로그 한 줄이 이벤트 하나이고, 필드를 가진 JSON처럼 다뤄진다.
- **자동으로 붙는 필드 :** `@timestamp` (기본은 Logstash가 **받은** 시각), `@version`, `host`, `event.original` 등
- **코덱 :** input/output에서 데이터 형식을 바꾼다.

<table>
    <thead>
        <tr>
			<th>코덱</th>
			<th>하는 일</th>
		</tr>
    </thead>
    <tbody>
        <tr>
            <td>plain</td>
            <td>문자열 그대로 message 필드에 넣음</td>
        </tr>
        <tr>
            <td>json</td>
            <td>JSON을 필드로 펼침</td>
        </tr>
        <tr>
            <td>json_lines</td>
            <td>줄바꿈 기준으로 JSON을 하나씩 잘라 처리 (TCP 스트림용)</td>
        </tr>
        <tr>
            <td>rubydebug</td>
            <td>사람이 읽기 좋게 출력 (stdout 디버깅용)</td>
        </tr>
    </tbody>
</table>

<br>

### 2.2 내부 흐름과 큐

```text
input ──▶ [큐] ──▶ worker 여러 개가 batch 단위로 filter → output
          메모리 큐(기본) 또는 디스크 큐(queue.type: persisted)
```

<table>
    <thead>
        <tr>
			<th></th>
			<th>메모리 큐 (기본)</th>
			<th>Persistent Queue</th>
		</tr>
    </thead>
    <tbody>
        <tr>
            <td>속도</td>
            <td>빠름</td>
            <td>조금 느림</td>
        </tr>
        <tr>
            <td>Logstash가 죽으면</td>
            <td>큐에 있던 이벤트 유실</td>
            <td>재시작 이어서 처리</td>
        </tr>
        <tr>
            <td>보장</td>
            <td>—</td>
            <td>At-least-once</td>
        </tr>
    </tbody>
</table>

- **Dead Letter Queue(DLQ) :** Elasticsearch가 거부한 문서(매핑 오류 등)을 따로 모아 두었다가 나중에 확인·재처리한다. `logstash.yaml` 에서 `dead_letter_queue.enable : true`로 켠다. 
- **역압(back pressure) :** output이 느려지면 input이 받는 속도를 자동으로 늦춘다.

<br>

### 2.3 메시지 전달 보장 방식

<table>
    <thead>
        <tr>
			<th>방식</th>
			<th>유실</th>
			<th>중복</th>
			<th>동작</th>
		</tr>
    </thead>
    <tbody>
        <tr>
            <td>At-most-once</td>
            <td>가능</td>
            <td>없음</td>
            <td>보내고 끝. 확인하지 않음</td>
        </tr>
        <tr>
            <td>At-least-once</td>
            <td>없음</td>
            <td>가능</td>
            <td>ACK가 올 때까지 다시 보냄</td>
        </tr>
        <tr>
            <td>Exactly-Once</td>
            <td>없음</td>
            <td>없음</td>
            <td>가장 이성적이지만 비용이 큼</td>
        </tr>
    </tbody>
</table>

At-least-once에서 중복이 생기는 경우는 **받는 쪽이 처리했는데 ACK만 사라진** 때다. 보내는 쪽은 실패로 알고 다시 보낸다. 그래서 실무에서는 At-least-once로 보내고, 받는 쪽에서 **중복을 걸러 낸다.**

<br>

### 2.4 grok + date - 텍스트 로그를 필드로

JSON이 아닌 로그(Nginx 접근 로그, 레거시 로그)는 grok으로 잘라 필드를 만든다.

```bash
# 원본
2026-10-17 10:15:30 ERROR [order-api] Payment failed orderId=1234

filter {
  grok {
    match => { "message" => "%{TIMESTAMP_ISO8601:timestamp} %{LOGLEVEL:level} \[%{DATA:service}\] %{GREEDYDATA:msg}" }
  }
  date {
    match    => ["timestamp", "yyyy-MM-dd HH:mm:ss"]
    timezone => "Asia/Seoul"
  }
}

# 결과
{ "timestamp": "2026-10-17 10:15:30", "level": "ERROR", "service": "order-api", "msg": "Payment failed orderId=1234" }
```

- `%{패턴:필드명}` 형식이다. `TIMESTAMP_ISO8601`, `LOGLEVEL`은 미리 이름 붙여 둔 정규식이다.
- 로그 시간에 시간대 정보가 없으면 `date`는 UTC로 본다. 한국 시간이면 `timezone`을 꼭 줘야 9시간 밀리지 않는다.
- grok은 정규식이라 CPU를 많이 쓴다. **앱이 JSON으로 남기면 grok 자체가 필요 없다.**

<br>

### 2.5 조건문과 `@metadata`

```bash
filter {
  if [level] == "ERROR" { mutate { add_tag => ["alert"] } }

  if "kafka" in [tags] {
    mutate { add_field => { "[@metadata][source]" => "kafka" } }
  }
}
output {
  elasticsearch { index => "applog-%{[@metadata][source]}-%{+YYYY.MM.dd}" }
}
```

- `[@metadata]`는 **파이프라인 안에서만 쓰는 임시 필드**다. Elasticsearch에 저장되지 않는다. 인덱스 이름 계산처럼 중간에 필요한 값을 둔다.
- `%{필드}`는 필드 값을 문자열에 끼워 넣는다.
- `${+YYYY.MM.dd}`는 `@timestamp`의 날짜인데 **UTC 기준**이다. 한국 시간 오전 9시 전 로그는 **다른 날짜 인덱스**에 들어간다.

<br>
<hr>

## 3. ELK + kafka 실습 구성 

```text
day-03
├── docker-compose.yml
├── elasticsearch/   Dockerfile, config/elasticsearch.yml
├── logstash/        Dockerfile, config/logstash.yml, config/pipelines.yml
│                    pipeline/applog.conf (TCP, Kafka)
│                    pipeline/logstash.conf (Spring Boot 로그 파일)
├── kibana/          Dockerfile, config/kibana.yml
├── examples/1.json  TCP 전송용 샘플
├── python/kafka-python.py   Kafka로 사용자 활동 로그 발행
├── spring-java-02/  Spring Boot JSON 로그 예제
└── elk-app/         Spring Boot 기본 구조화 로그 예제
```

<br>

### 3.1 파이프라인을 둘로 나누는 이유

`pipelines.yaml`에 **applog**와 **service-logs** 두 파이프라인을 등록해 동시에 돌린다. `.conf` 파일 여러개를 한 파이프라인에 넣으면 Logstash가 하나로 합쳐 버려서, **모든 input의 이벤트가 모든 output으로** 간다. TCP 로그가 service-logs 인덱스에도 들어가는 식이다.

```yaml
# logstash/config/pipelines.yml (예시)
- pipeline.id: applog
  path.config: "/usr/share/logstash/pipeline/applog.conf"
- pipeline.id: service-logs
  path.config: "/usr/share/logstash/pipeline/logstash.conf"
```

<br>

### 3.2 docker-compose에서 볼 부분

<table>
    <thead>
        <tr>
			<th>항목</th>
			<th>포인트</th>
		</tr>
    </thead>
    <tbody>
        <tr>
            <td>설정 파일</td>
            <td>바인드 마운트(:ro). 설정만 바꿨으면 재빌드 없이 docker compose restart 서비스명</td>
        </tr>
        <tr>
            <td>ES 데이터 볼륨</td>
            <td>컨테이너 안 /usr/share/elasticsearch/data 에 연결해야 컨테이너를 다시 만들어도 남는다.</td>
        </tr>
        <tr>
            <td>depends_on + service_healthy</td>
            <td>ES와 Kafka가 healthcheck를 통과한 뒤 Logstash를 띄운다. 없으면 Logstash가 먼저 떠서 연결 오류를 반복</td>
        </tr>
        <tr>
            <td>Kafka 이미지</td>
            <td>apache/kafka KRaft 모드 (ZooKeeper 없음)</td>
        </tr>
        <tr>
            <td>ES 설정</td>
            <td>discovery.type: single-node, 실습용 xpack.security.enabled: false (운영은 반드시 true)</td>
        </tr>
        <tr>
            <td>Kibana 설정</td>
            <td>elasticsearch.hosts 에 서비스 이름 http://elasticsearch:9200</td>
        </tr>
    </tbody>
</table>

<br>

### 3.3 Kafka 리스너를 두 개 두는 이유

Kafka 클라이언트는 처음 접속한 뒤, 브로커가 알려 주는 주소 (`ADVERTISED_LISTENERS`)로 **다시** 접속한다.

```yaml
KAFKA_LISTENERS: PLAINTEXT://:9092,INTERNAL://:29092,CONTROLLER://:29093
KAFKA_ADVERTISED_LISTENERS: PLAINTEXT://localhost:9092,INTERNAL://kafka:29092
```

<table>
    <thead>
        <tr>
			<th>클라이언트</th>
			<th>위치</th>
			<th>접속 주소</th>
		</tr>
    </thead>
    <tbody>
        <tr>
            <td>kafka-python.py</td>
            <td>내 PC</td>
            <td>localhost:9092</td>
        </tr>
        <tr>
            <td>Logstash</td>
            <td>컨테이너 안</td>
            <td>kafka:29092</td>
        </tr>
    </tbody>
</table>

컨테이너 안에서 `localhost`는 **그 컨테이너 자신**이다. Logstash에 `localhost:9092`를 주면 Kafka에 닿지 않는다.

<br>

### 3.4 applog.config - TCP와 Kafka를 받아 경로별 인덱스로 

```yaml
input {
  tcp   { port => 5001  codec => json_lines  tags => ["tcp"] }
  kafka {
    bootstrap_servers => "kafka:29092"
    topics            => ["user-activity"]
    group_id          => "logstash"
    auto_offset_reset => "earliest"   # 처음 붙는 그룹이면 토픽 처음부터
    codec             => json
    tags              => ["kafka"]
  }
}

filter {
  if [timestamp] {
    date { match => ["timestamp", "ISO8601"]  target => "@timestamp"  remove_field => ["timestamp"] }
  }
  if "kafka" in [tags] { mutate { add_field => { "[@metadata][source]" => "kafka" } } }
  else                 { mutate { add_field => { "[@metadata][source]" => "tcp" } } }
}

output {
  elasticsearch {
    hosts => ["http://elasticsearch:9200"]
    index => "applog-%{[@metadata][source]}-%{+YYYY.MM.dd}"   # applog-kafka-2026.10.17
  }
  stdout { codec => rubydebug }
}
```

- **date 필터가 중요한 이유 :** 없으면 `@timestamp`가 Logstash가 받은 시각이 된다. Kafka에 몇 시간 밀려 있던 로그를 나중에 처리하려면 Kibana 시간 그래프에 **처리한 시각**으로 찍혀 실제와 달라진다.
- **인덱스 이름 :** ES 8에는 `logs-*-*` 이름을 **데이터 스트림**으로 만드는 기본 템플릿이었다. 일반 인덱스로 실습하려고 `applog-*` 처럼 다른 접두사를 쓴다.
- Kafka 쪽 이벤트는 `kafka-python.py`가 `user_id`를 **Key**로 보낸다. 같은 Key는 같은 파티션에 들어가므로 **한 사용자의 이벤트 순서가 유지**된다.

<br>

### 3.5 실행과 확인 명령

```bash
# 실행 / 상태
docker compose up -d --build
docker compose ps
docker compose logs -f logstash

# 1) TCP: 샘플 JSON을 한 줄로 만들어 5001 포트로 전송 (json_lines는 끝에 줄바꿈 필요)
$json = (Get-Content examples/1.json -Raw | ConvertFrom-Json | ConvertTo-Json -Compress -Depth 10)
$c = New-Object System.Net.Sockets.TcpClient("localhost", 5001)
$w = New-Object System.IO.StreamWriter($c.GetStream()); $w.WriteLine($json); $w.Flush(); $c.Close()

# 2) Kafka: 사용자 활동 로그 발행
pip install kafka-python
python python/kafka-python.py

# 인덱스가 생겼는지
curl.exe "localhost:9200/_cat/indices/applog-*?v"
curl.exe "localhost:9200/applog-kafka-*/_search?size=1&pretty"
```

<br>
<hr>

## 4. Spring Boot 구조화 로그

<br>

### 4.1 왜 JSON으로 남기나

```bash
# 텍스트 로그 → Logstash에서 grok으로 잘라야 함
2026-10-17 10:15:30.123  INFO 1234 --- [nio-8080-exec-1] c.s.e.j.c.LogController : User 7 accessed their profile

# JSON 로그 → json 코덱 하나로 바로 필드가 됨
{"@timestamp":"2026-10-17T10:15:30.123+09:00","level":"INFO","message":"User 7 accessed their profile","request_id":"9f1c...","application":"java-02"}
```

- 파싱 비용이 없고, 로그 문구가 바뀌어도 패턴이 깨질 일이 없다.
- Kibana에서 `level : "ERROR" and request_id : "9f1c..."` 처럼 **필드 단위로 검색·집계**할 수 있다.

<br>

### 4.2 전체 흐름

```text
Spring Boot (호스트에서 bootRun, LogstashEncoder)
   │  한 줄 = JSON 하나
   ▼
spring-java-02/logs/application.log   ── 바인드 마운트 ──▶ Logstash 컨테이너 /log
                                                              │ file input
                                                              ▼
                                         Elasticsearch: service-logs-java-02-YYYY.MM.dd
                                                              ▼
                                                     Kibana (Discover, Lens)
```

<br>

### 4.3 logback 설정 핵심

```gradle
implementation 'net.logstash.logback:logstash-logback-encoder:8.1'
```

```xml
<!-- src/main/resources/logback-spring.xml (핵심만) -->
<appender name="FILE" class="ch.qos.logback.core.rolling.RollingFileAppender">
  <file>logs/application.log</file>
  <encoder class="net.logstash.logback.encoder.LogstashEncoder">
    <includeMdc>true</includeMdc>
    <customFields>{"application":"java-02","env":"local"}</customFields>
  </encoder>
  <rollingPolicy class="ch.qos.logback.core.rolling.SizeAndTimeBasedRollingPolicy">
    <fileNamePattern>logs/application-%d{yyyy-MM-dd}.%i.log</fileNamePattern>
    <maxFileSize>100MB</maxFileSize>
    <maxHistory>30</maxHistory>
    <totalSizeCap>3GB</totalSizeCap>
  </rollingPolicy>
</appender>
<!-- STDOUT 은 기본 CONSOLE_LOG_PATTERN, root 에 FILE + STDOUT 둘 다 연결 -->
```

<table>
    <thead>
        <tr>
			<th>설정</th>
			<th>역할</th>
		</tr>
    </thead>
    <tbody>
        <tr>
            <td>파일은 JSON, 콘솔은 기본 패턴</td>
            <td>사람은 터미널을 읽고, Logstash는 파일을 기계적으로 읽는다.</td>
        </tr>
        <tr>
            <td>includeMdc</td>
            <td>MDC값(request_id 등)이 JSON 필드로 들어간다.</td>
        </tr>
        <tr>
            <td>customFields의 application</td>
            <td>Logstash 인덱스 이름 service-logs-${[application]}-... 에 쓰인다.</td>
        </tr>
        <tr>
            <td>롤링 정책</td>
            <td>없으면 파일 하나가 끝없이 꺼진다. 날짜 + 100MB 단위로 자르고 30일 / 3GB를 넘으면 오래된 것부터 지운다.</td>
        </tr>
    </tbody>
</table>

> Spring Boot 3.4부터는 라이브러리 없이 `logging.structured.format.file: logstash` 설정만으로 JSON 파일 로그를 남길 수 있다. (`elk-app` 예제)

<br>

### 4.4 MDC - 요청 하나의 로그를 묶는 열쇠

MDC는 **현재 스레드**에 키-값을 넣어 두면, 그 스레드가 남기는 모든 로그에 자동으로 붙여주는 기능이다.

```java
@Component
public class MdcLoggingInterceptor implements HandlerInterceptor {

    @Override
    public boolean preHandle(HttpServletRequest req, HttpServletResponse res, Object handler) {
        String requestId = req.getHeader("X-Request-Id");      // 게이트웨이가 준 값 우선
        if (requestId == null || requestId.isBlank()) {
            requestId = UUID.randomUUID().toString();
        }
        MDC.put("request_id", requestId);
        MDC.put("client_ip", req.getRemoteAddr());
        MDC.put("http_method", req.getMethod());
        MDC.put("request_uri", req.getRequestURI());
        res.setHeader("X-Request-Id", requestId);               // 응답에도 돌려준다
        return true;
    }

    @Override
    public void afterCompletion(HttpServletRequest req, HttpServletResponse res, Object handler, Exception ex) {
        MDC.clear();   // 톰캣 스레드는 재사용된다 → 안 비우면 다음 요청 로그에 섞인다
    }
}
```

`WebMvcConfigurer.addInterceptors()`에 등록하면 모든 요청에 적용된다.

- Kibana에서 `request_id : "..."` 로 검색하면 **한 요청이 남긴 로그만** 모아 볼 수 있다.
- 응답 헤더의 `X-Request-Id`를 사용자나 CS가 전달해주면 해당 요청 로그로 바로 찾아갈 수 있다.
- Micrometer Tracing을 쓰면 `traceId`, `spanId`가 MDC에 자동으로 들어가 **서비스를 넘나드는 요청**도 하나로 묶인다.

<br>

### 4.5 `kv()` - 값을 메세지가 아닌 필드로 

```java
import static net.logstash.logback.argument.StructuredArguments.kv;

log.info("user activity {}",
         kv("event_type", request.eventType()),
         kv("event_id", eventId),
         kv("user_id", request.userId()),
         kv("price", request.price()),
         kv("log_type", "user_activity"));
```

```json
{"message":"user activity event_type=add_to_cart","event_type":"add_to_cart","user_id":"user_001","price":35000,"log_type":"user_activity", ...}
```

`"User 7 added product 1001"` 처럼 문자열에 섞으면 검색·합계가 어렵다. `kv()`를 쓰면 `event_type`, `price`가 **독립된 필드**가 되어 `log_type : "user_activity" and event_type : "add_to_cart"`로 검색하고 `price`로 합계를 낼 수 있다. 

<br>

### 4.6 로그 레벨 (간단히)

<table>
    <thead>
        <tr>
			<th>레벨</th>
			<th>언제</th>
			<th>예 (LogController)</th>
		</tr>
    </thead>
    <tbody>
        <tr>
            <td>INFO</td>
            <td>정상 흐름</td>
            <td>홈 접속, 프로필 조회</td>
        </tr>
        <tr>
            <td>WARN</td>
            <td>처리는 됐지만 지켜봐야 함</td>
            <td>느린 응답 감지</td>
        </tr>
        <tr>
            <td>ERROR</td>
            <td>실패</td>
            <td>예외. 예외 객체를 마지막 인자로 넘겨야 stack_trace가 남는다.</td>
        </tr>
    </tbody>
</table>

```powershell
curl.exe localhost:8080/api/logs-test
curl.exe localhost:8080/api/logs-test/users/7
curl.exe localhost:8080/api/logs-test/warn
curl.exe localhost:8080/api/logs-test/error
```

<br>

### 4.7 file input과 sincedb

```text
input {
  file {
    path           => "/log/*.log"
    mode           => "tail"
    start_position => "beginning"
    sincedb_path   => "/dev/null"      # 실습용
    codec          => json { charset => "UTF-8" }
  }
}
filter { mutate { remove_field => ["@version", "level_value", "log", "event"] } }
output {
  elasticsearch { hosts => ["http://elasticsearch:9200"]  index => "service-logs-%{[application]}-%{+YYYY.MM.dd}" }
}
```

- `start_position`의 기본은 `end`라서 Logstash가 뜨기 전에 쌓인 줄은 안 읽는다. 앱을 먼저 띄워도 놓치지 않게 `beginning`을 준다. 이 값은 **처음 보는 파일**에만 적용된다.
- **sincedb**는 파일을 어디까지 읽었는지 적어 두는 책갈피다.

<table>
    <thead>
        <tr>
			<th>sincedb_path</th>
			<th>재시작하면</th>
			<th>용도</th>
		</tr>
    </thead>
    <tbody>
        <tr>
            <td>/dev/null</td>
            <td>위치를 잊고 처음부터 다시 시작 → 중복 저장</td>
            <td>실습</td>
        </tr>
        <tr>
            <td>볼륨 안의 경로</td>
            <td>마지막 위치부터 이어서</td>
            <td>운영</td>
        </tr>
    </tbody>
</table>

- 앱과 Logstash가 다른 서버라면 앱 서버에 **Filebeat** 를 두고 Logstash로 보낸다.

```bash
docker compose exec logstash ls /log          # 마운트 확인
curl.exe "localhost:9200/_cat/indices/service-logs-*?v"
```

<br>
<hr>

## 5. 로그 인덱스 관리

<br>

로그는 매일 쌓인다. **얼마나 두고 언제 지울지** 정하지 않으면 디스크가 찬다.

<br>

### 5.1 날짜별 인덱스

`service-logs-java-02-2026.10.17` 처럼 날짜로 나누면, 오래된 데이터는 **인덱스째 삭제**하면 된다. 문서를 하나씩 지우는 것보다 빠르고 공간도 바로 돌아온다. Kibana Data View는 `service-logs-*` 로 여러 날짜를 한 번에 본다.

```bash
# 조회는 와일드카드 OK
curl.exe "localhost:9200/_cat/indices/service-logs-java-02-2026.09.*?v&h=index"
# 삭제는 이름을 정확히 (쉼표로 여러 개)
curl.exe -X DELETE "localhost:9200/service-logs-java-02-2026.09.01,service-logs-java-02-2026.09.02"
```

ES 8은 `action.destructive_requires_name: true`가 기본이라 **와일드카드 삭제를 막는다.** 반복 삭제는 ILM에 맡긴다.

<br>

### 5.2 인덱스 템플릿

날마다 새 인덱스가 생길 때 동적 매핑에 맡기면 날짜마다 타입이 달라질 수 있다. 템플릿은 **이름 패턴에 맞는 새 인덱스**에 같은 설정과 매핑을 입힌다.

```json
PUT _index_template/service-logs
{
  "index_patterns": ["service-logs-*"],
  "template": {
    "settings": {
      "number_of_shards": 1,
      "number_of_replicas": 0,
      "index.lifecycle.name": "logs-7d"
    },
    "mappings": {
      "properties": {
        "@timestamp":  { "type": "date" },
        "level":       { "type": "keyword" },
        "application": { "type": "keyword" },
        "request_id":  { "type": "keyword" },
        "client_ip":   { "type": "ip" },
        "event_type":  { "type": "keyword" },
        "price":       { "type": "long" },
        "message":     { "type": "text" }
      }
    }
  }
}
```

- **이미 있는 인덱스에는 적용되지 않는다.** 다음에 새로 만들어지는 인덱스부터다.
- `client_ip`를 `ip` 타입으로 두면 `client_ip : "10.0.0.0/8"`처럼 **대역으로 검색**할 수 있다.
- `index.lifecycle.name`을 넣으면 아래 ILM 정책이 새 인덱스마다 붙는다. (정책을 먼저 만들어 둔다.)

<br>

### 5.3 ILM - 보관 기간 자동화 

```json
PUT _ilm/policy/logs-7d
{
  "policy": {
    "phases": {
      "hot":    { "actions": {} },
      "delete": { "min_age": "7d", "actions": { "delete": {} } }
    }
  }
}
```

```json
GET service-logs-*/_ilm/explain     // 각 인덱스가 어느 단계에 있는지 확인
```

- 운영에서는 **hot → warm → cold → delete**로 옮기며 비용을 줄이고, ES 8의 **데이터 스트림**(`logs-*`)과 함께 쓰는 것이 표준이다.
- 보관 기간은 기술보다 **정책** 문제다. 개인정보가 든 로그는 정해진 기간을 넘겨 두면 안 되고, 감사 로그는 정해진 기간 이상 남겨야 한다.

<br>
<hr>

## 6. Logstash 성능 튜닝

<br>

먼저 어디가 느린지 확인한다.

```bash
curl.exe "localhost:9600/_node/stats/pipelines?pretty"    # 9600 포트를 열어 둔 경우
```

<table>
    <thead>
        <tr>
			<th>설정</th>
			<th>의미</th>
			<th>기본값</th>
		</tr>
    </thead>
    <tbody>
        <tr>
            <td>pipeline.workers</td>
            <td>filter/output 병렬 스레드 수</td>
            <td>CPU 코어 수</td>
        </tr>
        <tr>
            <td>pipeline.batch.size</td>
            <td>워커가 한 번에 가져가는 이벤트 수 = ES bulk 요청 단위. 늘리면 처리량 ↑ 메모리 ↑</td>
            <td>125</td>
        </tr>
        <tr>
            <td>pipeline.batch.delay</td>
            <td>배치가 안 찼을 때 기다리는 최대 시간</td>
            <td>50ms</td>
        </tr>
        <tr>
            <td>queue.type: persisted, queue.max_bytes</td>
            <td>디스크 큐와 최대 용량</td>
            <td>memory, 1024mb</td>
        </tr>
        <tr>
            <td>LS_JAVA_OPTS</td>
            <td>JVM 힙 (예: -Xms2g -Xmx2g)</td>
            <td>—</td>
        </tr>
    </tbody>
</table>

- grok 대신 **JSON 로그**를 받으면 필터 비용 자체가 사라진다. 단순 치환·형 변환은 `mutate`의 `gsub`, `convert`로 한다.
- 전송 단위는 `pipeline.batch.size`로 조절한다.

<br>
<hr>

## 7. 트러블슈팅 

<br>

데이터가 흐르는 순서대로 본다. **원천(파일/Kafka) → Logstash stdout → ES 인덱스 (`_cat/indices`) → Kibana Data View와 시간 범위**

<table>
    <thead>
        <tr>
			<th>증상</th>
			<th>원인과 해결</th>
		</tr>
    </thead>
    <tbody>
        <tr>
            <td>ES가 바로 종료</td>
            <td>Linux vm.max_map_count 부족 (sudo sysctl -w vm.max_map_count=262144) 또는 Docker 메모리 부족 (4GB 이상)</td>
        </tr>
        <tr>
            <td>"Kibana server is not ready yet"</td>
            <td>ES 준비 중. 1~2분 뒤 curl.exe localhost:9200/_cluster/health</td>
        </tr>
        <tr>
            <td>TCP로 보냈는데 저장 안 됨</td>
            <td>JSON 오류(_jsonparsefailure 태그) 또는 끝 줄바꿈 없음 (json_lines)</td>
        </tr>
        <tr>
            <td>Kafka로 보냈는데 저장 안 됨</td>
            <td>bootstrap_servers 를 localhost:9092 로 줌 → kafka:29092</td>
        </tr>
        <tr>
            <td>파일 로그가 안 들어옴</td>
            <td>마운트 경로 불일치, 앱을 다른 폴더에서 실행해 logs/ 위치가 다름 (docker compose exec logstash ls /log)</td>
        </tr>
        <tr>
            <td>Discover에 안 보임</td>
            <td>시간 범위 기본값이 최근 15분. 넓히고 Data View의 Timestamp field 확인</td>
        </tr>
        <tr>
            <td>인덱스 이름에 %{[application]}가 그대로</td>
            <td>로그에 application 필드 없음 → logback customFields 확인</td>
        </tr>
        <tr>
            <td>같은 로그가 중복 저장</td>
            <td>sincedb_path => "/dev/null" 이라 재시작마다 처음부터 읽음</td>
        </tr>
    </tbody>
</table>

<br>
<hr>

## 8. 핵심 정리

- 로그는 **한 곳에 모아야** MSA에서 요청을 추적할 수 있다. Kafka를 사이에 두면 유실 방지, 결합도 감소, 재처리가 된다.
- Logstash = **input → (큐) → filter → output.** Persistent Queue로 At-least-once, 중복은 받는 쪽에서 `_id`로 막는다.
- **date 필터로 `@timestamp`를 실제 발생 시각으로** 바꾼다. 시간대 없는 로그는 `timezone`을 준다.
- `${+YYYY.MM.dd}`는 UTC 기준이라 한국 시간 오전 9시 전 로그는 전날 인덱스로 간다.
- `[@metadata]`는 저장되지 않는 파이프라인 전용 필드다.
- 컨테이너 안에서 `localhost`는 자기 자신이다. Kafka는 호스트용/컨테이너용 리스너를 나눈다.
- 설정 파일 여러 개를 한 파이프라인에 넣으면 output이 섞인다. `pipelines.yml`로 나눈다.
- 앱은 **JSON 구조화 로그**로 남기고, **MDC**로 request_id를 모든 로그에 붙이고, **`kv`** 로 비즈니스 값을 필드로 남긴다. MDC는 요청 끝에 반드시 비운다.
- file input의 `start_position`은 처음 보는 파일에만, sincedb는 운영에서 **볼륨에** 둔다.
- 로그 인덱스는 **날짜별로 나누고, 템플릿으로 매핑을 고정하고, ILM으로 자동 삭제**한다.

<br>

