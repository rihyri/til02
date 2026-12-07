<br>

# Week 12 - Day 04. User Activity 로그 설계

<br>

이번 수업은 **로그 종류와 User Activity 로그의 쓰임 → 로그 필드 설계 원칙 → 이벤트 사전 정의 → 수집 구조 → Elasticsearch 매핑(strict) → event_id로 중복 막기 → 퍼널 분석(집계, EQL) → Logstash 파이프라인 연결** 순서로 진행됐다. 핵심은 **"무엇을 알고 싶은가"에서 출발해 이벤트와 필드를 정하고, 그 약속을 인덱스 템플릿(strict 매핑)으로 고정하며, event_id로 중복 없이 쌓는다**는 흐름이다.

> 명령은 Windows PowerShell 기준이다. Elasticsearch 요청은 Kibana Dev Tools(`localhost:5601` → Management → Dev Tools) 형식으로 적었다. PowerShell 에서 `curl.exe`로 JSON 본문을 보낼 때는 따옴표가 깨지기 쉬우므로, 본문을 파일로 저장하고 `--data-binary "@파일명.json"`으로 보내는 편이 안전하다.

<br>
<hr>

## 1. 로그의 종류와 User Activity 로그

<br>

로그는 시스템에서 일어난 일을 **시간 순서로 남긴 기록**이다. 그때 남기지 않은 정보는 나중에 만들어 낼 수 없으므로, 수집 전에 어떤 질문에 답할지를 먼저 정한다.

<table>
    <thead>
        <tr>
			<th>종류</th>
			<th>무엇을 남기나</th>
			<th>주로 보는 사람</th>
		</tr>
    </thead>
    <tbody>
        <tr>
            <td>Application</td>
            <td>실행 흐름, 예외, 외부 연동 실패</td>
            <td>개발자, 운영자</td>
        </tr>
        <tr>
            <td>Access</td>
            <td>HTTP 요청 (URL, 상태 코드, 응답 시간, IP)</td>
            <td>운영자</td>
        </tr>
        <tr>
            <td>Security / Adult</td>
            <td>로그인 시도, 권한 변경, 개인정보 조회</td>
            <td>보안 담당</td>
        </tr>
        <tr>
            <td>Business (User Activity)</td>
            <td>조회, 장바구니, 주문 같은 사용자 행동</td>
            <td>기획, 마케팅, 데이터 분석</td>
        </tr>
    </tbody>
</table>

User Activity는 **구매 전환 퍼널, 인기 상품과 이탈 구간, 개인화 추천, 이상 로그인 탐지**에 두루 쓰인다.

<br>
<hr>

## 2. 필드 설계: 세 겹 구조

<br>

<table>
    <thead>
        <tr>
			<th>층</th>
			<th>내용</th>
			<th>대표 필드</th>
		</tr>
    </thead>
    <tbody>
        <tr>
            <td>공통 필드</td>
            <td>모든 이벤트에 반드시 들어감</td>
            <td>event_id(UUID), event_type, event_version, timestamp, user_id, session_id, platform/device</td>
        </tr>
        <tr>
            <td>컨텍스트 필드</td>
            <td>이벤트가 일어난 환경</td>
            <td>page_url, referrer, user_agent, ip_address/geo, app_version</td>
        </tr>
        <tr>
            <td>이벤트별 속성</td>
            <td>event_type 마다 다름</td>
            <td>product, quantity, order_id, amount, search_keyword</td>
        </tr>
    </tbody>
</table>

- `event_id`는 **중복 제거의 기준**이다.
- `timestamp`는 **발생 시각**이고, ISO 8601에 **시간대(`Z` 또는 `+09:00`)를 반드시** 붙인다. 시간대가 없으면 읽는 쪽마다 다르게 해석한다.
- 비로그인 사용자는 `user_id`를 null로 두거나 익명 ID를 쓰고, `session_id`로 한 번의 방문을 묶는다.

<br>

### 2.1 설계 규칙

<table>
    <thead>
        <tr>
			<th>규칙</th>
			<th>지키지 않으면</th>
		</tr>
    </thead>
    <tbody>
        <tr>
            <td>필드 이름 표기법을 하나로 (snake_case 또는 camelCase)</td>
            <td>userId, user_id, uid 가 따로 집계된다.</td>
        </tr>
        <tr>
            <td>값 표기도 정해진 목록에서만</td>
            <td>Headphones 와 Headphone 이 다른 상품이 된다.</td>
        </tr>
        <tr>
            <td>같은 필드는 항상 같은 타입</td>
            <td>35000과 "35,000원"이 섞이면 매핑 충돌로 색인 실패</td>
        </tr>
        <tr>
            <td>금액은 원 단위 정수</td>
            <td>double 은 0.1 + 0.2 != 0.3 같은 오차가 생긴다.</td>
        </tr>
        <tr>
            <td>구조가 바뀌면 event_version 을 올리고 필드는 추가만</td>
            <td>이전 이벤트와 같이 분석할 수 없다.</td>
        </tr>
    </tbody>
</table>

- 필드 이름은 Elastic의 **ESC**(`@timestamp`, `user.id`, `client.ip` 등)를 참고하면 다른 분석과 맞추기 쉽다.
- 상품 정보는 **이벤트 발생 시점의 값**을 같이 남긴다. 나중에 가격이 바뀌어도 그때 가격으로 분석할 수 있다. 영수증과 같은 원리이다.

<br>

### 2.2 개인 정보는 남기지 않는다.

로그는 여러 사람이 보고, 오래 보관되고, 여러 시스템으로 복사된다. 그래서 이름, 전화번호, 이메일, 주소, 카드번호, 비밀번호, 주민등록번호는 **원문으로 남기지 않는다.**

- 사람은 **내부 식별자(`user_id`)** 로만 가리킨다.
- 꼭 필요하면 마스킹(`010-****-1234`)이나 해시로 남긴다.
- IP도 개인정보가 될 수 있으므로 보관 기간을 정해 둔다.

<br>

### 2.3 예시 : 장바구니 추가 이벤트

```json
{
  "event_id": "a1b2c3d4-5678-9012-3456-abcdef123456",
  "event_type": "add_to_cart",
  "event_version": 1,
  "timestamp": "2025-03-03T10:15:30Z",
  "user_id": "user_001",
  "session_id": "session_5678",
  "platform": "app",
  "device": "mobile",
  "app_version": "3.12.0",
  "geo": { "country": "KR", "city": "Seoul" },
  "ip_address": "203.0.113.10",
  "page_url": "/product/12345",
  "referrer": "/search?q=mouse",
  "product": { "id": "12345", "name": "Wireless Mouse", "category": "electronics", "price": 35000 },
  "quantity": 1
}
```

`203.0.113.x`는 문서 예시용으로 예약된 대역이다. 실제 위치 분석에는 사설 IP가 아니라 공인 IP가 필요하다.

<br>
<hr>

## 3. 이벤트 사전

<br>

이벤트 이름은 **미리 정한 목록 안에서만** 쓴다.

<table>
    <thead>
        <tr>
			<th>event_type</th>
			<th>언제</th>
			<th>주요 속성</th>
		</tr>
    </thead>
    <tbody>
        <tr>
            <td>view_category</td>
            <td>카테고리 페이지 진입</td>
            <td>category</td>
        </tr>
        <tr>
            <td>search</td>
            <td>검색</td>
            <td>search_keyword, result_count</td>
        </tr>
        <tr>
            <td>view_product</td>
            <td>상품 상세 조회</td>
            <td>product</td>
        </tr>
        <tr>
            <td>click_banner</td>
            <td>배너 클릭</td>
            <td>banner_id, campaign</td>
        </tr>
        <tr>
            <td>add_to_cart / remove_from_cart</td>
            <td>장바구니 추가 / 제거</td>
            <td>product, quantity</td>
        </tr>
        <tr>
            <td>begin_checkout</td>
            <td>결제 페이지 진입</td>
            <td>cart_amount, item_count</td>
        </tr>
        <tr>
            <td>purchase</td>
            <td>구매 완료</td>
            <td>order_id, amount, items</td>
        </tr>
        <tr>
            <td>login / login_failed / logout</td>
            <td>로그인 관련</td>
            <td>method / reason</td>
        </tr>
    </tbody>
</table>

<br>

### 3.1 참고: GA4 자동 수집 이벤트

Google Analytics 4는 설치만 해도 수집하는 이벤트가 있어서 설계 기준으로 참고하기 좋다.

<table>
    <thead>
        <tr>
			<th>분류</th>
			<th>예</th>
		</tr>
    </thead>
    <tbody>
        <tr>
            <td>자동 수집</td>
            <td>first_visit(앱은 first_open), session_start, user_engagement</td>
        </tr>
        <tr>
            <td>향상된 측정 (웹, 설정으로 on/off)</td>
            <td>page_view, scroll(90%), 외부 링크 click, view_search_results, file_download, form_start/form_submit, video_*</td>
        </tr>
        <tr>
            <td>앱 자동 수집</td>
            <td>app_update, screen_view, in_app_purchase, app_exception</td>
        </tr>
        <tr>
            <td>권장 이벤트 (직접 코드로 전송)</td>
            <td>이커머스의 view_item, add_to_cart, purchase 등</td>
        </tr>
    </tbody>
</table>

<br>
<hr>

## 4. 수집 구조

<br>

```text
Frontend(웹, 앱) ──수집 API──▶ Backend API ──┬─▶ ① Kafka (버퍼) ─────▶ Logstash (가공) ──┐
 조회, 클릭, 검색             서버 시각, IP 추가  │                                          ├─▶ Elasticsearch ─▶ Kibana
                              구매 완료 기록      └─▶ ② Log File (JSON 한 줄) ─▶ Filebeat ──┘
```


<table>
    <thead>
        <tr>
			<th>어디서 기록하나</th>
			<th>무엇을</th>
			<th>특징</th>
		</tr>
    </thead>
    <tbody>
        <tr>
            <td>프론트</td>
            <td>화면 조회, 클릭, 검색어 입력</td>
            <td>광고 차단, 네트워크 끊김, 이탈로 일부가 빠질 수 있다.</td>
        </tr>
        <tr>
            <td>서버</td>
            <td>주문 생성, 결제 승인, 환불</td>
            <td>사용자가 조작할 수 없어 매출처럼 정확해야 하는 지표의 기준</td>
        </tr>
    </tbody>
</table>

- 백엔드는 프론트에서 받은 이벤트에 **서버 시각과 IP**를 더해 Kafka로 보내거나 파일로 남긴다.
- 매출, 주문 수는 반드시 **서버 이벤트**로 센다.

<br>
<hr>

## 5. 설계를 Elasticsearch 매핑으로 옮기기

<br>

동적 매핑에 맡기면 타입을 추측하므로, **인덱스 템플릿으로 매핑을 고정**한다.

<br>

### 5.1 필드별 타입

<table>
    <thead>
        <tr>
			<th>필드</th>
			<th>타입</th>
			<th>이유</th>
		</tr>
    </thead>
    <tbody>
        <tr>
            <td>event_id, user_id, session_id, event_type, platform</td>
            <td>keyword</td>
            <td>정확히 일치 검색, 집계</td>
        </tr>
        <tr>
            <td>timestamp</td>
            <td>date</td>
            <td>기간 필터, 시간대별 집계</td>
        </tr>
        <tr>
            <td>ip_address</td>
            <td>ip</td>
            <td>203.0.113.0/24 같은 대역 검색</td>
        </tr>
        <tr>
            <td>price, amount, quantity</td>
            <td>long / integer</td>
            <td>합계, 평균</td>
        </tr>
        <tr>
            <td>product.name, search_keyword</td>
            <td>text + keyword 서브 필드</td>
            <td>부분 검색과 값별 집계 둘 다</td>
        </tr>
        <tr>
            <td>user_agent</td>
            <td>keyword + "index :" + false</td>
            <td>검색은 안 하고 저장만</td>
        </tr>
        <tr>
            <td>items</td>
            <td>object (필요하면 nested)</td>
            <td>주문 한 건의 여러 상품</td>
        </tr>
    </tbody>
</table>

<br>

### 5.2 템플릿

```json
PUT _index_template/user-activity
{
  "index_patterns": ["user-activity-*"],
  "template": {
    "settings": { "number_of_shards": 1, "number_of_replicas": 0 },
    "mappings": {
      "dynamic": "strict",
      "properties": {
        "event_id":      { "type": "keyword" },
        "event_type":    { "type": "keyword" },
        "event_version": { "type": "integer" },
        "timestamp":     { "type": "date" },
        "user_id":       { "type": "keyword" },
        "session_id":    { "type": "keyword" },
        "platform":      { "type": "keyword" },
        "device":        { "type": "keyword" },
        "app_version":   { "type": "keyword" },
        "ip_address":    { "type": "ip" },
        "user_agent":    { "type": "keyword", "index": false },
        "page_url":      { "type": "keyword" },
        "referrer":      { "type": "keyword" },
        "geo": { "properties": { "country": { "type": "keyword" }, "city": { "type": "keyword" } } },
        "product": {
          "properties": {
            "id":       { "type": "keyword" },
            "name":     { "type": "text", "fields": { "keyword": { "type": "keyword" } } },
            "category": { "type": "keyword" },
            "price":    { "type": "long" }
          }
        },
        "quantity":       { "type": "integer" },
        "search_keyword": { "type": "text", "fields": { "keyword": { "type": "keyword" } } },
        "order_id":       { "type": "keyword" },
        "amount":         { "type": "long" },
        "items": {
          "properties": {
            "product_id": { "type": "keyword" },
            "quantity":   { "type": "integer" },
            "price":      { "type": "long" }
          }
        }
        // result_count, banner_id, campaign, cart_amount, item_count,
        // payment_method, method, reason 도 같은 방식으로 추가
      }
    }
  }
}
```

```json
GET _index_template/user-activity           // 등록 확인
GET user-activity-*/_mapping                // 실제 인덱스에 적용된 매핑 확인
```

<br>

### 5.3 매핑 변경과 object vs nested

- 템플릿은 **이후에 만들어지는 인덱스**에만 적용된다. 이미 있는 인덱스는 `PUT user-activity-2025.03/_mapping` 으로 **필드 추가만** 할 수 있다.
- **이미 있는 필드 타입은 바꿀 수 없다.** 바꾸려면 새 인덱스를 만들고 `_reindex` 로 옮긴다.
- `items`를 `object`로 두면 배열이 필드별로 **납작하게** 저장된다. `items.product_id: [20001, 20002], items.quantity: [1, 2]` 처럼 짝이 사라져서 "20001을 2개 산 주문"을 정확히 찾을 수 없다. 이런 조건이 필요하면 `nested` 타입으로 두고 `nested` 쿼리를 쓴다.

<br>

### 5.4 dynamic 설정

<table>
    <thead>
        <tr>
			<th>dynamic</th>
			<th>템플릿에 없는 필드가 오면</th>
			<th>언제</th>
		</tr>
    </thead>
    <tbody>
        <tr>
            <td>true (기본)</td>
            <td>타입을 추측해 필드 추가</td>
            <td>구조를 아직 모를 때</td>
        </tr>
        <tr>
            <td>false</td>
            <td>_source 에는 남지만 검색·집계 불가</td>
            <td>느슨하게 받을 때</td>
        </tr>
        <tr>
            <td>strict</td>
            <td>문서 전체를 거부</td>
            <td>약속한 필드만 받아야 하는 로그</td>
        </tr>
    </tbody>
</table>

- strict는 약속 밖 필드가 늘어나는 것을 막는다. 타입이 안 맞는 값(숫자 필드에 `"abc"`)도 매핑이 고정돼 있으니 거부된다.
- 단, strict는 **필드 이름**만 본다. `event_type` 에 사전에 없는 값(`purchase_complete`)이 들어오는 것은 못 막는다. 값 검증은 이벤트를 만드는 코드(enum)나 Logstash 필터에서 한다.

```json
// strict 동작 확인: 템플릿에 없는 필드 → strict_dynamic_mapping_exception
POST user-activity-2025.03/_doc
{ "event_id": "test-1", "event_type": "view_product", "unknown_field": "x" }
```

<br>
<hr>

## 6. event_id 로 중복 막기

<br>

Kafka와 Logstash는 **At-least-once**로 전달하므로 같은 이벤트가 두 번 올 수 있다. 저장할 때 **`event_id`를 문서 `_id`로** 쓰면 두 번째는 새 문서가 아니라 덮어쓰기가 된다.

<table>
    <thead>
        <tr>
			<th>저장 방식</th>
			<th>같은 이벤트가 두 번 오면</th>
			<th>집계</th>
		</tr>
    </thead>
    <tbody>
        <tr>
            <td>_id 자동 생성</td>
            <td>문서 2개</td>
            <td>두 번 셈</td>
        </tr>
        <tr>
            <td>_id = event_id</td>
            <td>문서 1개 (result: updated, _version: 2)</td>
            <td>한 번만 셈</td>
        </tr>
    </tbody>
</table>

```json
// 같은 요청을 두 번 보내 보면 두 번째 응답이 "result": "updated", "_version": 2
PUT user-activity-2025.03/_doc/a1b2c3d4-5678-9012-3456-abcdef123456
{ "event_id": "a1b2c3d4-5678-9012-3456-abcdef123456", "event_type": "add_to_cart",
  "event_version": 1, "timestamp": "2025-03-03T10:15:30Z", "user_id": "user_001",
  "session_id": "session_5678", "product": { "id": "12345", "price": 35000 }, "quantity": 1 }

GET user-activity-2025.03/_count
```

> 덮어쓰기 대신 "이미 있으면 실패"로 처리하고 싶다면 `PUT 인덱스/_create/<id>`를 쓴다. 중복이면 409가 난다.

<br>
<hr>

## 7. 퍼널 분석 

<br>

퍼널(깔대기)은 **조회 → 장바구니 → 결제 진입 → 구매** 처럼 단계를 거칠수록 줄어드는 사용자 수를 보고, **가장 많이 빠지는 단계**를 찾는 분석이다.

<br>

### 7.1 집계로 구하는 퍼널

```json
GET user-activity-*/_search
{
  "size": 0,
  "aggs": {
    "funnel": {
      "filters": {
        "filters": {
          "1_view_product":   { "term": { "event_type": "view_product" } },
          "2_add_to_cart":    { "term": { "event_type": "add_to_cart" } },
          "3_begin_checkout": { "term": { "event_type": "begin_checkout" } },
          "4_purchase":       { "term": { "event_type": "purchase" } }
        }
      },
      "aggs": { "users": { "cardinality": { "field": "user_id" } } }
    }
  }
}
```

- `terms`는 값에 따라 버킷을 **자동으로,** `filters`는 이름 붙인 조건마다 버킷을 **직접** 만든다.
- `doc_count` (이벤트 수)가 아니라 `cardinality`(**고유 사용자 수**)를 본다. 한 사람이 다섯 번 조회해도 퍼널에서는 한 명이다.
- `cardinality`는 근사값이다. 기본 정밀도 기준(`precision_threshold`, 기본 3000) 이하에서는 거의 정확하고, 그보다 많으면 약간의 오차가 있다.
- **한계 :** 각 단계 이벤트를 "한 번이라도" 남긴 사람을 따로 셀 뿐, **순서와 기간은 보지 않는다.** 구매 후 다시 조회한 사람도 조회 단계에 들어간다.

<br>

### 7.2 EQL sequence - 순서와 기간까지

EQL(Event Query Language)은 **같은 키를 가진 이벤트가 정해진 순서로, 정해진 시간 안에** 일어났는지 찾는다. 원래 보안 분석용이지만 사용자 여정에도 그대로 쓸 수 있다.

```json
GET user-activity-*/_eql/search?filter_path=hits.total,hits.sequences.join_keys
{
  "timestamp_field": "timestamp",
  "event_category_field": "event_type",
  "query": """
    sequence by session_id with maxspan=30m
      [ view_product where true ]
      [ add_to_cart  where true ]
      [ purchase     where amount >= 50000 ]
  """
}
```

<table>
    <thead>
        <tr>
			<th>부분</th>
			<th>의미</th>
		</tr>
    </thead>
    <tbody>
        <tr>
            <td>timestamp_field, event_category_field</td>
            <td>EQL 기본값은 ECS 필드(@timestamp, event.category)라서 우리 필드 이름을 알려 준다.</td>
        </tr>
        <tr>
            <td>sequence by session_id</td>
            <td>같은 세션 안에서만 순서를 맞춘다. user_id 로 바꾸면 세션을 넘어 같은 사용자 여정을 찾는다.</td>
        </tr>
        <tr>
            <td>with maxspan=30m</td>
            <td>첫 단계부터 마지막 단계까지 30분 안</td>
        </tr>
        <tr>
            <td>[ purchase where amount >= 50000 ]</td>
            <td>단계마다 조건을 걸 수 있다.</td>
        </tr>
    </tbody>
</table>

> `"""`(여러 줄 문자열)는 Kibana Dev Tools 전용 문법이다. `curl.exe`로 보낼 JSON 파일에서는 `query `를 한 줄 문자열로 적는다.

<br>
<hr>

## 8. Logstash 파이프라인 연결 

<br>

```text
filter {
  # 1) 발생 시각으로 @timestamp를 맞추고, 그 기준으로 월 이름을 만든다
  date { match => ["timestamp", "ISO8601"]  target => "@timestamp" }
  mutate { add_field => { "[@metadata][month]" => "%{+YYYY.MM}" } }

  # 2) strict 매핑에 없는 필드는 지운다 (남겨 두면 문서가 거부된다)
  mutate { remove_field => ["@timestamp", "@version", "tags", "event", "host"] }
}

output {
  elasticsearch {
    hosts       => ["http://elasticsearch:9200"]
    index       => "user-activity-%{[@metadata][month]}"
    document_id => "%{event_id}"          # 6장: 재전송돼도 한 건
  }
}
```

- `[@metadata]`는 Elasticsearch에 저장되지 않으므로 계산용으로 안전하다.
- `%{+YYYY.MM}` 은 **UTC 기준**이다. 한국 시간 `2025-04-01T00:30:00+09:00`은 UTC로 3월 31일이라 `user-activity-2025.03`에 들어간다. 인덱스 경계는 UTC로 두고, 화면과 집계에서 `time_zone`으로 한국 시간에 맞춘다.
- 입력 플러그인이 붙이는 `tags`, ECS 호환 모드가 붙이는 `event.original` 같은 **자동 필드도 strict에서는 거부**된다.

```bash
# 거부된 문서는 Logstash 로그에 남는다
docker compose logs logstash | Select-String "strict_dynamic_mapping_exception"
```

<br>
<hr>

## 9. 로그 설계 순서

<br>

필드부터 정하지 않고 **질문에서 시작해 아래로 내려간다.**

1. 주요 흐름(홈 → 검색 → 상세 → 장바구니 → 결제 → 완료)을 따라가며 화면별로 사용자가 할 수 있는 행동을 적는다.
2. 행동마다 이벤트를 정의한다: `event_type`, 트리거(언제), 수집 위치(프론트/서버), 필수 필드와 속성.
3. 이벤트마다 **답할 수 있는 분석 질문**을 같이 적는다. 질문이 없는 이벤트는 빼도 되는 검토한다.
4. 개인정보 포함 여부, 이름 규칙과 타입 통일을 서로 리뷰한다.
5. 인덱스 템플릿으로 옮겨 본다. 막힘 없이 매핑으로 옮겨지면 좋은 설계다.

질문 없는 로그는 저장 비용만 늘리고, 필요한 필드가 빠진 로그는 나중에 복구할 수 없다.

<br>

## 10. 핵심 정리

<br>

- 로그는 **나중에 다시 만들 수 없다.** 답할 질문부터 정하고 이벤트와 필드를 설계한다.
- 필드는 **공통 / 컨텍스트 / 이벤트별 속성** 세 겹. `event_id`(UUID), 시간대 포함 `timestamp`, `event_version`이 기본이다.
- 이름, 값 표기, 타입을 통일하고 금액은 **원 단위 정수**로 남긴다. 구조 변경은 **버전 올리고 필드 추가만.**
- 개인정보는 남기지 않는다. 사용자는 `user_id`로, 필요하면 마스킹이나 해시.
- 프론트 이벤트는 빠질 수 있다. **매출, 주문은 서버 이벤트**가 기준이다.
- 인덱스 템플릿 + **`dynamic: strict`** 로 약속한 필드만 받는다. strict는 값 검증까지는 못 한다.
- 이미 있는 필드 타입은 못 바꾼다.(재색인) 배열 안 객체의 짝이 중요하면 `nested`.
- **`event_id`를 id로** 쓰면 At-least-once 중복이 덮어쓰기로 끝난다.
- 퍼널은 `filters` + `cardinality` 로 단계별 고유 사용자를 세고, **순서와 기간**까지 보려면 EQL `sequence`를 쓴다.
- Logstash에서는 strict에 없는 자동 필드를 지우고, 월 인덱스는 UTC 기준이라는 점을 기억한다.

<br>

