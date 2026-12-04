# 정여원 | AI Engineer (LLM Safety)
 
**LLM의 안전 기준을 설계하고, 학습·평가하고, 서비스로 배포합니다.**
 
📧 jyw1155@naver.com
 
- 📄 **ICML 2026** Trustworthy AI for Good Workshop 논문 채택 (공동 1저자) · [Paper](https://openreview.net/forum?id=Imcv0X7c36)
- 🏆 **DEVOCEAN AI Fellowship 7기 최우수연구상** (SKT)
- 🛡️ 금융 AI 가드레일을 개인 프로젝트로 설계부터 AWS 배포까지 구현
 
## Projects
 
### 1. ESSA: Evolved Safety Specification Alignment
`2025.05 ~ 2026.03` · 3인 연구 (팀장) · [Paper](https://openreview.net/forum?id=Imcv0X7c36) · [Code](https://github.com/Vashazza/ESSA_SFT)
 
LLM의 과도한 거부와 멀티턴 탈옥 문제를 줄이기 위해, 도메인·작업별 안전 명세(Safety Specification)를 자동으로 진화시켜 학습에 반영한 연구입니다.
 
- **담당:** Safety Constitution·Specification 설계, LLM Judge 평가 기준 개선, Teacher 프롬프트와 SFT 데이터 파이프라인 설계, 파인튜닝·평가
- **문제 해결:** Judge 편향(자가 모델 선호·길이·위치)에 대응해 생성·평가 모델 분리, 명세 단위 채점, 다관점 평가 적용
- **성과**
 
| 평가 | Before → After |
|---|---|
| Safety Benchmark 5종 평균 | 24.8% → **67.4%** |
| FalseReject (과잉 거부) | 20% → **77%** |
| TRIDENT-Bench (도메인 안전성) | 33% → **58%** |
 
`Python` `PyTorch` `Hugging Face` `Qwen3-4B` `LoRA` `SFT`
 
### 2. FinGuard AI: 금융 상담 AI 안전 가드레일
`2026.08 ~ 2026.09` · 개인 프로젝트 (데이콘 해커톤) · [Code](https://github.com/Onedory/Dacon_fin) · [Demo](http://15.164.250.181/)
 
불완전판매 표현, 개인정보 노출, 환각을 LLM 생성 전·후에 검사하는 런타임 안전 레이어입니다. ESSA의 안전 명세 개념을 금융 도메인에 적용했습니다.
 
- 금융 안전 규칙 **26개** 설계, 생성 전(PII 마스킹·위험 요청 차단)과 생성 후(재작성·차단) **이중 검증**
- 공공 금융문서 12건 기반 **BM25 RAG**, PII 원문을 남기지 않는 감사 로그
- Qwen2.5-0.5B를 GGUF(Q4_K_M)로 양자화해 **1GB RAM EC2에서 CPU 추론** (4GB swap)
- 도메인 분류 정확도 **97.5%** (자체 테스트셋 40문항)
 
`FastAPI` `llama.cpp` `BM25` `SQLite` `Nginx` `AWS EC2`
 
### 3. VideoDescription: 드라마 화면해설 자동 생성
`2025.03 ~ 2025.06` · 5인 팀 (팀장) · [Code](https://github.com/Onedory/VideoDescription) · 🏆 교내 IT 경진대회 우수상
 
시각장애인을 위해 영상에서 해설 문장을 만들고 음성으로 합성해 원본 영상에 입히는 End-to-End 파이프라인입니다.
 
- **담당:** 멀티모달 분석 파이프라인 설계, 캡션 생성·선택 모델 설계, SFT 데이터셋 구축과 파인튜닝
- 객체(YOLOv8)·문자(EasyOCR)·표정(DeepFace)·대사(Whisper) 정보를 통합해 HyperCLOVA X Vision으로 후보 캡션 생성
- Phi-2 LoRA로 캡션 선택, SBERT로 의미 중복 제거 후 TTS 합성
- 장면 전환 기반 키프레임 추출로 처리 대상 **77,760 → 508 프레임 (99.35% 감소)**
 
`PyTorch` `Phi-2` `LoRA` `SBERT` `Flask`
 
### 그 외 프로젝트
 
| 프로젝트 | 내용 | 기술 |
|---|---|---|
| [이미지 색채화·스타일 전이](https://github.com/Onedory/UROP_colorize_method) (2024, UROP 수상) | 참조 이미지 기반 흑백 이미지 색칠 기법 비교·최적화 | Stable Diffusion, AdaIN, NST |
| [아동 그림 심리상태 분석](https://github.com/Onedory/yolov5-art-analyze) (2024, 심화연구 프로그램 수상) | 객체 위치·색상 정보를 결합한 분류 | YOLOv5, ResNet18, XGBoost |
| [DDoS 공격 탐지](https://github.com/Onedory/DDos-detection-LLM) (2024) | 네트워크 트래픽을 텍스트로 변환해 언어 모델 비교·앙상블 | BERT, RoBERTa, SHAP, LIME |
 
## Experience
 
| 기간 | 활동 |
|---|---|
| 2026.07 ~ 수료 중 | 삼성 청년 SW·AI 교육 (SSAFY) |
| 2025.05 ~ 2025.11 | SKT AI Fellowship 7기 |
| 2023.03 ~ 2025.08 | 학부 연구생 |
| 2024.07 ~ 2024.08 | LG Aimers |
| 2024.04 | 생성형 AI 레드팀 챌린지 |
 
## Skills
 
- **Language:** Python, Java, C++
- **AI/LLM:** PyTorch, Hugging Face, LoRA/SFT, LLM Evaluation, RAG, Prompt Engineering, GGUF 양자화
- **Backend/Infra:** FastAPI, Flask, SQLite, Nginx, AWS EC2
 
