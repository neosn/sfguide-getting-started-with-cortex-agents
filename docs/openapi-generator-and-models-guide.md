# Cortex Agents 모델 생성 및 실행 가이드

이 문서는 `sfguide-getting-started-with-cortex-agents` 저장소에서 `openapi-generator.sh`, `models/`, 그리고 `data_agent_demo.py`가 어떻게 연결되어 동작하는지 정리한 문서입니다.

---

## 1. `openapi-generator.sh`와 `data_agent_demo.py`의 관계

`openapi-generator.sh`는 `data_agent_demo.py`가 사용하는 **API 요청·응답 데이터 모델(Pydantic 클래스)을 자동 생성하는 빌드/코드젠 스크립트**입니다.

```text
cortexagent-run.yaml (OpenAPI 명세)
        │
        ▼
openapi-generator.sh (Docker 기반 OpenAPI Generator 실행 + 후처리)
        │
        ▼
models/ (Pydantic 모델 패키지)
        │
        ▼
data_agent_demo.py (Streamlit 데모 앱에서 import 및 사용)
```

1. **OpenAPI 명세 정의 (`cortexagent-run.yaml`)**: Snowflake Cortex Agent API의 요청/응답 스펙을 정의합니다.
2. **코드 생성 (`openapi-generator.sh`)**: Docker 환경에서 `openapitools/openapi-generator-cli`를 실행해 `models/` 디렉터리 아래에 Pydantic 모델 클래스를 생성합니다.
3. **애플리케이션 사용 (`data_agent_demo.py`)**: Streamlit 앱은 생성된 `models/` 패키지를 가져와 API 요청·응답 객체를 다룹니다.

---

## 2. 후처리 명령어 상세 분석

OpenAPI Generator로 전체 Python 클라이언트를 임시 폴더(`pyclient.build`)에 생성한 뒤, 프로젝트에 필요한 `models/`만 추출하고 import 경로를 보정합니다.

```bash
rsync -r --include "*" pyclient.build/openapi_client/models .
rm -rf pyclient.build
find ./models -type f -name "*.py" -exec sed -i '' 's|from openapi_client.models.|from models.|g' {} +
```

### 2.1 `rsync -r --include "*" pyclient.build/openapi_client/models .`
* 임시 생성물(`pyclient.build/openapi_client/models`)에서 `models/` 디렉터리 자체를 현재 프로젝트 루트(`.`)로 재귀 복사합니다.
* `--include "*"`는 포함 의도를 명시한 옵션입니다.

### 2.2 `rm -rf pyclient.build`
* 클라이언트 코드, 테스트, 문서, `setup.py` 등 불필요한 생성물이 담긴 임시 빌드 폴더를 삭제합니다.

### 2.3 `find ./models -type f -name "*.py" -exec sed -i '' 's|from openapi_client.models.|from models.|g' {} +`
* 루트로 이동한 `models/` 내부의 `.py` 파일에서 `from openapi_client.models.`를 `from models.`로 일괄 치환합니다.
* 이를 생략하면 `ModuleNotFoundError: No module named 'openapi_client'`가 발생할 수 있습니다.
* **OS 호환성 주의**: `sed -i ''`는 macOS/BSD 문법입니다. Linux/WSL2 환경에서 직접 실행할 때는 `sed -i`로 수정해야 합니다.

---

## 3. 실행 전 `openapi-generator.sh` 실행 여부

* **일반 실행 (불필요)**: 저장소에 이미 `models/` 폴더가 포함되어 있으므로, 환경 변수와 PAT 설정 후 바로 `streamlit run data_agent_demo.py`를 실행할 수 있습니다.
* **재실행이 필요한 경우**:
  * `cortexagent-run.yaml` 스펙을 수정하거나 최신 API 변경사항을 반영해야 할 때
  * `models/` 파일이 누락·손상되었거나 Pydantic 모델을 새로 재생성하고 싶을 때 (Docker 데몬 필요)

### 기본 실행 체크포인트
1. `pip3 install -r requirements.txt`
2. 환경 변수 설정: `CORTEX_AGENT_DEMO_PAT`, `CORTEX_AGENT_DEMO_HOST`, `CORTEX_AGENT_DEMO_DATABASE`, `CORTEX_AGENT_DEMO_SCHEMA`, `CORTEX_AGENT_DEMO_AGENT`
3. `streamlit run data_agent_demo.py`

---

## 4. Streamlit 자동 실행 여부와 구조적 이유

* Streamlit은 `openapi-generator.sh`를 **자동 실행하지 않으며**, 저장소 내에도 `streamlit run` 시점에 코드젠 스크립트를 호출하는 훅이 없습니다.
* **역할 분리**: `openapi-generator.sh`는 빌드/코드젠 스크립트이고, `data_agent_demo.py`는 커밋된 `models/`를 소비하는 런타임 코드입니다.
* **환경 차이**: Streamlit 실행 환경(로컬 venv, 클라우드/Snowflake 배포 환경)에는 Docker나 `rsync`가 없는 경우가 많습니다.
* **자동화가 필요하다면**: 앱 내부가 아니라 **CI/CD(GitHub Actions 등)** 또는 **별도 래퍼 스크립트(`Makefile`, `run.sh`)**에서 코드젠 후 Streamlit을 실행하도록 구성합니다.

---

## 5. 저장소 `models/` 폴더의 성격과 관리 주의점

* 저장소의 `models/` 파일들은 `cortexagent-run.yaml` 기반으로 `openapi-generator.sh` 흐름을 거쳐 미리 생성·커밋된 결과물입니다.
* 자동 생성 이후 수동 패치나 보완이 들어갔을 가능성이 있으므로, 스펙 변경 없이 무분별하게 재생성하면 기존 수정사항이 덮어씌워질 수 있습니다.
* 재생성 전후에는 `git status` 및 `git diff models/`로 변경 범위를 반드시 검토하는 것이 안전합니다.
