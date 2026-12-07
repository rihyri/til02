<br>

# Week 12 - Day 01. Elasticsearch 아키텍처와 검색

<br>

이번 수업은 **Elasticsearch가 무엇인가 → 검색이 빠른 이유(역색인과 분석기) → 매핑 → Query DSL → 점수 계산 → 클러스터 구조** 순서로 진행됐다. 그 중 **역색인과 분석기가 저장 시점과 검색 시점에 똑같이 쓰인다는 것,** 그리고 **샤드 할당 상태에 따라 클러스터 색(green/yellow/red)이 정해진다는 것**이 핵심이다.

<br>
<hr>

## 1. Elasticsearch란

<br>

Lucene이라는 Java 검색 라이브러리 위에 **분산 저장, 복제, REST API**를 얹은 검색·분석 엔진이다.

Lucene이 "한 대의 컴퓨터에서 색인하고 검색하는 엔진"이라면, Elasticsearch는 그 엔진을 여러 서비스에 나눠 놓고 하나처럼 다루게 해 준다.

- **REST API + JSON :** HTTP 요청만 보낼 수 있으면 curl, Kibana Dev Tools, Java 클라이언트 어디서든 쓸 수 있다.
- **준실시간(Near Real-Time) :** 문서를 저장해도 바로 검색되지는 않고, 기본 1초 주기의 `refresh` 가 지나야 검색 결과에 보인다.
- **수평 확장 :** 노드를 늘리면 저장 공간과 처리량이 함께 늘어난다.
- **Query DSL**(검색)과 **Aggregation**(통계)을 제공한다.

<br>

#### · RDBMS와 대응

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
            <td>SQL</td>
            <td>Query DSL</td>
            <td>JSON으로 쓰는 검색 조건</td>
        </tr>
    </tbody>
</table>

<br>
<hr>

## 2. 검색의 원리 ⭐

<br>

### 2.1 LIKE 검색은 왜 한계가 있나

쇼핑몰 상품 테이블에서 "running shoes"를 찾는다고 해 보자.

```sql
SELECT * FROM product WHERE name LIKE '%running shoes%';
```

<table>
    <thead>
        <tr>
			<th>상품명</th>
			<th>LIKE 결과</th>
			<th>이유</th>
		</tr>
    </thead>
    <tbody>
        <tr>
            <td>Nike Running shoes</td>
            <td>✗</td>
            <td>대문자 R,S (DB 콜레이션에 따라 다름)</td>
        </tr>
        <tr>
            <td>running shoes for men</td>
            <td>✓</td>
            <td>글자가 정확히 들어 있음</td>
        </tr>
        <tr>
            <td>Shoes for Running</td>
            <td>✗</td>
            <td>단어 순서가 다름</td>
        </tr>
        <tr>
            <td>runner's shoes</td>
            <td>✗</td>
            <td>단어 형태가 다름</td>
        </tr>
    </tbody>
</table>

게다가 앞에 `%`가 붙으면 B-Tree 인덱스를 못 타서 **모든 행을 처음부터 끝까지 읽는다.(Full Scan)** 상품이 100만 건이면 100만 건을 다 읽는다. 결과에 "얼마나 잘 맞는지" 순서도 없다.

LIKE는 **"이 글자 덩어리가 그대로 들어 있나"** 를 묻고, 전문 검색은 **"이 단어들을 가진 문서가 어디 있나, 어느 게 가장 잘 맞나"**를 묻는다.

<br>

### 2.2 역색인 - 문서 → 단어가 아니라 단어 → 문서

일반 저장 방식은 "문서 1에는 이런 단어들이 있다"이다. 역색인(Inverted Index)은 이것을 **뒤집어서** "이 단어는 문서 몇 번에 있다"로 저장한다. 책 맨뒤의 **찾아보기(색인)** 와 같은 구조다.

예시 문서 3개:

<table>
    <thead>
        <tr>
			<th>_id</th>
			<th>name</th>
		</tr>
    </thead>
    <tbody>
        <tr>
            <td>1</td>
            <td>Nike Running Shoes</td>
        </tr>
        <tr>
            <td>2</td>
            <td>Shoes for Running</td>
        </tr>
        <tr>
            <td>3</td>
            <td>Leather Shoes</td>
        </tr>
    </tbody>
</table>

저장할 때 분석기가 소문자로 바꾸고 단어를 쪼개면 역색인은 이렇게 된다.

<table>
    <thead>
        <tr>
			<th>Term</th>
			<th>문서 ID</th>
		</tr>
    </thead>
    <tbody>
        <tr>
            <td>for</td>
            <td>2</td>
        </tr>
        <tr>
            <td>leather</td>
            <td>3</td>
        </tr>
        <tr>
            <td>nike</td>
            <td>1</td>
        </tr>
        <tr>
            <td>running</td>
            <td>1, 2</td>
        </tr>
        <tr>
            <td>shoes</td>
            <td>1, 2, 3</td>
        </tr>
    </tbody>
</table>

이제 `"running shoes"`로 검색하면:

```aiignore
1. 검색어도 같은 분석기로 처리 → {running, shoes}
2. 사전에도 running 찾기 → {1, 2}
3. 사전에서 shoes 찾기   → {1, 2, 3}
4. 두 단어를 모두 가진 1, 2 가 가장 높은 점수, shoes 만 가진 3 은 낮은 점수
```

- 사전은 **정렬되어 있어서** 단어 하나를 찾는 데 문서 수와 거의 상관없이 빠르다. 문서가 100건이든 100만 건이든 "running" 줄을 찾는 일은 비슷하다.
- 대소문자와 단어 순서가 달라도 찾는다. LIKE에서 놓쳤던 `Nike Running Shoes`, `Shoes for Running`이 모두 나온다.
- `runner's shoes`처럼 **형태가 다른 단어**까지 맞추려면 분석기에 어간 추출이나 동의어를 더해야 한다. 이것이 다음 절의 분석기 역할이다.

<br>

### 2.3 분석기 (Analyzer)

텍스트는 역색인에 들어가기 전에 분석기를 거친다. 분석기는 세 단계 파이프라인이다.

```aiignore
원문 "<b>Running</b> Shoes!"
  │
  ├─ Character Filter (0개 이상)  : HTML 태그 제거 등   → "Running Shoes!"
  ├─ Tokenizer        (정확히 1개) : 단어로 자르기       → [Running, Shoes]
  └─ Token Filter     (0개 이상)  : 소문자, 불용어, 어간 → [run, shoe]
  │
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
            <td>소문자 변환만</td>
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

- **어간 추출(Stemming) :** 어미를 규칙으로 잘라 같은 뿌리로 모은다. `running`, `runs` → `run`. 결과가 `engin`처럼 실제 단어가 아니어도 괜찮다. 사람이 읽을 단어가 아니라 **같은 단어끼리 묶기 위한 표식**이기 때문이다. `good/better` 처럼 형태가 전혀 다른 단어는 규칙으로 못 묶으므로 동의어 사전을 쓴다.
- **가장 중요한 점 : 검색어에도 같은 분석기가 적용된다.** 저장할 때 `run`으로 줄였다면, 검색어 `RUNNING`도 `run`으로 줄여서 비교한다. 양쪽을 같은 규칙으로 정리해야 맞아떨어진다. 
- **한국어**는 조사가 붙어 띄어쓰기만으로 못 자른다. (`삼성전자에서` → `삼성`, `전자`). 형태소 분석기 **Nori**(`analysis-nori` 플러그인)을 쓴다.

분석 결과는 `_analyze` API로 직접 확인한다.

```bash
curl -X POST "localhost:9200/_analyze?pretty" -H 'Content-Type: application/json' -d '
{ "analyzer": "standard", "text": "The Running Shoes" }'

curl -X POST "localhost:9200/_analyze?pretty" -H 'Content-Type: application/json' -d '
{ "analyzer": "english", "text": "The Running Shoes" }'

# 분석기 부품을 직접 조합해 보기
curl -X POST "localhost:9200/_analyze?pretty" -H 'Content-Type: application/json' -d '
{
  "char_filter": ["html_strip"],
  "tokenizer": "standard",
  "filter": ["lowercase", "stop", "stemmer"],
  "text": "<b>The Running</b> Shoes"
}'
```

<br>
<hr>

## 3. 매핑과 필드 타입

<br>

### 3.1 text vs keyword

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
            <td>분석기로 잘라서 여러 Term으로 저장</td>
            <td>전문 검색 (match)</td>
            <td>상품명, 설명, 로그 메시지</td>
        </tr>
        <tr>
            <td>keyword</td>
            <td>원문 그대로 Term 하나로 저장</td>
            <td>정확히 일치, 정렬, 집계 (term)</td>
            <td>카테고리, 상태값, 도시, ID</td>
        </tr>
    </tbody>
</table>

`"Nike Running Shoes"`를 text로 넣으면, `nike`, `running`, `shoes` 세 Term이 되고, keyword로 넣으면 `Nike Running Shoes` Term 하나가 된다.

<br>

### 3.2 동적 매핑 vs 정적 매핑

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
            <td>첫 문서를 보고 타입을 추측. 문자열은 text + 하위 필드 .keyword로 둘 다 만든다.</td>
            <td>첫 값이 "30"(문자열)이면 나이 필드가 text로 굳어 범위 검색·평균이 안 된다.</td>
        </tr>
        <tr>
            <td>정적</td>
            <td>인덱스 생성 시 타입을 직접 정한다.</td>
            <td>운영에서는 이쪽을 권장</td>
        </tr>
    </tbody>
</table>

**한번 정해진 필드 타입은 바꿀 수 없다.** 바꾸려면 새 인덱스를 만들고 `_reindex`로 옮겨야 한다.

```bash
# 정적 매핑으로 인덱스 생성
curl -X PUT "localhost:9200/sample_index?pretty" -H 'Content-Type: application/json' -d '
{
  "settings": { "number_of_shards": 1, "number_of_replicas": 0 },
  "mappings": {
    "properties": {
      "name": { "type": "text" },
      "age":  { "type": "integer" },
      "city": { "type": "keyword" }
    }
  }
}'

curl "localhost:9200/sample_index/_mapping?pretty"

# 문서 넣기 (refresh=true: 바로 검색되게)
curl -X POST "localhost:9200/sample_index/_doc/1?refresh=true" -H 'Content-Type: application/json' -d '
{ "name": "John Doe", "age": 32, "city": "Busan" }'
```

<br>
<hr>

## 4. Query DSL

<br>

### 4.1 match vs term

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

**함정 :** text 필드에 `term`을 쓰면 0건이 나오기 쉽다.

```aiignore
저장: name = "John Doe"  →  역색인에는 [john, doe]
검색: { "term": { "name": "John" } }  →  "John" 그대로 찾음  →  john ≠ John  →  0건
검색: { "match": { "name": "John" } } →  "John" → john 으로 분석  →  1건
```

정리하면 **text에는 match, keyword에는 term**이다.

<br>

### 4.2 bool 쿼리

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
            <td>만족하면 가산점. must/filter 가 없으면 최소 하나는 만족해야함 (OR)</td>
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
GET sample_index/_search
{
  "query": {
    "bool": {
      "must":     [ { "match": { "name": "john" } } ],
      "filter":   [ { "range": { "age": { "gte": 30 } } } ],
      "must_not": [ { "term":  { "city": "Seoul" } } ]
    }
  }
}
```

"얼마나 잘 맞나"가 중요하면 `must`, "맞다/아니다"만 가르면 `filter`에 둔다. 가격 범위, 카테고리, 판매 상태 같은 조건은 대부분 `filter`다.

<br>

### 4.3 wildcard

<table>
    <thead>
        <tr>
			<th>기호</th>
			<th>의미</th>
			<th>te* / te?t 예</th>
		</tr>
    </thead>
    <tbody>
        <tr>
            <td>*</td>
            <td>0개 이상의 문자</td>
            <td>test, team, text</td>
        </tr>
        <tr>
            <td>?</td>
            <td>정확히 1개 문자</td>
            <td>text, test (tet, toast는 아님)</td>
        </tr>
    </tbody>
</table>

```json
GET sample_index/_search
{ "query": { "wildcard": { "city": { "value": "bus*", "case_insensitive": true } } } }
```

- 패턴은 **분석된 Term**에 대고 비교한다. text 필드는 소문자로 저장됐으니 패턴도 소문자로 쓴다.
- keyword는 원문 그대로라 대소문자를 구분한다. `case_insensitive: true`로 끌 수 있다.
- `*abc`처럼 **앞에 와일드카드**를 쓰면 사전 전체를 훑어야 해서 느리다. 자주 쓰는 검색 n-gram 분석기로 미리 쪼개 둔다. 

<br>

### 4.4 match_phrase와 slop

`match_phrase`는 단어가 **순서대로 붙어 있어야** 맞는다. `slop`은 단어 위치를 몇 칸까지 옮겨도 되는지다.

<table>
    <thead>
        <tr>
			<th>slop</th>
			<th>"quick fox"로 검색</th>
			<th>결과</th>
		</tr>
    </thead>
    <tbody>
        <tr>
            <td>0</td>
            <td>quick brown fox</td>
            <td>✗ (사이에 brown)</td>
        </tr>
        <tr>
            <td>1</td>
            <td>quick brown fox</td>
            <td>✓</td>
        </tr>
        <tr>
            <td>2</td>
            <td>fox quick</td>
            <td>✓ (순서를 뒤집는 데 2칸)</td>
        </tr>
    </tbody>
</table>

```json
GET sample_index/_search
{ "query": { "match_phrase": { "name": { "query": "John Doe", "slop": 1 } } } }
```

<br>
<hr>

## 5. 관련도 점수: TF-IDF와 BM25

<br>

`match`처럼 점수를 내는 쿼리는 `_score`가 높은 순서로 결과를 준다.

#### · TF-IDF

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
            <td>검색어가 드문 단어일수록 ↑, 모든 문서에 다 있는 단어면 ↓</td>
        </tr>
    </tbody>
</table>

"엘라스틱서치 설치 방법"을 검색하면 어디에나 있는 "방법"보다 드문 "엘라스틱서치"가 순위를 크게 좌우한다.

**BM25 (Elasticsearch 5.0부터 기본)는 TF-IDF에 두 가지를 더했다.**

- **TF 포화 :** 같은 단어를 100번 반복해도 점수가 끝없이 커지지 않는다. 키워드 도배 문서가 1위가 되는 것을 막는다. (`k1`, 기본 1.2)
- **문서 길이 보정 :** 짧은 문서에서 나온 단어에 더 높은 점수를 준다. 상품명 한 줄의 "노트북"이 긴 리뷰 속 "노트북"보다 무겁다. (`b`, 기본 0.75)

점수가 어떻게 나왔는지는 `explain`으로 본다.

```json
GET sample_index/_search
{ "explain": true, "query": { "match": { "name": "john" } } }
```

#### · 검색 응답 읽기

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
            <td>검색에 걸린 시간(ms)</td>
        </tr>
        <tr>
            <td>hits.total.value / relation</td>
            <td>맞는 문서 수. eq는 정확, gte는 "그 이상" (기본 1만건까지만 정확히 셈)</td>
        </tr>
        <tr>
            <td>hits.hits[]._score</td>
            <td>관련도 점수, 높은 순 정렬</td>
        </tr>
        <tr>
            <td>hits.hits[]._source</td>
            <td>저장했던 원본 JSON</td>
        </tr>
    </tbody>
</table>

<br>
<hr>

## 6. 클러스터 아키텍처

<br>

### 6.1 구성 요소

<table>
    <thead>
        <tr>
			<th>구성</th>
			<th>설명</th>
		</tr>
    </thead>
    <tbody>
        <tr>
            <td>Cluster</td>
            <td>같은 cluster.name 을 가진 노드 묶음</td>
        </tr>
        <tr>
            <td>Node</td>
            <td>Elasticsearch 프로세스 하나</td>
        </tr>
        <tr>
            <td>Index</td>
            <td>문서의 논리적 묶음</td>
        </tr>
        <tr>
            <td>Shard</td>
            <td>인덱스를 나눈 조각. 각각이 독립된 Lucene 인덱스</td>
        </tr>
        <tr>
            <td>Replica</td>
            <td>Primary 샤드의 복제본. 장애 대비 + 읽기 분산</td>
        </tr>
    </tbody>
</table>

노드 역할(`node.roles`, 지정 안 하면 전부 수행) :

<table>
    <thead>
        <tr>
			<th>역할</th>
			<th>하는 일</th>
		</tr>
    </thead>
    <tbody>
        <tr>
            <td>Master</td>
            <td>클러스터 상태, 인덱스 생성/삭제, 샤드를 어느 노드에 둘지 결정</td>
        </tr>
        <tr>
            <td>Data</td>
            <td>샤드 저장, 색인·검색·집계 실행</td>
        </tr>
        <tr>
            <td>Ingest</td>
            <td>저장 전 전처리 파이프라인</td>
        </tr>
        <tr>
            <td>Coordinating</td>
            <td>요청을 받아 샤드별로 나눠 보내고 결과를 모아 응답 (모든 노드 기본)</td>
        </tr>
    </tbody>
</table>

<br>

### 6.2 샤드 개수 규칙 

문서가 들어갈 샤드는 대략 `hash(_id) % primary 샤드 수`로 정해진다.

- **Primary 샤드 수는 인덱스 생성 후 못 바꾼다.** 3개에서 4개로 바꾸면 같은 `_id` 의 계산 결과가 달라져 기존 문서를 엉뚱한 샤드에서 찾게 된다.
- **Replica 수는 언제든 바꿀 수 있다.** 복제본은 위치 계산에 쓰이지 않기 때문이다.

<br>

### 6.3 클러스터 상태 ⭐

색은 **"샤드가 노드에 배치(할당)됐는가"** 로만 정해진다. 판단 순서는 이렇다.

```aiignore
할당 안 된 Primary 가 하나라도 있다?  ── 예 ──→  RED
          │ 아니오
할당 안 된 Replica 가 하나라도 있다?  ── 예 ──→  YELLOW
          │ 아니오
                                              GREEN
```

<table>
    <thead>
        <tr>
			<th>상태</th>
			<th>뜻</th>
			<th>읽기/쓰기</th>
			<th>위험</th>
		</tr>
    </thead>
    <tbody>
        <tr>
            <td>Green</td>
            <td>Primary, Replica 모두 배치</td>
            <td>정상</td>
            <td>없음</td>
        </tr>
        <tr>
            <td>Yellow</td>
            <td>Primary는 다 있고 Replica 일부가 없음</td>
            <td>정상 (데이터 빠짐 없음)</td>
            <td>지금 Primary가 있는 노드가 죽으면 그 데이터의 사본이 없다.</td>
        </tr>
        <tr>
            <td>Red</td>
            <td>Primary 일부가 없음</td>
            <td>해당 샤드 데이터는 검색·색인 실패</td>
            <td>복구 못 하면 데이터 손실</td>
        </tr>
    </tbody>
</table>

- 클러스터 색은 **가장 나쁜 인덱스의 색**을 따른다. Red여도 다른 인덱스는 정상적으로 쓸 수 있다.
- Yellow는 "고장"이 아니라 **"예비 타이어 없이 달리는 중"** 이다. 지금은 잘 달리지만 펑크 나면 끝이다.

<br>

#### · 시나리오로 보기 - `products` 인덱스, Primary 1개, Replica 1개

<table>
    <thead>
        <tr>
			<th>상황</th>
			<th>배치</th>
			<th>상태</th>
			<th>이유</th>
		</tr>
    </thead>
    <tbody>
        <tr>
            <td>노드 1대</td>
            <td>Node1:P0 / R0: 갈 곳 없음</td>
            <td>Yellow</td>
            <td>Replica는 Primary와 같은 노드에 둘 수 없다. 노드가 하나면 영원히 할당 안 됨</td>
        </tr>
        <tr>
            <td>노드 2대</td>
            <td>Node1:P0 / Node2: R0</td>
            <td>Green</td>
            <td>둘 다 배치됨</td>
        </tr>
        <tr>
            <td>2대 중 Node1 다운</td>
            <td>Node2의 R0가 Primary로 승격 / 새 Replica 갈 곳 없음</td>
            <td>Yellow</td>
            <td>데이터는 살아 있음 (복제의 효과)</td>
        </tr>
        <tr>
            <td>노드 1대, Replica 0, 그 노드 디스크 손상</td>
            <td>P0</td>
            <td>Red</td>
            <td>사본이 없어서 복구 불가</td>
        </tr>
    </tbody>
</table>

그래서 로컬 단일 노드 실습에서 인덱스가 Yellow인 건 정상이다. Green으로 보고 싶으면 Replica를 0으로 줄인다. 

```bash
curl -X PUT "localhost:9200/products/_settings" -H 'Content-Type: application/json' -d '
{ "index": { "number_of_replicas": 0 } }'
```

<br>

#### · 진단 순서

```bash
# 1. 전체 상태와 미할당 샤드 수
curl "localhost:9200/_cluster/health?pretty"

# 2. 인덱스별 색 — 어느 인덱스가 문제인지
curl "localhost:9200/_cat/indices?v&health=yellow"

# 3. 샤드별 배치 — prirep: p=Primary, r=Replica / state: UNASSIGNED 찾기
curl "localhost:9200/_cat/shards?v&h=index,shard,prirep,state,node,unassigned.reason&s=state"

# 4. 왜 할당이 안 되는지 설명 듣기
curl "localhost:9200/_cluster/allocation/explain?pretty"
```

단일 노드에서 3번을 실행하면 대략 이런 결과가 나온다. 

```aiignore
index    shard prirep state      node   unassigned.reason
products 0     r      UNASSIGNED        INDEX_CREATED
products 0     p      STARTED    node-1
```

`r`(Replica)이 `UNASSIGNED`이고 `p`는 `STARTED`이니 Yellow다. 4번 explain을 보면 "같은 샤드의 복사본이 이미 이 노드에 있다"는 이유가 나온다. 반대로 `p`가 `UNASSIGNED`면 Red이고, 노드 이탈(`NODE_LEFT`)이나 디스크 부족을 먼저 확인한다.

<br>
<hr>

## 7. 핵심 정리

- Elasticsearch = **Lucene + 분산 + 복제 + REST API.** 저장 후 refresh(기본 1초)가 지나야 검색된다.
- LIKE는 글자 덩어리를 전부 훑고, 전문 검색은 **단어 → 문서 목록(역색인)** 사전에서 바로 찾는다.
- 분석기 = Character Filter → Tokenizer(1개) → Token Filter. **검색어에도 같은 분석기가 적용된다.**
- **text는 잘라서, keyword는 통째로** 저장한다. text엔 `match`, keyword엔 `term`.
- 필드 타입과 Primary 샤드 수는 **나중에 못 바꾼다.** 정적 매핑을 쓰고 처음부터 잘 정한다.
- bool: `must / should` 는 점수 계산, `filter / must_not` 은 점수 없이 걸러내기 (더 빠름).
- 앞쪽 와일드카드(`*abc`)는 느리다. `slop`은 단어 사이 허용 거리다.
- **BM25 = TF-IDF + 반복 포화 + 문서 길이 보정.**
- 클러스터 색: **Primary 빠짐 = Red, Replica만 빠짐 = Yellow, 다 있음 = Green.** 단일 노드에 Replica ≥ 1이면 항상 Yellow.
- Yellow/Red는 `_cat/shards`로 UNASSIGNED를 찾고 `_cluster/allocation/explain`으로 이유를 본다.

<br>

