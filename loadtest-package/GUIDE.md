
# loadtest-orchestrator 사용 가이드

k6 스크립트를 직접 짜지 않고, **exe 파일 더블클릭 한 번**으로 부하테스트를 실행할 수 있는 테스트 버전입니다.

---

## 1. 사전 준비

### Docker Desktop 설치
https://www.docker.com/products/docker-desktop

설치 후 **Docker Desktop을 실행**해두세요. (실행 중이어야 합니다)

---

### k6 설치

**Windows**
```bash
winget install k6 --source winget
```
설치 후 터미널을 껐다 켜야 적용됩니다.

**macOS**
```bash
brew install k6
```

**설치 확인**
```bash
k6 version
```

---

## 2. 제공 파일 구조

```
loadtest-package/
├── loadtest-orchestrator-1.0.0-windows-amd64.exe   # 실행 파일 (Windows)
├── loadtest-orchestrator-1.0.0-darwin-arm64        # 실행 파일 (macOS M1/M2)
├── loadtest-orchestrator-1.0.0-darwin-amd64        # 실행 파일 (macOS Intel)
├── docker-compose.yml                               # DB + 앱 컨테이너 설정
├── scenario_docker.yml                                     # 테스트 시나리오
├── templates/
│   ├── k6_http_get_no_auth.js.tmpl
│   └── k6_http_actions_cookie_auth.js.tmpl
└── GUIDE.md                                         # 이 파일
```

---

## 3. 실행 방법

### Windows
`loadtest-orchestrator-1.0.0-windows-amd64.exe` 더블클릭

### macOS
터미널에서 순서대로 실행하세요.

```bash
# 1. 격리 속성 제거 (보안 경고 방지)
xattr -d com.apple.quarantine loadtest-orchestrator-1.0.0-darwin-arm64

# 2. 실행 권한 부여
chmod +x loadtest-orchestrator-1.0.0-darwin-arm64

# 3. 실행
./loadtest-orchestrator-1.0.0-darwin-arm64
```

> Intel Mac이라면 `darwin-arm64` 대신 `darwin-amd64`로 바꿔서 실행하세요.

> `xattr` 없이 실행하면 "개발자를 확인할 수 없음" 보안 경고가 뜹니다.
> 경고가 떴다면 **시스템 설정 → 개인 정보 보호 및 보안 → 그래도 열기** 를 클릭하세요.

---

## 4. 실행 흐름

```
[1단계] DB + 앱 컨테이너 자동 시작 (자동으로 미리 만들어 둔 app,db이미지를 받고 실행시킵니다.)
           ↓
[2단계] 앱 준비될 때까지 자동 대기 (최대 60초)
           ↓
[3단계] lazy-loading 부하테스트 ─┐
        fetch-join 부하테스트   ─┘  동시 실행 (각 30초)
           ↓
[4단계] results/ 폴더에 결과 자동 저장
```

---

## 5. 결과 확인

실행 완료 후 `results/n+1-comparison/report.md` 파일을 열면 됩니다.

```
results/
└── n+1-comparison/
    ├── lazy-loading/
    │   ├── summary.json
    │   └── k6.log
    ├── fetch-join/
    │   ├── summary.json
    │   └── k6.log
    └── report.md   ← 여기 확인
```

| 항목 | 설명 |
|------|------|
| p95 | 전체 요청 중 상위 5%가 이 시간 안에 응답 |
| p99 | 전체 요청 중 상위 1%가 이 시간 안에 응답 |
| pass rate | 2xx 응답 비율 |
| requests | 총 요청 수 |

---

## 6. 문제 해결

| 상황 | 해결 |
|------|------|
| 실행했는데 바로 꺼짐 | Docker Desktop이 실행 중인지 확인 |
| `k6: command not found` | 터미널 껐다 켜기, 그래도 안 되면 k6 재설치 |
| `Waiting for app...` 반복 후 실패 | Docker Desktop 재시작 후 재시도 |
| 포트 8080 사용 중 오류 | 8080 포트 사용하는 다른 앱 종료 후 재시도 |
| macOS 보안 경고 뜸 | `xattr -d com.apple.quarantine 파일명` 실행 후 재시도 |
| macOS에서 실행 안 됨 | `chmod +x` 권한 부여했는지 확인 |