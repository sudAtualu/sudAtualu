### 안녕하세요 👋

도서관 정보 시스템을 개발·운영하며, **현장 데이터로 AI를 실제 업무에 붙이는 일**을 하고 있습니다.
숭실대학교 AI·SW 융합학과 석사과정에서 머신러닝과 자연어 처리를 공부하고 있습니다.

- 관심 분야: 텍스트 분류, 모델 평가·검증, 사람과 AI가 나눠 맡는 업무 설계
- 일하는 방식: 정확도 숫자보다 **"이 모델을 현장에 어떻게 쓸 수 있는가"** 와 **"그 성능이 진짜 이해에서 나오는가"** 를 먼저 묻습니다.

---

### 📌 프로젝트

#### 📚 [도서 KDC 대분류 자동 추천 모델](https://github.com/sudAtualu/kdc-book-classifier) · [▶ 데모](https://huggingface.co/spaces/sudAtualu/kdc-classifier)
책의 제목·저자·출판사만으로 한국십진분류(KDC) 대분류를 추천하고, 확신이 낮은 책만 사서 검토로 넘기는 보조 모델
- 구립도서관 11곳 소장 목록 34만 행 → 18.7만 종 정제, 도서관 간 분류 일치율(94.1%)을 사람 기준선으로 측정
- 6개 모델 비교에서 글자 n-gram TF-IDF + 선형 SVM이 최고 (Macro-F1 0.645, Top-2 0.872)
- 확신도 80% 기준이면 전체의 29%를 정확도 95.7%로 자동 처리
- `scikit-learn` · 패키지화 · pytest 35개 · GitHub Actions · Gradio 데모

#### 📰 [뉴스 헤드라인 풍자 탐지: 모델은 풍자를 배우는가, 매체 문체를 배우는가](https://github.com/sudAtualu/news-sarcasm-detection)
TF-IDF + 로지스틱 회귀, GloVe + Bi-LSTM, DistilBERT를 같은 조건에서 비교하고, 높은 성능의 원인을 실험으로 검증
- DistilBERT F1 0.909로 가장 높았고, 순위는 McNemar 검정(Holm 보정)으로 확인
- 문체만 남긴 모델도 F1 0.759 → 성능의 상당 부분이 매체 문체에서 나온다는 것을 단어 가림·단서 마스킹 실험으로 보임
- Attention 가중치와 실제 단어 영향의 상관은 0.242 → attention을 설명으로 쓰면 안 된다는 근거
- `TensorFlow/Keras` · `KerasHub` · 로지스틱 회귀·LSTM NumPy 직접 구현 · 통계 검정

<!-- 세 번째 프로젝트(llm-judge-ai-exposure)를 공개하면 여기에 추가
#### 🤖 [LLM 평가자로 직무별 AI 노출도 다시 매기기](https://github.com/sudAtualu/llm-judge-ai-exposure)
-->

---

### 🛠 기술

`Python` `pandas` `scikit-learn` `TensorFlow / Keras` `KerasHub` `Gradio` `pytest` `GitHub Actions` `Google Colab`

