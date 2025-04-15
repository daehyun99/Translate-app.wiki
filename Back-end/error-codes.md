- 규칙
> [HTTP 상태 코드][서비스 코드][세부 오류 코드]
- 예시
> 5001001 → 500 (SERVER_ERROR) + 1 (LLM) + 001 (Unknown Error)

### HTTP 상태 코드 목록
| 코드 | HTTP |
| ----- | ---------- |
| 499 | TEMP_ERROR (개발용)|
| 200 | SUCCESS |
| 400 | CLIENT_ERROR |
| 500 | SERVER_ERROR |

### 서비스 코드 목록 (수정 필요)
| 코드 | 서비스 |
| ----- | ---------- |
| 0 | DEFAULT (개발용)|
| 1 | LLM |
| 2 | Database |
| 3 | Video |
| 4 | FILE |

### 세부 오류 코드 목록 (수정 필요)
| 코드 | 설명 |
| ----- | ---------- |
| 001 | 일반적인 오류 (Unknown Error) |
| 002 | 요청한 리소스를 찾을 수 없음 (Not Found) |
| 003 | 요청 데이터가 유효하지 않음 (Invalid Data) |
| 004 | 권한 없음 (Permission Denied) |
| 005 | 인증 실패 (Authentication Failed) |
| 006 | 시간 초과 (Timeout) |
| 007 | 지원되지 않는 형식 (Unsupported Format) |
| 008 | 서비스 사용 제한 (Rate Limit Exceeded) |
| 009 | 내부 시스템 오류 (Internal System Error) |


