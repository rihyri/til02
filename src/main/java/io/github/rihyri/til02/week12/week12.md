<br>

# Week 12. Elasticsearch와 ELK로 검색하고 로그 모으기

<br>

이번 주는 **Elasticsearch가 검색을 빠르게 하는 원리(역색인, 분석기)와 매칭 → Query DSL과 점수 계산 → 클러스터와 샤드 상태 → 집계(Aggregation)로 통계 내기 → Logstash와 Kafka로 로그 모으기 → Spring Boot 구조화 로그와 로그 인덱스 관리 → User Activity 로그 설계와 퍼널 분석** 순서로 진행됐다. 그 중 **저장과 검색에 같은 분석기가 쓰인다는 것, text/keyword와 match/term의 짝, 샤드 할당에 따른 클러스트 색, `@timestamp`와 시간대(UTC)문제, `dynamic: strict`와 `event_id`로 로그 품질을 강제하는 방법이 특히 중요하다.** 모두 놓치면 검색이 0건이 되거나, 로그가 엉뚱한 날짜에 쌓이거나, 같은 이벤트가 두 번 집계되는 문제로 이어진다.

<br>
<hr>

## 1. Elasticsearch와 검색의 원리

<br>

### 1.1 Elasticsearch란

Lucene(Java 검색 라이브러리) 위에 **분산 저장, 복제, REST API**를 얹은 검색·분석 엔진이다. Lucene이 한 대에서 색인하고 검색하는 엔진이라면, Elasticsearch는 그 엔진을 여러 노드에 나눠 두고 하나처럼 다루게 해 준다.
- **REST API + JSON :** HTTP 요청만 보낼 수 있으면 curl, Kibana Dev Tools, Java 클라이언트 어디서든 쓴다.
- **준실시간(Near Real Time) :** 저장한 문서는 기본 1초 주기의 `refresh`가 지나야 검색된다. 테스트에서는 `?refresh=true`를 붙인다.
- **수평 확장 :** 노드를 늘리면 저장 공간과 처리량이 함께 늘어난다.

<table>
    <thead>
        <tr>
			<th>RDBMS</th>
			<th>Elasticsearch</th>
			<th>비고</th>
		</tr>
    </thead>
    <tbody>
        <tr>
            <td>Table</td>
            <td>Index</td>
            <td>문서 묶음</td>
        </tr>
        <tr>
            <td>Row</td>
            <td>Document</td>
            <td>JSON 한 건, _id로 식별</td>
        </tr>
        <tr>
            <td>Column</td>
            <td>Field</td>
            <td>문서의 속성</td>
        </tr>
        <tr>
            <td>Schema</td>
            <td>Mapping</td>
            <td>필드 이름과 타입</td>
        </tr>
        <tr>
            <td>SQL / GROUP BY</td>
            <td>Query DSL / Aggregation</td>
            <td>JSON으로 쓰는 검색 조건과 통계</td>
        </tr>
    </tbody>
</table>

<br>

## 1.2 LIKE와 역색인 ⭐

```sql
SELECT * FROM product WHERE name LIKE '%running shoes%';
```

LIKE는 **"이 글자 덩어리가 그대로 들어 있나"** 를 묻는다. 대소문자나 단어 순서가 다르면(`shoes for Running`) 못 찾고, 앞에 `%`가 붙으면 인덱스를 못 타서 **모든 행을 읽는다.** 결과에 "얼마나 잘 맞는지" 순서도 없다.

역색인(Inverted Index)은 "문서 → 단어"를 뒤집어 **"단어 → 문서 목록"** 으로 저장한다. 책 맨 뒤의 찾아보기와 같다.

<table>
    <thead>
        <tr>
			<th>문서</th>
			<th>Term</th>
			<th>문서 ID</th>
		</tr>
    </thead>
    <tbody>
        <tr>
            <td>1: Nike Running Shoes</td>
            <td>running</td>
            <td>1, 2</td>
        </tr>
        <tr>
            <td>2: Shoes for Running</td>
            <td>shoes</td>
            <td>1, 2, 3</td>
        </tr>
        <tr>
            <td>3: Leather Shoes</td>
            <td>nike / for / leather</td>
            <td>1 / 2 / 3</td>
        </tr>
    </tbody>
</table>

```text
"running shoes" 검색
1. 검색어도 같은 분석기로 처리 → {running, shoes}
2. 사전에서 running → {1, 2}, shoes → {1, 2, 3}
3. 두 단어를 모두 가진 1, 2가 높은 점수, shoes만 가진 3은 낮은 점수
```

- 사전은 **정렬되어 있어서** 문서가 100건이든 100만 건이든 단어 하나를 찾는 일은 비슷하게 빠르다.
- 차이는 **언제 일을 하느냐**다. LIKE는 검색할 때마다 전부 읽고, 전문 검색은 **저장할 때 미리 쪼개서 사전을 만들어 둔다.**

<br>

### 1.3 분석기 (Analyzer) ⭐⭐

텍스트는 역색인에 들어가기 전에 분석기의 세 단계를 거친다.

```text
원문 "<b>Running</b> Shoes!"
  ├─ Character Filter (0개 이상)  : HTML 태그 제거 등   → "Running Shoes!"
  ├─ Tokenizer        (정확히 1개) : 단어로 자르기       → [Running, Shoes]
  └─ Token Filter     (0개 이상)  : 소문자, 불용어, 어간 → [run, shoe]
  ▼
역색인에 저장
```

<table>
    <thead>
        <tr>
			<th>분석기</th>
			<th>"The Running Shoes" 결과</th>
			<th>특징</th>
		</tr>
    </thead>
    <tbody>
        <tr>
            <td>standard (기본)</td>
            <td>the, running, shoes</td>
            <td>소문자 변화만</td>
        </tr>
        <tr>
            <td>english</td>
            <td>run, shoe</td>
            <td>불용어(the) 제거 + 어간 추출</td>
        </tr>
        <tr>
            <td>whitespace</td>
            <td>The, Running, Shoes</td>
            <td>공백으로만 자르고 대소문자 유지</td>
        </tr>
        <tr>
            <td>keyword</td>
            <td>The Running Shoes</td>
            <td>자르지 않고 통째로 하나</td>
        </tr>
    </tbody>
</table>

- **가장 중요한 점 : 검색어에도 같은 분석기가 적용된다.** 저장할 때 `run`으로 줄였다면 검색어 `RUNNING`도 `run`으로 줄여서 비교한다. 양쪽을 같은 모양으로 맞춰야 맞아떨어진다.
- **어간 추출(Stemming)** 결과는 `engine → engin`처럼 실제 단어가 아니어도 된다. 같은 뿌리끼리 묶는 표식일 뿐이다. `good/better` 처럼 형태가 전혀 다른 단어는 동의어 사전으로 묶는다.
- **한국어**는 조사가 붙어 띄어쓰기만으로 못 자른다. (`예: 삼성전자에서`) 형태소 분석기 **Nori**(`analysis-nori` 플러그인)을 쓴다.


```bash
# 분석 결과 직접 확인
curl -X POST "localhost:9200/_analyze?pretty" -H 'Content-Type: application/json' -d '
{ "analyzer": "english", "text": "The Running Shoes" }'

# 부품을 직접 조합
curl -X POST "localhost:9200/_analyze?pretty" -H 'Content-Type: application/json' -d '
{ "char_filter": ["html_strip"], "tokenizer": "standard",
  "filter": ["lowercase", "stop", "stemmer"], "text": "<b>The Running</b> Shoes" }'
```

<br>

### 1.4 매핑: text vs keyword, 동적 vs 정적 ⭐

<table>
    <thead>
        <tr>
			<th>타입</th>
			<th>저장 방식</th>
			<th>쓰는 곳</th>
			<th>예</th>
		</tr>
    </thead>
    <tbody>
        <tr>
            <td>text</td>
            <td>분석기로 잘라 여러 Term으로 저장</td>
            <td>전문 검색 (match)</td>
            <td>상품명, 설명, 로그 메시지</td>
        </tr>
        <tr>
            <td>keyword</td>
            <td>원문 그대로 Term 하나로 저장 + doc values</td>
            <td>정확히 일치, 정렬, 집계 (term)</td>
            <td>카테고리, 상태값, 도시, ID</td>
        </tr>
    </tbody>
</table>

<table>
    <thead>
        <tr>
			<th>방식</th>
			<th>동작</th>
			<th>주의</th>
		</tr>
    </thead>
    <tbody>
        <tr>
            <td>동적</td>
            <td>첫 문서를 보고 타입을 추측. 문자열은 text + 하위 필드.keyword 둘 다 만든다.</td>
            <td>첫 값이 "30"(문자열)이면 나이 필드가 text로 굳어 범위 검색·평균이 안 된다.</td>
        </tr>
        <tr>
            <td>정적</td>
            <td>인덱스 생성 시 타입을 직접 정한다.</td>
            <td>운영에서는 이쪽을 권장</td>
        </tr>
    </tbody>
</table>

- **한 번 정해진 필드 타입은 바꿀 수 없다.** 필드 추가는 `_mapping`으로 되지만, 타입 변경은 새 인덱스를 만들고 `_reindex`로 옮겨야 한다.
- 검색과 집계를 둘 다 하려면 **multi-field**로 정의한다. 검색은 `name`, 집계·정렬은 `name.raw`로 한다.

```json
PUT products_v2
{
  "settings": { "number_of_shards": 1, "number_of_replicas": 0 },
  "mappings": {
    "properties": {
      "category": { "type": "keyword" },
      "age":      { "type": "integer" },
      "name":     { "type": "text", "fields": { "raw": { "type": "keyword" } } }
    }
  }
}
```

<br>
<hr>

## 2. Query DSL과 관련도 점수

<br>

### 2.1 match vs term ⭐

<table>
    <thead>
        <tr>
			<th>쿼리</th>
			<th>검색어 분석</th>
			<th>맞는 필드</th>
		</tr>
    </thead>
    <tbody>
        <tr>
            <td>match</td>
            <td>한다 (저장 때와 같은 분석기)</td>
            <td>text</td>
        </tr>
        <tr>
            <td>term</td>
            <td>안 한다 (입력 그대로 비교)</td>
            <td>keyword, 숫자, 날짜</td>
        </tr>
    </tbody>
</table>

```text
저장: name = "John Doe" (text)         →  역색인에는 [john, doe]
검색: { "term":  { "name": "John" } }  →  "John" 그대로 찾음 → john ≠ John → 0건
검색: { "match": { "name": "John" } }  →  "John" → john 으로 분석 → 1건
```

**text에는 match, keyword에는 term.** 저장된 모양과 검색어 모양이 다르면 안 맞는다.

<br>

### 2.2 bool 쿼리 ⭐

<table>
    <thead>
        <tr>
			<th>절</th>
			<th>의미</th>
			<th>점수 반영</th>
		</tr>
    </thead>
    <tbody>
        <tr>
            <td>must</td>
            <td>반드시 만족 (AND)</td>
            <td>O</td>
        </tr>
        <tr>
            <td>should</td>
            <td>만족하면 가산점. must/fliter가 없을 때만 최소 하나는 만족해야 함 (OR)</td>
            <td>O</td>
        </tr>
        <tr>
            <td>must_not</td>
            <td>제외 (NOT)</td>
            <td>X</td>
        </tr>
        <tr>
            <td>filter</td>
            <td>반드시 만족 (AND)</td>
            <td>X (캐시 가능, 빠름)</td>
        </tr>
    </tbody>
</table>

```json
GET sales/_search
{
  "query": {
    "bool": {
      "filter": [
        { "term":  { "category": "electronics" } },
        { "range": { "price": { "gte": 1000 } } }
      ],
      "should": [
        { "term": { "region": "Seoul" } },
        { "term": { "region": "Busan" } }
      ],
      "minimum_should_match": 1
    }
  }
}
```

- "얼마나 잘 맞나"가 중요하면 `must`, "맞다/아니다"만 가르면 `filter`다. 가격 범위, 카테고리, 기간, 상태값은 대부분 `filter`에 둔다.
- **`must`나 `filter`가 있으면 `should`는 가산점만 준다.** "서울 또는 부산 중 하나는 반드시"로 쓰려면 `minimum_should_match: 1`이 필요하다.

<br>

### 2.3 wildcard와 match_phrase

- **wildcard :** `*`(0개 이상), `?`(정확히 1개). 패턴은 **분석된 Term**과 비교하므로 text 필드는 소문자로 쓴다. keyword는 대소문자를 구분하며 `case_insensitive: true`로 끈다. `*abc`처럼 **앞에 와일드카드**를 쓰면 사전 전체를 훑어 느리다.
- **match_phrase :** 단어가 순서대로 붙어 있어야 맞는다. `slop`은 단어 위치를 몇 칸까지 옮겨도 되는지다. `"quick fox"`는 slop 1이면 `quick brown fox`에, slop 2면 `fox quick`에도 맞는다.

```json
GET sample_index/_search
{ "query": { "match_phrase": { "name": { "query": "John Doe", "slop": 1 } } } }
```

<br>

### 2.4 TF-IDF와 BM25

<table>
    <thead>
        <tr>
			<th>요소</th>
			<th>의미</th>
		</tr>
    </thead>
    <tbody>
        <tr>
            <td>TF (단어 빈도)</td>
            <td>이 문서에 검색어가 자주 나올수록 ↑</td>
        </tr>
        <tr>
            <td>IDF (역문서 빈도)</td>
            <td>드문 단어 일수록 ↑, 모든 문서에 있는 단어면 ↓</td>
        </tr>
        <tr>
            <td>BM25 추가 1:TF 포화 (k1, 기본 1.2)</td>
            <td>같은 단어를 100번 반복해도 점수가 끝없이 오르지 않는다. 키워드 도배 방지</td>
        </tr>
        <tr>
            <td>BM25 추가 2: 길이 보정 (b, 기본 0.75)</td>
            <td>짧은 문서에서 나온 단어가 더 무겁다. 상품명 한 줄의 "노트북" > 긴 리뷰 속 "노트북"</td>
        </tr>
    </tbody>
</table>

- Elasticsearch 5.0부터 **BM25가 기본**이다. 점수 계산 과정은 `"explain": true`로 본다.
- 응답의 `hits.total`은 기본 **1만 건까지 정확히** 센다. `relation`이 `gte`면 "그 이상"이라는 뜻이다.

<br>
<hr>

## 3. 클러스터 구조

<br>

### 3.1 구성 요소와 노드 역할

<table>
    <thead>
        <tr>
			<th>구성</th>
			<th>설명</th>
		</tr>
    </thead>
    <tbody>
        <tr>
            <td>Cluster / Node</td>
            <td>같은 cluster.name을 가진 노드 묶음 / Elasticsearch 프로세스 하나</td>
        </tr>
        <tr>
            <td>Shard</td>
            <td>인덱스를 나눈 조각. 각각이 독립된 Lucene 인덱스</td>
        </tr>
        <tr>
            <td>Replica</td>
            <td>Primary 샤드의 복제본. 장애 대비 + 읽기 분산</td>
        </tr>
        <tr>
            <td>Master 역할</td>
            <td>클러스터 상태, 인덱스 생성/삭제, 샤드 배치 결정</td>
        </tr>
        <tr>
            <td>Data 역할</td>
            <td>샤드 저장, 색인·검색·집계 실행</td>
        </tr>
        <tr>
            <td>Ingest 역할</td>
            <td>저장 전 전처리 파이프라인</td>
        </tr>
        <tr>
            <td>Coordinating</td>
            <td>요청을 샤드별로 나눠 보내고 결과를 모아 응답 (모든 노드 기본)</td>
        </tr>
    </tbody>
</table>

<br>

### 3.2 샤드 개수 규칙

문서가 들어갈 샤드는 대략 `hash(_id) * primary 샤드 수`로 정해진다.

- **Primary 샤드 수는 인덱스 생성 후 못 바꾼다.** 개수가 바뀌면 같은 `_id` 의 계산 결과가 달라져 기존 문서를 엉뚱한 샤드에서 찾는다.
- **Replica 수는 언제든 바꿀 수 있다.** 위치 계산에 쓰이지 않기 때문이다.

<br>

### 3.3 클러스터 상태 ⭐⭐

색은 **"샤드가 노드에 배치(할당)됐는가"** 로만 정해진다.

```text
할당 안 된 Primary가 하나라도 있다?  ── 예 ──→  RED
          │ 아니오
할당 안 된 Replica가 하나라도 있다?  ── 예 ──→  YELLOW
          │ 아니오
                                              GREEN
```

<table>
    <thead>
        <tr>
			<th>상황 (Primary 1, Replica 1)</th>
			<th>상태</th>
			<th>이유</th>
		</tr>
    </thead>
    <tbody>
        <tr>
            <td>노드 1대</td>
            <td>Yellow</td>
            <td>Replica는 Primary와 같은 노드에 둘 수 없어 영원히 할당 안 됨. 읽기·쓰기는 정상</td>
        </tr>
        <tr>
            <td>노드 2대</td>
            <td>Green</td>
            <td>둘 다 배치됨</td>
        </tr>
        <tr>
            <td>2대 중 Primary 노드 다운</td>
            <td>Yellow</td>
            <td>Replica가 Primary로 승격. 데이터는 살아 있음 (복제의 효과)</td>
        </tr>
        <tr>
            <td>노드 1대, Replica 0, 디스크 손상</td>
            <td>Red</td>
            <td>사본이 없어 그 샤드 데이터 검색·색인 실패, 복구 못 하면 손실</td>
        </tr>
    </tbody>
</table>

- Yellow는 고장이 아니라 **"예비 타이어 없이 달리는 중"** 이다. 로컬 단일 노드에서 Yellow는 정상이며, Green으로 보려면 `number_of_replicas`를 0으로 줄인다.
- 클러스터 색은 **가장 나쁜 인덱스의 색**을 따른다. Red여도 다른 인덱스는 정상적으로 쓸 수 있다.

```bash
curl "localhost:9200/_cluster/health?pretty"                                       # 1. 전체 상태
curl "localhost:9200/_cat/indices?v&health=yellow"                                 # 2. 문제 인덱스
curl "localhost:9200/_cat/shards?v&h=index,shard,prirep,state,node,unassigned.reason&s=state"  # 3. UNASSIGNED 샤드
curl "localhost:9200/_cluster/allocation/explain?pretty"                           # 4. 미할당 이유
curl -X PUT "localhost:9200/products/_settings" -H 'Content-Type: application/json' -d '
{ "index": { "number_of_replicas": 0 } }'                                          # 단일 노드 실습용
```

`prirep`이 `r`인 샤드만 `UNASSIGNED`면 Yellow, `p`가 `UNASSIGNED`면 Red다. Red는 노드 이탈(`NODE_LEFT`)이나 디스크 부족부터 확인한다. **추측하지 말고 `allocation/explain`부터 본다.**

<br>
<hr>

## 4. 집계 (Aggregation)

<br>

### 4.1 집계의 구조

검색 결과를 **그룹으로 나누고 통계를 내는 기능**이다. SQL의 `GROUP BY` + `SUM()`, `AVG()`에 해당하고, **검색 조건(query)과 집계(aggs)를 한 요청으로** 보낸다.

<table>
    <thead>
        <tr>
			<th>유형</th>
			<th>하는 일</th>
			<th>예</th>
		</tr>
    </thead>
    <tbody>
        <tr>
            <td>Bucket</td>
            <td>문서를 기준별로 묶는다.</td>
            <td>terms, date_histogram, range, filters</td>
        </tr>
        <tr>
            <td>Metric</td>
            <td>숫자를 계산한다.</td>
            <td>sum, avg, stats, cardinality, percentiles</td>
        </tr>
        <tr>
            <td>Pipeline</td>
            <td>다른 집계의 결과로 다시 계산한다.</td>
            <td>moving_fn, derivative, max_bucket</td>
        </tr>
        <tr>
            <td>Matrix</td>
            <td>여러 숫자 필드 사이의 관계를 본다.</td>
            <td>matrix_stats (상관계수)</td>
        </tr>
    </tbody>
</table>

```json
GET sales/_search
{
  "size": 0,
  "query": { "range": { "date": { "gte": "2025-01-01" } } },
  "aggs": {
    "by_category": {
      "terms": { "field": "category" },
      "aggs": {
        "revenue": { "sum": { "script": "doc['price'].value * doc['quantity'].value" } }
      }
    }
  }
}
```

- `by_category`, `revenue`는 **내가 붙인 이름**이고, 응답의 `aggregations` 아래에서 이름으로 찾는다.
- `aggs`안에 `aggs`를 넣으면 **바깥 버킷마다** 안쪽 집계가 따로 계산된다. 엑셀 핏의 행 아래에 행을 넣는 것과 같다.
- 집계만 필요하면 **`"size": 0`** 이다. 문서 본문도 점수도 건너뛰고, 요청 캐시 대상이 된다.

<br>

### 4.2 Bucket 집계 ⭐

<table>
    <thead>
        <tr>
			<th>집계</th>
			<th>묶는 기준</th>
			<th>주의할 옵션</th>
		</tr>
    </thead>
    <tbody>
        <tr>
            <td>terms</td>
            <td>필드의 고유 값마다</td>
            <td>size(기본10), order(기본 _count 내림차순, 하위 집계 이름으로 정렬 가능)</td>
        </tr>
        <tr>
            <td>date_histogram</td>
            <td>시간 간격</td>
            <td>calendar_interval(month 등) / fixed_interval(1h 등), time_zone, min_doc_count: 0</td>
        </tr>
        <tr>
            <td>range</td>
            <td>직접 정한 구간</td>
            <td>from은 이상(포함), to는 미만(미포함)</td>
        </tr>
        <tr>
            <td>filters</td>
            <td>이름 붙인 조건마다 직접</td>
            <td>퍼널 단계처럼 버킷을 내가 정할 때 (8.6)</td>
        </tr>
    </tbody>
</table>

```json
GET sales/_search
{
  "size": 0,
  "aggs": {
    "monthly": {
      "date_histogram": {
        "field": "date",
        "calendar_interval": "month",
        "format": "yyyy-MM",
        "time_zone": "Asia/Seoul",
        "min_doc_count": 0
      }
    },
    "by_region": {
      "terms": { "field": "region" },
      "aggs": {
        "top3": {
          "terms": { "field": "product", "size": 3, "order": { "qty": "desc" } },
          "aggs": { "qty": { "sum": { "field": "quantity" } } }
        }
      }
    }
  }
}
```

- **`time_zone` 기본은 UTC다.** 지정하지 않으면 한국 시간 3월 1일 오전 8시 주문이 UTC로는 2월 28일이라 2월 버킷으로 들어간다.
- `by_region > top3`은 "지역별 상위 3개 상품"이다. SQL이면 `ROW_NUMBER() OVER (PARTITION BY ...)`가 필요한 질문이다.
- 샤드가 여러 개면 terms는 샤드마다 상위 N개를 뽑아 합치므로 `doc_count`가 근사값일 수도 있다. 그래서 `doc_count_error_upper_bound`가 붙는다.

#### · 필드 이름 함정

<table>
    <thead>
        <tr>
			<th>상황</th>
			<th>결과</th>
		</tr>
    </thead>
    <tbody>
        <tr>
            <td>동적 매핑으로 생긴 문자열 필드</td>
            <td>category가 아니라 category.keyword로 집계해야 한다.</td>
        </tr>
        <tr>
            <td>text 필드로 집계</td>
            <td>fielddata 관련 오류 (doc values가 없다.)</td>
        </tr>
        <tr>
            <td>없는 필드로 집계</td>
            <td>오류 없이 빈 버킷 → 결과가 비면 GET 인덱스/_mapping 부터 확인</td>
        </tr>
    </tbody>
</table>

<br>

### 4.3 Metric 집계

<table>
    <thead>
        <tr>
			<th>집계</th>
			<th>결과</th>
			<th>SQL</th>
		</tr>
    </thead>
    <tbody>
        <tr>
            <td>avg, sum, min, max</td>
            <td>값 하나</td>
            <td>AVG, SUM, MIN, MAX</td>
        </tr>
        <tr>
            <td>stats / extended_stats</td>
            <td>count, min, max, avg, sum 한 번에 / + 분산, 표준편차</td>
            <td>—</td>
        </tr>
        <tr>
            <td>cardinality</td>
            <td>고유 값 개수 (근사값)</td>
            <td>COUNT(DISTINCT ...)</td>
        </tr>
        <tr>
            <td>percentiles</td>
            <td>백분위수 (근사값)</td>
            <td>PERCENTILE_COUNT</td>
        </tr>
    </tbody>
</table>

- **cardinality는 HyperLogLog++로 고정된 메모리 안에서 추정**한다. `precision_threshold` (기본 3000, 최대 400000) 아래까지는 거의 정확하고, 그 이상이면 작은 오차가 생기지만 메모리는 늘지 않는다.
- **평균은 튀는 값 하나에 끌려간다.** 응답 시간, 10, 11, 12, 13, 5000ms의 평균은 약 843이지만 중앙값은 12다. 그래서 응답 시간은 p95, p99로 본다.

<br>

### 4.4 Pipeline 집계

문서를 직접 읽지 않고 **다른 집계의 결과를 재료로** 다시 계산한다. 어떤 결과를 쓸지는 `buckets_path`로 가리킨다.

```json
GET sales/_search
{
  "size": 0,
  "aggs": {
    "monthly": {
      "date_histogram": { "field": "date", "calendar_interval": "month", "format": "yyyy-MM" },
      "aggs": {
        "revenue": { "sum": { "script": "doc['price'].value * doc['quantity'].value" } },
        "ma3":  { "moving_fn": { "buckets_path": "revenue", "window": 3, "script": "MovingFunctions.unweightedAvg(values)" } },
        "diff": { "derivative": { "buckets_path": "revenue" } }
      }
    },
    "best_month": { "max_bucket": { "buckets_path": "monthly>revenue" } }
  }
}
```

<table>
    <thead>
        <tr>
			<th>월</th>
			<th>revenue</th>
			<th>ma3 (shift 0, 기본)</th>
			<th>ma3 (shift 1)</th>
            <th>diff</th>
		</tr>
    </thead>
    <tbody>
        <tr>
            <td>01</td>
            <td>100</td>
            <td>null</td>
            <td>100</td>
            <td>(없음)</td>
        </tr>
        <tr>
            <td>02</td>
            <td>160</td>
            <td>100</td>
            <td>130</td>
            <td>+60</td>
        </tr>
        <tr>
            <td>03</td>
            <td>130</td>
            <td>130</td>
            <td>130</td>
            <td>-30</td>
        </tr>
        <tr>
            <td>diff</td>
            <td>(없음)</td>
            <td>+60</td>
            <td>-30</td>
            <td>+60</td>
        </tr>
    </tbody>
</table>

- **`moving_fn`은 기본으로 현재 버킷을 빼고 직접 window개**로 계산한다. 4월의 130은 1~3월 평균이고, 1월은 앞이 없어 null이다. 현재 달까지 포함하려면 `"shift": 1`이다.
- `derivative`는 직전 버킷과의 차이라서 첫 달에는 값이 없다.
- Parent(`moving_fn`, 'derivative')는 히스토그램 **안에** 두어 버킷마다 값이 붙고, Sibling(`max_bucket`)은 **나란히** 두어 결과가 하나다. `monthly>revenue`의 `>`는 "버킷 집계 안으로 들어가서"라는 경로 구분자다.
- `matrix_stats`는 여러 숫자 필드의 상관계수를 준다. 1에 가까우면 같이 오르고, -1이면 반대로, 0이면 관계가 거의 없다. 상관관계가 인과관계는 아니다.

<br>

### 4.5 검색·집계 성능

<table>
    <thead>
        <tr>
			<th>방법</th>
			<th>효과</th>
		</tr>
    </thead>
    <tbody>
        <tr>
            <td>집계·정렬·필터 필드는 keyword</td>
            <td>열 단위로 모아 둔 doc values로 빠르게 훑는다.</td>
        </tr>
        <tr>
            <td>"size":0/ "_source": ["필드"]</td>
            <td>필요 없는 본문을 안 받는다.</td>
        </tr>
        <tr>
            <td>점수가 필요 없는 조건은 filter</td>
            <td>점수 계산을 건너뛰고 캐시된다.</td>
        </tr>
        <tr>
            <td>filter로 줄인 뒤 집계</td>
            <td>집계는 query를 통과한 문서만 대상으로 한다.</td>
        </tr>
        <tr>
            <td>스크립트 대신 색인 시점에 계산</td>
            <td>읽을 때마다 계산하지 않고, 쓸 때 한 번 계산한다.</td>
        </tr>
    </tbody>
</table>

```json
PUT _ingest/pipeline/calc_revenue
{ "processors": [ { "script": { "source": "ctx.revenue = ctx.price * ctx.quantity" } } ] }

POST sales/_doc?pipeline=calc_revenue
{ "product": "Laptop", "price": 1200, "quantity": 2, "category": "electronics", "date": "2026-03-01" }
```

이후 집계는 `"sum": { "field": "revenue" }`로 끝난다. 이미 들어간 문서는 `_update_by_query?pipeline=calc_revenue`로 적용한다.

<br>
<hr>

## 5. Logstash와 ELK 파이프라인

<br>

### 5.1 로그를 한 곳에 모으는 이유

MSA에서는 요청 하나가 여러 서비스와 컨테이너를 거치고, **Pod가 지워지면 그 안의 로그도 같이 사라진다.** 그래서 모든 서비스의 로그를 실시간으로 모아 저장하고 검색·분석하는 곳을 따로 둔다.

```text
앱 / Beats(Filebeat) ──▶ Kafka (버퍼, 선택) ──▶ Logstash ──▶ Elasticsearch ──▶ Kibana
   로그 수집                                      가공          저장·검색·집계      화면·대시보드
```

**Kafka를 사이에 두면** 트래픽이 몰리거나 Elasticsearch가 느려져도 로그가 쌓여 있다가 처리되어 **잃어버리지 않고,** 앱은 Logstash 상태를 신경 쓰지 않아도 되며, 오프셋을 되돌려 **다시 처리**할 수 있다.

<br>

### 5.2 Logstash 구조

```text
input { }    # 어디서 받나: tcp, kafka, file, beats, http, jdbc ...
filter { }   # 어떻게 바꾸나: json, grok, date, mutate ... (생략 가능)
output { }   # 어디로 보내나: elasticsearch, kafka, file, stdout ...

input ──▶ [큐] ──▶ worker 여러 개가 batch 단위로 filter → output
```

- **이벤트**는 Logstash가 다루는 데이터 한 건이다. `@timestamp` (기본은 Logstash가 **받은** 시각), `@version`, `host`, `event.original` 등이 자동으로 붙는다.
- **코덱 :** plain(문자열 그대로 message에), `json`(필드로 펼침), `json_lines`(줄바꿈 기준으로 잘라 처리, TCP 스트림용), `rubydebug` (stdout 디버깅용)

<table>
    <thead>
        <tr>
			<th></th>
			<th>메모리 큐 (기본)</th>
			<th>Persistent Queue (queue.type:persisted)</th>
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
            <td>재시작 후 이어서 처리 (At-least-once)</td>
        </tr>
    </tbody>
</table>

- **Dead Letter Queue(DLQ) :** Elasticsearch가 거부한 문서(매핑 오류 등)를 따로 모아 두었다가 확인·재처리한다. `logstash.yaml`의 `dead_letter_queue.enabled: true`로 켠다.
- **역압(back pressure) :** output이 느려지면 input이 받는 속도를 자동으로 늦춘다.

<br>

### 5.3 메시지 전달 보장 ⭐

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
            <td>Exactly-once</td>
            <td>없음</td>
            <td>없음</td>
            <td>가장 이상적이지만 비용이 큼</td>
        </tr>
    </tbody>
</table>

At-least-once의 중복은 **받는 쪽이 처리했는데 ACK만 사라진** 때 생긴다. 그래서 실무에서는 At-least-once로 보내고, **받는 쪽에서 `event_id`를 `_id`로 써서 중복을 막는다.**

<br>

### 5.4 filter : grok, date, `@metadata`

```bash
# 원본: 2026-10-17 10:15:30 ERROR [order-api] Payment failed orderId=1234
filter {
  grok {
    match => { "message" => "%{TIMESTAMP_ISO8601:timestamp} %{LOGLEVEL:level} \[%{DATA:service}\] %{GREEDYDATA:msg}" }
  }
  date {
    match    => ["timestamp", "yyyy-MM-dd HH:mm:ss"]
    timezone => "Asia/Seoul"
    target   => "@timestamp"
  }
  if "kafka" in [tags] { mutate { add_field => { "[@metadata][source]" => "kafka" } } }
  else                 { mutate { add_field => { "[@metadata][source]" => "tcp" } } }
}
output {
  elasticsearch {
    hosts => ["http://elasticsearch:9200"]
    index => "applog-%{[@metadata][source]}-%{+YYYY.MM.dd}"
  }
}
```

- grok은 `%{패턴:필드명}` 형식의 정규식이라 CPU를 많이 쓴다. **앱이 JSON으로 남기면 grok 자체가 필요 없다.**
- `[@metadata]`는 **파이프라인 안에서만 쓰는 임시 필드**로, Elasticsearch에 저장되지 않는다. 인덱스 이름 계산처럼 중간 값을 둔다.
- ES 8에는 `logs-*-*` 이름을 **데이터 스트림**으로 만드는 기본 템플릿이 있다. 일반 인덱스로 실습하려면 `applog-*`처럼 다른 접두사를 쓴다.

<br>

## 5.5 `@timestamp`와 시간대 ⭐⭐

이번 주 내내 같은 문제가 모양만 바꿔 나왔다.

<table>
    <thead>
        <tr>
			<th>위치</th>
			<th>기본 동작</th>
			<th>해결</th>
		</tr>
    </thead>
    <tbody>
        <tr>
            <td>Logstash @timestamp</td>
            <td>Logstash가 받은 시각. Kafka에 밀려 있던 로그는 처리한 시각으로 찍힌다.</td>
            <td>date 필터로 실제 발생 시각을 @timestamp로 옮긴다.</td>
        </tr>
        <tr>
            <td>date 필터</td>
            <td>문자열에 시간대가 없으면 UTC로 읽어 9시간 밀린다.</td>
            <td>timezone => "Asia/Seoul"</td>
        </tr>
        <tr>
            <td>인덱스 이름 % {+YYYY.MM.dd}</td>
            <td>@timestamp의 UTC 날짜. 한국 시간 오전 9시 전 로그는 전날 인덱스로 간다.</td>
            <td>정상 동작. 조회는 와일드카드로 여러 날을 함께 본다.</td>
        </tr>
        <tr>
            <td>date_histogram</td>
            <td>UTC 기준으로 날짜·월을 자른다.</td>
            <td>"time_zone": "Asia/Seoul"</td>
        </tr>
        <tr>
            <td>이벤트 timestamp 필드</td>
            <td>시간대가 없으면 읽는 쪽마다 다르게 해석한다.</td>
            <td>ISO 8601에 Z 또는 +09:00을 반드시 붙인다.</td>
        </tr>
    </tbody>
</table>

> **저장은 UTC, 해석과 표시에서 시간대를 맞춘다.** 이 원칙 하나로 위 다섯 가지가 모두 설명된다.

<br>

### 5.6 실습 구성에서 볼 부분

<table>
    <thead>
        <tr>
			<th>항목</th>
			<th>포인트</th>
		</tr>
    </thead>
    <tbody>
        <tr>
            <td>pipelines.yaml</td>
            <td>conf 파일 여러 개를 한 파이프라인에 넣으면 하나로 합쳐져 모든 input이 모든 output으로 간다. pipeline.id로 나눈다.</td>
        </tr>
        <tr>
            <td>Kafka 리스너</td>
            <td>클라이언트는 ADVERTISED_LISTENERS 주소로 다시 접속한다. 내 PC는 localhost:9092, 컨테이너(Logstash)는 Kafka:29092</td>
        </tr>
        <tr>
            <td>depends_on + service_health</td>
            <td>ES와 Kafka가 healthcheck를 통과한 뒤 Logstash를 띄운다.</td>
        </tr>
        <tr>
            <td>설정 파일 바운드 마운트 (:ro)</td>
            <td>설정만 바꿨으면 재빌드 없이 docker compose restart 서비스명</td>
        </tr>
        <tr>
            <td>ES 설정</td>
            <td>discovery:single-node, 실습용 xpack.security.enabled:false (운영은 반드시 true)</td>
        </tr>
        <tr>
            <td>Kafka 메시지 Key</td>
            <td>user_id를 Key로 보내면 같은 파티션에 들어가 사용자별 순서가 유지된다.</td>
        </tr>
    </tbody>
</table>

```yaml
# logstash/config/pipelines.yml
- pipeline.id: applog
  path.config: "/usr/share/logstash/pipeline/applog.conf"
- pipeline.id: service-logs
  path.config: "/usr/share/logstash/pipeline/logstash.conf"
```

```yaml
# Kafka (KRaft 모드)
KAFKA_LISTENERS: PLAINTEXT://:9092,INTERNAL://:29092,CONTROLLER://:29093
KAFKA_ADVERTISED_LISTENERS: PLAINTEXT://localhost:9092,INTERNAL://kafka:29092
```

> 컨테이너 안에서 `localhost`는 **그 컨테이너 자신**이다. Logstash에 `localhost:9092`를 주면 Kafka에 닿지 않는다.

<br>
<hr>

## 6. Spring Boot 구조화 로그

<br>

### 6.1 JSON 로그와 logback 설정

```bash
# 텍스트 로그 → Logstash에서 grok으로 잘라야 함
2026-10-17 10:15:30.123  INFO 1234 --- [nio-8080-exec-1] c.s.e.j.c.LogController : User 7 accessed their profile

# JSON 로그 → json 코덱 하나로 바로 필드가 됨
{"@timestamp":"2026-10-17T10:15:30.123+09:00","level":"INFO","message":"User 7 accessed their profile","request_id":"9f1c...","application":"java-02"}
```

파싱 비용이 없고, 문구가 바뀌어도 패턴이 깨지지 않으며, Kibana에서 `level : "ERROR" and request_id : "9f1c..."` 처럼 **필드 단위로 검색·집계** 할 수 있다.


```xml
<!-- implementation 'net.logstash.logback:logstash-logback-encoder:8.1' -->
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
<!-- 콘솔은 사람이 읽는 기본 패턴, 파일은 Logstash가 읽는 JSON -->
```
- `includeMdc`로 MDC 값이 JSON 필드가 되고, `customFields`의 `application`은 인덱스 이름 `service-logs-%{[application]}-...`에 쓰인다.
- 롤링 정책이 없으면 파일 하나가 끝없이 커진다.
- Spring Boot 3.4부터는 라이브러리 없이 `logging.structured.format.file: logstash`만으로 JSON 파일 로그를 남길 수 있다.

<br>

### 6.2 MDC - 요청 하나의 로그를 묶는 열쇠 ⭐

MDC는 **현재 스레드**에 키-값을 넣어 두면 그 스레드가 남기는 모든 로그에 자동으로 붙여 준다.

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
        res.setHeader("X-Request-Id", requestId);               // 응답에도 돌려준다
        return true;
    }

    @Override
    public void afterCompletion(HttpServletRequest req, HttpServletResponse res, Object handler, Exception ex) {
        MDC.clear();   // 톰캣 스레드는 재사용된다 → 안 비우면 다음 요청 로그에 섞인다
    }
}
```

- Kibana에서 `request_id : "..."`로 검색하면 **한 요청이 남긴 로그만** 모아 볼 수 있다. CS가 응답 헤더의 `X-Request-Id`를 전달해 주면 바로 찾아간다.
- Micrometer Tracing을 쓰면 `traceId`, `spanId`가 MDC에 자동으로 들어가 **서비스를 넘나드는 요청**도 하나로 묶인다.

<br>

### 6.3 `kv()`와 로그 레벨

```java
import static net.logstash.logback.argument.StructuredArguments.kv;

log.info("user activity {}",
         kv("event_type", request.eventType()),
         kv("user_id", request.userId()),
         kv("price", request.price()));
// → {"message":"user activity event_type=add_to_cart","event_type":"add_to_cart","user_id":"user_001","price":35000, ...}
```

- 값을 문자열에 섞지 않고 **독립된 필드**로 남겨서 `event_type`으로 검색하고 `price`로 합계를 낼 수 있다.
- 레벨은 INFO(정상 흐름), WARN(처리는 됐지만 지켜봐야 함), ERROR(실패)다. **`log.error("...", e)`처럼 예외를 마지막 인자로 넘겨야** `stack_trace` 필드가 남는다.

<br>

### 6.4 file input과 sincedb

```text
input {
  file {
    path           => "/log/*.log"
    start_position => "beginning"
    sincedb_path   => "/dev/null"      # 실습용
    codec          => json { charset => "UTF-8" }
  }
}
```

- `start_position`의 기본은 `end`라서 Logstash가 뜨기 전에 쌓인 줄은 안 읽는다. `beginning`은 **처음 보는 파일**에만 적용된다.
- **sincedb**는 파일을 어디까지 읽었는지 적어 두는 책갈피다. `/dev/null` 이면 재시작마다 처음부터 다시 읽어 **중복 저장**되므로, 운영에서는 **볼륨 안의 경로**에 둔다.
- 앱과 Logstash가 다른 서버라면 앱 서버에 **Filebeat**를 두고 Logstash로 보낸다.

<br>
<hr>

## 7. 로그 인덱스 관리

<br>

로그는 매일 쌓인다. **얼마나 두고 언제 지울지** 정하지 않으면 디스크가 찬다.

<table>
    <thead>
        <tr>
			<th>도구</th>
			<th>역할</th>
			<th>주의</th>
		</tr>
    </thead>
    <tbody>
        <tr>
            <td>날짜별 인덱스</td>
            <td>오래된 데이터를 인덱스째 삭제. 문서 단위 삭제보다 빠르고 공간이 바로 돌아온다.</td>
            <td>ES 8은 와일드카드 삭제를 기본으로 막는다. (조회는 와일드카드, 삭제는 정확한 이름)</td>
        </tr>
        <tr>
            <td>인덱스 템플릿</td>
            <td>이름 패턴에 맞는 새 인덱스에 같은 설정과 매핑을 입힌다.</td>
            <td>이미 있는 인덱스에는 적용되지 않는다.</td>
        </tr>
        <tr>
            <td>ILM</td>
            <td>hot → warm → cold → delete로 보관 기능을 자동화한다.</td>
            <td>보관 기간은 기술보다 정책 문제 (개인정보는 짧게, 감사 로그는 길게)</td>
        </tr>
    </tbody>
</table>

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

PUT _index_template/service-logs
{
  "index_patterns": ["service-logs-*"],
  "template": {
    "settings": { "number_of_shards": 1, "number_of_replicas": 0, "index.lifecycle.name": "logs-7d" },
    "mappings": {
      "properties": {
        "@timestamp":  { "type": "date" },
        "level":       { "type": "keyword" },
        "application": { "type": "keyword" },
        "request_id":  { "type": "keyword" },
        "client_ip":   { "type": "ip" },
        "message":     { "type": "text" }
      }
    }
  }
}

GET service-logs-*/_ilm/explain
```

<br>
<hr>

## 8. User Activity 로그 설계 

<br>

### 8.1 필드는 세 겹으로 ⭐

로그는 **그때 남기지 않으면 나중에 만들 수 없다.** 그래서 필드보다 "어떤 질문에 답할지" 를 먼저 정한다. User Activity(Business) 로그는 구매 전환 퍼널, 인기 상품과 이탈 구간, 개인화 추천, 이상 로그인 탐지에 쓰인다.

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
            <td>event_type마다 다름</td>
            <td>product, quantity, order_id, amount, search_keyword</td>
        </tr>
    </tbody>
</table>

<table>
    <thead>
        <tr>
			<th>규칙</th>
			<th>지키지 않으면</th>
		</tr>
    </thead>
    <tbody>
        <tr>
            <td>필드 이름 표기법을 하나로 (snake_case 등)</td>
            <td>userId, user_id, uid가 따로 집계된다.</td>
        </tr>
        <tr>
            <td>값 표기도 정해진 목록에서만</td>
            <td>Headphones와 HeadPhone이 다른 상품이 된다.</td>
        </tr>
        <tr>
            <td>금액은 원 단위 정수</td>
            <td>double은 0.1 + 0.2 != 0.3 같은 오차가 생긴다.</td>
        </tr>
        <tr>
            <td>같은 필드는 항상 같은 타입</td>
            <td>35000과 "35,000원"이 섞이면 매핑 충돌로 색인 실패</td>
        </tr>
        <tr>
            <td>구조가 바뀌면 event_version을 올리고 필드는 추가만</td>
            <td>이전 이벤트와 같이 분석할 수 없다.</td>
        </tr>
    </tbody>
</table>

- 상품 정보는 **이벤트 발생 시점의 값**을 같이 넘긴다. 나중에 가격이 바뀌어도 당시 가격으로 분석할 수 있다. 영수증과 같은 원리이다.
- 필드 이름은 Elastic의 **ECS**(`@timestamp`, `user.id`, `client.ip`)를 참고하면 다른 분석과 맞추기 쉽다.
- **개인정보(이름, 전화번호, 이메일, 주소, 카드번호, 주민등록번호)는 원문으로 남기지 않는다.** 사람은 `user_id`로만 가리키고, 꼭 필요하면 마스킹이나 해시로 남긴다. IP도 개인정보가 될 수 있어 보관 기간을 정한다.

<br>

### 8.2 이벤트 사전과 수집 위치

이벤트 이름은 **미리 정한 목록 안에서만** 쓴다. (view_category, search, view_product, click_banner, add_to_cart, remove_from_cart, begin_checkout, purchase, login, login_failed, logout) GA4의 자동 수집 이벤트(page_view, session_start, view_item 등) 도 설계 기준으로 참고하기 좋다.

```text
Frontend ──수집 API──▶ Backend API ──┬─▶ Kafka ─────▶ Logstash ──┐
조회, 클릭, 검색      서버 시각, IP 추가  │                           ├─▶ Elasticsearch ─▶ Kibana
                    주문, 결제 기록     └─▶ Log File ─▶ Filebeat ──┘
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
            <td>사용자가 조작할 수 없어 매출, 주문 수 같은 정확한 지표의 기준</td>
        </tr>
    </tbody>
</table>

<br>

### 8.3 템플릿과 `dynamic: strict` ⭐⭐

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
        "ip_address":    { "type": "ip" },
        "user_agent":    { "type": "keyword", "index": false },
        "product": {
          "properties": {
            "id":    { "type": "keyword" },
            "name":  { "type": "text", "fields": { "keyword": { "type": "keyword" } } },
            "price": { "type": "long" }
          }
        },
        "quantity": { "type": "integer" },
        "amount":   { "type": "long" }
      }
    }
  }
}
```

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
            <td>_source에는 남지만 검색·집계 불가</td>
            <td>느슨하게 받을 때</td>
        </tr>
        <tr>
            <td>strict</td>
            <td>문서 전체를 거부 (strict_dynamic_mapping_exception)</td>
            <td>약속한 필드만 받아야 하는 로그</td>
        </tr>
    </tbody>
</table>

- strict는 **필드 이름**만 본다. 타입이 안 맞는 값은 고정된 매핑 때문에 거부되지만, `event_type`에 사전에 없는 값(`purchase_complete`)이 오는 것을 못 막는다. **구조는 strict가, 값은 코드(enum)나 Logstash가** 지킨다.
- `user_agent`는 `index: false`로 두어 저장만 하고 색인 비용은 아낀다.

<br>

### 8.4 object vs nested 

`items`를 `object`로 두면 배열이 필드별로 **납작하게** 저장된다.

```text
원본:   items: [ {product_id: 20001, quantity: 1}, {product_id: 20002, quantity: 2} ]
저장:   items.product_id: [20001, 20002],  items.quantity: [1, 2]   ← 짝이 사라짐
검색:   "20001을 2개 산 주문" → 잘못 걸린다
```

객체 하나 안의 값끼리 묶어서 검색해야 하면 `nested` 타입과 `nested` 쿼리를 쓴다. 다만 nested는 내부적으로 문서가 늘어나므로 정말 필요한지 먼저 따진다.

<br>

### 8.5 event_id로 중복 막기 ⭐

Kafka와 Logstash는 At-least-once라 같은 이벤트가 두 번 올 수 있다. **`event_id`를 문서 `_id`로 쓰면 두 번째는 덮어쓰기가 된다.**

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
        <tr>
            <td>PUT 인덱스/_create/<id></td>
            <td>두 번째는 409 Conflict</td>
            <td>"있으면 실패"가 필요할 때</td>
        </tr>
    </tbody>
</table>

<br>

### 8.6 퍼널 분석 

퍼널은 **조회 → 장바구니 → 결제 진입 → 구매**처럼 단계마다 줄어드는 사용자를 보고 **가장 많이 빠지는 단계**를 찾는 분석이다.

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

- 이벤트 수(`doc_count`)가 아니라 **고유 사용자 수(`cardinality`)** 를 본다. 한 사람이 다섯 번 조회해도 퍼널에서는 한 명이다.
- `filters`는 **순서와 기간을 모른다.** 구매 후 다시 조회한 사람도 조회 단계에 들어간다.

순서와 기간까지 보려면 **EQL `sequence`** 를 쓴다.

```json
GET user-activity-*/_eql/search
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
- `sequence by session_id`는 같은 세션 안에서만 순서를 맞추고, `user_id`로 바꾸면 세션을 넘는 사용자 여정을 찾는다. `maxspan=30m`은 첫 단계부터 마지막 단계까지 30분 안이다.
- EQL 기본값은 ESC 필드(`@timestamp`, `event.category`)라서 우리 필드 이름을 `timestamp_field`, `event_category_field`로 알려 준다.
- `"""`는 Kibana Dev Tools 전용 문법이다. curl용 JSON 파일에서는 한 줄 문자열로 적는다.

<br>

### 8.7 Logstash 연결

```text
filter {
  # 1) 발생 시각으로 @timestamp를 맞추고, 그 기준으로 월 이름을 먼저 계산한다
  date   { match => ["timestamp", "ISO8601"]  target => "@timestamp" }
  mutate { add_field => { "[@metadata][month]" => "%{+YYYY.MM}" } }

  # 2) strict 매핑에 없는 자동 필드는 지운다 (남겨 두면 문서가 거부된다)
  mutate { remove_field => ["@timestamp", "@version", "tags", "event", "host"] }
}
output {
  elasticsearch {
    hosts       => ["http://elasticsearch:9200"]
    index       => "user-activity-%{[@metadata][month]}"
    document_id => "%{event_id}"          # 재전송돼도 한 건
  }
}
```

- **순서가 중요하다.** `@timestamp`를 지우기 전에 월 이름을 `[@metadata]` 에 계산해 둬야 인덱스 이름을 만들 수 있다.
- `%{+YYYY.MM}`도 UTC 기준이다. 한국 시간 `2025-04-01T00:30:00+09:00`은 `user-activity-2025.03`에 들어간다. 인덱스 경계는 UTC로 두고, 조회할 때 `time_zone`으로 맞춘다.
- 거부된 문서는 Logstash 로그에서 `strict_dynamic_mapping_exception`으로 찾는다.

<br>

### 8.8 로그 설계 순서

1. 주요 흐름 (홈 → 검색 → 상세 → 장바구니 → 결제 → 완료)을 따라가며 화면별 사용자 행동을 적는다.
2. 행동마다 `event_type`, 트리거, 수집 위치(프론트/서버), 필수 필드를 정한다.
3. 이벤트마다 **답할 수 있는 분석 질문**을 적는다. 질문이 없는 이벤트는 뺄지 검토한다.
4. 개인정보 포함 여부, 이름 규칙과 타입 통일을 리뷰한다.
5. 인덱스 템플릿으로 옮겨 본다. 막힘 없이 매핑으로 옮겨지면 좋은 설계다.

<br>

## 9. 트러블슈팅

<br>

데이터가 흐르는 순서대로 본다. **원천(파일/Kafka) → Logstash stdout → ES 인덱스(`_cat/indices`) → Kibana Data View와 시간 범위**

<table>
    <thead>
        <tr>
			<th>증상</th>
			<th>원인과 해결</th>
		</tr>
    </thead>
    <tbody>
        <tr>
            <td>term 검색이 0건</td>
            <td>text 필드에 term을 씀 → match 또는 keyword 필드로</td>
        </tr>
        <tr>
            <td>terms 집계 결과가 빔</td>
            <td>필드 이름 오류, 동적 매핑이면 .keyword 필요 → _mapping 확인</td>
        </tr>
        <tr>
            <td>단일 노드인데 Yellow</td>
            <td>Replica가 갈 곳이 없음. 정상이며 number_of_replicas: 0으로 Green</td>
        </tr>
        <tr>
            <td>ES가 바로 종료</td>
            <td>Linux vm.max_map_count 부족 (sysctl -w vm.max_map_count=262144) 또는 Docker 메모리 부족 (4GB 이상)</td>
        </tr>
        <tr>
            <td>"Kibana server is not ready yet"</td>
            <td>ES 준비 중. 1~2분 뒤 _cluster/health 확인</td>
        </tr>
        <tr>
            <td>TCP로 보냈는데 저장 안 됨</td>
            <td>JSON 오류(_jsonparsefailure 태그) 또는 끝 줄바꿈 없음 (json_lines)</td>
        </tr>
        <tr>
            <td>Kafka로 보냈는데 저장 안 됨</td>
            <td>마운트 경로 불일치 (docker compose exec logstash ls /log)</td>
        </tr>
        <tr>
            <td>파일 로그가 안 들어옴</td>
            <td>마운트 경로 불일치 (docker compose exec logstash ls /log)</td>
        </tr>
        <tr>
            <td>Discover에 안 보임</td>
            <td>시간 범위 기본값이 최근 15분. 넓히고 Data View의 Timestamp field 확인</td>
        </tr>
        <tr>
            <td>인덱스 이름에 %{[application]}이 그대로</td>
            <td>로그에 application 필드 없음 → logback customFields 확인</td>
        </tr>
        <tr>
            <td>같은 로그가 중복 저장</td>
            <td>sincedb_path => "/dev/null" 또는 _id 자동 생성 → sincedb는 볼륨에, document_id는 event_id</td>
        </tr>
        <tr>
            <td>strict_dynamic_mapping_exception</td>
            <td>Logstash 자동 필드(tags, @version, event.original)가 남아 있음 → remove_field</td>
        </tr>
    </tbody>
</table>

<br>
<hr>

## 10. 핵심 정리 

- Elasticsearch = **Lucene + 분산 + 복제 + REST API.** 저장 후 refresh(기본 1초)가 지나야 검색된다.
- 전문 검색은 **저장할 때 미리 조개 둔 역색인**에서 찾는다. 분석기는 Character Filter → Tokenizer(1개) → Token Filter이고, **검색어에도 같은 분석기가 적용된다.**
- **text는 잘라서, keyword는 통째로** 저장한다. text엔 `match`, keyword엔 `term`. 필드 타입과 Primary 샤드 수는 **나중에 못 바꾼다.**
- bool의 `must / should`는 점수를 계산하고, `filter / must_not`은 점수 없이 걸러 내며 filter는 캐시된다. filter와 함께 쓴 should는 `minimum_should_match`가 있어야 조건이 된다.
- **BM25 = TF-IDF + 반복 포화 + 문서 길이 보정.**
- 클러스터 색: **Primary 빠짐 = Red, Replica만 빠짐 = Yellow, 다 있음 = Green.** 원인은 `_cat/shards`와 `_cluster/allocation/explain`으로 본다.
- 집계 = **Bucket으로 묶고 → Metric으로 계산하고 → Pipeline으로 다시 계산.** 집계만 필요하면 `size: 0`, 결과가 비면 `_mapping`부터 본다.
- cardinality와 percentiles는 **근사값**이고, moving_fn은 기본으로 **현재 버킷을 제외**한다.
- Logstash = **input → 큐 → filter → output.** Persistent Queue로 At-least-once, 중복은 받는 쪽에서 `_id`로 막는다. 파이프라인은 `pipelines.yml`로 나눈다.
- **저장은 UTC, 해석과 표시에서 시간대를 맞춘다.** date 필터로 `@timestamp`를 발생 시각으로 바꾸고, 인덱스 날짜와 date_histogram은 UTC 기준임을 기억한다.
- 컨테이너 안의 `localhost`는 자기 자신이다. Kafka는 호스트용/컨테이너용 리스너를 나눠 광고한다.
- 앱은 **JSON 구조화 로그 + MDC(request_id) + `kv()`** 로 남기고, MDC는 요청 끝에 반드시 비운다.
- 로그 인덱스는 **날짜별로 나누고, 템플릿으로 매핑을 고정하고, ILM으로 자동삭제**한다. sincedb는 운영에서 볼륨에 둔다.
- User Activity 로그는 **질문에서 시작해** 공통/컨텍스트/이벤트 별 속성 세 겹으로 설계하고, 금액은 정수, 개인정보는 남기지 않는다. 매출·주문은 **서버 이벤트**로 센다.
- **`dynamic: strict`로 구조를, `event_id = id`로 중복을** 막는다. strict는 값까지는 검증하지 못한다.
- 퍼널은 `filters` + `cardinality` 로 단계별 고유 사용자를 세고, **순서와 기간**까지 보려면 EQL `sequence`를 쓴다.