## 테스트 계획
- 수행 기간 : ~ 2025.04.30
- 목표 :
    - 프롬프팅 엔지니어링에 따른 번역 품질 향상
    - 번역 모델 경량화 가능성 확인

- OpenAI API 무료 토큰 확보 (조건 : 데이터 공유에 따른)
```
You're eligible for free daily usage on traffic shared with OpenAI through April 30, 2025.

Up to 250 thousand tokens per day across gpt-4.5-preview, gpt-4.1, gpt-4o and o1
Up to 2.5 million tokens per day across gpt-4.1-mini, gpt-4.1-nano, gpt-4o-mini, o1-mini and o3-mini
Usage beyond these limits, as well as usage for other models, will be billed at standard rates. Some limitations apply. 
```

## 세부 계획
| 일자 | 목표 | 논문 정보 | 프롬프트 버전 | 번역 엔진1 | 번역 엔진2 |
| --- | --- | --- | --- | --- | --- |
| 2024.04 | 프롬프트로 번역 품질 향상 가능성 확인 | Attentions Is All You Need | 002 | DeepL | GPT-4o |
| 2024.04 | LLM 모델에 따른 번역 품질 향상 가능성 확인 | BERT: Pre-training of Deep Bidirectional Transformers for Language Understanding | 002 | GPT-4o | GPT-4.1 |
| 2024.04 | LLM 모델 경량화 및 프롬프트에 따른 번역 품질 향상 가능성 확인 | RoBERTa: A Robustly Optimized BERT Pretraining Approach | 003 | GPT-4.1 | GPT-4.1-mini |
| 2024.04 | LLM 모델 경량화 및 프롬프트에 따른 번역 품질 향상 가능성 확인 | ALBERT: A Lite BERT for Self-supervised Learning of Language Representations | 005 | GPT-4.1-mini | GPT-4.1-nano |
| 2024.04 | 최신 LLM 모델에 따른 번역 품질 향상 가능성 확인 | Improving Language Understanding by Generative Pre-Training | 006 | gpt-4.5-preview | o1 |
- LLaMA