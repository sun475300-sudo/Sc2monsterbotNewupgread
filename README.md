# 저그 AI 봇 이전 버전 (Sc2monsterbotNewupgread)

**한국어** | [English](README.en.md)

게임 **스타크래프트 II**에서 저그 종족을 스스로 조작하는 AI 봇의 2026년 1월 기록입니다.

> **더 이상 개발하지 않습니다.** 지금 개발하는 봇은 [Swarm-control-in-sc2bot](https://github.com/sun475300-sudo/Swarm-control-in-sc2bot)에 있습니다. 봇을 직접 실행해 보고 싶다면 그쪽을 봐 주세요.

## 어떤 프로젝트인가요?

스타크래프트 II는 자원을 모아 건물과 유닛을 만들고 상대와 싸우는 게임입니다. 사람 대신 프로그램이 이 모든 일을 하도록 만든 것이 이 봇입니다.

![봇의 작동 흐름](docs/images/how-it-works-ko.svg)

유닛 여러 개를 동시에 움직이는 방법을 연구해, 여러 대의 드론을 함께 조종하는 데 응용하려고 시작했습니다.

## 주요 기능

코드에 들어 있는 기능입니다. 각 기능이 실제 경기에서 얼마나 잘 작동하는지는 다시 확인하지 않았습니다.

| 기능 | 파일 |
|---|---|
| 전체 지휘 | `wicked_zerg_bot_pro.py` |
| 일꾼과 자원 관리 | `economy_manager.py` |
| 유닛과 건물 생산 | `production_manager.py`, `unit_factory.py`, `tech_advancer.py` |
| 전투와 세밀한 조작 | `combat_manager.py`, `combat_tactics.py`, `micro_controller.py` |
| 정찰과 적 정보 파악 | `scouting_system.py`, `intel_manager.py` |
| 여왕 관리 | `queen_manager.py` |
| 강화학습용 신경망 | `zerg_net.py` |
| 오류를 AI로 고치는 실험 | `self_healing_orchestrator.py` |

## 기술 스택

Python, burnysc2(스타크래프트 II 봇 라이브러리), PyTorch, Vertex AI(Gemini)

## 시작하기

이 저장소는 **이 상태로는 실행되지 않습니다.** 확인한 문제는 다음과 같습니다.

- `run.py`와 `zerg_net.py`가 한국어 옛 문자 방식(CP949)으로 저장되어 Python 3가 읽지 못합니다.
- 코드가 부르는 파일 일부가 저장소에 없습니다. 예: `bot_api_connector`, `self_evolution`

실행하려면 [Swarm-control-in-sc2bot](https://github.com/sun475300-sudo/Swarm-control-in-sc2bot)을 이용해 주세요. 이 저장소는 예전 코드를 살펴보는 용도입니다.

## 폴더 안내

```text
Sc2monsterbotNewupgread/
├── *.py                  봇 코드 (위 표 참고)
├── run.py                AI Arena 대회용 시작 파일
├── main_integrated.py    훈련용 시작 파일
├── train.bat             Windows 훈련 스크립트
├── requirements.txt      필요한 라이브러리 목록
└── docs/                 당시 작성한 안내서와 보고서
```

`docs/`의 문서는 2026년 1월에 쓴 그대로입니다. 지금은 없는 파일을 가리키는 내용도 있습니다. 예전 README는 [docs/README_2026-01.md](docs/README_2026-01.md)에 있습니다.

## 라이선스

[작성 필요] 이 저장소에는 라이선스 파일이 없습니다.
