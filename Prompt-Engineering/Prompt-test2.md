## 테스트 계획
- 수행 기간 : ~ 2025.04.30
- 목표 :
    - 프롬프팅 엔지니어링에 따른 번역 품질 향상
    - 번역 모델 경량화 가능성 확인

- OpenAI API 무료 토큰 확보 (조건 : 데이터 공유에 따른)
```
# 2025.04.17 기준
You're eligible for free daily usage on traffic shared with OpenAI through April 30, 2025.

Up to 250 thousand tokens per day across gpt-4.5-preview, gpt-4.1, gpt-4o, o1 and o3
Up to 2.5 million tokens per day across gpt-4.1-mini, gpt-4.1-nano, gpt-4o-mini, o1-mini, o3-mini and o4-mini
Usage beyond these limits, as well as usage for other models, will be billed at standard rates. Some limitations apply
```

## 번역 모델에 따른
| 테스트 날짜 | 번역 모델1 | 번역 모델2 | 프롬프트 버전 | 목표 | 평가 | 링크 |
| --- | --- | --- | --- | --- | --- | --- |
| 2025.04.13 | GPT-4o | GPT-4.1 | 003 | (1) 모델에 따른 번역 성능 평가 | (1) `GPT 4.1` 모델의 경우, 의역으로 번역함. | - |

## 프롬프트에 따른
| 테스트 날짜 | 프롬프트 버전1 | 프롬프트 버전2 | 번역 모델 | 개선 사항 | 평가 | 링크 |
| --- | --- | --- | --- | --- | --- | --- |
| 2025.04.13 | 001 | 002 | GPT-4o-mini | (1) 가독성 향상을 위해 고유명사를 원문 형태로 제공함. (2) 번역 일관성 확보를 위한 퓨샷 프롬프팅 적용. | (1) 번역할 단어와 번역하지 않을 단어를 명확히 구분할 수 있는 기준이 필요함. (2) 번역 일관성이 아직 충분히 확보되지 않음. | - |
| 2025.04.16 | 002 | 003 | GPT-4o-mini | (1) 가독성 향상을 위해 AI 관련 기술용어를 원문 형태로 제공함. | - | [링크](https://drive.google.com/file/d/1vkkYL0FPmcJYqbPDghfC-lms-68QwWmZ/view?usp=sharing) |


## 번역 모델 종류
- DeepL
- GPT-4o
- GPT-4o-mini
- GPT-4.1
- GPT-4.1-mini
- GPT-4.1-nano
- gpt-4.5-preview
- o1
- o3
- o3-mini
- o4-mini