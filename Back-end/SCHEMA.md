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

## email_info (이메일 정보)
```sql
CREATE TABLE email_info (
  id INT AUTO_INCREMENT PRIMARY KEY,
  email VARCHAR(255) NOT NULL UNIQUE,
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
```

| Column | Data Type | Constraints | Description |
| ----- | ----- | ----- | ----- |
id | INT | NOT NULL, AUTO_INCREMENT, PRIMARY KEY | 이메일 고유 ID
email | VARCHAR(255) | NOT NULL, UNIQUE | 사용자 이메일
created_at | TIMESTAMP | DEFAULT CURRENT_TIMESTAMP | 생성일

## email_verification (이메일 인증)
```sql
CREATE TABLE email_verification (
  id INT AUTO_INCREMENT PRIMARY KEY,
  email_id INT NOT NULL,
  verification_code CHAR(6) NOT NULL,
  verified BOOLEAN DEFAULT FALSE,
  requested_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  FOREIGN KEY (email_id) REFERENCES email_info(id) ON DELETE CASCADE
);

```

| Column | Data Type | Constraints | Description |
| ----- | ----- | ----- | ----- |
id | INT | NOT NULL, AUTO_INCREMENT, PRIMARY KEY | 인증 시도 고유 ID
email_id | INT | NOT NULL, FOREIGN KEY REFERENCES email_info(id) ON DELETE CASCADE | 참조 이메일 ID
verification_code | CHAR(6) | NOT NULL | 인증 코드
verified | BOOLEAN | DEFAULT FALSE | 인증 성공 여부
requested_at | TIMESTAMP | DEFAULT CURRENT_TIMESTAMP | 인증 요청 시간

## service_usage (번역 서비스 이용 로그)
```sql
CREATE TABLE service_usage (
  id INT AUTO_INCREMENT PRIMARY KEY,
  email_id INT NOT NULL,
  used_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  FOREIGN KEY (email_id) REFERENCES email_info(id) ON DELETE CASCADE
);

```

| Column | Data Type | Constraints | Description |
| ----- | ----- | ----- | ----- |
id | INT | NOT NULL, AUTO_INCREMENT, PRIMARY KEY | 서비스 이용 기록 ID
email_id | INT | NOT NULL, FOREIGN KEY REFERENCES email_info(id) ON DELETE CASCADE | 참조 이메일 ID
used_at | TIMESTAMP | DEFAULT CURRENT_TIMESTAMP | 이용 시간

## email_service_quota (이메일 서비스 용량)
```sql
CREATE TABLE email_service_quota (
  id INT AUTO_INCREMENT PRIMARY KEY,
  email_id INT NOT NULL,
  service_name VARCHAR(50) NOT NULL,
  remaining_uses INT DEFAULT 3,
  UNIQUE (email_id, service_name),
  FOREIGN KEY (email_id) REFERENCES email_info(id) ON DELETE CASCADE
);

```

| Column | Data Type | Constraints | Description |
| ----- | ----- | ----- | ----- |
id | INT | NOT NULL, AUTO_INCREMENT, PRIMARY KEY | 이메일 서비스 용량 고유 ID
email_id | INT | NOT NULL, FOREIGN KEY REFERENCES email_info(id) ON DELETE CASCADE | 참조 이메일 ID
service_name | VARCHAR(50) | NOT NULL, UNIQUE(email_id, service_name) | 서비스 이름
remaining_uses | INT | DEFAULT 3 | 남은 이용 가능 횟수