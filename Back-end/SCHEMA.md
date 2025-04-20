## temps
| Column | Data Type | Constraints | Description |
| ----- | ----- | ----- | ----- |
| id | INT | NOT NULL, AUTO_INCREMENT, PRIMARY KEY |  |
| timestamp | TIMESTAMP | NOT NULL, DEFAULT CURRENT_TIMESTAMP | 로그가 기록된 시간 |
| layer | ENUM('PRESENTATION', 'BUSINESS', 'PERSISTENCE', 'DATABASE') | NOT NULL | 로그가 기록된 계층 |
| log_type | ENUM('REQUEST', 'RESPONSE') | NOT NULL | 로그 유형: 요청(request) 또는 응답(response) |
| correlation_id | VARCHAR(255) | NOT NULL, Indexed | 요청과 응답을 연계하기 위한 고유 식별자 |
| status | VARCHAR(255) | DEFAULT NULL | 응답의 상태 코드 또는 메시지 (필요한 경우) |
| msg | VARCHAR(255) | DEFAULT NULL | 로그 메시지 (상태 설명 등) |
| error | JSON | DEFAULT NULL | 오류 발생 시 에러 정보 (JSON 형식) |
| data | JSON | DEFAULT NULL | 요청 또는 응답에 포함된 데이터 (JSON 형식) |

---


# V1.0.0
- system_logs (시스템 로그)
- translation_logs (번역 서비스 이용 로그)
- email_verifications (이메일 인증)
- email_users (이메일 기반 사용자 계정 대체)