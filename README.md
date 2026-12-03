# demo-deploy

[demo-app](https://github.com/PhillipKwon/demo-app)(Vite + React 할 일 목록, nginx로 서비스)의 배포 매니페스트 저장소다.
Argo CD가 이 저장소의 `main` 브랜치를 지켜보다가 바뀌면 클러스터에 반영한다(GitOps).
소스 저장소와 나눈 이유: Jenkins가 이미지 태그를 여기에 커밋할 때 소스 저장소의 CI가 다시 돌지 않게 하고, 배포 이력을 따로 남기려고.

## 구성
| 파일 | 내용 |
|---|---|
| `namespace.yaml` | `demo` 네임스페이스, Istio 사이드카 자동 주입 라벨 |
| `deployment-stable.yaml` | 안정 버전 2개 (`track: stable`). Downward API 환경변수, probe, 자원 요청·제한, 컨테이너 보안 설정 |
| `deployment-canary.yaml` | 카나리 1개 (`track: canary`) |
| `service.yaml` | ClusterIP `demo-app`(80→8080), NodePort `demo-app-nodeport`(30080) |
| `istio-gateway.yaml` | 게이트웨이가 80으로 받을 호스트(지금은 `*`) |
| `istio-destinationrule.yaml` | track 라벨로 stable·canary 묶음 |
| `istio-virtualservice.yaml` | 헤더 `x-canary: true`면 canary, 나머지는 stable 80 / canary 20 |
| `kustomization.yaml` | 위 파일 묶음 |

## 적용과 확인 (bastion)
```bash
kubectl apply -k .                                   # Argo CD 전 수동 확인용
kubectl -n demo get pods -o wide
curl -s http://10.255.27.230:30080/api/info          # NodePort (worker)
curl -s http://10.255.27.192:30080/api/info          # NodePort (master, Pod가 없어도 됨)
# 브라우저: http://10.255.27.230:30080
```
