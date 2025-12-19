# 1984STYLE-Social-criticism

시연 영상입니다.
https://youtu.be/IcVIzvL8dTw

1984 스타일 사회 비평글 생성 시스템

[프로젝트 개요]
조지 오웰의 소설 "1984"의 문체와 분위기를 학습하여, 현대 사회 문제를 4개 층위(시스템/개인/심리/철학)의 암울한 사회 비평 텍스트로 자동 생성하는 NLP 시스템입니다.

[주요 기능]
1. 한국어 입력을 다층 NLP기법으로 구조화(keyBERT, spaCy)
2. 1984 원문 5829개 문장을 SetFit으로 층위별 자동 분류(91.8% 신뢰도)
3. 앙상블 Sentence Transformer로 유사 예시 동적 선택
4. Few-shot learning 기반 텍스트 생성 (Google Gemini)
5. Fine-tuned DistilBERT로 스타일 검증
6. spaCy NER 및 Sentence-BERT로 엔티티 일관성 검증
7. 한국어 문학적 번역 
[기술 스택]
- 분류: SetFit (few-shot learning), DistilBERT (fine-tuned)
- 임베딩: Sentence Transformers (앙상블 3개 모델)
- 생성: Google Gemini 2.5 Flash
- 분석: spaCy (NER, 형태소 분석), BERTopic, KeyBERT
- 언어: Python 3.11

[파일 구조]
phase0.py                           - 입력 구조화 및 앵커 생성
phase1.py                           - 1984 원문 층위별 분류 (SetFit)
phase2.py                           - 앙상블 기반 예시 선택
phase3pre.py                        - DistilBERT 스타일 분류기 학습
phase3.py                           - 텍스트 생성 및 스타일 검증
phase4.py                           - 엔티티 일관성 검증
phase5.py                           - 한국어 번역

[테스트 입력 예시]
phase0.py 파일 상단에 USER_INPUT 변수로 예시가 포함되어 있습니다
다른 입력으로 테스트하려면 
1. phase0.py 파일을 열어 USER_INPUT 변수 수정
2. phase0.py부터 순차적으로 재실행

all_classifications.json            - 1984 원문 5,829개 문장 분류 결과
modern_style_sentences_1000.json    - DistilBERT 학습용 네거티브 샘플
training_results.json               - DistilBERT 학습 결과 (99.75% F1)
phase0_structured_input.json        - 구조화된 입력 정보
phase0_common_anchors.json          - 공통 앵커 (엔티티 일관성용)
phase2_selected_examples.json       - 층위별 선택된 Few-shot 예시
phase3_generated_layers.json        - 생성된 영어 텍스트 (검증 결과 포함)
phase3_prompts_used.json            - 생성 시 사용된 프롬프트
phase4_entity_consistency.json      - 엔티티 검증 결과
phase5_korean_output.json           - 최종 한국어 출력

[실행 방법]
1. 필요한 라이브러리 설치:
   pip install setfit sentence-transformers transformers spacy keybert google-generativeai

2. spaCy 한국어 모델 설치:
   python -m spacy download ko_core_news_lg
   python -m spacy download en_core_web_lg

3. API 키 설정:
   - phase0.py, phase3.py, phase4.py, phase5.py 상단의 GOOGLE_API_KEY 입력

4. 순차 실행 (Phase 1은 이미 완료됨):
   python phase0.py    # 입력 구조화
   python phase2.py    # 예시 선택
   python phase3.py    # 텍스트 생성
   python phase4.py    # 엔티티 검증
   python phase5.py    # 한국어 번역

5. 결과 확인:
   phase5_korean_output.json에서 최종 한국어 출력 확인

[주요 성과]
- SetFit 분류 정확도: 91.8% (5,829개 문장)
- DistilBERT 스타일 검증: F1 score 99.75%
- 앙상블 유사도 계산: 3개 모델 가중 평균
- 엔티티 일관성: 층위별 차등 임계값 적용
- 1984 특유의 냉정하고 암울한 톤 재현

[제한사항]
- Google Gemini API 무료 한도 (RPM: 5, RPD: 20)
- 재생성은 각 단계에서 1회로 제한
- 한국어 입력 → 영어 생성 → 한국어 번역 과정

[참고]
- 1984 원문 전체 (Part I, II, III) 사용
- SetFit 학습: 254개 수작업 레이블 데이터
- DistilBERT 학습: 1984 문장 1,000개 + 현대 문장 1,000개
