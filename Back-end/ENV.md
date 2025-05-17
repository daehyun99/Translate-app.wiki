## 환경설정
- [FFmpeg 설치 필요](https://www.ffmpeg.org/download.html)
```sh
# 가상환경 생성
conda create -n translate-app python=3.10

# 가상환경 활성화
conda activate translate-app

# 패키지 설치
pip install -r requirements.txt
```

## .env 생성 및 설정
```py
# "production" or "development"
ENV = "development"

# API keys
DEEPL_AUTH_KEY = ""
OPENAI_API_KEY = ""

# Models
OPENAI_MODEL = "gpt-4o"
whisperAI_MODEL_NAME = "tiny"

# Databases
DB_HOST = db # docker-compose -> db # localhost -> "localhost"
DB_USER = ""
DB_PW = ""
DB_PORT = ""
DB_NAME = ""

# MYSQL_ROOT_PW = ""

# cookie
COOKIES = "" # youtube_cookie

# SMTP 서버 설정
SMTP_SERVER = "smtp.gmail.com"
SMTP_PORT = 587
Email_LOGIN_ID = ""
Email_LOGIN_PW = ""

Email_SENDER = "Using-AI-Tools"

EMAIL_RECEIVER_TEST = ""

SURVEY_FORM_URL = ""
```

### 실행
```sh
uvicorn app.main:app --host 127.0.0.1 --port 8000 --reload
```

- 도커 배포
```sh
docker build -t [Docker 계정]/fastapi-server:latest --load .

docker run -d -p 8000:8000 [Docker 계정]/fastapi-server:latest

# or

docker-compose up --build
```