(수정 중) [관련 이슈](https://github.com/daehyun99/Using-AI-Tools-Back/issues/67)
---
## 객체 목록
### User
- 책임 : 사용자 정보(최상위 객체)
	### Auth
	- 책임 : 사용자 인증 로직
	### Register
	- 책임 : 신규 사용자 등록
### Paper
- 책임 : 번역 (최상위 객체)
	### File
	- 책임 : 파일(.pdf, .docx) 관리 
	### Translate
	- 책임 : 파일 번역 로직
### Email
- 책임 : 이메일 (최상위 객체)
	### Forms
	- 책임 : 이메일 전송 폼 관리
	### Smtp
	- 책임 : 이메일 실제 전송 로직
### Logger
- 책임 : 로그 기록 (최상위 객체)
	### ErrorCode
	- 책임 : 에러 코드 정보 관리
	### Logging
	- 책임 : 로깅 로직


---

## User
- 책임 : 사용자 정보(최상위 객체)
    | 객체 | 계층 | 책임 | 속성 | 메서드 |
    | --- | --- | --- | --- | --- |
    | User | Domain | `도메인 로직` | `id`, `pw`, `email`, `service_enabled` | `register()`, `auth()` |
    | UserService| Application | `사용자 등록` | `User`, `UserRepository`, `EmailService`, `AuthService`, `validator`, `generator` | `register_user()` |
    | UserRepository | Persistence | `Database 접근`, `CRUD`, `DAO` | --- | `create_user(user)`, `read_user_by_email(user)`, `read_user_by_uuid(user)`, `update_user(user)` |
    | validator | `None(common/)` | `사용자 이메일 검증` | --- | `is_valid_email()` |
    | generator | `None(common/)` | `사용자 ID, PW 발급` | --- | `generate_id()`, `generate_pw()` |

	## Auth
	- 책임 : 사용자 인증 로직
        | 객체 | 계층 | 책임 | 속성 | 메서드 |
        | --- | --- | --- | --- | --- |
        | Auth | Domain | `도메인 로직` | --- | --- |
        | AuthService | Application | `사용자 인증 로직` | --- | `auth_user()` |
	## Register
	- 책임 : 신규 사용자 등록

---

## Paper
- 책임 : 번역 (최상위 객체)
    | 객체 | 계층 | 책임 | 속성 | 메서드 |
    | --- | --- | --- | --- | --- |
    | Paper | Domain | `도메인 로직` | `engine` | `translate()` |
    | TranslateService | Application | `번역 서비스 로직`, `번역본 이메일 전송`, `파일 관리` | `Paper`, `TranslateRepository`, `FileService`, `EmailService`, `prompt` | `translate_paper()` |
    | TranslateRepository | Persistence | `Database 접근`, `CRUD`, `DAO` | --- | `create_service_usage()` |
    | prompt | `None(common/)` | `번역 프롬프트 로드` | --- | `load_prompt_path()` |

	## File
	- 책임 : 파일(.pdf, .docx) 관리 
        | 객체 | 계층 | 책임 | 속성 | 메서드 |
        | --- | --- | --- | --- | --- |
        | File | Domain | `도메인 로직` | `title(name)`, `path` | --- |
        | FileService | Application | `파일 관리 로직` | --- | `upload_file()`, `delete_file()` |
	## Translate
	- 책임 : 파일 번역 로직
---
## Email
- 책임 : 이메일 (최상위 객체)
    | 객체 | 계층 | 책임 | 속성 | 메서드 |
    | --- | --- | --- | --- | --- |
    | Email | Domain | `도메인 로직` | `subject`, `body`, `attachment` | --- |
    | EmailService | Application | `이메일 전송 로직` | `Email`, `EmailRepository`, `FileService`, `smtp`, `attachment` | `send_email()` |
    | EmailRepository | Persistence | `Database 접근`, `CRUD` | --- | --- |
    | smtp | `None(common/)`| `SMTP 서버` | `sender`, `receiver`, `smtp_server`, `smtp_port`, `login_id`, `login_pw`, `survey_form_url` | `starttls()`, `login()`, `send_message()` |
    | attachment | `None(common/)` | `첨부 파일` | --- | `attach()` |
	## Forms
	- 책임 : 이메일 전송 폼 관리
	## Smtp
	- 책임 : 이메일 실제 전송 로직
        | 객체 | 계층 | 책임 | 속성 | 메서드 |
        | --- | --- | --- | --- | --- |
        | Smtp | Domain | `도메인 로직` | `sender(host)`, `receiver`, `smtp_server`, `smtp_port`, `login_id`, `login_pw` | --- |
        | SmtpService | Application | `SMTP` | `Smtp`, `SmtpRepository` | --- |
        | SmtpRepository | Persistence | `Database 접근`, `CRUD` | --- | --- |
        | form | `None(common/)` | `메일 템플릿 양식` | `subject`, `body`, `attachment`, `survey_form_url` | --- |

---
## Logger
- 책임 : 로그 기록 (최상위 객체)
    | 객체 | 계층 | 책임 | 속성 | 메서드 |
    | --- | --- | --- | --- | --- |
    | Logger | Domain | `도메인 로직` | `layer`, `log_type`, `status`, `msg`, `error`, `data` | --- |
    | LoggerService | Application | `로깅 로직` | `Logger`, `LoggerRepository`, `ErrorCodeService` | `logging()` |
    | LoggerRepository | Persistence | `Database 접근`, `CRUD` | --- | `request()`, `response()`, `fail()`, `error()` |
	## ErrorCode
	- 책임 : 에러 코드 정보 관리
        | 객체 | 계층 | 책임 | 속성 | 메서드 |
        | --- | --- | --- | --- | --- |
        | ErrorCode | Domain | `도메인 로직` | `StatusCode`, `Service`, `DetailCode` | --- |
        | ErrorCodeService | Application | --- | --- | --- |
	## Logging
	- 책임 : 로깅 로직


