<br>

# Week 12 - Day 02. 집계(Aggregation)와 검색 기능

<br>

이번 수업은 **집계가 무엇인가 → Bucket 집계 → Metric 집계 → Pipeline 집계 → Matrix 집계 → 검색·집계 성능 최적화** 순서로 진행됐다. 핵심은 **Bucket으로 묶고, 그 안에서 Metric으로 계산하고, 그 결과를 Pipeline이 다시 계산한다**는 흐름과, **걸러내기만 하는 조건은 filter에 둔다**는 것이다.

> 예시는 Kibana Dev Tools(`localhost:5601` → Management → Dev Tools) 형식으로 적었다. 
> 
> curl로 보낼 때는 `GET sales/_search` 대신 `curl -X GET "localhost:9200/sales/_search?pretty" -H "Content-Type: application/json" -d '{...}'` 형태로 바꾼다. Windows PowerShell에서는 `curl`이 `Invoke-WebRequest`의 별칭이므로 `curl.exe`로 호출하거나 Dev Tools를 쓰는 편이 편하다.

<br>
<hr>

## 1. 집계란

<br>

검색 결과를 대상으로 **그룹을 나누고 통계를 내는 기능**이다. SQL의 **GROUP BY,** `SUM()`, `AVG()`에 해당 하고, **검색 조건(query)과 집계(aggs)를 한 요청에 같이** 보낼 수 있다.

<table>
    <thead>
        <tr>
			<th>SQL</th>
			<th>Elasticsearch</th>
		</tr>
    </thead>
    <tbody>
        <tr>
            <td>WHERE date >= '2025-01-01'</td>
            <td>"query": { "range": { "date": { "gte": "2025-01-01" } }</td>
        </tr>
        <tr>
            <td>GROUP BY category</td>
            <td>"terms": { "field": "category" }</td>
        </tr>
        <tr>
            <td>SUM(price * quantity)</td>
            <td>"sum": { "script": "..." }</td>
        </tr>
        <tr>
            <td>SELECT 결과 행</td>
            <td>aggregations 안의 buckets</td>
        </tr>
    </tbody>
</table>

```json
GET sales/_search
{
  "size": 0,
  "query": { "range":  { "date":  { "gte":  "2025-01-01" } } },
  "aggs": {
    "by_category": {
      "terms": { "field": "category" } ,
      "aggs": {
        "revenue": {
          "sum": { "script":  "doc['price'].value * doc['quantity'].value" }
        }
      }
    }
  }
}
```

- `by_category`, `revenue`는 **내가 붙이는 이름**이다. 응답에서 이 이름으로 결과를 찾는다.
- `aggs` 안에 다시 `aggs`를 넣으면 **바깥 버킷마다** 안쪽 집계가 따로 계산된다. SQL과 달리 여러 단계로 중첩할 수 있다.
- Kibana의 차트와 대시보드도 내부적으로는 전부 이런 집계 요청이다.

#### · 집계의 4가지 유형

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
            <td>카테고리별, 월별, 가격대별</td>
        </tr>
        <tr>
            <td>Metric</td>
            <td>숫자를 계산한다.</td>
            <td>합계, 평균, 최대/최소, 고유 개수</td>
        </tr>
        <tr>
            <td>Pipeline</td>
            <td>다른 집계의 결과로 다시 계산한다.</td>
            <td>이동 평균, 전월 대비 증감, 최고 매출 월</td>
        </tr>
        <tr>
            <td>Matrix</td>
            <td>여러 숫자 필드 사이의 관계를 본다.</td>
            <td>가격과 수량의 상관관계</td>
        </tr>
    </tbody>
</table>

<br>
<hr>

## 2. 응답 읽는 법

<br>

```json
{
  "took": 12,
  "_shards": { "total": 1, "successful": 1, "failed": 0 },
  "hits": { "total": { "value": 10000, "relation": "eq" }, "hits": [] },
  "aggregations": {
    "total_sales_per_product": {
      "doc_count_error_upper_bound": -1,
      "sum_other_doc_count": 7483,
      "buckets": [
        { "key": "Laptop", "doc_count": 479, "revenue": { "value": 9595721.0 } },
        { "key": "Camera", "doc_count": 509, "revenue": { "value": 6948853.0 } }
      ]
    }
  }
}
```

<table>
    <thead>
        <tr>
			<th>필드</th>
			<th>의미</th>
		</tr>
    </thead>
    <tbody>
        <tr>
            <td>took</td>
            <td>처리 시간(ms)</td>
        </tr>
        <tr>
            <td>hits.total</td>
            <td>조건에 맞는 문서 수. query가 없으면 전체</td>
        </tr>
        <tr>
            <td>hits.hits</td>
            <td>"size": 0이면 빈 배열 (문서 본문은 안 받음)</td>
        </tr>
        <tr>
            <td>buckets[].key</td>
            <td>그룹 기준 값</td>
        </tr>
        <tr>
            <td>buckets[].doc_count</td>
            <td>그 그룹에 속한 문서 수</td>
        </tr>
        <tr>
            <td>sum_other_doc_count</td>
            <td>상위 N개 버킷에 못 들어간 나머지 문서 수</td>
        </tr>
        <tr>
            <td>doc_count_error_upper_bound</td>
            <td>doc_count가 틀릴 수 있는 최대 치. 하위 집계 값으로 정렬하면 계산하지 않아 -1</td>
        </tr>
    </tbody>
</table>

<br>
<hr>

## 3. Bucket 집계

<br>

### 3.1 terms - 값 별로 묶기

필드의 **고유 값마다** 버킷을 만든다. keyword, 숫자, 날짜 필드에 쓴다.

```json
GET /sales/_search
{
  "size": 0,
  "aggs": {
    "top_products": {
      "terms": {
        "field": "product",
        "size": 5,
        "order": { "revenue":  "desc" }
      },
      "aggs": {
        "revenue": { "sum": { "script": "doc['price'].value * doc['quantity'].value" } }
      }
    }
  }
}
```

<table>
    <thead>
        <tr>
			<th>옵션</th>
			<th>의미</th>
		</tr>
    </thead>
    <tbody>
        <tr>
            <td>size</td>
            <td>받을 버킷 개수. 기본 10</td>
        </tr>
        <tr>
            <td>order</td>
            <td>기본은 _count(문서 수) 내림차순. 하위 집계 이름을 적으면 그 값으로 정렬</td>
        </tr>
    </tbody>
</table>

#### · 필드 이름 함정 

<table>
    <thead>
        <tr>
			<th>상황</th>
			<th>써야 할 필드</th>
		</tr>
    </thead>
    <tbody>
        <tr>
            <td>정적 매핑에서 keyword로 만든 필드</td>
            <td>category 그대로</td>
        </tr>
        <tr>
            <td>동적 매핑으로 생긴 문자열 필드</td>
            <td>category.keyword</td>
        </tr>
        <tr>
            <td>text 필드</td>
            <td>집계 불가 → fielddata 관련 오류</td>
        </tr>
        <tr>
            <td>없는 필드</td>
            <td>오류 없이 빈 버킷 → 결과가 비면 GET sales/_mapping 부터 확인</td>
        </tr>
    </tbody>
</table>

> 샤드가 여러 개면 terms는 **샤드마다 상위 N개를 뽑아 합치기** 때문에 `doc_count`가 근사값이 될 수 있다. 그래서 `doc_count_error_upper_bound`가 응답에 붙는다. 실습의 sales 인덱스처럼 샤드가 1개면 정확하다.

<br>

### 3.2 date_histogram - 시간 간격으로 묶기

<table>
    <thead>
        <tr>
			<th>옵션</th>
			<th>의미</th>
			<th>값</th>
		</tr>
    </thead>
    <tbody>
        <tr>
            <td>calendar_interval</td>
            <td>달력 단위. 월마다 일수가 달라도 정확히 "한 달"</td>
            <td>day, week, month, quarter, year</td>
        </tr>
        <tr>
            <td>fixed_interval</td>
            <td>고정 길이</td>
            <td>30m, 1h, 7d</td>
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
      },
      "aggs": {
        "revenue": { "sum": { "script": "doc['price'].value * doc['quantity'].value" } }
      }
    }
  }
}
```

- `format` : 버킷 키를 `key_as_string`에 `2025-03`처럼 보여 준다.
- `time_zone` : 기본은 UTC다. 지정하지 않으면 한국 시간 3월 1일 오전 8시 주문이 UTC로는 2월 28일이라 **2월 버킷에 들어간다.**
- `min_doc_count: 0` : 주문이 없는 달도 0으로 남겨 그래프가 끊기지 않게 한다.

<br>

### 3.3 range - 직접 정한 구간으로 묶기

```json
GET sales/_search
{
  "size": 0,
  "aggs": {
    "price_ranges": {
      "range": {
        "field": "price",
        "ranges": [
          { "key": "저가",   "to": 100 },
          { "key": "중가",   "from": 100, "to": 1000 },
          { "key": "고가",   "from": 1000 }
        ]
      }
    }
  }
}
```

`from`은 **이상(포함),** `to`는 **미만(미포함)** 이다. 가격이 정확히 100이면 "중가"에 들어간다.

<br>

### 3.4 중첩 - 버킷 안의 버킷

"지역별로 가장 많이 팔린 상품 3개"처럼 **그룹 안에 다시 그룹**을 만든다.

```json
GET sales/_search
{
  "size": 0,
  "aggs": {
    "by_region": {
      "terms": { "field":  "region" },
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

```text
by_region
 ├─ Seoul ─ top3 ─ [Tablet, Mouse, Laptop]   (각각 qty 합계)
 ├─ Busan ─ top3 ─ [...]
 └─ ...
```

SQL로는 `ROW_NUMBER() OVER (PARTITION BY region ORDER BY ...)` 같은 윈도우 함수가 필요한 질문이다.

<br>
<hr>

## 4. Metric 집계 

<br>

단독으로 쓰면 **전체(또는 query에 걸린)문서**를, 버킷 안에 넣으면 **버킷마다** 계산한다.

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
            <td>status</td>
            <td>count, min, max, avg, sum 한 번에</td>
            <td>—</td>
        </tr>
        <tr>
            <td>extended_status</td>
            <td>status + 분산, 표준편차 등</td>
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
            <td>PERCENTILE_CONT</td>
        </tr>
    </tbody>
</table>

```json
GET sales/_search
{
  "size": 0,
  "aggs": {
    "price_stats":      { "stats":       { "field": "price" } },
    "total_qty":        { "sum":         { "field": "quantity" } },
    "unique_customers": { "cardinality": { "field": "customer_id" } },
    "price_pct":        { "percentiles": { "field": "price", "percents": [50, 95, 99] } }
  }
}
```

<br>

#### · cardinality가 근사값인 이유

정확히 세려면 모든 고유 값을 메모리에 다 담아야 한다. 고객이 수천만 명이면 그만큼 메모리를 쓴다. 그래서 Elasticsearch는 HyperLogLog++ 알고리즘으로 **고정된 메모리 안에서 추정**한다.

- `precision_threshold` (기본 3000, 최대 40000) 아래의 개수까지는 거의 정확하다.
- 그 이상이면 아주 작은 오차가 생기지만 메모리 사용량은 늘지 않는다.

#### · percentiles를 쓰는 이유

<table>
    <thead>
        <tr>
			<th>응답 시간(ms)</th>
			<th>10, 11, 12, 13, 5000</th>
		</tr>
    </thead>
    <tbody>
        <tr>
            <td>평균</td>
            <td>약 843 — 대부분 요청은 빠른데 "느리다"로 보인다.</td>
        </tr>
        <tr>
            <td>중앙값 (50%)</td>
            <td>12 — 보통 요청의 체감</td>
        </tr>
        <tr>
            <td>99%</td>
            <td>거의 5000 — 가장 느린 소수의 체감</td>
        </tr>
    </tbody>
</table>

평균은 튀는 값 하나에 끌려간다. 그래서 응답 시간 모니터링에서는 p95, p99를 본다.

<br>
<hr>

## 5. Pipeline 집계 

<br>

**다른 집계의 결과를 재료로** 다시 계산한다. 문서를 직접 읽지 않는다. 어떤 결과를 쓸지는 `buckets_path`로 가리킨다.

<table>
    <thead>
        <tr>
			<th>종류</th>
			<th>위치</th>
			<th>예</th>
		</tr>
    </thead>
    <tbody>
        <tr>
            <td>Parent</td>
            <td>히스토그램 안에 넣음. 버킷마다 값이 붙음</td>
            <td>moving_fn, derivative, cumulative_sum</td>
        </tr>
        <tr>
            <td>Sibling</td>
            <td>히스토그램과 나란히 둠. 결과가 하나</td>
            <td>max_bucket, min_bucket, avg_bucket</td>
        </tr>
    </tbody>
</table>

```json
GET sales/_search
{
  "size": 0,
  "aggs": {
    "monthly": {
      "date_histogram": { "field": "date", "calendar_interval": "month", "format": "yyyy-MM" },
      "aggs": {
        "revenue": { "sum": { "script": "doc['price'].value * doc['quantity'].value" } },
        "ma3": {
          "moving_fn": {
            "buckets_path": "revenue",
            "window": 3,
            "script": "MovingFunctions.unweightedAvg(values)"
          }
        },
        "diff": { "derivative": { "buckets_path": "revenue" } }
      }
    },
    "best_month": { "max_bucket": { "buckets_path": "monthly>revenue" } }
  }
}
```

**결과를 표로 따라가 보기** (매출 단위: 만 원, 예시 숫자)

<table>
    <thead>
        <tr>
			<th>월</th>
			<th>revenue</th>
			<th>ma3 (shift 0)</th>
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
            <td>—</td>
        </tr>
        <tr>
            <td>02</td>
            <td>160</td>
            <td>100</td>
            <td>130</td>
            <td>-30</td>
        </tr>
        <tr>
            <td>03</td>
            <td>130</td>
            <td>130</td>
            <td>130</td>
            <td>-30</td>
        </tr>
        <tr>
            <td>04</td>
            <td>190</td>
            <td>130</td>
            <td>160</td>
            <td>+60</td>
        </tr>
    </tbody>
</table>

- `moving_fn`은 기본 (`shift: 0`)으로 **현재 달을 빼고 직전 3개월**의 평균이다. 4월의 130은 1~3월 평균이다. 첫 달은 이전 값이 없어 null 이다. 
- `"shift": 1`을 주면 창이 한 칸 오른쪽으로 밀려 **현재 달까지 포함**한다. 4월은 2~4월 평균 160이 된다.
- 데이터가 처음 몇 달처럼 창보다 적으면 있는 값으로만 계산한다.
- `derivative`는 직전 버킷과의 차이다. 첫 달은 비교 대상이 없어 값이 같다.
- `best_month`는 `monthly` 버킷들의 `revenue` 중 최대값(190)과 그 달의 키(`2025-04`)를 돌려 준다. `>`는 "버킷 집계 안으로 들어가서"라는 경로 구분자다.

<br>
<hr>

## 6. Matrix 집계

<br>

`matrix_stats`는 여러 숫자 필드를 받아 평균, 분산, 공분산, **상관계수**를 계산한다.

```json
GET sales/_search
{
  "size": 0,
  "aggs": {
    "price_vs_qty": { "matrix_stats": { "fields": ["price", "quantity"] } }
  }
}
```

<table>
    <thead>
        <tr>
			<th>상관계수</th>
			<th>뜻</th>
		</tr>
    </thead>
    <tbody>
        <tr>
            <td>1에 가까움</td>
            <td>한쪽이 오르면 다른 쪽도 오른다.</td>
        </tr>
        <tr>
            <td>-1에 가까움</td>
            <td>한쪽이 오르면 다른 쪽은 내려간다.</td>
        </tr>
        <tr>
            <td>0에 가까움</td>
            <td>거의 관계없다. (샘플 데이터는 수량이 무작위라 이쪽)</td>
        </tr>
    </tbody>
</table>

상관관계가 있다고 원인과 결과 관계가 있는 것은 아니다.

<br>
<hr>

## 7. 검색·집계 성능 최적화

<br>

### 7.1 집계·정렬·필터용 필드는 keyword

- `text`는 단어로 쪼개 저장하므로 집계·정렬에 기본적으로 못 쓴다.
- `keyword`는 문서별 값을 **열(column) 단위로 모아 둔 doc values**를 함께 만들어서, "모든 문서의 category 값"을 빠르게 훑을 수 있다.
- 검색과 집계를 둘 다 하려면 **multi-field**로 정의한다.

```json
PUT products_v2
{
  "mappings": {
    "properties": {
      "category": { "type": "keyword" },
      "name": {
        "type": "text",
        "fields": { "raw": { "type": "keyword" } }
      }
    }
  }
}
```

검색은 `name`, 집계·정렬은 `name.raw`로 한다.

<br>

### 7.2 필요한 것만 받기

<table>
    <thead>
        <tr>
			<th>방법</th>
			<th>효과</th>
		</tr>
    </thead>
    <tbody>
        <tr>
            <td>"size": 0</td>
            <td>문서 본문을 안 가져오고 점수도 안 매김. 요청 캐시(shard request cache) 대상이 됨</td>
        </tr>
        <tr>
            <td>"_source": ["product", "price"]</td>
            <td>문서가 필요해도 필요한 필드만 받아 응답이 가벼워짐</td>
        </tr>
    </tbody>
</table>

<br>

### 7.3 must vs filter 

<table>
    <thead>
        <tr>
			<th></th>
			<th>must</th>
			<th>filter</th>
		</tr>
    </thead>
    <tbody>
        <tr>
            <td>질문</td>
            <td>"얼마나 잘 맞나?"</td>
            <td>"맞나, 안 맞나?"</td>
        </tr>
        <tr>
            <td>점수 계산</td>
            <td>함</td>
            <td>안 함 (_score 0)</td>
        </tr>
        <tr>
            <td>캐시</td>
            <td>안 함</td>
            <td>자주 쓰는 조건은 캐시</td>
        </tr>
        <tr>
            <td>쓰는 곳</td>
            <td>전문 검색 (match)</td>
            <td>카테고리, 기간, 가격 범위, 상태값</td>
        </tr>
    </tbody>
</table>

```json
GET sales/_search
{
  "size": 3,
  "query": {
    "bool": {
      "filter": [
        { "term":  { "category":  "electronics" } },
        { "range":  { "price":  { "gte":  1000 } } }
      ],
      "should": [
        { "term": { "region":  "Seoul" } },
        { "term": { "region":  "Busan" } }
      ],
      "minimum_should_match": 1
    }
  }
}
```
- `filter` 배열 안의 조건은 **모두** 만족해야 한다. (AND)
- `filter`나 `must`가 함께 있으면 `should`는 **가산점만** 준다. "서울 또는 부산 중 하나는 반드시" 만들려면 `minimum_should_match: 1`이 필요하다.
- 제외 조건은 `must_not`에 둔다. 이것도 점수를 계산하지 않는다.

#### · 자주 쓰는 filter 조건 

<table>
    <thead>
        <tr>
			<th>조건</th>
			<th>쿼리 조각</th>
		</tr>
    </thead>
    <tbody>
        <tr>
            <td>정확히 일치</td>
            <td>{ "term": { "region": "Seoul" } }</td>
        </tr>
        <tr>
            <td>여러 값 중 하나</td>
            <td>{ "terms": { "category": ["electronics", "furniture"] } }</td>
        </tr>
        <tr>
            <td>숫자 범위</td>
            <td>{ "range": { "quantity": { "gte": 10 } } }</td>
        </tr>
        <tr>
            <td>날짜 범위</td>
            <td>{ "range": { "date": { "gte": "now-30d/d" } } }</td>
        </tr>
        <tr>
            <td>접두어 (keyword는 대소문자 구분)</td>
            <td>{ "prefix": { "product": "Head" } }</td>
        </tr>
    </tbody>
</table>

<br>

### 7.4 filter로 줄인 뒤 집계 

```json
GET sales/_search
{
  "size": 0,
  "query": {
    "bool": {
      "filter": [
        { "term":  { "category": "electronics" } },
        { "range": { "date": { "gte": "2026-01-01" } } }
      ]
    }
  },
  "aggs": {
    "by_product": {
      "terms": { "field": "product" },
      "aggs": { "qty": { "sum": { "field": "quantity" } } }
    }
  }
}
```

집계는 **query를 통과한 문서만** 대상으로 한다. 먼저 걸러 내면 집계할 문서 수 자체가 줄어든다.

<br>

### 7.5 스크립트 대신 색인할 때 계산해 두기 

`price * quantity` 스크립트는 **집계할 때마다 문서 하나하나** 계산한다. 자주 쓰는 값이라면 저장할 때 `revenue` 필드로 한 번 계산해 넣어 두는 편이 빠르다. Ingest Pipeline으로 할 수 있다. 

```json
PUT _ingest/pipeline/calc_revenue
{
  "processors": [
    { "script": { "source": "ctx.revenue = ctx.price * ctx.quantity" } }
  ]
}

POST sales/_doc?pipeline=calc_revenue
{ "product": "Laptop", "price": 1200, "quantity": 2, "category": "electronics", "date": "2026-03-01" }
```

이후 집계는 `"sum": { "field": "revenue" }`로 끝난다. **읽을 때마다 계산하지 않고, 쓸 때 한 번 계산**하는 방식이다. 이미 들어간 문서에는 `_update_by_query?pipeline=calc_revenue`로 적용할 수 있다.

<br>
<hr>

## 8. 핵심 정리

- 집계 = **Bucket으로 묶고 → Metric으로 계산하고 → Pipeline으로 다시 계산.** `aggs`는 몇 단계든 중첩할 수 있다.
- 집계만 필요하다면 `"size": 0`.
- terms는 keyword 필드에. 결과가 비면 필드 이름(`.keyword 여부`)부터 `_mapping`으로 확인.
- date_histogram은 `time_zone`을 안 주면 UTC 기준으로 날짜가 잘린다. `min_doc_count: 0`으로 빈 구간을 채운다.
- range의 `from`은 포함, `to`는 미포함.
- cardinality와 percentiles는 **근사값**이다. 대신 메모리를 아낀다.
- moving_fn은 기본으로 **현재 버킷을 제외**한다. 포함하려면 `shift:1`.
- `buckets_path`의 `>`는 버킷 집계 안쪽 값을 가리킨다.
- 점수가 필요 없는 조건은 must 대신 **filter**. 점수 계산을 건너뛰고 캐시까지 된다.
- filter + should 조합에서 "하나는 반드시"는 `minimum_should_match: 1`.
- 자주 쓰는 계산 값은 스크립트 대신 **색인 시점에 필드로 저장**한다.

<br>

