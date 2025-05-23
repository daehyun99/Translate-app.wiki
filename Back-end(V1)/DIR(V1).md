| 계층 | 디렉토리 위치 | 설명 |
| ----- | ----- | ----- |
| **Presentation** | `app/api/` | FastAPI 라우터, 사용자 요청/응답 | 
| **Business** (Service) | `app/service/` | 비즈니스 로직 |
| **Business** (Domain) | `app/domain/` | 도메인 로직 |
| **Persistence**, **Database** | `app/infrastructure/` | DB 연결, 세션 설정 |
| - | `app/core/`, `app/common/` | 공통 |
| - | `app/tmp/` | 임시 파일 |
| - | `tests/` | 테스트 코드 |


## app 구조
```py
app/
├─api/
│ ├─routes/ # Presentation
│ │ └─v1/
│ │   ├─auth.py
│ │   └─translate.py
│ └─deps.py # 의존성 주입
├─service/ # Business
├─domain/ # Business
├─infrastructure/ # Persistence, Database
│ ├─db/
│ │ ├─conn.py # session.py
│ │ ├─crud.py
│ │ ├─schema.py
│ └─logging.py
├─core/
│ ├─config.py
│ ├─lifespan.py
│ ├─request.py
│ ├─response.py
│ ├─status.py
│ ├─exceptions.py
│ └─prompts/
│   └─[시스템 프롬프트]
├─common/ # 유틸성 함수
│ ├─const.py
│ ├─masking.py
│ ├─generator.py 
│ ├─validator.py 
└─tmp/
  ├─docs/
  │ └─[문서]
  └─videos/
    └─[영상]
tests/
└─[테스트 코드 및 테스트용 파일]
main.py
models.py


core - config, const, security
   logging - request, response
   exception




├─database
│  ├─conn.py
│  ├─crud.py
│  └─schema.py
├─prompt
│  ├─[프롬프트1]
│  └─[프롬프트2]
├─routes

│  ├─EmailManager.py
│  ├─FileManager.py

├─services
│  ├─emailmanage.py
│  ├─filemanage.py
│  ├─translatemanage.py
│  └─promptmanage.py
├─tests

├─tmp
│  ├─docs
│  │  ├─[문서1]
│  │  └─[문서2]
│  └─videos
│     ├─[영상1]
│     └─[영상2]
├─
├─
├─
│
├─main.py
├─models.py
├─requirements.txt
└─README.md
docker-compose.yml
Dockerfile
init.sql
pytest.ini
.env
.gitignore
.github
└─workflows
   └─test.yml
```

```
app
├─api
│  ├─exceptions.py
│  ├─request.py
│  └─response.py
├─common
│  ├─status.py
│  ├─const.py
│  ├─lifespan.py
│  ├─utils.py
│  └─config.py
├─database
│  ├─conn.py
│  ├─crud.py
│  └─schema.py
├─prompt
│  ├─[프롬프트1]
│  └─[프롬프트2]
├─routes
│  ├─Auth.py
│  ├─EmailManager.py
│  ├─FileManager.py
│  └─TranslateManager.py
├─services
│  ├─emailmanage.py
│  ├─filemanage.py
│  ├─translatemanage.py
│  └─promptmanage.py
├─tests
│  └─[테스트 코드 및 테스트용 파일]
├─tmp
│  ├─docs
│  │  ├─[문서1]
│  │  └─[문서2]
│  └─videos
│     ├─[영상1]
│     └─[영상2]
├─
├─
├─
│
├─main.py
├─models.py
├─requirements.txt
└─README.md
docker-compose.yml
Dockerfile
init.sql
pytest.ini
.env
.gitignore
.github
└─workflows
   └─test.yml
```