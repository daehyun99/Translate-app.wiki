## app 구조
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
│  ├─logger.py
│  ├─utils.py
│  └─config.py
├─database
│  ├─conn.py
│  └─schema.py
├─prompt
│  ├─[프롬프트1]
│  └─[프롬프트2]
├─routes
│  ├─FileManager.py
│  ├─VideoManager.py
│  ├─TranslateManager.py
│  └─PipeLine.py
├─services
│  ├─videomanage.py
│  ├─filemanage.py
│  ├─translatemanage.py
│  ├─promptmanage.py
│  └─llm_models.py
├─tests
│  └─[테스트 코드 및 테스트용 파일]
├─tmp
│  ├─docs
│  │  ├─[문서1]
│  │  └─[문서2]
│  └─videos
│     ├─[영상1]
│     └─[영상2]
├─docker-compose.yml
├─Dockerfile
├─init.sql
│
├─main.py
├─models.py
├─requirements.txt
└─README.md
```