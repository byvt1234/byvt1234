<div align="center">

# 박건희 · Park Gun Hee

### AI Service · Backend · Data

컴퓨터공학을 바탕으로 AI와 백엔드를 연결하는 프로젝트를 진행했습니다.<br />
문제의 원인을 분석하고, 구현 결과를 검증하며 개선했습니다.

<a href="https://app.notion.com/p/42979a1c6e3880a79d5ad0726ef927ee"><img alt="Notion Portfolio" src="./assets/badges/notion-portfolio.svg" /></a>
<a href="https://editor53723.tistory.com/"><img alt="Tistory Blog" src="./assets/badges/tistory-blog.svg" /></a>
<a href="mailto:gunhee010630@gmail.com"><img alt="Email" src="./assets/badges/email-contact.svg" /></a>

</div>

---

## About

- **희망 직무:** AI 엔지니어 · AI 서비스/백엔드 개발
- **학력:** 상지대학교 컴퓨터공학과 졸업 (2020.03–2026.02)
- **교육:** 코리아 AI아카데미 — 랭체인을 활용한 AI 영상객체탐지분석 플랫폼 구축과정 (2026.05–2026.12)
- **전공 기반:** 자료구조 · 알고리즘 · 운영체제 · 컴퓨터구조 · 데이터베이스 · 네트워크
- **협업 경험:** 팀 프로젝트 팀장 및 학과 학생회장 활동을 통해 의견·역할·일정을 조율했습니다.

## Tech Stack

**AI · Algorithm**

<p>
  <img alt="Python" src="./assets/badges/python.svg" />
  <img alt="PyTorch" src="./assets/badges/pytorch.svg" />
  <img alt="scikit-learn" src="./assets/badges/scikit-learn.svg" />
  <img alt="LightGBM" src="./assets/badges/lightgbm.svg" />
  <img alt="NetworkX" src="./assets/badges/networkx.svg" />
</p>

**LLM · Search**

<p>
  <img alt="LangChain" src="./assets/badges/langchain.svg" />
  <img alt="LangGraph" src="./assets/badges/langgraph.svg" />
  <img alt="ChromaDB" src="./assets/badges/chromadb.svg" />
</p>

**Backend · Database**

<p>
  <img alt="FastAPI" src="./assets/badges/fastapi.svg" />
  <img alt="Node.js" src="./assets/badges/node-js.svg" />
  <img alt="Express" src="./assets/badges/express.svg" />
  <img alt="PostgreSQL" src="./assets/badges/postgresql.svg" />
  <img alt="MySQL" src="./assets/badges/mysql.svg" />
</p>

**Web · VR · Collaboration**

<p>
  <img alt="JavaScript" src="./assets/badges/javascript.svg" />
  <img alt="React" src="./assets/badges/react.svg" />
  <img alt="Unity" src="./assets/badges/unity.svg" />
  <img alt="C Sharp" src="./assets/badges/c.svg" />
  <img alt="Git" src="./assets/badges/git.svg" />
  <img alt="GitHub" src="./assets/badges/github.svg" />
</p>

---

## 대표 프로젝트

### 01. [JJAIYA](https://github.com/moon-light-6/JJAIYA)

<p align="center">
  <a href="https://github.com/moon-light-6/JJAIYA"><img src="https://raw.githubusercontent.com/moon-light-6/JJAIYA/main/docs/images/home.png" width="760" alt="JJAIYA 재무 조사 서비스 첫 화면" /></a>
</p>

가상사회 실험에서 관찰한 정보 전달·검증·복구 문제를 실제 재무 조사 업무에 적용한 멀티에이전트 서비스입니다.

- **담당:** Research Loop · Backend
- 재무 데이터 조회·계산·문서 검색을 연결하고, 근거 평가와 재검색·종료 처리를 구현·개선했습니다.
- 완료된 결과를 재사용하고, 필요한 질문만 보완하도록 조직 실행 흐름과 검증·오류 복구를 연결했습니다.
- **기술:** Python · FastAPI · LangChain · LangGraph · PostgreSQL · ChromaDB · SQLite

---

### 02. [RunStop](https://github.com/hurwan0629/RunStop)

<p align="center">
  <a href="https://github.com/hurwan0629/RunStop">
    <img src="https://raw.githubusercontent.com/hurwan0629/RunStop/main/assets/service-screenshot/5.jpg" height="290" alt="RunStop 사용자 경로 선호 설정" />
    <img src="https://raw.githubusercontent.com/hurwan0629/RunStop/main/assets/service-screenshot/9.jpg" height="290" alt="RunStop 후보 경로 추천 비교" />
    <img src="https://raw.githubusercontent.com/hurwan0629/RunStop/main/assets/service-screenshot/11.jpg" height="290" alt="RunStop 추천 경로와 환경 정보" />
  </a>
</p>

거리·경사·자연환경·야간 안전 등 사용자 선호를 반영한 러닝·보행 경로 추천 서비스입니다.

- **담당:** 경로 생성 가중치 알고리즘 · AI 추천 모델
- 도로별 탐색 비용과 후보 경로 점수를 설계하고, 특성별 벌점 정규화와 경유점 기반 후보 생성을 구현했습니다.
- 6개 모델의 추천 성능·학습 시간·메모리를 비교하고, RankNet·LightGBM 튜닝과 Warm·Cold Test를 수행했습니다.
- **기술:** Python · NetworkX · PyTorch · LightGBM / 프로젝트 구성: FastAPI · PostgreSQL·PostGIS

---

### 03. [월하사신 · guardians-moonlight](https://github.com/moon-light-6/guardians-moonlight)

<p align="center">
  <a href="https://github.com/moon-light-6/guardians-moonlight"><img src="./assets/moonlight.png" width="760" alt="월하사신 게임 시작 화면" /></a>
</p>

사신을 소환·강화·배치하는 타워 디펜스 게임과 강화학습 실험 프로젝트입니다.

- **담당:** 맵 · 데이터 · 밸런스
- 타워 디펜스 자료 조사와 반복 플레이를 통해 맵·데이터와 게임 밸런스를 점검했습니다.
- PPO 실험의 보상·행동 패널티·학습량에 따른 결과를 살펴봤으며, 포트폴리오의 결과는 저장소 main의 설정과 평가 CSV를 기준으로 정리했습니다.
- **기술:** Python · Pygame · JSON / 강화학습 실험: PyTorch · NumPy · Matplotlib

---

### 04. [TableTennis-Portfolio](https://github.com/byvt1234/TableTennis-Portfolio)

<p align="center">
  <a href="https://github.com/byvt1234/TableTennis-Portfolio"><img src="https://raw.githubusercontent.com/byvt1234/TableTennis-Portfolio/main/docs/screenshots/vr-training.png" width="760" alt="개인 졸업작품 VR 탁구 시뮬레이터의 타깃 훈련 화면" /></a>
</p>

개인 졸업작품으로 제작한 VR 탁구 시뮬레이터입니다. (2025.08–2025.11)

- **담당:** 개인 프로젝트 개발
- VR 라켓 입력, 공의 충돌·반사와 타깃 훈련, 진행 정보 및 종료 화면을 구현했습니다.
- 공개용 저장소에는 직접 작성한 C# 코드와 README·스크린샷을 정리했습니다.
- **기술:** Unity · C# · OpenXR · XR Interaction Toolkit · Rigidbody · Collider

---

### 05. [감자나라 · potato-land](https://github.com/hurwan0629/potato-land)

<p align="center">
  <a href="https://github.com/hurwan0629/potato-land"><img src="./assets/potato-land.png" width="760" alt="감자나라 중고거래·경매 서비스 메인 화면" /></a>
</p>

중고거래·경매와 실시간 소통 기능을 제공하는 팀 프로젝트입니다.

- **담당:** 팀장 · 인증/회원 · 의견 조율 · 병합
- 인증·회원 기능을 구현하고, 팀원 간 의견과 작업 내용을 조율하며 기능을 통합했습니다.
- **기술:** Node.js · Express · PostgreSQL / 프로젝트 구성: Redis · Socket.IO · JWT

---

### 06. [Study-Public](https://github.com/byvt1234/Study-Public)

<img alt="Learning Archive" src="./assets/badges/learning-archive.svg" />

Python·알고리즘·웹 개발·데이터베이스·데이터 분석·AI 분야의 학습 코드와 실습 노트를 정리했습니다.

- 머신러닝·딥러닝, 자연어 처리, LLM·AI Agent와 논문 리뷰를 포함했습니다.
- 개인 실습과 팀 프로젝트 모음은 [Project-Submission](https://github.com/byvt1234/Project-Submission)에 별도로 정리했습니다.

각 기술의 활용 범위와 개인 담당, 구현 과정·실험 결과는 **[Notion 포트폴리오](https://app.notion.com/p/42979a1c6e3880a79d5ad0726ef927ee)**에 정리했습니다.
