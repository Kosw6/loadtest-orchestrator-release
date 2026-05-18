# loadtest-orchestrator-release

`loadtest-orchestrator`는 k6 기반 성능 테스트 스크립트 생성을 자동화하기 위한 CLI 도구입니다.

이 저장소는 실행 파일과 사용 예제를 배포하기 위한 **release 전용 저장소**입니다.  
실제 소스 코드는 포함하지 않으며, GitHub Release를 통해 압축 파일을 제공합니다.

---

## 현재 버전

현재 릴리즈: `v1.0.0`

`v1.0.0`은 첫 번째 안정 릴리즈입니다.  
실행 파일을 더블클릭(또는 터미널 실행)하는 것만으로, **테스트용 애플리케이션과 DB가 자동으로 구성**되고  
**Lazy Loading vs Fetch Join N+1 성능 비교 실험이 즉시 실행**됩니다.

---

## 다운로드

GitHub Release에서 압축 파일을 받을 수 있습니다.

```text
https://github.com/Kosw6/loadtest-orchestrator-release/releases
```

`v1.0.0` 기준 제공 파일:

```text
loadtest-package.zip
```

---

## 압축 파일 구성

```text
loadtest-package/
├─ loadtest-orchestrator-1.0.0-windows-amd64.exe   # 실행 파일 (Windows)
├─ loadtest-orchestrator-1.0.0-darwin-arm64        # 실행 파일 (macOS M1/M2)
├─ loadtest-orchestrator-1.0.0-darwin-amd64        # 실행 파일 (macOS Intel)
├─ docker-compose.yml                               # DB + 앱 컨테이너 구성
├─ scenario_docker.yml                              # 테스트 시나리오
├─ templates/                                       # k6 템플릿 파일
└─ GUIDE.md                                         # 상세 사용 가이드
```

> 자세한 사용법은 압축 파일 내 **`GUIDE.md`** 를 참고하세요.

---

## 실행 흐름

실행 파일을 실행하면 아래 과정이 자동으로 진행됩니다.

```
[1단계] DB + 앱 컨테이너 자동 시작 (Docker)
           ↓
[2단계] 앱 준비 완료까지 자동 대기 (최대 60초)
           ↓
[3단계] Lazy Loading 부하테스트
        Fetch Join   부하테스트   ← 동시 실행 (각 30초)
           ↓
[4단계] results/ 폴더에 결과 자동 저장
```

테스트가 끝나면 `results/n+1-comparison/report.md`에서 결과를 확인할 수 있습니다.

---

## 사전 요구사항

| 도구 | 용도 |
|------|------|
| [Docker Desktop](https://www.docker.com/products/docker-desktop) | DB + 앱 컨테이너 실행 |
| [k6](https://k6.io/docs/get-started/installation/) | 부하 테스트 실행 |

---

## 목표

이 프로젝트의 장기 목표는 k6를 대체하는 것이 아닙니다.

k6는 부하 생성 엔진으로 사용하고,  
`loadtest-orchestrator`는 성능 실험의 준비, 실행 흐름, 결과 해석을 자동화하는 오케스트레이션 계층을 목표로 합니다.

향후 목표는 다음과 같습니다.

- YAML 기반 성능 테스트 시나리오 정의
- step 간 의존성 표현
- DAG 기반 순차/병렬 실행
- 응답값 기반 조건 분기
- k6 스크립트 자동 생성
- summary 결과 파싱
- p95 / p99 / checks 기반 리포트 생성
- SLO PASS / FAIL 판정
- UI 기반 DAG 시나리오 빌더

---

## 현재 한계

`v1.0.0`은 N+1 비교 시나리오 자동 실행에 집중합니다.

아래 기능은 아직 지원하지 않습니다.

* `params.json` 기반 파라미터 주입
* step 간 `depends_on` 기반 DAG 실행 (일부 지원)
* 조건 기반 workflow
* 응답값 추출 및 동적 바인딩
* k6 자동 실행 (현재는 orchestrator가 직접 호출)
* SLO PASS / FAIL 판정
* UI 기반 DAG builder

---

## Roadmap

### v0.1.0 ✅ (완료)
기본 k6 스크립트 생성기

* scenario.yml 파싱
* k6 step 설정 읽기
* template 기반 k6 script 생성

### v1.0.0 ✅ (현재)
첫 번째 안정 릴리즈

* 테스트 애플리케이션(Spring Boot) 및 DB(PostgreSQL) 자동 세팅
* Lazy Loading / Fetch Join N+1 비교 시나리오 기본 제공
* 결과 리포트 자동 생성 (`report.md`)
* Windows / macOS(arm64, amd64) 멀티 플랫폼 지원

---

## Versioning Policy

이 프로젝트는 Semantic Versioning을 따릅니다.

* `v0.x.x`: 개발 단계입니다. scenario.yml 스펙과 CLI 옵션은 변경될 수 있습니다.
* `v1.x.x`: 안정 릴리즈입니다. scenario.yml 스펙과 CLI 옵션은 하위 호환성을 유지합니다.

---

## 프로젝트 방향

이 도구는 단순히 k6 실행을 감싸는 wrapper가 아니라,
반복적인 성능 실험을 재현 가능한 workflow로 구성하는 것을 목표로 합니다.

예를 들어 향후에는 다음과 같은 흐름을 하나의 시나리오로 표현할 수 있도록 확장할 예정입니다.

```text
reset
  ↓
health check
  ↓
login
  ↓
read/write load test
  ↓
summary parsing
  ↓
SLO report
```

또한 MSA, 샤딩, scale-out 환경에서는 다음과 같은 병렬 흐름도 지원하는 것을 목표로 합니다.

```text
resolve target
  ↓
 ┌──────────────┬──────────────┐
hit app-1      hit app-2
  ↓              ↓
collect result  collect result
  └───────┬──────┘
          ↓
   aggregate report
```

---

## License

라이선스는 추후 공개 범위와 배포 방식에 따라 결정할 예정입니다.