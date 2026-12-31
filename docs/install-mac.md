# macOS 설치와 제거

[안내서 처음으로](../README.md) · [English](../en/docs/install-mac.md)

## 필요한 것

- [지원하는 환경](../README.md#지원하는-환경)에 맞는 Mac(macOS 14 이상). **Intel Mac은 지원하지 않습니다.** macOS 14 미만에서는 앱을 열 때 macOS 14 이상이 필요하다는 안내가 바로 나옵니다.
- [스토어 상품 페이지](https://app.gujo.io/products/287?lang=ko)의 시스템 요구 사항에 적힌 메모리와 저장 공간. 처음 풀 때는 zip 파일의 자리도 함께 필요합니다.
- 연결할 AI 에이전트의 계정. 에이전트는 [에이전트 연결](agents.md)에서 고릅니다.

예전 `Agent Liche.app`을 쓰고 있다면 [예전 Agent Liche에서 옮기기](updates.md#예전-agent-liche에서-옮기기)를 먼저 읽습니다.

## GUJO Cloud Apps로 설치하기 (macOS 15 이상)

1. [GUJO Cloud Apps](https://app.gujo.io/download)를 받아 열고, 리체를 구매한 계정으로 로그인합니다. 이미 쓰고 있다면 1.11.75 이상인지 확인합니다.
2. Liche의 **받기**를 누릅니다.
3. 설치가 끝나면 [처음 열기](#3-처음-열기)로 갑니다.

macOS 14이거나 BOOTH에서 구매했다면 아래 1번부터 따라 직접 설치합니다.

## 1. 내려받기

Gujo 스토어에 로그인한 뒤 [상품 페이지](https://app.gujo.io/products/287?lang=ko)에서 macOS용 zip 파일을 내려받습니다. 스토어의 라이브러리에는 리체 파일이 없습니다. 거기서는 **상품 상세**를 누르면 같은 페이지가 열립니다. BOOTH에서 구매했다면 BOOTH 구매 내역에서 zip 파일을 내려받습니다. 받은 zip 파일을 Finder에서 더블클릭해 풀면 **`GUJO Agent Liche.app`**이 생깁니다. 같은 상품 구매에 Windows와 macOS 파일이 모두 포함됩니다.

### 받은 파일 확인하기 (선택)

파일마다의 SHA-256 값은 [스토어 상품 페이지](https://app.gujo.io/products/287?lang=ko)의 **정보**에 있습니다. 짧게 줄여 보이므로 옆의 **복사**를 눌러 전체 값을 얻습니다. 터미널에서 아래 명령을 실행하면 받은 파일의 SHA-256 값이 나옵니다. `<받은 파일>`에는 zip 파일의 이름을 적습니다. 상품 페이지의 값과 다르면 열지 말고 고객지원에 알려 주십시오.

```sh
shasum -a 256 ~/Downloads/"<받은 파일>"
```

## 2. 응용 프로그램 폴더로 옮기기

Finder에서 `GUJO Agent Liche.app`을 **응용 프로그램**으로 끌어다 놓습니다. 옮긴 뒤 다운로드 폴더의 zip 파일은 지워도 됩니다.

외장 드라이브에 둔 채 열면 macOS가 이동식 볼륨에 접근해도 되는지 묻고, 답할 때까지 앱이 기다립니다. **허용**을 누르거나, 앱을 응용 프로그램 폴더로 옮긴 뒤 엽니다.

## 3. 처음 열기

1. 응용 프로그램 폴더에서 **GUJO Agent Liche**를 더블클릭합니다.
2. 인터넷에서 다운로드된 앱을 열지 묻는 확인 창이 뜨면, 아래 [Gatekeeper 확인 창](#gatekeeper-확인-창)을 읽고 **열기**를 누릅니다.
3. [처음 실행](first-run.md)에 따라 에이전트를 연결합니다.

### Gatekeeper 확인 창

**Mac 판은 Apple Developer ID로 서명하고 Apple 공증(notarization)을 받았습니다.** 그래서 처음 열 때 macOS의 Gatekeeper가 인터넷에서 받은 앱을 열지 묻는 확인 창만 보여 줍니다. 이 창에는 Apple이 악성 소프트웨어를 확인했고 발견하지 않았다는 문장이 함께 보입니다. **열기**를 누르면 됩니다. 이 확인 창은 처음 한 번만 뜹니다.

아래 경고가 뜬다면 정상 파일이 아닐 수 있습니다. 열지 말고 창의 문장과 받은 곳을 고객지원에 알려 주십시오.

- 개발자를 확인할 수 없다거나, Apple이 악성 소프트웨어가 없는지 확인할 수 없다는 경고
- 앱이 손상되었다는 경고

보안 기능을 끄거나 `xattr` 같은 명령으로 확인을 건너뛰지 마십시오. 공증을 받은 앱에는 필요하지 않습니다.

## 4. macOS가 묻는 권한

리체 자체는 화면 기록, 손쉬운 사용, 입력 모니터링 권한을 요구하지 않습니다.

| 질문 | 묻는 때와 답하는 방법 |
| --- | --- |
| GUJO Agent Liche의 알림 | 첫 설정에서 **알림 허용**을 누를 때 묻습니다. 나중에 **시스템 설정 › 알림**에서 바꿉니다 |
| 이동식 볼륨 접근 | 앱을 외장 드라이브에 둔 채 열거나, 탐색기에서 외장·네트워크 드라이브를 열거나 등록할 때 물을 수 있습니다. 답할 때까지 앱이 기다립니다 |
| 문서, 데스크탑, 다운로드 폴더 접근 | 탐색기에서 그 폴더를 열거나 [등록](folders.md)할 때, 또는 에이전트가 그 안의 파일을 읽고 쓸 때 물을 수 있습니다. 리체가 그 폴더를 읽어도 된다면 **허용**합니다 |
| 연결한 에이전트의 권한 | 에이전트가 필요한 권한은 그 프로그램의 요청입니다. 요청 내용과 프로그램을 확인한 뒤 답합니다 |

이런 창은 다른 창 뒤에 숨어 있을 수 있습니다. 답할 때까지 작업이 멈춥니다. 작업 창에 **아직 소식이 없습니다**가 보이면 숨은 창이 있는지 확인합니다.

## 5. 로그인할 때 자동으로 켜기

첫 설정의 마지막 단계나 **설정 › 컴퓨터를 켜면 시작**에서 **컴퓨터를 켜면 리체도 시작**을 켜고 끕니다. 켜 두면 Mac에 로그인할 때 리체가 함께 시작합니다.

macOS의 **시스템 설정 › 일반 › 로그인 항목**에서 리체의 백그라운드 항목을 끄면 리체가 저절로 시작하지 않습니다. 그 목록에는 이름이 Agent Liche로 보일 수 있습니다.

## 6. 끄기

카드 오른쪽 위의 **⋯**를 누르고 **리체 끝내기**를 고릅니다. 앱 메뉴나 Dock 아이콘의 오른쪽 클릭 메뉴에서도 같은 항목을 고를 수 있고, 작업 창이 앞에 있을 때는 `⌘Q`를 눌러도 됩니다. 작업 창을 닫으면 창만 숨고 리체는 계속 켜져 있습니다.

## 7. 제거하기

1. **설정 › 정보 › 제거 전 정리…**를 누르고 **정리**를 누릅니다. 리체의 서비스가 멈추고 로그인할 때 시작하지 않게 됩니다. 대화와 설정은 그대로 남습니다.
2. **리체 끝내기**를 누릅니다.
3. 응용 프로그램 폴더의 `GUJO Agent Liche.app`을 휴지통으로 옮깁니다.
4. 대화와 설정까지 지우려면 필요한 파일을 먼저 복사한 뒤 Finder에서 `⌘⇧G`로 아래 경로를 하나씩 열어 지웁니다. 폴더가 없다면 건너뜁니다. **폴더째 지운 대화와 파일은 되돌릴 수 없습니다.**

| 위치 | 들어 있는 것 |
| --- | --- |
| `~/Library/Application Support/Liche` | 대화 기록과 첨부, 봇과 폴더의 대화, 등록한 폴더의 색인, 저장한 연결, 설정, 카드의 위치와 크기 |
| `~/Library/Application Support`의 `Liche.bak-…` | GUJO Cloud Apps가 업데이트하기 전에 복사해 둔 대화와 설정이 있다면 |
| `~/Liche` | 리체와 봇의 글(`bots` 폴더)과 모드별 에이전트 작업 폴더(`daily`, `developer`). 에이전트가 만든 파일이 있는지 먼저 확인합니다 |
| `~/Library/Logs/Liche` | 로그 |
| `~/Library/LaunchAgents`의 `io.gujo.liche.…`, `~/.local/bin/liche` | 자동 시작 항목과 명령줄 도구의 링크. **제거 전 정리**가 지우므로 남아 있을 때만 지웁니다 |
| `~/Library/Logs/DiagnosticReports`의 `liche…`, `LicheCharacter…` | macOS가 남긴 오류 보고서가 있다면 |
| 바탕 화면의 `Liche-diagnostics-….zip` | **진단 파일 만들기**로 만든 파일이 있다면 |

macOS가 앱마다 만드는 파일도 남을 수 있습니다. `~/Library/Preferences`, `~/Library/Caches`, `~/Library/WebKit`, `~/Library/Saved Application State`에서 이름이 `com.agentliche.`로 시작하는 항목이 있으면 함께 지웁니다.

연결한 에이전트와 단추로 설치한 연결 도구는 리체와 별도여서, 앱을 지워도 그 프로그램과 데이터는 남습니다. 연결 도구는 `npm uninstall --global --prefix ~/.local @agentclientprotocol/claude-agent-acp`처럼 지웁니다. Codex의 연결 도구는 이름 자리에 `@agentclientprotocol/codex-acp`를 적습니다.

### 예전 Agent Liche가 남긴 것

예전 `Agent Liche.app`을 썼다면 아래 항목이 더 남아 있을 수 있습니다. 예전 앱으로 돌아갈 일이 없을 때만 지웁니다.

| 위치 | 들어 있는 것 |
| --- | --- |
| `~/Library/Application Support/LicheWidget` | 예전 앱의 대화 기록과 첨부, 연결, 설정, 로그 |
| `~/Library/Application Support/Epic/LicheWidget` | 예전 카드의 위치와 크기 |
| `~/Library/Application Support/Epic/AgentLiche/Saved`, `~/Library/Logs/AgentLiche` | 예전 앱의 엔진 설정과 로그 |
| `~/Liche`의 `common.md`, `daily/daily.md`, `developer/developer.md` | 예전 지침 파일. 새 앱은 읽기만 하고 바꾸지 않습니다 |
| 로그인 키체인의 `com.agentliche.jev` | 예전 감정 판단(JEV)의 키 |

키체인 항목은 이렇게 지웁니다.

1. Spotlight에서 **키체인 접근**을 검색해 엽니다.
2. **로그인** 키체인을 골라 `com.agentliche.jev`를 검색합니다.
3. 해당 항목을 오른쪽 클릭하고 **삭제**를 고릅니다.

## 다음 단계

- [처음 실행](first-run.md)
- [에이전트 연결](agents.md)
- [문제 해결](troubleshooting.md)
