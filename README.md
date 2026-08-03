<h1 align="center">Hi, I'm 유영록 (YouYoungRok) 👋</h1>

<p align="center">
  <b>On-Device AI · 모바일 시스템 자원 관리에 관심 있는 컴퓨터공학도</b>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/-C-A8B9CC?style=flat-square&logo=c&logoColor=white" />
  <img src="https://img.shields.io/badge/-Java-007396?style=flat-square&logo=openjdk&logoColor=white" />
  <img src="https://img.shields.io/badge/-JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black" />
  <img src="https://img.shields.io/badge/-Python-3776AB?style=flat-square&logo=python&logoColor=white" />
  <img src="https://img.shields.io/badge/-R-276DC3?style=flat-square&logo=r&logoColor=white" />
  <img src="https://img.shields.io/badge/-SQL-4479A1?style=flat-square&logo=postgresql&logoColor=white" />
</p>

---

### 🙋 About Me

- 중앙대학교 미래교육원 컴퓨터공학과 (2022 입학, 2027.02 졸업 예정)
- 정보처리산업기사 취득 (2024.09)
- 관심 분야: **On-Device AI**, 모바일 운영체제의 메모리·전력 관리, Edge AI를 위한 경량 추론
- 최근에는 딥러닝 프레임워크에 기대지 않고 **NumPy만으로 LSTM을 직접 구현**해보며, 논문에 나온 알고리즘을 처음부터 끝까지 재현하는 데 관심을 두고 있습니다.

### 🔭 Featured Projects — 논문 재구현

모바일 OS의 자원 관리(메모리/전력)를 딥러닝으로 최적화하는 논문 두 편을,
프레임워크 없이 NumPy로 직접 구현하고 정확성을 gradient check로 검증한
프로젝트들입니다.

| 프로젝트 | 원 논문 | 핵심 |
|---|---|---|
| [**m2arp-relaunch-distance**](https://github.com/YouYoungRok/m2arp-relaunch-distance) | Lee & Park, *"An Efficient Memory Management for Mobile OS Based on Prediction of Relaunch Distance"*, CSSE 2023 | 앱이 다시 실행될 때까지의 거리를 LSTM으로 예측해 백그라운드 앱 종료(LRU) 정책을 개선 |
| [**neuro-governor-lstm**](https://github.com/YouYoungRok/neuro-governor-lstm) | Lee, Nam & Park, *"Energy-Efficient Control of Mobile Processors Based on LSTM"*, IEEE Access 2019 | 프로세서 사용량을 LSTM으로 미리 예측해, 반응형 거버너보다 적은 전력으로 CPU 주파수를 제어 |

두 프로젝트 모두:
- **NumPy만으로 LSTM 순전파·역전파(BPTT)를 직접 구현** — 수치미분 대비 gradient check로 정확성 검증
- 논문이 실제로 쓴 데이터셋/기기에 접근할 수 없어 합성 데이터로 대체 — README에 원 논문과의 차이점을 표로 투명하게 공개
- 정확성 검증 테스트, 결과 재현 스크립트, 그래프까지 포함

### 🛠 Tools

VS Code · Android Studio

---

<p align="center"><i>연락 및 협업 제안은 언제든 환영합니다 🙌</i></p>
