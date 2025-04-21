## Kubernetes Ingress 상세 설명

**Ingress란 무엇인가?**

Kubernetes Ingress는 클러스터 **내부**의 서비스(Service)에 대한 **외부** HTTP 및 HTTPS 경로를 관리하는 API 객체입니다. 클러스터 외부에서 들어오는 트래픽을 내부의 어떤 서비스로 보낼지를 정의하는 **규칙(Rule)들의 집합**이라고 생각할 수 있습니다.

쉽게 말해, Ingress는 L7(Application Layer) 로드 밸런서나 리버스 프록시 역할을 수행하여, 외부 사용자가 특정 URL 경로 또는 호스트 이름을 통해 클러스터 내의 적절한 서비스에 접근할 수 있도록 해줍니다.

**Ingress가 왜 필요한가?**

1.  **단일 진입점(Single Entry Point):** 여러 서비스를 외부에 노출해야 할 때, 각 서비스마다 `LoadBalancer` 타입의 서비스를 생성하면 클라우드 제공업체의 로드 밸런서 비용이 증가하고 관리 포인트가 늘어납니다. Ingress는 단일 IP 주소와 로드 밸런서를 통해 여러 서비스로 트래픽을 분산시킬 수 있게 해줍니다.
2.  **URL 기반 라우팅:** `service1.example.com/api`는 `api-service`로, `service2.example.com/web`은 `web-service`로 보내는 등, URL 경로 또는 호스트 이름을 기반으로 트래픽을 라우팅할 수 있습니다. `NodePort`나 `LoadBalancer` 타입 서비스만으로는 이런 L7 라우팅이 어렵습니다.
3.  **TLS/SSL 종료 (Termination):** Ingress에서 HTTPS 트래픽을 처리하고, 암호화된 트래픽을 복호화하여 내부 서비스에는 HTTP로 전달할 수 있습니다. 즉, 인증서 관리를 Ingress 계층에서 중앙 집중적으로 처리할 수 있습니다.
4.  **기타 L7 기능:** 이름 기반 가상 호스팅(Name-based virtual hosting), 쿠키 기반 세션 어피니티(Session Affinity), 요청/응답 헤더 조작 등 다양한 L7 기능을 제공할 수 있습니다 (구현체에 따라 다름).

**Ingress 작동 방식:**

Ingress 자체는 **규칙 명세(Specification)**일 뿐, 실제 트래픽 라우팅을 수행하지 않습니다. 실제 작업은 **Ingress Controller**가 담당합니다.

1.  **Ingress 리소스 정의:** 사용자는 YAML 파일을 통해 `Ingress` 리소스를 생성합니다. 이 리소스에는 어떤 호스트 이름(host)이나 경로(path)로 들어온 요청을 어떤 서비스(backend service)와 포트(port)로 전달할지에 대한 규칙(rules)이 명시됩니다. TLS 설정 (인증서 정보 등)도 포함될 수 있습니다.
2.  **Ingress Controller 실행:** Kubernetes 클러스터에는 Ingress Controller라는 특별한 파드(Pod) 또는 파드 집합이 실행되고 있어야 합니다. 이 컨트롤러는 보통 Nginx, HAProxy, Traefik 등과 같은 리버스 프록시/로드 밸런서를 기반으로 만들어집니다.
3.  **Ingress 리소스 감시:** Ingress Controller는 Kubernetes API 서버를 지속적으로 감시(watch)하면서 `Ingress` 리소스의 생성, 변경, 삭제 이벤트를 감지합니다.
4.  **프록시 설정 업데이트:** Ingress Controller는 감지된 `Ingress` 리소스의 규칙에 따라 자신이 관리하는 리버스 프록시(예: Nginx)의 설정을 동적으로 업데이트합니다. (예: `nginx.conf` 파일 수정 및 리로드)
5.  **트래픽 라우팅:** 외부 트래픽이 Ingress Controller의 외부 IP 주소(보통 `LoadBalancer` 타입 서비스나 `NodePort`를 통해 노출됨)로 들어오면, 업데이트된 프록시 설정에 따라 요청의 호스트 이름이나 경로를 분석하여 `Ingress` 리소스에 정의된 적절한 내부 서비스로 트래픽을 전달합니다.

**주요 구성 요소:**

*   **Ingress 리소스:** 라우팅 규칙, TLS 설정 등을 정의하는 Kubernetes API 객체 (`apiVersion: networking.k8s.io/v1`)
*   **Ingress Controller:** Ingress 리소스의 규칙을 실제 프록시 설정으로 변환하고 트래픽 라우팅을 수행하는 소프트웨어 (Nginx Ingress Controller, Traefik, HAProxy Ingress 등). **Kubernetes 자체는 기본 Ingress Controller를 제공하지 않으므로, 사용자가 직접 설치해야 합니다.**
*   **규칙(Rules):** 호스트(Host), 경로(Path), 백엔드 서비스(Backend Service)를 매핑하는 정의.
*   **TLS:** HTTPS 통신을 위한 인증서 및 비밀키 설정.

---

## OpenShift Router 상세 설명 및 Ingress와의 비교

**OpenShift Router란 무엇인가?**

OpenShift Router는 OpenShift Container Platform(OCP)에서 **기본적으로 제공하는 Ingress 솔루션**입니다. Kubernetes Ingress와 동일한 목적, 즉 클러스터 외부 트래픽을 내부 서비스로 라우팅하는 역할을 수행합니다. 하지만 OpenShift는 표준 Kubernetes Ingress 리소스 대신 자체적인 **`Route`**라는 API 객체 (`apiVersion: route.openshift.io/v1`)를 주로 사용합니다.

OpenShift Router는 일반적으로 **HAProxy**를 기반으로 구현되며, 클러스터 설치 시 기본적으로 배포되고 관리됩니다.

**OpenShift Router의 특징:**

1.  **기본 제공 및 통합:** OCP 설치 시 HAProxy 기반의 Router가 기본적으로 배포되므로, 사용자가 별도로 Ingress Controller를 설치하고 관리할 필요가 없습니다 (물론 원한다면 다른 Ingress Controller를 설치하여 사용할 수도 있습니다). OpenShift의 네트워킹, 보안 모델과 긴밀하게 통합되어 있습니다.
2.  **`Route` 리소스 사용:** Kubernetes의 `Ingress` 리소스 대신 OpenShift 고유의 `Route` 리소스를 사용하여 라우팅 규칙을 정의합니다. `Route` 리소스는 `Ingress`와 유사한 기능을 제공하지만, 몇 가지 추가적인 기능과 옵션을 가지고 있습니다.
3.  **다양한 TLS 종료 옵션:**
    *   **Edge:** Router에서 TLS 연결을 종료하고, Router와 내부 파드(Pod) 간에는 암호화되지 않은 HTTP 통신을 합니다. (Ingress의 일반적인 TLS 종료와 유사)
    *   **Passthrough:** Router는 TLS 연결을 종료하지 않고 암호화된 트래픽을 그대로 내부 파드로 전달합니다. 파드 내의 애플리케이션이 직접 TLS를 처리해야 합니다.
    *   **Re-encrypt:** Router에서 TLS 연결을 종료하고, 다시 **새로운 TLS 연결**을 맺어 Router와 내부 파드 간에도 암호화된 통신을 합니다.
4.  **기타 기능:** 와일드카드 경로 지원, 트래픽 분할(Canary 배포 지원), 타임아웃 설정, 로드 밸런싱 전략(roundrobin, leastconn, source) 등 다양한 설정을 `Route` 리소스에서 직접 지정할 수 있습니다.

**Kubernetes Ingress vs. OpenShift Router 비교**

| 항목                  | Kubernetes Ingress                                         | OpenShift Router (Route)                                    |
| :-------------------- | :--------------------------------------------------------- | :---------------------------------------------------------- |
| **주요 목적**         | 클러스터 외부 트래픽을 내부 서비스로 라우팅 (L7)               | 클러스터 외부 트래픽을 내부 서비스로 라우팅 (L7)                |
| **API 리소스**        | `Ingress` (`networking.k8s.io/v1`)                         | `Route` (`route.openshift.io/v1`) (주요) / `Ingress`도 지원 가능 |
| **구현체 (Controller)** | **기본 제공 안 됨.** 사용자가 직접 설치 (Nginx, Traefik 등) | **기본 제공됨.** (주로 HAProxy 기반) 클러스터가 관리         |
| **설치 및 관리**      | 사용자가 Ingress Controller의 설치, 업그레이드, 관리 책임   | OCP 클러스터 설치 시 자동 배포 및 관리 (Operator 통해)        |
| **기본 구현**         | 다양한 선택지 존재 (Nginx, Traefik, HAProxy, Contour 등)     | HAProxy                                                     |
| **TLS 처리**          | TLS 종료 지원 (세부 기능은 Controller 구현에 따라 다름)      | Edge, Passthrough, Re-encrypt 등 다양한 모드 지원            |
| **플랫폼 통합**       | Kubernetes 표준 방식                                       | OpenShift 플랫폼(SDN, 보안 등)과 긴밀하게 통합                 |
| **사용 편의성**       | Controller 선택 및 설치 필요                               | 기본 제공되어 바로 사용 가능 (Route 리소스 생성)              |
| **기능 확장성**       | 사용하는 Controller의 기능에 따라 결정됨                   | Route 리소스 자체에서 다양한 옵션 제공 (TLS 모드, LB 전략 등) |

**핵심 요약:**

*   **Ingress**는 Kubernetes에서 외부 접근을 정의하는 **표준 명세(Specification)**이며, 실제 동작은 사용자가 선택하여 설치한 **Ingress Controller**가 담당합니다.
*   **OpenShift Router**는 OpenShift에서 제공하는 **구체적인 구현체**이며, 자체적인 **`Route`** 리소스를 사용하여 Ingress와 유사한 기능을 **기본적으로 제공**합니다. OpenShift 환경에서는 일반적으로 `Route`를 사용하는 것이 더 자연스럽고 통합된 경험을 제공합니다.

즉, 둘 다 "외부 트래픽을 내부 서비스로 연결하는 L7 라우터"라는 근본적인 역할은 같지만, Kubernetes는 '명세'를 제공하고 구현은 사용자에게 맡기는 반면, OpenShift는 '명세(`Route`)'와 '기본 구현체(HAProxy Router)'를 함께 제공한다는 차이가 있습니다.