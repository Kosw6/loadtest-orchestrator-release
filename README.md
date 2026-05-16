# loadtest-orchestrator-release

`loadtest-orchestrator`는 k6 기반 성능 테스트 스크립트 생성을 자동화하기 위한 실험적 CLI 도구입니다.

이 저장소는 실행 파일과 사용 예제를 배포하기 위한 **release 전용 저장소**입니다.  
실제 소스 코드는 포함하지 않으며, GitHub Release를 통해 실행 파일을 제공합니다.

---

## 현재 버전

현재 릴리즈: `v0.1.0`

`v0.1.0`은 첫 번째 개발 단계 릴리즈이며, 기본 k6 스크립트 생성 기능에 집중합니다.

현재 지원하는 기능은 다음과 같습니다.

- `scenario.yml` 파일 읽기
- YAML 설정 기반 k6 step 파싱
- k6 템플릿 파일에 설정값 주입
- 실행 가능한 k6 스크립트 생성
- CLI 옵션을 통한 입력/출력 경로 지정

아직 DAG 실행, 조건 분기, k6 자동 실행, 결과 파싱, SLO 리포트 기능은 포함하지 않습니다.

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

## 다운로드

실행 파일은 GitHub Release에서 받을 수 있습니다.

Release 페이지:

```text
https://github.com/Kosw6/loadtest-orchestrator-release/releases
````

`v0.1.0` 기준 제공 예정 파일:

```text
loadtest-orchestrator-windows-amd64.exe
```

향후 Linux, macOS용 바이너리도 추가할 예정입니다.

---

## 사용 방법

### 1. 실행 파일 다운로드

GitHub Release에서 Windows용 실행 파일을 다운로드합니다.

예:

```text
loadtest-orchestrator-windows-amd64.exe
```

---

### 2. 예제 파일 준비

아래와 같은 구조를 준비합니다.

```text
project/
├─ loadtest-orchestrator-windows-amd64.exe
├─ scenario.yml
├─ templates/
│  └─ k6_base.js.tmpl
└─ generated/
```

---

### 3. scenario.yml 예시

```yaml
meta:
  name: basic-load-test
  description: 기본 k6 스크립트 생성 테스트

steps:
  - name: node-read-test
    type: k6
    base_url: http://localhost:8080
    vus: 10
    duration: 30s
    endpoints:
      - name: nodes
        method: GET
        path: /api/nodes
      - name: edges
        method: GET
        path: /api/edges
```

---

### 4. template 예시

`templates/k6_base.js.tmpl`

```js
import http from 'k6/http';
import { check } from 'k6';

export const options = {
  vus: {{.VUs}},
  duration: '{{.Duration}}',
};

const BASE_URL = '{{.BaseURL}}';

export default function () {
  {{range .Endpoints}}
  const {{.Name}}Res = http.{{.MethodLower}}(`${BASE_URL}{{.Path}}`);

  check({{.Name}}Res, {
    '{{.Name}} status is 2xx': (res) => res.status >= 200 && res.status < 300,
  });
  {{end}}
}
```

---

### 5. 실행

PowerShell에서 실행 파일이 있는 위치로 이동한 뒤 실행합니다.

```powershell
.\loadtest-orchestrator-windows-amd64.exe `
  --scenario scenario.yml `
  --template templates/k6_base.js.tmpl `
  --out generated/scenario.generated.js
```

한 줄로 실행할 수도 있습니다.

```powershell
.\loadtest-orchestrator-windows-amd64.exe --scenario scenario.yml --template templates/k6_base.js.tmpl --out generated/scenario.generated.js
```

---

### 6. 생성 결과

정상 실행되면 아래 파일이 생성됩니다.

```text
generated/scenario.generated.js
```

생성된 파일은 k6로 실행할 수 있습니다.

```bash
k6 run generated/scenario.generated.js
```

---

## CLI 옵션

| 옵션           | 기본값                               | 설명                 |
| ------------ | --------------------------------- | ------------------ |
| `--scenario` | `scenario.yml`                    | 읽을 시나리오 YAML 파일 경로 |
| `--template` | `templates/k6_base.js.tmpl`       | 사용할 k6 템플릿 파일 경로   |
| `--out`      | `generated/scenario.generated.js` | 생성할 k6 스크립트 출력 경로  |

---

## 현재 한계

`v0.1.0`은 기본 generator 기능만 포함합니다.

아래 기능은 아직 지원하지 않습니다.

* `params.json` 기반 파라미터 주입
* 여러 step의 독립 실행
* step 간 `depends_on` 기반 DAG 실행
* 병렬 step 실행
* 조건 기반 workflow
* 응답값 추출 및 동적 바인딩
* k6 자동 실행
* `summary.json` 결과 파싱
* p95 / p99 / checks 기반 리포트 생성
* SLO PASS / FAIL 판정
* UI 기반 DAG builder

---

## Roadmap

### v0.1.0

기본 k6 스크립트 생성기

* scenario.yml 파싱
* k6 step 설정 읽기
* template 기반 k6 script 생성


---

## Versioning Policy

이 프로젝트는 Semantic Versioning을 따릅니다.

* `v0.x.x`: 개발 단계입니다. scenario.yml 스펙과 CLI 옵션은 변경될 수 있습니다.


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


