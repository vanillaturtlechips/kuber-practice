# kuber-practice

# 문제: <질문 제목> (예: CrashLoopBackOff)

### ❓ 질문
> (여기에 문서에 있는 질문을 그대로 복사합니다.)
> CrashLoopBackOff : 중요한 파드가 CrashLoopBackOff 상태로 계속해서 재시작하고 있습니다. 단계별 디버깅 절차를 설명하세요.

---

### 📖 핵심 개념
(여기에 질문과 관련된 이론, 개념을 자신의 언어로 정리합니다.)
- **CrashLoopBackOff란?**: 컨테이너가 시작된 직후 비정상적으로 종료되어 쿠버네티스가 재시작을 계속 시도하지만 실패가 반복되는 상태를 의미합니다.
- **주요 원인**: 애플리케이션 버그, 설정 오류(잘못된 환경변수, 설정 파일 누락), 리소스 부족 등이 있습니다.

---

### 💻 실습 시나리오

#### 1. 문제 상황 재현
의도적으로 에러를 발생하는 파드를 배포하여 `CrashLoopBackOff` 상태를 만듭니다. 아래는 1초 후에 에러 코드(1)를 반환하며 종료되는 컨테이너입니다.

**`04_crashloop-pod.yaml`**
```yaml
apiVersion: v1
kind: Pod
metadata:
  name: crashloop-pod
spec:
  containers:
  - name: crashing-app
    image: busybox
    command: ["sh", "-c", "sleep 1; exit 1"]