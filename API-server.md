# API Server
- **main.py**
  - **기능**: FastAPI를 사용하여 다양한 API 요청에 대해 응답하는 서버입니다. MongoDB에 연결하여 데이터를 처리합니다.
  - **Features**: A server that responds to various API requests using FastAPI. Connects to MongoDB to process data.
  - **API Endpoints**:
    - **Root (`/`)**: Returns a simple message indicating that the server is running.
    - **Top 5 News (`/news/{team_id}`)**: Returns the top 5 recent news articles for a specific team ID.
    - **Top 3 Positive News (`/news/positive/{team_id}`)**: Returns the top 3 positive news articles with sentiment scores above 0.6 for a specific team ID.
    - **Top 3 Negative News (`/news/negative/{team_id}`)**: Returns the top 3 negative news articles with sentiment scores below -0.6 for a specific team ID.
    - **SNS Data (`/sns/{team_id}`)**: Returns SNS data for a specific team ID.
  - **기술 / Technologies**: FastAPI, Python, MongoDB

# FastAPI

FastAPI는 Python을 기반으로 한 현대적인 웹 프레임워크로, 빠르고 효율적인 웹 API를 구축하는 데 중점을 두고 있습니다. 이 프레임워크는 성능, 사용의 용이성, 보안 및 표준 준수를 중요시하며, 다양한 기능을 제공합니다.

## 주요 특징

1. **고성능**:
   FastAPI는 Starlette와 Pydantic을 기반으로 구축되어 높은 성능을 자랑합니다. ASGI(Asynchronous Server Gateway Interface)를 사용하여 비동기 기능을 제공하며, 이는 처리 속도를 크게 향상시킵니다.

2. **간편한 사용성**:
   FastAPI는 사용자가 신속하게 API를 구축할 수 있도록 직관적이고 간결한 코드 작성을 지원합니다. Python의 타입 힌팅(type hinting)을 적극 활용하여 코드의 가독성과 유지보수성을 높입니다.

3. **자동 문서화**:
   FastAPI는 OpenAPI와 JSON Schema를 기반으로 API 문서를 자동으로 생성합니다. 이를 통해 개발자는 Swagger UI와 Redoc을 통해 손쉽게 API를 테스트하고 문서화할 수 있습니다.

4. **데이터 검증**:
   Pydantic을 사용하여 입력 데이터의 유효성을 검사하고, 데이터 모델을 정의할 수 있습니다. 이를 통해 데이터의 무결성을 보장하고, 버그를 사전에 방지할 수 있습니다.

5. **보안**:
   FastAPI는 OAuth2, JWT(Json Web Token) 등을 포함한 다양한 인증 및 권한 부여 메커니즘을 지원합니다. 이를 통해 안전한 API를 구축할 수 있습니다.

## 주요 구성 요소

- **Starlette**: ASGI 기반의 가볍고 빠른 웹 프레임워크로, FastAPI의 핵심 기능을 제공합니다.
- **Pydantic**: 데이터 유효성 검사 및 설정 관리를 위한 라이브러리로, 데이터 모델을 정의하고 검증하는 데 사용됩니다.

## 기본 사용 예제

다음은 FastAPI를 사용하여 간단한 API를 만드는 예제입니다.

```python
from fastapi import FastAPI

app = FastAPI()

@app.get("/")
def read_root():
    return {"Hello": "World"}

@app.get("/items/{item_id}")
def read_item(item_id: int, q: str = None):
    return {"item_id": item_id, "q": q}
```

이 예제는 FastAPI 애플리케이션을 생성하고 두 개의 엔드포인트를 정의합니다. `/` 엔드포인트는 "Hello World" 메시지를 반환하며, `/items/{item_id}` 엔드포인트는 경로 매개변수와 쿼리 매개변수를 처리하여 JSON 응답을 반환합니다.

## 설치 및 실행

FastAPI를 설치하려면 다음 명령어를 사용합니다.

```bash
pip install fastapi
pip install "uvicorn[standard]"
```

애플리케이션을 실행하려면 uvicorn을 사용합니다.

```bash
uvicorn main:app --reload
```

여기서 `main`은 FastAPI 애플리케이션이 정의된 Python 파일의 이름이며, `app`은 FastAPI 인스턴스입니다. `--reload` 옵션은 코드 변경 시 자동으로 서버를 재시작하도록 합니다.
