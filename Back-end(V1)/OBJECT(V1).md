(수정 중) [관련 이슈](https://github.com/daehyun99/Using-AI-Tools-Back/issues/67)
---
## 객체 전체 목록
| User | Domain | `User 정보 관리`, <br>`User 상태 변경` | `id: str`, <br>`pw: str`, <br>`email: str`, <br>`service_enabled: bool` | `is_service_enabled(id: User.id)` |
| UserService| Application | `고수준 UseCase 조율 및 관리(회원가입 전체 로직)` | `User`, <br>`Validator`, <br>`ValidatorService`, `RegisterService`, `EmailService` | `sign_up(email: User.email)` |
| UserRepository | Persistence | `User 객체의 영속성 관리`, <br>`Database 추상화`, <br>`DAO`, <br>`CRUD` | `User` | `create_user(user: User)`, <br>`read_user(user: User)`, <br>`update_user(user: User)`, <br>`delete_user(user: User)` |
| Validator | `None(common/)` | `사용자 입력 형식 검증` | `User` | `is_valid_email(email: User.email)` |
| ValidatorService | Application | `사용자 입력 중복 검증` | `UserRepository` | `is_unique_email(email: User.email)` |
| Auth |
| Register |

--- 

### User
- 책임 : 사용자 정보(최상위 객체)
### Auth
- 책임 : 사용자 인증 로직
### Register
- 책임 : 사용자 등록 로직
### Paper
- 책임 : 논문 정보 (최상위 객체)
### File
- 책임 : 논문 파일(.pdf, .docx) 관리 
### Translate
- 책임 : 논문 번역 로직
### Email
- 책임 : 이메일 정보 (최상위 객체)
### Forms
- 책임 : 이메일 전송 폼 관리
### Smtp
- 책임 : 이메일 전송 로직
### Logger
- 책임 : 로그 정보 (최상위 객체)
### Status
- 책임 : 상태 정보 관리
### Record
- 책임 : 로그 기록 로직

---
## User
- 책임 : 사용자 정보
    | 객체 | 계층 | 책임 | 속성 | 메서드 |
    | --- | --- | --- | --- | --- |
    | User | Domain | `도메인 로직` | `id: str`, `pw: str`, `email: str`, `service_enabled: bool` | `is_service_enabled()` |
    | UserService| Application | `회원가입 비즈니스 로직` | `UserRepository`, `RegisterService`, `AuthService`, `EmailService` | `sign_up()` |
    | UserRepository | Persistence | `User 관련 DAO` | `user: User` | `create_user()`, `read_user()`, `update_user(user: User)`, `delete_user()` |


---

# ❌
## User
- 책임 : 사용자 정보(최상위 객체)
    | 객체 | 계층 | 책임 | 속성 | 메서드 |
    | --- | --- | --- | --- | --- |
    | User | Domain | `도메인 로직` | `id`, `pw`, `email`, `service_enabled` | --- |
    | UserService| Application | `사용자 등록` | `User`, `UserRepository`, `RegisterService`, `AuthService` | `register(email)`, `auth(uuid, pw)`, `service()` |
    | UserRepository | Persistence | `Database 접근`, `CRUD`, `DAO` | `User` | `create()`, `read()`, `update()`, `delete()` |

	## Auth
	- 책임 : 사용자 인증 로직 (User 하위 객체)
        | 객체 | 계층 | 책임 | 속성 | 메서드 |
        | --- | --- | --- | --- | --- |
        | Auth | Domain | `도메인 로직` | `uuid`, `pw` | --- |
        | AuthService | Application | `사용자 인증 로직` | `Auth`, `AuthRepository` | `auth_user(uuid, pw)` |
        | AuthRepository | Persistence | `Database 접근`, `CRUD`, `DAO` | `Auth` | `read_user(uuid)` |

	## Register
	- 책임 : 사용자 등록 로직 (User 하위 객체)
        | 객체 | 계층 | 책임 | 속성 | 메서드 |
        | --- | --- | --- | --- | --- |
        | Register | Domain | `도메인 로직` | `email` | --- |        
        | RegisterService | Application | `사용자 등록 로직` | `Register`, `RegisterRepository`, `Validator`, `Generator` | `register_user()` |
        | RegisterRepository | Persistence | `Database 접근`, `CRUD`, `DAO` | `Register` | `create_user()`, `read_user(email)`, `update_user()`, `delete_user()` |
        | Validator | `None(common/)` | `사용자 이메일 검증` | `Register` | `is_valid_email()`, `is_unique_email()` |
        | Generator | `None(common/)` | `사용자 ID, PW 발급` | `Register` | `generate_id()`, `generate_pw()` |
        | Security | `None(core/)` | `pw 해쉬처리` | --- | `hashed()` |


---

## Paper
- 책임 : 논문 정보 (최상위 객체)
    | 객체 | 계층 | 책임 | 속성 | 메서드 |
    | --- | --- | --- | --- | --- |
    | Paper | Domain | `도메인 로직` | --- | --- |
    | PaperService | Application | `번역 서비스 로직`, `번역본 이메일 전송`, `파일 관리` | `Paper`, `PaperRepository`, `FileService`, `TranslateService` | `translate()` |
    | PaperRepository | Persistence | `Database 접근`, `CRUD`, `DAO` | --- | --- |

	## File
	- 책임 : 논문 파일(.pdf, .docx) 관리 (Paper 하위 객체)
        | 객체 | 계층 | 책임 | 속성 | 메서드 |
        | --- | --- | --- | --- | --- |
        | File | Domain | `도메인 로직` | `title(name)`, `path` | --- |
        | FileService | Application | `파일 관리 로직` | `File` | `upload_file()`, `delete_file()` |
	## Translate
	- 책임 : 논문 번역 로직 (Paper 하위 객체)
        | 객체 | 계층 | 책임 | 속성 | 메서드 |
        | --- | --- | --- | --- | --- |
        | Translate | Domain | `도메인 로직` | `engine`, `prompt_version` | --- |
        | TranslateService | Application | `번역 로직` | `Translate`, `TranslateRepository`, `Prompt` | `translate_paper()` |
        | TranslateRepository | Persistence | `Database 접근`, `CRUD`, `DAO` | `Translate` | `create_service_usage()` |
        | Prompt | `None(common/)` | `번역 프롬프트 로드` | `Translate` | `load_prompt_path()` |
---
## Email
- 책임 : 이메일 정보 (최상위 객체)
    | 객체 | 계층 | 책임 | 속성 | 메서드 |
    | --- | --- | --- | --- | --- |
    | Email | Domain | `도메인 로직` | `subject`, `body`, `attachment` | --- |
    | EmailService | Application | `이메일 전송 로직` | `Email`, `EmailRepository`, `FormService`, `SmtpService` | `send_email()` |
    | EmailRepository | Persistence | `Database 접근`, `CRUD` | --- | --- |

	## Form
	- 책임 : 이메일 전송 폼 관리 (Email 하위 객체)
        | 객체 | 계층 | 책임 | 속성 | 메서드 |
        | --- | --- | --- | --- | --- |
        | Form | Domain | `메일 템플릿 양식` | `subject`, `body`, `attachment`, `survey_form_url` | --- |
        | FormService | Application | --- | `Form` | `create_id_pw_form()`, `create_translate_form()` |
	## Smtp
	- 책임 : 이메일 전송 로직 (Email 하위 객체)
        | 객체 | 계층 | 책임 | 속성 | 메서드 |
        | --- | --- | --- | --- | --- |
        | Smtp | Domain | `도메인 로직` | `sender(host)`, `receiver`, `smtp_server`, `smtp_port`, `login_id`, `login_pw` | --- |
        | SmtpService | Application | `SMTP` | `Smtp`, `SmtpRepository`, `Attachment` | `setting_smtp()` |
        | SmtpRepository | Persistence | `Database 접근`, `CRUD` | --- | --- |
        | Attachment | `None(common/)` | `첨부 파일` | --- | --- |

---
## Logger
- 책임 : 로그 정보 (최상위 객체)
    | 객체 | 계층 | 책임 | 속성 | 메서드 |
    | --- | --- | --- | --- | --- |
    | Logger | Domain | `도메인 로직` | `layer`, `log_type`, `status`, `msg`, `error`, `data` | --- |
    | LoggerService | Application | `로깅 로직` | `Logger`, `LoggerRepository`, `StatusService` , `RecordService`| `record()` |
    | LoggerRepository | Persistence | `Database 접근`, `CRUD` | --- | `request()`, `response()`, `fail()`, `error()` |
	## Status
	- 책임 : 상태 정보 관리 (Logger 하위 객체)
        | 객체 | 계층 | 책임 | 속성 | 메서드 |
        | --- | --- | --- | --- | --- |
        | Status | Domain | `도메인 로직` | `StatusCode`, `Service`, `DetailCode` | --- |
        | StatusService | Application | --- | `Status`, `Request`, `Response`, `Exception` | `create_status()` |
        | Request | `None(core/)` | --- | `Status` | --- |
        | Response | `None(core/)` | --- | `Status` | --- |
        | Exception | `None(core/)` | --- | `Status` | --- |
	## Record
	- 책임 : 로그 기록 로직 (Logger 하위 객체)
        | 객체 | 계층 | 책임 | 속성 | 메서드 |
        | --- | --- | --- | --- | --- |
        | Record | Domain | `도메인 로직` | --- | --- |
        | RecordService | Application | --- | --- | `record_request()`, `record_response()` |
        | Masking | `None(common/)` | `로그 마스킹 처리` | --- | `masking()` |
