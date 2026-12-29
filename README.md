<img width="100%" src="./banner.svg" alt="Seoyeong Bang — Artificial Intelligence, Sogang University" />

<div align="center">

<a href="mailto:bsy2024@sogang.ac.kr"><img src="https://img.shields.io/badge/Email-EA4335?style=for-the-badge&logo=gmail&logoColor=white" alt="Email" /></a>
<a href="https://github.com/sy212-894"><img src="https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white" alt="GitHub" /></a>
<img src="https://komarev.com/ghpvc/?username=sy212-894&style=for-the-badge&color=0e7490&label=PROFILE+VIEWS" alt="Profile views" />

</div>

<br>

## 👋 About

안녕하세요! **서강대학교 인공지능학과 방서영**입니다.<br>
수어 인식, 로봇 데이터 선별, 강화학습 프로젝트를 하며 배운 내용을 직접 적용하고 검증하고 있습니다.

```yaml
name:      방서영 # Seoyeong Bang
education: Sogang University
major:     Artificial Intelligence
interests: Computer Vision, Data Selection
github:    sy212-894
```

<br>

## 🚀 Featured Projects

<table>
<tr>
<td colspan="2" valign="top">

<sub>01 / SIGN LANGUAGE RECOGNITION · 팀 프로젝트 (4인, 팀장) · 2026.11 – 12</sub>

### 🤟 Sign-in-Bank

**수어를 모르는 은행 직원과 농인 고객을 연결하는 AI 은행 창구 서비스**

고객이 웹캠 앞에서 수어로 용건을 말하면 AI가 단어를 인식하고, 고객이 확인한 단어를 한국어 문장으로 정리해 직원에게 전달합니다. 영상은 서버로 보내지 않고 관절 좌표만 사용하며, 인식 모델과 언어 모델은 자체 서버에서 실행합니다.

**결과**
- 웹캠 단어 인식 정확도 **82%** (500단어, 영상 314개) · 처음 보는 사람은 **68%** (교차 검증)
- 문장 전달 성공률 **72.5%** (평가 80문항)

**담당**
- 프로젝트 발제·총괄, 데이터 전처리
- 수어 인식 모델(Transformer + GRU 앙상블) 학습·평가, 웹캠 환경 추가 학습
- 문장 생성 언어 모델 LoRA 미세조정, 가드레일 구현

`Python` `PyTorch` `MediaPipe` `LoRA` `Ollama` `FastAPI`

[![Repo](https://img.shields.io/badge/Repo-181717?style=flat-square&logo=github)](https://github.com/sy212-894/sign-in-bank)

</td>
</tr>
<tr>
<td width="50%" valign="top">

<sub>02 / ROBOT LEARNING · 개인 프로젝트 · 2026.09 – 12</sub>

### 🤖 RoboPick

**로봇 시범 데이터 선별 에이전트**

로봇 모방학습용 시범 데이터를 학습 전에 진단하고, 좋은 시범만 골라 학습 키트로 만들어 주는 에이전트입니다. 학습한 결과 파일을 올리면 선별 효과도 판정합니다.

**결과**<br>
시범 절반(135개)만 골라 학습해 성공률 **87.7%**, 전체 270개를 쓰면 74.7% (robomimic Can)

**담당**<br>
품질 점수 설계, 모방학습 비교 실험, Dify·MCP 에이전트와 웹 화면 구현

`Python` `robomimic` `Dify` `MCP` `React`

[![Repo](https://img.shields.io/badge/Repo-181717?style=flat-square&logo=github)](https://github.com/sy212-894/robopick)

</td>
<td width="50%" valign="top">

<sub>03 / AI FOR SOCIAL GOOD · 팀 프로젝트 (6인) · 2026.07 – 10</sub>

### 🏠 돌아오길

**실종 치매 노인 수색 지원 서비스**

생활 습관과 보행 시뮬레이션으로 위치 확률 지도를 만들고, 해당 구역의 시민에게 알림을 보내 제보를 받는 서비스입니다. AI ROOKIE 국내 AI 트랙 결선에 진출했습니다.

**결과**<br>
알림 구역이 실제 위치를 포함한 비율 52.8% → **63.0%** (본선 대비, 합성 경로 351개)

**담당**<br>
백엔드 개발, 언어 모델·문서 검색 비교 평가, 알림 기준 검증 실험

`Python` `FastAPI` `LLM · RAG`

[![Repo](https://img.shields.io/badge/Repo-181717?style=flat-square&logo=github)](https://github.com/Donghaeng-AI-ROOKIE/Come-back-home) [![Service](https://img.shields.io/badge/Service-0e7490?style=flat-square)](https://doraogil.pages.dev/)

</td>
</tr>
</table>

<details>
<summary><b>📁 Other Projects</b></summary>

<br/>

### ⚙️ 반도체 공정 가스 교체 강화학습

반도체 이온 주입 장비의 가스를 지금 교체할지 기다릴지 결정하는 강화학습개론 팀 프로젝트입니다. 시뮬레이션 시험에서 DQN이 기준 규칙보다 작업 지연을 평균 **13.0%** 줄였습니다.

**담당** · DQN 실험 설계·실행·분석, 검증 과정의 메모리 누수 수정

`Python` `PyTorch` `DQN` `PPO`

[![Repo](https://img.shields.io/badge/Repo-181717?style=flat-square&logo=github)](https://github.com/sy212-894/26-2-rl-project-fab)

---

### 🏭 반도체 Fab AMR 관제 시스템

반도체 공장 시뮬레이터에서 자율 이동 로봇의 배차와 충전을 최적화한 팀 프로젝트입니다. INSIGHT 자유 주제 경진대회에서 1위를 했습니다.

**담당** · 충전 강화학습 실험, 배차 보상 설계

`Python` `Stable-Baselines3` `MaskablePPO`

[![Repo](https://img.shields.io/badge/Repo-181717?style=flat-square&logo=github)](https://github.com/sy212-894/insicon-ai-mcs)

</details>

<br>

## 🛠️ Tech Stack

<div align="center">

**Languages**

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![C / C++](https://img.shields.io/badge/C%20%2F%20C%2B%2B-00599C?style=for-the-badge&logo=cplusplus&logoColor=white)
![Java](https://img.shields.io/badge/Java-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white)
![SQL](https://img.shields.io/badge/SQL-4479A1?style=for-the-badge)

<br/>

**AI & Machine Learning**

![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=for-the-badge&logo=pytorch&logoColor=white)
![Transformers](https://img.shields.io/badge/Transformers-FFD21E?style=for-the-badge&logo=huggingface&logoColor=black)
![PEFT · LoRA](https://img.shields.io/badge/PEFT%20%C2%B7%20LoRA-7C3AED?style=for-the-badge)
![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?style=for-the-badge&logo=scikitlearn&logoColor=white)
![Stable-Baselines3](https://img.shields.io/badge/Stable--Baselines3-6750A4?style=for-the-badge)
![robomimic](https://img.shields.io/badge/robomimic-276DC3?style=for-the-badge)

<br/>

**Vision & Data**

![MediaPipe](https://img.shields.io/badge/MediaPipe-0097A7?style=for-the-badge&logo=mediapipe&logoColor=white)
![OpenCV](https://img.shields.io/badge/OpenCV-5C3EE8?style=for-the-badge&logo=opencv&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-013243?style=for-the-badge&logo=numpy&logoColor=white)
![pandas](https://img.shields.io/badge/pandas-150458?style=for-the-badge&logo=pandas&logoColor=white)

<br/>

**LLM & Backend**

![Ollama](https://img.shields.io/badge/Ollama-000000?style=for-the-badge&logo=ollama&logoColor=white)
![Dify](https://img.shields.io/badge/Dify-1C64F2?style=for-the-badge)
![MCP](https://img.shields.io/badge/MCP-6B4FBB?style=for-the-badge)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=for-the-badge&logo=fastapi&logoColor=white)
![SQLite](https://img.shields.io/badge/SQLite-003B57?style=for-the-badge&logo=sqlite&logoColor=white)
![pytest](https://img.shields.io/badge/pytest-0A9EDC?style=for-the-badge&logo=pytest&logoColor=white)

<br/>

**Web & App**

![React](https://img.shields.io/badge/React-20232A?style=for-the-badge&logo=react&logoColor=61DAFB)
![React Native](https://img.shields.io/badge/React%20Native-20232A?style=for-the-badge&logo=react&logoColor=61DAFB)
![Expo](https://img.shields.io/badge/Expo-000020?style=for-the-badge&logo=expo&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind%20CSS-06B6D4?style=for-the-badge&logo=tailwindcss&logoColor=white)

<br/>

**Development & Infrastructure**

![Git](https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white)
![GitHub](https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub%20Actions-2088FF?style=for-the-badge&logo=githubactions&logoColor=white)

</div>

<br/>

## 📈 GitHub Stats

<div align="center">

<img width="46%" src="./stats.svg" alt="GitHub stats" />
<img width="46%" src="./langs.svg" alt="Repository languages" />

<img width="93%" src="./activity.svg" alt="Contribution graph" />

<sub>2026.12.29 기준 · 언어 카드는 프로젝트 저장소 5개(포크 포함) 중 해당 언어가 코드의 5% 이상인 저장소 수입니다.</sub>

</div>

<br/>

## 🏆 Experience & Awards

### 주요 활동

| 기간 | 활동 | 역할 |
| :--- | :--- | :--- |
| 2026.03 – 12 | INSIGHT 16기 · 교육팀 | AI 기초 스터디 운영, 학회 GitHub 관리 |
| 2026.04 – | 차세대공학리더 YEHS | 학술 교류와 주니어 공학기술교실 봉사 |

### 주요 수상 · 성과

| 시기 | 수상 · 성과 | 프로젝트 |
| :--- | :--- | :--- |
| 2026.12 | **1위** · INSIGHT 자유 주제 경진대회 | Sign-in-Bank |
| 2026.10 | **2위** · INSIGHT 데이터 분석 경진대회 | InsightStay |
| 2026.09 | **결선 진출** · AI ROOKIE 국내 AI 트랙 | 돌아오길 |
| 2026.06 | **1위** · INSIGHT 자유 주제 경진대회 | AMR 관제 시스템 |

<details>
<summary>수상 · 자격 더 보기</summary>

- 2026.04 · INSIGHT 데이터 분석 경진대회 1위 / Insight Financial
- 2026.09 · SQLD 자격 취득

</details>

<br>

## 📫 Contact

프로젝트와 공부한 내용을 GitHub에 기록합니다.

[bsy2024@sogang.ac.kr](mailto:bsy2024@sogang.ac.kr) · [@sy212-894](https://github.com/sy212-894)

<br>

<div align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./github-contribution-grid-snake-dark.svg" />
    <source media="(prefers-color-scheme: light)" srcset="./github-contribution-grid-snake.svg" />
    <img width="100%" src="./github-contribution-grid-snake.svg" alt="Contribution snake animation" />
  </picture>
</div>

<img width="100%" src="./footer.svg" alt="Thanks for visiting" />

<br>

<div align="center">
  <a href="https://www.gitanimals.org/en-US?utm_medium=image&amp;utm_source=sy212-894&amp;utm_content=farm">
    <img src="https://render.gitanimals.org/farms/sy212-894" width="600" height="300" alt="sy212-894의 GitAnimals 농장" />
  </a>
</div>
