## 프롬프트 번역 성능 평가
### 정량적 평가
- None

### 정성적 평가
- 사용자 UseCase에 기반한 평가
    - UseCase 확보방법 및 계획 필요
        - [방법1](https://github.com/daehyun99/Using-AI-Tools-Front/wiki/PROJECT-MANAGE(v1.0.0)#%EC%9A%94%EA%B5%AC%EC%82%AC%ED%95%AD-%EB%B6%84%EC%84%9D)
            - 사용자 모집을 위한 홍보방법 및 계획 필요
        - 방법2
    - UseCase 평가방법 및 계획 필요

## 버전 관리
### v0.0.1
- [링크](https://github.com/daehyun99/Using-AI-Tools/blob/main/app/prompt/translate__prompt001.txt)

### v0.0.2
- [링크](https://github.com/daehyun99/Using-AI-Tools/blob/main/app/prompt/translate__prompt002.txt)

| 원문(번역 성능 평가를 위한 샘플) | 이전 버전 번역 결과 | 현재 버전 번역 결과 |
| ----- | ----- | ----- |
| 4 Why Self-Attention | 자기 주의가 필요한 이유 | 4 왜 Self-Attention 인가 |
| 3.2.3 Applications of Attention in our Model | 3.2.3 모델에서 주의의 적용 | 3.2.3 Attention의 우리 모델에서의 응용 |
| 3.4 Embeddings and Softmax | 3.4 임베딩 및 소프트맥스 | 3.4 임베딩과 Softmax |

#### 개선사항
- 가독성 향상을 위한 고유명사를 원문 형태로 제공함.
- 번역 일관성 확보를 위한 퓨샷 프롬프팅 적용.

#### 평가
- 번역할 단어와 번역하지 않을 단어를 명확히 구분할 수 있는 기준이 필요함.
- 번역 일관성이 아직 충분히 확보되지 않음.

### Reference
- [프롬프트 버전 관리와 테스트 방법](https://github.com/lim-hyo-jeong/Wanted-Pre-Onboarding-AI-2407/blob/main/w2-2/%5B240714%5D%20w2-2%20%ED%94%84%EB%A1%AC%ED%94%84%ED%8A%B8%20%EB%B2%84%EC%A0%84%20%EA%B4%80%EB%A6%AC%EC%99%80%20%ED%85%8C%EC%8A%A4%ED%8A%B8%20%EB%B0%A9%EB%B2%95.pdf)
- [프롬프트와 구분 기호](https://www.linkedin.com/posts/activity-7306986347863449600-nKhJ?utm_source=share&utm_medium=member_desktop&rcm=ACoAAFPm2pgBrBa9HZfiA5ouyT2loc_Kl0OrA7Y)
- [프롬프트 & 프롬프트 엔지니어링 FAQs](https://www.linkedin.com/posts/activity-7266034388964913152-8uUX?utm_source=share&utm_medium=member_desktop&rcm=ACoAAFPm2pgBrBa9HZfiA5ouyT2loc_Kl0OrA7Y)