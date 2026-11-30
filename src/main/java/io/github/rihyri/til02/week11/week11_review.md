<br>

# Week 11. 회고

<br>

## 이번주에 배운 것

- 컨테이너 오케스트레이션이 필요한 이유와, 원하는 상태를 YAML로 선언하면 Kubernetes가 계속 맞춰 주는 **선언형** 방식을 배웠다.
- 컨트롤 플레인(apiserver, etcd, scheduler, controller-manager)과 노드(kubelet, kube-proxy, 컨테이너 런타임)의 역할, 그리고 `kubectl apply` 한 번에 API 서버를 중심으로 일이 이어지는 흐름을 배웠다.
- etcd 과반수 원리 때문에 컨트롤 플레인을 3대, 5대처럼 홀수로 둔다는 것을 배웠다.
- Pod 상태(`Pending`, `CrashLoopBackOff`, `OOMKilled` 등)와 종료 코드를 읽고 `describe`와 `logs --previous`로 원인을 찾는 순서를 익혔다.
- Deployment → ReplicaSet → Pod 구조와 롤링 업데이트, 롤백, 스케일링, 그리고 라벨과 셀렉터로 리소스가 서로를 찾는 방법을 배웠다.
- Service로 Pod 앞에 고정 주소를 두고, 세 가지 타입(Cluster IP, NodePort, LoadBalancer)과 Ingress로 외부 진입점을 하나로 묶는 방법을 배웠다.
- liveness, readiness, startup Probe의 차이와, readinessProbe + 롤링 업데이트 옵션 + PreStop/Graceful Shutdown으로 무중단 배포를 만드는 방법을 배웠다.
- emptyDir, hostPath, PV/PVC로 데이터를 지키는 방법과 반환 정책, 그리고 StatefulSet과 Secret으로 MySQL을 띄우는 방법을 배웠다.

<br>

## 헷갈렸던 점
### 스케줄러가 Pod를 띄우는 줄 알았다.
이름만 보고 스케줄러가 Pod를 실행까지 하는 줄 알았다. 실제로는 **어느 노드에 둘지 API 서버에 적기만** 하고, 그 노드의 kubelet이 API 서버를 지켜보다 자기에게 배정된 Pod를 발견해 실행한다. 구성 요소끼리 직접 명령하지 않고 **API 서버라는 게시판으로만 일을 주고받는다**는 구조를 잡고 나니, 컨트롤러가 Pod를 만들어도 노드가 비어 있는 이유, 맞는 노드가 없으면 `Pending` 에 머무는 이유까지 한 흐름으로 이어졌다.

### `Running`인데 왜 요청이 실패할까

`Running`이면 앱이 다 뜬 줄 알았는데, `Running`은 **컨테이너 프로세스가 실행 중**이라는 뜻일 뿐이었다. Spring Boot처럼 기동이 느린 앱은 프로세스가 떠 있어도 아직 요청을 받을 수 없다. 그래서 준비 여부는 `READY`열과 readinessProbe로 따로 보고, 롤링 업데이트에서 readinessProbe가 빠지면 준비 안 된 새 Pod 요청이 가서 502가 섞여 나온다. 

### liveness와 readiness, 둘 다 상태 검사인데 뭐가 다를까
검사 방식은 같고 **실패했을 때 하는 일**이 다르다는 게 핵심이었다. liveness는 컨테이너를 **재시작**하고, readiness는 재시작 없이 **트래픽에서만 뺀다.** 그래서 DB 연결 확인을 liveness에 넣으면 DB가 잠깐 흔들릴 때 모든 앱 컨테이너가 한꺼번에 재시작되는 사고가 난다. "망한 가게는 새로 차리고, 재료 준비 중인 가게는 문만 잠깐 닫는다"는 비유로 기억하기로 했다. 

#### Retain인데 왜 다시 못 쓰나
Retain은 데이터를 보존하니까 같은 이름의 PVC를 다시 만들면 쓸 수 있을 줄 알았다. 하지만 PV는 `Released` 상태로 이전 PVC 정보(`claimRef`)를 붙잡고 있어서, 새 PVC는 다른 요청으로 취급되어 `Pending`에 머문다. **데이터 보존과 자동 재사용은 별개**였다. 비슷하게 PVC가 `Terminating`에서 멈춘 것도 고장이 아니라 아직 쓰는 Pod가 있어서 finalizer가 막고 있는 것이었다. 안 되는 것처럼 보이는 상태가 사실은 데이터를 지키는 장치라는 점이 공통이었다.

<br>

### 새롭게 알게 된 것
- etcd를 4대로 늘려도 3대와 버틸 수 있는 장애 수(1대)가 같다. 짝수 증설은 비용만 늘린다.
- etcd가 과반을 잃어도 이미 돌고 있는 Pod는 멈추지 않는다. 새 배포나 변경만 막힌다.
- kubelet은 Pod가 아니라 노드의 일반 프로세스라서 `kubectl get pods -n kube-system`에 보이지 않는다.
- Deployment가 만든 Pod는 `Failed`가 되지 않고 `CrashLoopBackOff`로 보인다. 재시작 직후에는 `logs --previous`를 봐야 원인이 나온다.
- `selector`와 `template`의 라벨이 다르면 생성 자체가 거부된다.
- NameSpace는 네트워크까지 막지 않는다. 다른 Namespace의 Service에도 `이름.네임스페이스`로 접속된다.
- ClusterIP는 가상 IP라 `ping`이 안 될 수 있지만 Service는 정상이다. LoadBalancer는 구현체가 없으면 `EXTERNAL-IP`가 계속 `<pending>`이다.
- Ingress는 대상 Service가 없어도 만들어지고, `rewrite-target`은 리다이렉트가 아니다. DNS에 없는 도메인도 `curl -H "Host: ..."`로 테스트할 수 있다.
- Pod가 종료될 때 엔드포인트 제거와 컨테이너 종료가 동시에 시작된다. preStop으로 몇 초 기다리지 않으면 그 틈에 들어온 요청이 실패한다.
- hostPath의 host는 내 PC가 아니라 노드다. 그리고 빈 볼륨을 마운트하면 그 경로의 기존 파일이 가려져 403이 날 수 있다.
- ReadWriteOnce는 Pod 하나가 아니라 노드 하나 기준이다.
- StatefulSet을 지우거나 줄여도 PVC는 남는다. 다시 늘리면 같은 번호의 Pod에 같은 PVC가 붙는다.
- Secret의 base64는 암호화가 아니라 인코딩이다. Secret은 "숨긴 것"이 아니라 "설정과 분리한 것"에 가깝다.

<br>

Week10에서 Docker로 직접 했던 일들이 Kubernetes에서는 리소스 하나씩으로 바뀌었다. `docker run -p`는 Service, Compose의 서비스 이름 DNS는 CoreDNS, `healthcheck`와 `depends_on`은 Probe, `-v` 볼륨은 PV/PVC, `--memory`와 137 종료 코드는 `resources.limits`와 `OOMKilled`로 이어졌다. 그래서 새로 외울 것이 많아 보였지만, 대부분은 **지난 주에 배운 개념을 여러 서버 규모로 자동화한 것**이라고 이해하니 훨씬 덜 낯설었다.

<br>

이번 주 실습에서 만난 `Pending`, `CrashLoopBackOff`, 비어 있는 Ingress `ADDRESS`, `Released`에 멈춘 PV는 모두 **"누가 이 일을 맡는가"를 알면 설명되는 상태**였다. 그래서 Kubernetes에서 문제가 생기면 바로 고치려 하기보다, **어느 구성 요소가 처리할 차례에서 멈췄는지 `get` → `describe (Events)` → `logs` 순서로 좁혀 가는 습관**을 들여야겠다는 결론을 얻었다.

<br>

