# Agent Liche 사용 안내서

[English](en/README.md)

Agent Liche(리체)는 바탕 화면에 사는 AI 비서입니다. 언리얼 엔진으로 만든 3D 캐릭터 리체가 반투명한 유리 카드 안에 서 있고, 이야기는 작업 창에서 나눕니다. 리체를 두 번 누르거나 카드 왼쪽 위의 대화 아이콘을 누르면 작업 창이 열립니다.

리체의 답은 여러분이 직접 연결한 AI 에이전트가 만듭니다. 리체는 Claude Code, Codex, OpenClaw, Hermes 같은 에이전트와 대화를 주고받으며, 대화에서 일어난 일에 따라 표정을 바꿉니다. 업무 모드에서 에이전트가 일하는 동안에는 노트북을 두드리며 기다립니다. 에이전트가 파일을 고치거나 명령을 실행하기 전에 물으면 작업 창에서 허용하거나 거절합니다.

이 안내서는 Gujo 스토어에서 [Agent Liche](https://app.gujo.io/products/287?lang=ko)(상품 번호 287)를 산 분을 위한 설명서입니다. 판매자는 라노드(Ranode)입니다.

> 이 안내서는 지금 판매하는 Mac 판을 설명합니다. 앱 이름이 `Agent Liche.app`인 예전 Mac 판을 계속 쓴다면 [예전 안내서](https://github.com/gujo-io/agent-liche-docs/blob/10195bc6e828c5bf0f4457245621089223f57481/README.md)를 봅니다. 버전마다 달라진 점은 [변경 기록](CHANGELOG.md)에 있습니다.

## 지원하는 환경

| 플랫폼 | 지원하는 환경 | 서명 |
| --- | --- | --- |
| macOS | macOS 14 이상, Apple Silicon(M1 이상) Mac | Developer ID 서명과 Apple 공증을 마쳤습니다 |
| Windows | Windows 11 64비트(x64), DirectX 12를 지원하는 그래픽 카드 | 코드 서명 없음. 처음 실행할 때 SmartScreen 창이 뜹니다 ([방법](docs/install-windows.md#windows의-pc-보호-창이-뜰-때-smartscreen)) |

- **Intel Mac, Windows 10, ARM 기반 Windows는 지원하지 않습니다.**
- 필요한 메모리와 저장 공간은 [스토어 상품 페이지](https://app.gujo.io/products/287?lang=ko)의 시스템 요구 사항에 있습니다. 리체는 3D 캐릭터를 계속 그립니다. 노트북이나 오래된 Mac에서는 [성능 프로필](docs/settings.md#성능)의 **절약**이나 가벼운 **도트** 리체를 권합니다.
- 한 번 구매하면 같은 상품의 Windows와 macOS 파일을 모두 받을 수 있습니다. 에이전트의 계정·구독·API 요금은 별도입니다.

## Windows 판

Windows 판은 지금 판매하고 있고, 새 판을 준비하고 있습니다. Mac 판보다 기능이 적고 코드 서명이 없어 설치할 때 경고가 나옵니다. 나오는 시기는 정해지면 알려 드립니다.

설치 방법은 [Windows 설치와 제거](docs/install-windows.md)에 있습니다. 다른 페이지는 대부분 Mac 판의 화면과 기능을 설명하며, Windows 판이 다른 점은 [Mac 판과 다른 점](docs/install-windows.md#mac-판과-다른-점)에 모았습니다.

## 빠르게 시작하기

1. 리체를 설치합니다. [macOS 설치](docs/install-mac.md) 또는 [Windows 설치](docs/install-windows.md)를 따라 합니다.
2. 리체와 연결할 AI 에이전트를 하나 준비합니다. 에이전트는 리체에 들어 있지 않고, 그 에이전트의 계정이나 구독도 따로 필요합니다. [에이전트 연결](docs/agents.md)에서 고를 수 있는 에이전트를 확인합니다. Windows 판에는 Hermes만 연결할 수 있습니다.
3. 리체를 처음 실행하고 안내에 따라 에이전트를 연결합니다. [처음 실행](docs/first-run.md)에 순서가 있습니다.
4. 입력칸에 첫 메시지를 쓰고 `Enter`로 보냅니다. 줄을 바꾸려면 `Shift+Enter`를 누릅니다.

## 안내서 목차

| 문서 | 내용 |
| --- | --- |
| [macOS 설치와 제거](docs/install-mac.md) | 내려받기, 파일 확인, 응용 프로그램 폴더로 옮기기, Gatekeeper 확인 창, 권한, 제거와 데이터 위치 |
| [Windows 설치와 제거](docs/install-windows.md) | 내려받기, 파일 확인, 첫 실행, SmartScreen과 방화벽 창, 끄기, 제거와 데이터 위치, Mac 판과 다른 점 |
| [처음 실행](docs/first-run.md) | 첫 설정, 첫 대화, 답을 기다리는 시간, 기본 조작, 우는 리체와 조는 리체 |
| [에이전트 연결](docs/agents.md) | 연결할 수 있는 에이전트, 연결 방법, 승인 요청, 에이전트별 모델과 생각 깊이 |
| [리체 안내문과 봇](docs/guides.md) | 리체의 성격과 말투를 정하는 글, 맡긴 일 하나만 하는 봇, 봇의 폴더와 파일 |
| [폴더에 묻기](docs/folders.md) | 폴더 등록과 검색, 폴더 대화, 폴더 묶음 |
| [설정](docs/settings.md) | 작업 창의 설정 항목, 리체의 겉모습과 움직임, 성능 |
| [개인정보와 데이터](docs/privacy.md) | 컴퓨터에 남는 것, 바깥으로 나가는 연결 전체 목록, 데이터 지우기 |
| [문제 해결](docs/troubleshooting.md) | 연결이 안 될 때 이유별로 할 일, 자주 묻는 질문, 알려진 문제 |
| [업데이트](docs/updates.md) | 새 버전으로 바꾸는 방법, 예전 Agent Liche에서 옮기기와 되돌리기 |
| [변경 기록](CHANGELOG.md) | 버전마다 달라진 점과 알려진 문제 |
| [제3자 고지](legal/third-party-notices.md) | 리체에 들어 있는 다른 회사의 소프트웨어와 글꼴, 고지 파일의 위치 |
| [감정 판단 (JEV)](docs/jev.md) | 예전 Mac 판에만 있는 선택 기능. 지금 판에는 없습니다 |

## 도움이 필요할 때

문제가 생기면 아래로 연락해 주십시오. Mac 판에서는 **설정 › 정보 › 진단 파일 만들기**로 고객지원용 zip 파일을 만들 수 있습니다. 대화 기록과 첨부는 넣지 않고, 로그에 남은 대화 글과 키는 가립니다. 어디에도 보내지 않습니다. 내용을 확인한 뒤 직접 첨부해 주십시오. [문의할 때 알려 주시면 좋은 것](docs/troubleshooting.md#문의할-때-알려-주시면-좋은-것)도 함께 참고해 주십시오.

- 이메일: help@ranode.net
- 고객지원: https://support.gujo.io
- 전화: 010-2193-6227 (평일 오전 10시부터 오후 6시까지)

## 약관과 정책

- [Agent Liche 최종 사용자 사용권 계약 (EULA)](legal/eula.md)
- [이용약관](https://account.gujo.io/ko/terms)
- [환불 정책](https://account.gujo.io/ko/refund)
- [개인정보 처리방침](https://account.gujo.io/ko/privacy)
