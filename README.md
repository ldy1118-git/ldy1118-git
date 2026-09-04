# 임대윤 · Daeyun Lim

수원대학교 AI데이터과학부 · DS&ML 센터(안홍렬 교수님) 학부연구생 `2025.09 ~`

**LLM이 수치를 얼마나 이해하는지**에 관심이 있습니다. 정형 데이터를 언어로 바꿔 추론시키거나, 아주 적은 데이터로 모델을 학습시키는 문제를 주로 다뤘습니다. 연구만 하기보다 **직접 만들어서 굴려보는 쪽**을 좋아해서, 서비스 개발과 실습 서버 운영도 함께 하고 있습니다.

---

## 연구

| 논문 | 학회 | 역할 |
|---|---|---|
| 농업인 손상 예측을 위한 LLM 추론 성능 평가 | **KSC 2025** (한국소프트웨어종합학술대회) | 3저자 · LLM 8종 × 2조건 실험 |
| 소규모 산업 결함 검출을 위한 생성형 AI 증강 효과 | **KCC 2026** (한국컴퓨터종합학술대회) | 2저자 · 증강 실험 및 모델 비교 |
| 나스닥 주가 보간 예측 생성형 AI 벤치마킹 | 투고 | 실험 설계 · 파이프라인 구축 |

세 편 모두 **"LLM이 통계·수치를 다룰 때 어디서 무너지는가"** 를 다룹니다.
농업인 손상 논문에서는 모델이 클수록 오히려 성능이 낮아지는 역스케일링을,
주가 보간 논문에서는 양 끝점을 줘도 선형보간을 못 이긴다는 결과를 확인했습니다.

---

## 프로젝트

**[ai-hwaseong](https://github.com/ldy1118-git/ai-hwaseong)** — 화성시 소상공인 지원사업 매칭 서비스
조건에 맞는 지원사업을 찾아주고 신청까지 동행합니다. 매칭 엔진, 사업자등록증 OCR, 서버리스 API, 공고 수집 자동화를 맡았습니다. `Python` `Vercel` `easyocr`

**[LLM_midprice_prediction](https://github.com/ldy1118-git/LLM_midprice_prediction)** — 주가 보간 예측 벤치마크
ChatGPT · Gemini · Claude 세 모델을 동일 조건에서 100회씩 비교한 실험 코드. `Python` `pandas`

**[VISION-Instance-Seg](https://github.com/ldy1118-git/VISION-Instance-Seg)** — 산업 결함 인스턴스 세그멘테이션
KCC 2026 논문 실험 코드. 검출 모델 6종 비교. `PyTorch` `Detectron2` `mmdetection`

**AI 길벗** — 교통약자 음성 AI 이동상담 *(KT디인재 × 한국교통안전공단)*
프론트엔드 17개 화면 단독 개발. 백엔드 없이 동작하는 Mock 구조로 팀 간 대기를 없앴습니다. `React` `Vite` `TypeScript`

**AI ETF 대회 운영 플랫폼** — Flask 풀스택
제출·채점·리더보드까지 갖춘 대회 운영 서비스를 만들고 직접 운영했습니다. `Flask` `SQLAlchemy`

---

## 개발환경 구축 · 운영

교내 해커톤 두 곳에서 참가자 실습 환경을 맡았습니다.

- **JupyterHub + Docker** 다중 사용자 환경 구성, Claude Code 자격 정보 동기화
- 137명 규모 계정 일괄 생성 및 환경 셋업 자동화
- `cloudflared` 터널, cron 기반 데이터 수집·알림 운영
- 서버 사고 발생 시 `/proc/PID/fd/`·`gcore` 기반 증거 복구 및 재발방지 설계

---

## 수상 · 자격

- **최우수상** — 수원대학교 바이브코딩 해커톤 2026 (CarNeRF, 팀 아이니쥬카)
- **우수상** — 2025 DS-DAY AI·빅데이터 분석 경진대회 (화성시연구원 × 수원대)
- **AICE Associate** — KT · 한국경제신문 (2026.08)
- **KT 디지털인재장학생** (2026)

---

## 기술

**연구·모델링** `Python` `PyTorch` `scikit-learn` `LightGBM` `TabPFN` `Detectron2` `mmdetection` `BGE-M3` `RAG/Chroma`
**서비스** `React` `Vite` `TypeScript` `Next.js` `Flask` `SQLAlchemy` `Tailwind`
**인프라** `Linux` `Docker` `JupyterHub` `cron` `cloudflared` `Git`

---

📮 limdy0109@gmail.com
