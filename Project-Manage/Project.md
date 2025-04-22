### Translate
- 수행 기간 : 2025.04월 중
- [v1.0.0](https://github.com/daehyun99/Using-AI-Tools-Front/milestone/1)
- MVP

# 가정 & 가설
0. 번역된 논문을 읽으면, 사용자의 학습 효율이 향상될 것이다.
0. 해당 서비스 이용자는 번역된 논문을 얻을 수 있다.
0. 프롬프팅 엔지니어링을 활용해서, 논문 번역 품질을 향상시킬 수 있을 것이다. ([관련 이슈](https://github.com/daehyun99/Using-AI-Tools/issues/18))
0. 사용자로부터 설문을 받아, 수요 및 개선점을 확인할 수 있을 것이다.

# 요구사항 분석 & 기획
## 요구사항 분석
- None

## 기획
- 일일 OpenAI API 무료 사용량 제한(토큰)에 따른, 번역할 수 있는 논문의 갯수(페이지 수) : `확인 필요`
- 메일 일일 전송 한도 : 500회 ([Gmail 전송 한도](https://support.google.com/a/answer/166852?hl=ko))
- ~~메일 계정 당 무료 번역 횟수 제한 : 1회~~
- 기본으로 제공하는 번역 논문 리스트 작성 필요

# 설계
- ![Home](https://raw.githubusercontent.com/wiki/daehyun99/Translate-app/images/Home.jpg)
- ![Email](https://raw.githubusercontent.com/wiki/daehyun99/Translate-app/images/Email.jpg)
- ![Translate](https://raw.githubusercontent.com/wiki/daehyun99/Translate-app/images/Translate.jpg)

# 개발
- 프론트엔드 : 바이브 코딩

# 테스트 및 디버깅
- None

# 배포
- Ngrock

# 유지보수 & 사용자 피드백 반영
- 설문 폼

## Reference
- None