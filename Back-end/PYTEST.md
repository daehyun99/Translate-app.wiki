## 실행 코드
```sh
pytest tests/ --cov=. -s

# or

pytest tests/ --cov=. --cov-report=term-missing -s
```

## 테스트 로드맵
### 통합 테스트 (FastAPI Endpoint) ([v0.6.0](https://github.com/daehyun99/Using-AI-Tools/milestone/10))
- test_integration_speech2text.py
```sh
set RUN_INTEGRATION=true && pytest tests/test_integration_speech2text.py -s --cov=app --cov-report=term-missing
```
- test_integration_translate.py
```sh
set RUN_INTEGRATION=true && pytest tests/test_integration_translate.py -s --cov=app --cov-report=term-missing
```

### 기능 단위 테스트 ([temp-mileston (pytest)](https://github.com/daehyun99/Using-AI-Tools/milestone/13))
- Speech2Text
    ```py
    Todo
    1. download_video 실패
        - 클라이언트
            - 잘못된 형식의 URL, 존재하지 않는 URL
            - 삭제된 영상, 비공개 영상
        - 서버
            - 네트워크 문제
            - 디스크 용량 부족
            - yt_dlp, ffmpeg

    2. rename_video 실패
        - 클라이언트
            - None
        - 서버
            - None

    3. transcribe 실패
        - 클라이언트
            - None
        - 서버
            - None

    4. delete_video 실패
        - 클라이언트
            - None
        - 서버
            - None

    5. delete_file 실패
        - 클라이언트
            - None
        - 서버
            - None

    ```
- Translate
    ```py
    Todo
    1. upload_file 실패
        - 클라이언트
            - None
        - 서버
            - None

    2. translate_ 실패
        - 클라이언트
            - None
        - 서버
            - None
        
    3. delete_file 실패
        - 클라이언트
            - None
        - 서버
            - None

    ```

### 성능 테스트 ([None]())
- None

## 주의할 점
1. 파일 이름은 `test_*.py` 또는 `*_test.py` 형식이어야 함
2. 테스트 함수는 반드시 `def test_*():` 형태여야 `pytest`가 인식함

## Reference
- [PyTest: 테스팅 프레임워크](https://wikidocs.net/226791)
- [FastAPI 테스트 코드 작성하기. (프로가 되는 길)](https://youtu.be/_ddFPkV5NYA?si=e59tzh7ktfNLIKrv)
- [Jonghyun Park: 파이썬에서 편하게 테스트 케이스 작성하기: pytest, Travis CI, 그리고 도커](https://youtu.be/rxCjxX4tT1E?si=FX6dvLbv4xOTPm3i)