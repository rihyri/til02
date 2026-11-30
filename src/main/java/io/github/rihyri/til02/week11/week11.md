<br>

# Week 11. Kubernetes로 컨테이너 운영하기

<br>

이번 주는 **컨테이너 오케스트레이션이 왜 필요한지와 Kubernetes 구조(컨트롤 플레인, 노드) → Pod와 Deployment로 앱을 띄우고 상태 읽기 → Service와 Ingress로 Pod에 고정 주소와 외부 진입점 만들기 → Probe와 롤링 업데이트로 무중단 배포하기 → 볼륨, PV/PVC, StatefulSet으로 데이터 지키기** 순서로 진행됐다. 그 중 **API 서버 중심의 동작 방식, Deployment → ReplicaSet → Pod 관계, liveness와 readiness의 차이, PV/PVC 반환 정책이 특히 중요하다.** 모두 놓치면 Pod가 왜 안 뜨는지 못 찾거나, 배포 중 요청이 끊기거나, 데이터가 사라지는 문제로 이어진다.

<br>
<hr>

## 1. Kubernetes 구조

<br>

### 1.1 컨테이너 오케스트레이션과 선언형

서버가 수십, 수백 대가 되면 **어느 서버에 컨테이너를 몇 개 띄울지, 죽은 컨테이너를 누가 다시 띄울지, 새 버전으로 어떻게 바꿀지**를 사람이 정할 수 없다. 이 일을 대신 맡는 것이 컨테이너 오케스트레이션이고, 대표 도구가 Kubernetes(k8s)다.

<table>
    <thead>
        <tr>
			<th>방식</th>
			<th>예</th>
			<th>누가 상태를 맞추나</th>
		</tr>
    </thead>
    <tbody>
        <tr>
            <td>명령형 (Docker)</td>
            <td>"nginx 컨테이너 하나 실행해"</td>
            <td>사람이 명령한 그 순간에만</td>
        </tr>
        <tr>
            <td>선언형 (Kubernetes)</td>
            <td>"nginx Pod가 항상 3개 있어야 한다" (YAML)</td>
            <td>Kubernetes가 계속 현재 상태를 보며 차이를 메운다.</td>
        </tr>
    </tbody>
</table>

선언형은 에어컨의 희망 온도와 같다. Pod가 하나 죽어 "3개여야 하는데 2개"가 되면, Kubernetes가 새 Pod를 만들어 다시 3개로 맞춘다.

<br>

### 1.2 Node와 Pod

<table>
    <thead>
        <tr>
			<th>Docker에서</th>
			<th>Kubernetes에서</th>
		</tr>
    </thead>
    <tbody>
        <tr>
            <td>Docker가 설치된 서버</td>
            <td>Node (클러스터에 속한 컴퓨터 한 대, 물리 서버 또는 VM)</td>
        </tr>
        <tr>
            <td>컨테이너</td>
            <td>Pod 안의 컨테이너 (관리 단위는 Pod)</td>
        </tr>
        <tr>
            <td>docker run</td>
            <td>Pod 명세(YAML)를 API 서버에 제출</td>
        </tr>
    </tbody>
</table>

- **Pod는 Kubernetes의 가장 작은 배포 단위**다. 같은 Pod의 컨테이너는 같은 노드에서 돌고, **IP와 볼륨을 통해 `localhost`로 통신**한다.
- 보통 Pod 하나에 컨테이너 하나를 넣는다. 로그 수집기처럼 메인 앱을 돕는 사이드카만 함께 넣는다.
- Pod는 **일회용**이다. 죽은 Pod를 살리지 않고 새 Pod(새 이름, 새 IP)를 만든다. 그래서 Pod는 Deployment에 맡기고, IP 대신 Service 이름으로 접근한다.

<br>

### 1.3 컨트롤 플레인과 노드 구성 요소 

```text
                 kubectl / 사용자
                        │ REST API (HTTPS)
┌─ Control Plane ───────▼─────────────────────────────────┐
│  etcd ◀──▶ kube-apiserver ◀── kube-scheduler             │
│            (모든 요청의 관문) ◀── kube-controller-manager  │
└───────────────────────▲─────────────────────────────────┘
                        │ watch / 상태 보고
┌─ Worker Node ─────────┴────┐
│ kubelet → 컨테이너 런타임 → Pod │
│ kube-proxy (Service 규칙)     │
└────────────────────────────┘
```

<table>
    <thead>
        <tr>
			<th>위치</th>
			<th>구성 요소</th>
			<th>역할</th>
		</tr>
    </thead>
    <tbody>
        <tr>
            <td>컨트롤 플레인</td>
            <td>kube-apiserver</td>
            <td>클러스터의 유일한 관문. etcd와 직접 통신하는 유일한 구성 요소</td>
        </tr>
        <tr>
            <td></td>
            <td>etcd</td>
            <td>클러스터의 모든 상태를 저장하는 분산 키-값 저장소</td>
        </tr>
        <tr>
            <td></td>
            <td>kube-scheduler</td>
            <td>노드가 정해지지 않은 Pod를 어느 노드에 둘지 정하기만 한다.</td>
        </tr>
        <tr>
            <td></td>
            <td>kube-controller-manager</td>
            <td>Deployment, ReplicaSet 등 여러 컨트롤러로 현재 상태를 원하는 상태에 맞춘다.</td>
        </tr>
        <tr>
            <td>노드</td>
            <td>kubelet</td>
            <td>자기 노드에 배정된 Pod의 컨테이너를 실행하고 상태를 보고한다. 노드의 일반 프로세스라 Pod 목록에 안 보인다.</td>
        </tr>
        <tr>
            <td></td>
            <td>kube-proxy</td>
            <td>Service로 온 요청을 Pod로 보내는 규칙을 커널(iptables 등)에 깔아 둔다.</td>
        </tr>
        <tr>
            <td></td>
            <td>컨테이너 런타임</td>
            <td>containerd 등. Docker로 만든 OCI 이미지를 그대로 실행한다.</td>
        </tr>
    </tbody>
</table>

> **구성 요소끼리 서로 직접 명령하지 않는다.** 모두 API 서버를 지켜보다가(watch) 자기 일을 발견하면 처리하고 결과를 다시 API 서버에 적는다. 게시판에 업무가 올라오면 담당자가 가져가는 방식과 같다.

<br>

### 1.4 `kubectl apply`하면 일어나는 일 ⭐

`replica: 2`인 Deployment를 적용하면 다음 순서로 이어진다.

1. kubectl이 생성 요청을 API 서버에 보낸다.
2. API 서버가 인증 → 인가 → 어드미션 → 검증을 거쳐 etcd에 저장한다. **이 시점에는 컨테이너가 하나도 없다.**
3. 컨트롤러가 ReplicaSet과 Pod 2개를 만든다. 아직 노드는 정해지지 않았다.
4. 스케줄러가 필터링 → 스코어링으로 노드를 골라 API 서버에 기록한다. 맞는 노드가 없으면 `Pending`.
5. 그 노드의 kubelet이 자기에게 배정된 Pod를 발견하고 런타임으로 컨테이너를 실행한다.
6. kubelet이 Pod 상태를 `Running`으로 보고한다.

```bash
kubectl create deployment web --image=nginx:1.27 --replicas=2
kubectl get deployment,rs,pods -o wide                      # Deployment → ReplicaSet → Pod
kubectl get events --sort-by=.metadata.creationTimestamp    # Scheduled → Pulling → Created → Started
```

<br>

### 1.5 컨트롤 플레인을 3대 이상, 홀수로 두는 이유 ⭐⭐

- API 서버는 **액티브-액티브**로 모두 요청을 받고, 스케줄러와 컨트롤 매니저는 **리더 한 대만** 실제로 결정한다.
- etcd는 **전체의 과반수가 동의해야 쓰기를 확정**한다. 네트워크가 갈라져도 과반을 가진 쪽만 쓸 수 있어 Split-Brain을 막는다.
- 과반을 잃으면 쓰기를 멈춘다. **이미 실행 중인 Pod는 계속 돌지만** 새 배포나 변경은 할 수 없다.

<table>
    <thead>
        <tr>
			<th>etcd 수</th>
			<th>과반수</th>
			<th>버틸 수 있는 장애</th>
		</tr>
    </thead>
    <tbody>
        <tr>
            <td>1</td>
            <td>1</td>
            <td>0</td>
        </tr>
        <tr>
            <td>2</td>
            <td>2</td>
            <td>0</td>
        </tr>
        <tr>
            <td>3</td>
            <td>2</td>
            <td>1</td>
        </tr>
        <tr>
            <td>4</td>
            <td>3</td>
            <td>1</td>
        </tr>
        <tr>
            <td>5</td>
            <td>3</td>
            <td>2</td>
        </tr>
    </tbody>
</table>

짝수로 한 대 늘려도 버틸 수 있는 장애 수는 그대로라서 3대나 5대로 구성한다. 온프레미스에서는 API 서버 앞에 **HAProxy(로드 밸런서) +  Keepalived(가상 IP 공유, Failover)** 를 둔다.

<br>

### 1.6 Minikube와 kubectl

<table>
    <thead>
        <tr>
			<th>도구</th>
			<th>역할</th>
		</tr>
    </thead>
    <tbody>
        <tr>
            <td>Minikube</td>
            <td>로컬 PC에 연습용 클러스터를 만들고, 멈추고, 지우는 도구. 기본은 노드 하나가 컨트롤 플레인과 워커를 함께 맡는다.</td>
        </tr>
        <tr>
            <td>kubectl</td>
            <td>~/.kube/config에 적힌 API 서버로 명령을 보내는 CLI 형식은 kubectl [command] [TYPE] [NAME] [flags]</td>
        </tr>
    </tbody>
</table>

```bash
minikube start --driver-docker
minikube addons enable metrics-server                 # kubectl top을 쓰려면 필요
kubectl get nodes                                     # STATUS가 Ready여야 Pod가 배치된다.
kubectl get pods -A                                   # 모든 네임스페이스
kubectl create deployment web --image=nginx:1.27 --dry-run=client -o yaml > web.yaml # YAML 초안

kubectl config current-context                       # 명령을 보낼 클러스터 확인
kubectl config use-context minikube
```

> 회사 클러스터와 Minikube를 쓴다면 **명령 전에 현재 context를 확인하는 습관**이 중요하다. 연습용 명령을 운영 클러스터에 보내는 실수를 막는다.

<br>
<hr>

## 2. Pod와 Deployment

<br>

### 2.1 컨테이너 재시작과 Pod 교체

<table>
    <thead>
        <tr>
			<th>구분</th>
			<th>무엇이 바뀌나</th>
			<th>언제</th>
		</tr>
    </thead>
    <tbody>
        <tr>
            <td>컨테이너 재시작</td>
            <td>Pod는 그대로. 이름과 IP 유지, RESTARTS 만 올라간다.</td>
            <td>컨테이너 프로세스가 죽었을 때 kubelet이 같은 Pod 안에서 다시 띄움</td>
        </tr>
        <tr>
            <td>Pod 교체</td>
            <td>새 Pod. 이름과 IP가 바뀐다.</td>
            <td>Pod 삭제, 노드 장애, 새 버전 배포</td>
        </tr>
    </tbody>
</table>

<br>

### 2.2 Pod 상태 읽기 ⭐

Phase는 `Pending`, `Running`, `Succeeded`, `Failed`, `Unknown` 다섯 가지다. **`Running`은 컨테이너 프로세스가 떠 있다는 뜻일 뿐, 요청을 받을 준비가 됐다는 뜻이 아니다.** 준비 여부는 `READY` 열(`1/1`)과 readinessProbe로 본다.

<table>
    <thead>
        <tr>
			<th>STATUS</th>
			<th>의미</th>
			<th>확인할 것</th>
		</tr>
    </thead>
    <tbody>
        <tr>
            <td>Pending</td>
            <td>노드를 못 정했거나 준비 중</td>
            <td>describe Events의 Insufficient cpu/memory</td>
        </tr>
        <tr>
            <td>ImagePullBackOff/ ErrImagePull</td>
            <td>이미지를 받지 못함</td>
            <td>이미지 이름, 태그 오타/비공개 레지스트리 인증</td>
        </tr>
        <tr>
            <td>CrashLoopBackOff</td>
            <td>시작하자마자 죽기를 반복. 대기 시간이 10초부터 두 배씩, 최대 5분</td>
            <td>kubectl logs <pod> -- previous</td>
        </tr>
        <tr>
            <td>OOMKilled</td>
            <td>메모리 제한 초과로 강제 종료 (종료 코드 137)</td>
            <td>resources.limits.memory와 실제 사용량</td>
        </tr>
        <tr>
            <td>Completed</td>
            <td>exit 0으로 끝남</td>
            <td>웹 서버라면 왜 프로세스가 끝났는지</td>
        </tr>
    </tbody>
</table>

- 종료 코드 128 이상은 **128 + 시그널 번호**다. 137은 SIGKILL(9), 143은 SIGTERM(15)다.
- Deployment가 만든 Pod는 `restartPolicy: Always` 라서 `Failed`가 되지 않고 `CrashLoopBackOff` 로 보인다.

```bash
kubectl get pods                  # 1. STATUS, RESTARTS
kubectl describe pod <pod>        # 2. Events: Kubernetes가 본 원인 (스케줄링, 이미지, 자원)
kubectl logs <pod>                # 3. 애플리케이션이 남긴 원인
kubectl logs <pod> --previous     # 4. 재시작 중이면 직전에 죽은 컨테이너의 로그
```

<br>

### 2.3 Deployment → ReplicaSet → Pod ⭐

```aiignore
Deployment: nginx-deployment              ← 버전 교체(롤링 업데이트), 롤백
  ▼
ReplicaSet: nginx-deployment-7c5ddbdf54   ← 라벨이 맞는 Pod 를 N개로 유지
  ├─ Pod: nginx-deployment-7c5ddbdf54-abcde
  └─ Pod: nginx-deployment-7c5ddbdf54-fghij
        └ 이름 = Deployment 이름 - ReplicaSet 해시 - 무작위 문자열
```

- ReplicaSet은 **개수 유지**만 한다. Deployment는 이미지가 바뀌면 **새 ReplicaSet을 만들어 Pod를 옮기고, 옛 ReplicaSet은 기록으로 남긴다.** 롤백은 옛 ReplicaSet을 다시 키우는 것이다.
- Deployment는 **stateless 앱** 용이다. DB처럼 상태가 있는 앱은 StatefulSet을 쓴다.
- `kubectl run`은 관리하는 컨트롤러 없이 Pod 하나만 만든다. 지우면 다시 생기지 않는다.

```bash
kubectl scale deployment nginx-app --replicas=3
kubectl set image deployment/nginx-app nginx-app=nginx:1.27     # 롤링 업데이트
kubectl rollout status deployment/nginx-app
kubectl rollout history deployment/nginx-app
kubectl rollout undo deployment/nginx-app                       # 직전 버전으로 롤백
kubectl get rs                                                  # ReplicaSet 2개 확인
```

`kubectl get deployment`의 `READY`(준비됐나), `UP-TO-DATE`(최신 템플릿인가), `AVAILABLE`(요청을 받을 수 있나)은 평소에는 같고, **업데이트 중이거나 문제가 있을 때 갈라진다.**

<br>

### 2.4 라벨과 셀렉터

Deployment와 Service는 Pod를 이름이 아니라 **라벨**로 찾는다.

```yaml
spec:
  selector:
    matchLabels:
      app: nginx            # ② 이 라벨을 가진 Pod 를 내 Pod 로 관리한다.
  template:
    metadata:
      labels:
        app: nginx          # ① 이 템플릿으로 만든 Pod 에 붙는 라벨
```

`selector`와 `template`의 라벨이 다르면 `selector does not match template labels` 오류로 **생성 자체가 거부된다.**

<br>

### 2.5 Namespace

한 클러스터 안의 리소스를 팀, 프로젝트, 환경별로 나누는 **논리적인 공간**이다. 실습 리소스를 한 Namespace에 모으면 Namespace째로 지워 한 번에 정리할 수 있다.

- 기본 설정에서 다른 Namespace의 Service에도 `서비스이름.네임스페이스`로 접속된다. **네트워크까지 막으려면 NetworkPolicy가 필요하다.**
- Node, PV, Namespace처럼 어느 Namespace에도 속하지 않는 클러스터 범위 리소스도 있다.

```bash
kubectl create namespace practice
kubectl apply -f nginx-apply.yaml -n practice
kubectl config set-context --current --namespace=practice  # 기본 Namespace 변경
kubectl delete namespace practice                         # 안의 리소스까지 삭제
```

<br>
<hr>

## 3. Service와 Ingress 

<br>

### 3.1 Service가 필요한 이유

Pod IP는 Pod가 바뀔 때마다 달라진다. Service는 **바뀌는 Pod들 앞에 바뀌지 않는 IP와 dns 이름을 세우고** 요청을 나눠 준다. 직원이 바뀌어도 그대로인 회사 대표번호와 같다.

- 라벨 셀렉터로 대상 Pod를 고르고, 그 Pod IP 목록(EndpointSlice)은 자동으로 갱신된다. 실제 전달은 kube-proxy 규칙이 한다.
- ClusterIP 장치에 붙지 않은 **가상 IP**라서 `ping`은 안 될 수 있지만 정해진 포트로는 정상 동작한다.
- CoreDNS가 `<서비스>.<네임스페이스>.svc.cluster.local` 이름을 자동 등록하므로, 설정 파일에는 **IP 대신 서비스 이름**을 적는다.

<table>
    <thead>
        <tr>
			<th>필드</th>
			<th>누구의 포트인가</th>
			<th>메모</th>
		</tr>
    </thead>
    <tbody>
        <tr>
            <td>port</td>
            <td>Service</td>
            <td>클라이언트는 서비스이름:port로 접속</td>
        </tr>
        <tr>
            <td>targetPort</td>
            <td>컨테이너</td>
            <td>요청이 최종 도착하는 포트. 생략하면 port와 같다.</td>
        </tr>
        <tr>
            <td>nodePort</td>
            <td>각 노드</td>
            <td>NodePort 타입만. 30000~32767</td>
        </tr>
    </tbody>
</table>

```yaml
apiVersion: v1
kind: Service
metadata:
  name: order-service
spec:
  type: NodePort
  selector:
    app: order
  ports:
    - port: 80                # 클러스터 안에서 order-service: 80
      targetPort: 8080        # 컨테이너는 8080에서 받는다.
      nodePort: 30080         # 밖에서는 노드 IP:30080
```

<br>

## 3.2 Service 타입 ⭐

**ClusterIP ⊂ NodePort ⊂ LoadBalancer.** 위 타입을 만들면 아래 타입이 함께 생기고, 외부 요청은 `외부 LB → NodePort → Cluster IP → Pod` 순서로 들어온다.

<table>
    <thead>
        <tr>
			<th>타입</th>
			<th>접근 범위</th>
			<th>주 용도</th>
			<th>단점</th>
		</tr>
    </thead>
    <tbody>
        <tr>
            <td>ClusterIP (기본)</td>
            <td>클러스터 내부</td>
            <td>서비스 간 통신, DB, 내부 API</td>
            <td>밖에서 접근 불가</td>
        </tr>
        <tr>
            <td>NodePort</td>
            <td>노드 IP를 아는 외부</td>
            <td>개발, 테스트, 온프레미스</td>
            <td>포트 범위 제한, 노드 IP 변경에 취약</td>
        </tr>
        <tr>
            <td>LoadBalancer</td>
            <td>인터넷</td>
            <td>운영 환경 외부 공개</td>
            <td>Service마다 LB가 생겨 비용 증가</td>
        </tr>
    </tbody>
</table>

- NodePort는 **모든 노드에 같은 포트**를 연다. Pod가 없는 노드로 들어와도 kube-proxy가 넘겨준다.
- LoadBalancer는 클라우드나 MetalLB 같은 구현체가 없으면 `EXTERNAL-IP` 가 계속 `<pending>` 이다. Minikube에서는 `minikube tunnel`을 띄워 둔다.

```bash
kubectl expose deployment my-app --type=NodePort --port=80
# 터널을 열고 URL 출력 (터미널 유지)
minikube service my-app --url
# 개발 중 잠깐 확인
kubectl port-forward deployment/my-app 8080:80
# 클러스터 안에서 확인
kubectl run tmp --rm -it --image=busybox --restart=Never -- wget -qO- http://my-app
```

<br>

### 3.3 Ingress와 Ingress Controller ⭐

Ingress는 HTTP 요청의 **호스트와 경로**를 보고 어느 Service로 보낼지 정한다. Service마다 LoadBalancer를 만들지 않고 **외부 진입점 하나로 여러 Service를 노출**할 수 있고, TLS 인증서도 여기서 처리한다.

> **Ingress는 규칙 문서일 뿐 스스로 아무것도 하지 않는다.** 규칙을 읽어 실제로 트래픽을 받는 것은 클러스터 안에 Pod로 떠 있는 **Ingress Controller**(ingress-nginx 등)다.

```aiignore
클라이언트 → 컨트롤러 Service(NodePort/LB) → 컨트롤러 Pod (nginx)
         → 규칙에 맞는 백엔드 Sercice → 백엔드 Pod 
```

```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: test
  annotations:
    nginx.ingress.kubernetes.io/rewrite-target: /     # 백엔드로 넘길 때 경로를 / 로
spec:
  ingressClassName: nginx                             # 이 규칙을 처리할 컨트롤러
  rules:
    - host: foo.bar.com
      http:
        paths:
          - path: /foos1                              # foo.bar.com/foos1 → s1:80
            pathType: Prefix
            backend:
              service:
                name: s1
                port:
                  number: 80
```

- `rewrite-target`은 **리다이렉트가 아니다.** 브라우저 주소는 그대로고, 백엔드로 넘길 때만 경로를 바꾼다.
- **`ingressClassName`을 빠뜨리면** 기본 IngressClass가 없는 클러스터에는 아무것도 처리하지 않아 `ADDRESS`가 비어 있다.
- Ingress는 대상 Service가 있는지 검사하지 않는다. 오타가 나도 조용히 만들어지니 `describe`의 Backends를 확인한다.

```bash
minikube addons enable ingress 
kubectl get pods -n ingress-nginx
kubectl describe ingress test                     # Rules, Backends 확인
# DNS 없이 Host 헤더로 테스트  
curl -H "Host: foo.bar.com" http://$(minikube ip):<nodePort>/foos1  
```

<br>
<hr>

## 4. Probe와 무중단 배포

<br>

### 4.1 세 가지 Probe ⭐⭐

프로세스가 떠 있어도 데드락이나 초기화 중일 수 있다. 그래서 kubelet이 앱에 직접 상태를 묻는다. 검사 방식(`httpGet`,`tcpSocket`, `exec`, `grpc`)은 같고 **실패했을 때 하는 일이 다르다.**

<table>
    <thead>
        <tr>
			<th>Probe</th>
			<th>묻는 것</th>
			<th>실패하면</th>
		</tr>
    </thead>
    <tbody>
        <tr>
            <td>livenessProbe</td>
            <td>살아 있나?</td>
            <td>컨테이너 재시작</td>
        </tr>
        <tr>
            <td>readinessProbe</td>
            <td>요청을 받을 준비가 됐나?</td>
            <td>재시작 없이 Service 엔드포인트에서 제외</td>
        </tr>
        <tr>
            <td>startupProbe</td>
            <td>시작을 마쳤나?</td>
            <td>성공 전에는 나머지 Probe 보류, 계속 실패하면 재시작</td>
        </tr>
    </tbody>
</table>

- **liveness에는 DB 같은 외부 의존성을 넣지 않는다.** DB가 잠깐 끊기면 모든 앱 컨테이너가 한꺼번에 재시작된다. 외부 의존성은 readliness에 둔다.
- liveness 판정을 너무 빡빡하게 잡으면 잠깐 느려진 컨테이너까지 재시작되어 **연쇄 재시작**이 난다. `timeoutSeconds`, `failureThreshold`를 넉넉하게 둔다.
- startupProbe는 Spring Boot처럼 기동이 느린 앱이 시작 도중 liveness에 걸려 **뜨지도 못하고 재시작만 반복하는** 문제를 막는다.

```yaml
startupProbe:
  httpGet: { path: /actuator/health, port: 8080 }
  periodSeconds: 5
  failureThreshold: 30                    # 최대 150초까지 기동을 기다린다.
readinessProbe:
  httpGet: { path: /actuator/health/readiness, port: 8080 }
  periodSeconds: 5
livenessProbe:
  httpGet: { path: /actuator/health/liveness, port: 8080 }
  periodSeconds: 10
```

Spring Boot는 Kubernetes 환경에서 liveness, readiness 엔드포인트를 자동으로 켜고, 로컬에서는 `management.endpoint.health.probes.enabled=true` 로 켠다.

<br>

### 4.2 무중단 배포는 세 가지가 맞물려야 한다. ⭐

<table>
    <thead>
        <tr>
			<th>시점</th>
			<th>지켜 주는 것</th>
		</tr>
    </thead>
    <tbody>
        <tr>
            <td>새 Pod를 들일 때</td>
            <td>readinessProbe - 준비되기 전에는 트래픽을 받지 않는다.</td>
        </tr>
        <tr>
            <td>교체 속도와 순서</td>
            <td>롤링 업데이트 옵션 - maxSurge, maxUnavailable</td>
        </tr>
        <tr>
            <td>이전 Pod를 내보낼 때</td>
            <td>preStop + Graceful Shutdown - 트래픽이 끊긴 뒤, 처리 중인 요청을 마치고 종료</td>
        </tr>
    </tbody>
</table>

```yaml
spec:
  replicas: 3
  strategy:
    type: RollingUpdate
    rollingUpdate:
      maxSurge: 1             # 최대 4개까지 띄울 수 있다.
      maxUnavailable: 0       # Ready Pod 가 3개 아래로 내려가지 않는다.
  template:
    spec:
      terminationGracePeriodSeconds: 30
      containers:
        - name: my-container
          lifecycle:
            preStop:
              exec:
                command: ["sleep", "5"]     # 엔드포인트 제거가 반영될 때까지 대기
```

- 진행 순서는 **새 Pod 하나 생성 → readiness 통과 → 이전 Pod 하나 종료**의 반복이다.
- Pod가 종료되면 **엔드포인트 제거와 컨테이너 종료가 동시에** 시작된다. preStop으로 몇 초 버티지 않으면 그 틈에 들어온 요청이 실패한다.
- Spring Boot는 `server.shutdown=graceful`로 처리 중인 요청을 마치고 종료한다. preStop과 종료 대기 시간은 `terminationGracePeriodSeconds` 안에 끝나야 하며, 넘기면 SIGKILL이다.
- **두 버전이 동시에 트래픽을 받는 구간이 있다.** API와 DB 스키마는 이전 버전과 하위 호환되어야 한다. 두 버전이 함께 뜨면 안 될 때만 `Recreate`를 쓴다.
- readinessProbe가 없으면 기동이 느린 앱은 롤링 업데이트 중 502, connection refused가 섞여 나온다.

```bash
# 터미널 1 : 업데이트 중 응답 코드 확인 (200만 나와야 한다.)
kubectl run curl --rm --it --image=curlimages/curl --restart=Never -- \
  sh -c 'while true; do curl -s -o /dev/null -w "%{http_code}\n" http://my-app; sleep 0.2; done'
  
# 터미널 2 : 이미지 교체
kubectl set image deployment/my-app my-container=nginx:1.27
kubectl annotate deployment/my-app kubernetes.io/change-cause="nginx 1.27로 업데이트"
kubectl rollout status deployment/my-app
```

<br>
<hr>

## 5. 볼륨과 PV/PVC

<br>

### 5.1 볼륨 종류 ⭐

Kubernetes에서는 컨테이너뿐 아니라 **Pod도 언제든 지워지고 다른 노드에서 다시 만들어진다.** 볼륨은 `volumes`(어떤 저장소)와 `volumeMounts`(어느 경로)로 나눠 적고 `name`으로 연결하고, **데이터를 어디에 두느냐가 수명을 정한다.**

<table>
    <thead>
        <tr>
			<th>상황</th>
			<th>컨테이너 파일시스템</th>
			<th>emptyDir</th>
			<th>hostPath</th>
            <th>NFS / PV</th>
		</tr>
    </thead>
    <tbody>
        <tr>
            <td>컨테이너 재시작</td>
            <td>사라짐</td>
            <td>유지</td>
            <td>유지</td>
            <td>유지</td>
        </tr>
         <tr>
            <td>Pod 삭제</td>
            <td>사라짐</td>
            <td>사라짐</td>
            <td>노드에 남음</td>
            <td>유지</td>
        </tr>
         <tr>
            <td>다른 노드로 이동</td>
            <td>사라짐</td>
            <td>사라짐</td>
            <td>이전 노드에만 있음</td>
            <td>다시 연결됨</td>
        </tr>
    </tbody>
</table>

- **emptyDir**은 같은 Pod 컨테이너끼리 파일을 나누는 사이드카, 캐시에 쓴다. `medium: Memory`면 메모리 사용량에 잡힌다.
- **hostPath의 host는 내 PC가 아니라 노드다.** Minikube 노드는 컨테이너라 내 PC 경로를 적으면 `type check failed`가 난다. 내 PC 폴더는 `minikube mount`로 먼저 노드에 연결한다.
- **마운트한 경로의 기존 파일은 가려진다.** 빈 PVC를 nginx html 경로에 붙이면 기본 `index.html`이 안 보여 403이 난다.

<br>

### 5.2 PV와 PVC 

<table>
    <thead>
        <tr>
			<th>리소스</th>
			<th>누가</th>
			<th>범위</th>
			<th>역할</th>
		</tr>
    </thead>
    <tbody>
        <tr>
            <td>PV</td>
            <td>관리자 또는 StorageClass</td>
            <td>클러스터</td>
            <td>실제 저장소를 등록한 것</td>
        </tr>
        <tr>
            <td>PVC</td>
            <td>개발자</td>
            <td>네임스페이스</td>
            <td>"1Gi, RWO 저장소가 필요하다"는 요청</td>
        </tr>
        <tr>
            <td>StorageClass</td>
            <td>관리자</td>
            <td>클러스터</td>
            <td>PVC가 들어오면 PV를 자동으로 만드는 프로비저너 (동적 프로비저닝)</td>
        </tr>
    </tbody>
</table>

- Pod는 PV를 모르고 **PVC 이름만** 안다. 저장소가 바뀌어도 앱 YAML은 그대로다. 호텔에 "2인실 하나"를 예약하면 실제 호실은 프런트가 정하는 것과 같다.
- **StorageClass, 접근 모드, 용량 (PV ≥ PVC)** 이 모두 맞아야 1:1로 바인딩된다. 맞는 PV가 없으면 실패가 아니라 `Pending` 으로 기다린다.
- **RWO는 Pod 하나가 아니라 노드 하나** 기준이다. Pod 하나로 제한하려면 RWOP(ReadWriteOncePod)를 쓴다. 여러 노드에서 쓰려면 RWX(NFS, EFS)가 필요하다.
- 운영에서는 **동적 프로비저닝이 표준**이고, Minikube에는 기본 StorageClass `standard` 가 있다.

<br>

### 5.3 라이프사이클과 반환 정책 ⭐⭐

```aiignore
PV 상태 : Available ──바인딩──▶ Bound ──PVC 삭제──▶ Released ─┬─ Delete → PV와 실제 디스크 삭제
             ▲                                               └─ Retain → 데이터 보존
             └───────────── 관리자가 claimRef 를 지우면 ──────────┘
```

<table>
    <thead>
        <tr>
			<th>정책</th>
			<th>PVC 삭제 후</th>
			<th>쓰는 곳</th>
		</tr>
    </thead>
    <tbody>
        <tr>
            <td>Retain</td>
            <td>PV가 Released로 남고 데이터 보존</td>
            <td>DB처럼 잃으면 안 되는 데이터</td>
        </tr>
        <tr>
            <td>Delete</td>
            <td>PV와 실제 스토리지까지 삭제</td>
            <td>캐시, 개발 데이터. 동적 프로비저닝 기본값</td>
        </tr>
        <tr>
            <td>Recycle</td>
            <td>데이터 삭제 후 재사용</td>
            <td>Deprecated</td>
        </tr>
    </tbody>
</table>

- **Retain으로 남은 PV는 새 PVC와 자동으로 묶이지 않는다.** 이전 PVC 정보 (`claimRef`)가 남아 있어, 같은 이름의 PVC도 다른 요청으로 보고 `Pending`으로 둔다. 데이터를 확인한 뒤 `claimRef`를 지워야 다시 `Available`이 된다.
- 동적으로 만든 중요한 볼륨은 `kubectl patch`로 정책을 Retain으로 바꿀 수 있다.
- AWS EBS처럼 가용 영역에 묶이는 디스크는 `volumeBindingMode: WaitForFirstConsumer`로 **위치가 정해진 뒤** 디스크를 만든다.

```bash
kubectl get storageclass
kubectl get pv                      # Available / Bound / Released
kubectl get pvc                     # Pending / Bound
kubectl describe pvc my-pvc         # Pending 이유는 Events 에

kubectl patch pv my-retain-pv -p '{"spec":{"claimRef":null}}'       # Released → Available
kubectl patch pv <pv> -p '{"spec":{"persistentVolumeReclaimPolicy":"Retain"}}'  # 정책 변경
```

<br>

### 5.4 PVC가 Terminating에서 멈출 때

대부분 **아직 그 PVC를 쓰는 Pod가 있어서** `kubernetes.io/pvc-protection finalizer`가 삭제를 붙잡고 있는 것이다. 고장이 아니라 보호 장치가 정상 동작하는 상태다. 그래서 **쓰는 쪽부터, Pod → PVC → PV 순서로** 지운다.

```bash
kubectl describe pvc my-pvc | grep "Used By"    # 1) 쓰는 Pod 삭제
kubectl scale statefulset web --replicas=0      # 2) 컨트롤러 소속이면 Pod만 지워도 다시 생긴다.
kubectl get pvc my-pvc -w                       # 3) Pod 가 사라지면 자동으로 삭제 완료
```

finalizer 강제 제거 (`kubectl patch pvc ... finalizers:null`)는 사용 중인 볼륨의 데이터를 깨뜨릴 수 있는 **최후의 수단**이다.

<br>
<hr>

## 6. StatefulSet과 Secret 

<br>

### 6.1 StatefulSet이 필요한 이유 ⭐

Deployment에 PVC를 붙이면 모든 replica가 **PVC 하나를 나눠 쓴다.** MySQL, Redis, Kafka 처럼 상태를 가진 앱은 인스턴스마다 자기 데이터, 고정된 이름, 순서가 필요하다.

<table>
    <thead>
        <tr>
			<th>구분</th>
			<th>Deployment</th>
			<th>StatefulSet</th>
		</tr>
    </thead>
    <tbody>
        <tr>
            <td>Pod 이름</td>
            <td>web-7c5ddbdf54-x8k2p (무작위)</td>
            <td>web-0, web-1, web-2 (고정 순서, 재생성해도 같음)</td>
        </tr>
        <tr>
            <td>저장소</td>
            <td>PVC 하나를 공유하거나 없음</td>
            <td>volumeClaimTemplates 로 Pod 마다 전용 PVC</td>
        </tr>
        <tr>
            <td>네트워크</td>
            <td>Service 하나로만 접근</td>
            <td>Headless Service 로 Pod 마다 고정 DNS</td>
        </tr>
        <tr>
            <td>순서</td>
            <td>동시에</td>
            <td>0 → 1 → 2 생성, 역순 삭제 (기본 OrderedReady)</td>
        </tr>
        <tr>
            <td>용도</td>
            <td>웹/API 서버</td>
            <td>DB, 메시지 브로커, 분산 저장소</td>
        </tr>
    </tbody>
</table>

```yaml
apiVersion: v1
kind: Service
metadata:
  name: nginx
spec:
  clusterIP: None
  selector:
    app: web
  ports:
    - port: 80
---
apiVersion: apps/v1
kind: StatefulSet
metadata:
  name: web
spec:
  serviceName: nginx
  replicas: 3
  selector:
    matchLabels:
      app: web
  template:
    metadata:
      labels:
        app: web
    spec:
      containers:
        - name: nginx
          image: nginx:1.27
          volumeMounts:
            - name: www
              mountPath: /usr/share/nginx/html
  volumeClaimTemplates:
    - metadata:
        name: www
      spec:
        accessModes: ["ReadWriteOnce"]
        resources:
          requests:
            storage: 100Mi
```

- Headless Service는 nslookup 결과로 **Pod IP 전부**를 돌려주고, `web-1.nginx`처럼 특정 Pod에 바로 접속할 수 있다. 전체 이름은 `<pod>.<service>.<namespace>.svc.cluster.local` 이다.
- Pod가 같은 이름으로 다시 생기면 **같은 PVC가 다시 붙는다.**
- **StatefulSet을 지우거나 줄여도 PVC는 남는다.** 데이터를 지키기 위해서이며, 실습 뒤에는 PVC를 직접 지운다.

```bash
kubectl get pods -w -l app=web             # web-0 → web-1 → web-2 순서로 생성
kubectl delete pod web-1                   # 같은 이름, 같은 데이터로 돌아오는지
kubectl run tmp --rm -it --image=busybox:1.36 --restart=Never -- nslookup nginx
kubectl delete pvc -l app=web              # 실습 후 정리
```

<br>

### 6.2 Secret으로 DB 비밀번호 분리

```yaml
apiVersion: v1
kind: Secret
metadata:
  name: mysql-secret
type: Opaque
stringData:                       # 평문으로 적으면 저장할 때 base64 로 바뀐다.
  MYSQL_ROOT_PASSWORD: password
  MYSQL_DATABASE: memo
```

StatefulSet 컨테이너에서 `envFrom.secretRef`로 모든 키를 환경 변수로 받고, `/var/lib/mysql`을 전용 PVC(`data-mysql-0`)에 연결하면 Pod를 지워도 데이터가 남는다. Spring Boot는 `jdbc:mysql://mysql-0.mysql:3306/memo`처럼 Pod DNS로 접속한다.

- **base64는 인코딩일 뿐 암호화가 아니다.** `base64 -d` 한 줄로 풀린다.
- Secret 매니페스트는 Git에 올리지 않고, `kubectl create secret` 명령이나 Sealed Secrets, External Secrets 같은 도구를 쓴다.


```bash
kubectl create secret generic mysql-secret \
  --from-literal=MYSQL_ROOT_PASSWORD='<비밀번호>' \
  --from-literal=MYSQL_DATABASE=memo
kubectl get secret mysql-secret -o jsonpath='{.data.MYSQL_DATABASE}' | base64 -d; echo
```

<br>
<hr>

## 7. 핵심 정리 

- Kubernetes는 **선언형**이다. 원하는 상태를 YAML로 적으면 컨트롤러가 계속 현재 상태를 맞춘다.
- **모든 구성 요소는 API 서버를 통해서만** 소통하고, etcd와 직접 이야기하는 것은 API 서버뿐이다. 스케줄러는 노드를 **정하기만** 하고 실행은 kubelet이 한다.
- etcd는 **과반수**가 있어야 쓰기를 한다. 그래서 컨트롤 플레인은 **3, 5대처럼 홀수**로 둔다.
- Pod는 일회용이다. **컨테이너 재시작**은 같은 Pod 안의 일(IP 유지), **Pod 교체**는 새 Pod(이름, IP 변경)다.
- `Running`은 준비 완료가 아니다. 문제 Pod는 `get pods` → `describe` → `logs` → `logs --previous` 순으로 보고, 137은 OOMKilled, 143은 SIGTERM이다.
- **Deployment → ReplicaSet → Pod**가 라벨로 이어진다. ReplicaSet은 개수 유지, Deployment는 버전 교체와 롤백을 맡는다.
- Namespace는 **논리적** 구분이다. 네트워크 격리는 NetworkPolicy가 따로 필요하다.
- Service는 바뀌는 Pod 앞의 **고정 주소**다. `port`는 Service, `targetPort`는 컨테이너, `nodePort`는 노드의 포트이고, **ClusterIP ⊂ NodePort ⊂ LoadBalancer**다.
- **Ingress는 규칙일 뿐이고 실제 처리는 Ingress Controller가 한다.** `ingressClassName`을 빠뜨리지 않는다.
- **liveness 실패 → 재시작, readiness 실패 → 트래픽 제외, startup 성공 전 → 나머지 보류.** liveness에는 외부 의존성을 넣지 않는다.
- 볼륨은 **데이터 위치가 수명을 정하고,** hostPath의 host는 노드다. Pod는 PVC만 알고, 바인딩은 StorageClass, 접근 모드, 용량이 모두 맞아야 한다.
- **Retain은 보존하지만 자동 재사용은 안 되고(claimRef 정리), Delete는 실제 디스크까지 지운다.** PVC가 Terminating이면 먼저 쓰는 Pod를 찾는다.
- StatefulSet = **고정 이름 + Pod별 전용 PVC + 순서 + Headless DNS**이고, 지워도 PVC는 남는다. Secret의 base64는 암호화가 아니다.

<br>

