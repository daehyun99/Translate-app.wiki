# V1.0.0 (수정 중)
```mermaid
erDiagram
    USERS {
        INT        id             "ID (AUTO_INCREMENT)"
        VARCHAR    uuid           PK "고유 ID"
        VARCHAR    email          "이메일"
        VARCHAR    password_hash  "비밀번호 해시"
        BOOLEAN    service_enabled "서비스 이용 가능 여부"
        TIMESTAMP  created_at     "가입 일시"
    }

    SURVEY_SUBMISSIONS {
        INT       id            "ID (AUTO_INCREMENT)"
        VARCHAR   uuid          FK "고유 ID"
        DATETIME  submitted_at  "응시 시각"
        JSON      payload       "설문 데이터"
    }

    SERVICE_USAGE {
        INT       id               "ID (AUTO_INCREMENT)"
        VARCHAR   uuid             FK "고유 ID"
        VARCHAR   correlation_id   "요청과 응답을 연계하기 위한 고유 식별자 (Indexed)"
        DATETIME  used_at          "이용 시각"
    }

    SYSTEM_LOGS { 
        INT        id               "ID (AUTO_INCREMENT)"
        TIMESTAMP  timestamp        "로그가 기록된 시간"
        ENUM       layer            "PRESENTATION/BUSINESS/PERSISTENCE/DATABASE (로그가 기록된 계층)"
        ENUM       log_type         "REQUEST/RESPONSE (요청 또는 응답 구분)"
        VARCHAR    correlation_id   FK "요청과 응답을 연계하기 위한 고유 식별자 (Indexed)"
        VARCHAR    status           "응답의 상태 코드 또는 메시지 (nullable)"
        VARCHAR    msg              "로그 메시지 (nullable)"
        JSON       error            "오류 발생 시 에러 정보 (nullable, JSON 형식)"
        JSON       data             "요청 또는 응답 데이터 (nullable, JSON 형식)"
    }

    SERVICE_USAGE ||--o{ SYSTEM_LOGS        : "has"
    USERS ||--o{ SURVEY_SUBMISSIONS : "has"
    USERS ||--o{ SERVICE_USAGE      : "has"
```