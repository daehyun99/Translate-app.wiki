- Presentation - Business(service, domain) - Persistence - Database
- `api/` : Presentation
- `service/` : Business(service)
- `domain/` : Business(domain)
- `infrastructure/` : Persistence, Database

## app 구조
```py
app
├─api/
│  ├─routes/ # 엔드포인트
│  │  └─v1/
│  │     ├─auth.py
│  │     └─translate.py
│  └─deps.py # 의존성 주입
├─service/
├─domain/
└─infrastructure/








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

│  ├─EmailManager.py
│  ├─FileManager.py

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