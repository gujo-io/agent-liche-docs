# Windows 설치와 제거

[안내서 처음으로](../README.md) · [English](../en/docs/install-windows.md)

> 지금 판매하는 판과 새 판의 안내는 [Windows 판](../README.md#windows-판)에 있습니다.

이 페이지는 Windows 파일 0.1.0(`Liche-0.1.0-windows-x64.zip`)의 설명입니다. 안내서의 다른 페이지에 나오는 Windows 설명은 공개하지 않은 판을 기준으로 적은 것이어서 이 파일과 다를 수 있습니다.

## 필요한 것

- Windows 11 64비트(x64) PC. **Windows 10과 ARM 기반 Windows는 지원하지 않습니다.**
- DirectX 12를 지원하는 그래픽 카드.
- 메모리 16 GB를 권하고, 최소 8 GB가 필요합니다.
- 내려받은 zip 파일과 풀린 폴더를 함께 둘 여유 공간 1 GB 이상.
- 별도로 설치하고 로그인한 AI 에이전트 Hermes. 연결하는 순서는 [처음 실행](first-run.md#windows-연결-설정-창)에 있습니다.

## 1. 내려받기

Gujo 스토어에 로그인한 뒤 라이브러리에서 Agent Liche의 Windows용 zip 파일을 내려받습니다.

### 받은 파일 확인하기 (선택)

Windows 판은 코드 서명이 없어서, 받은 파일이 스토어가 배포한 파일과 같은지 직접 확인해 두면 좋습니다. 파일의 이름, 크기, SHA-256 값은 [스토어 상품 페이지](https://app.gujo.io/products/287?lang=ko)의 **버전 기록**에 있습니다.

PowerShell에서 아래 명령을 실행하면 받은 파일의 SHA-256 값이 나옵니다(다른 폴더에 받았거나 파일 이름이 다르면 경로를 바꿉니다). 상품 페이지의 값과 한 글자라도 다르면 실행하지 말고 고객지원에 알려 주십시오.

```powershell
Get-FileHash -Algorithm SHA256 "$env:USERPROFILE\Downloads\Liche-0.1.0-windows-x64.zip"
```

## 2. 압축 풀기

1. zip 파일을 오른쪽 클릭하고 **모두 압축 풀기…**를 고릅니다.
2. 자주 옮기지 않을 폴더를 정하고 압축을 풉니다.
3. **풀린 폴더 맨 위의 `Liche.exe`와 그 옆의 `a001_Cartoon`, `Engine` 폴더를 함께 두십시오.** 실행 파일 하나만 옮기면 실행되지 않습니다.

주요 파일은 이렇게 놓여 있습니다. 이 밖에 고지와 파일 목록이 함께 들어 있습니다.

```text
<압축을 푼 폴더>\
├── Liche.exe                   리체를 시작하는 실행 파일 (이것을 더블클릭합니다)
├── a001_Cartoon\
│   └── Binaries\Win64\
│       ├── a001_Cartoon.exe    리체 캐릭터 프로그램
│       └── LizeInput.exe       대화창 프로그램
└── Engine\                     엔진 파일
```

## 3. 처음 실행하기

1. 맨 위의 **`Liche.exe`**를 더블클릭합니다. `a001_Cartoon\Binaries\Win64` 안의 파일을 찾아 실행할 필요는 없습니다.
2. **"Windows의 PC 보호"** 창이 뜨면 아래 [SmartScreen 안내](#windows의-pc-보호-창이-뜰-때-smartscreen)를 따릅니다.
3. PC에 Visual C++ 런타임이 없으면 "The following component(s) are required to run this program … Would you like to install them now?"라는 창이 뜹니다. **예**를 누르면 패키지에 들어 있는 Microsoft Visual C++ 재배포 패키지가 설치됩니다.
4. 바탕 화면에 유리 카드와 대화창이 나타납니다.
5. [처음 실행](first-run.md#windows-연결-설정-창)에 따라 에이전트를 연결합니다. 리체의 대답은 연결한 AI 에이전트가 만듭니다.

### "Windows의 PC 보호" 창이 뜰 때 (SmartScreen)

**Windows 판에는 코드 서명이 없습니다.** 그래서 처음 실행할 때 Microsoft Defender SmartScreen이 "Windows의 PC 보호" 창을 띄우고, 게시자가 **알 수 없는 게시자**로 보입니다.

1. Gujo 스토어에서 받은 파일인지 확인합니다. 위의 [SHA-256 확인](#받은-파일-확인하기-선택)을 해 두면 더 확실합니다.
2. 창 안의 **추가 정보**를 누릅니다.
3. 앱 이름이 `Liche.exe`인지 확인한 뒤 **실행**을 누릅니다.

이 창이 다시 뜨면 같은 순서로 실행합니다. 출처를 모르는 파일이거나 Microsoft Defender가 악성 파일로 탐지했다면 실행하지 말고 고객지원에 알려 주십시오. SmartScreen이나 Microsoft Defender를 통째로 끄지 마십시오.

Windows 보안의 **스마트 앱 컨트롤**이 켜진 PC에서는 **실행** 단추 없이 막힐 수 있습니다. 스마트 앱 컨트롤을 끄는 것은 PC 전체의 보안 설정을 바꾸는 일이라 권하지 않습니다. 이 경우 고객지원에 알려 주십시오.

### 방화벽 창이 뜰 때

처음 실행할 때 Windows 방화벽이 "UnrealGame"의 네트워크 허용 여부를 물을 수 있습니다. Windows 판에 들어 있는 언리얼 엔진의 진단 기능 때문에 뜨는 창입니다. 리체의 캐릭터와 대화창은 이 기능을 쓰지 않으니 **취소**를 눌러도 그대로 잘 동작합니다. 별도로 설치한 에이전트가 묻는 창은 그 프로그램의 안내를 따릅니다.

## 4. 끄기

- 리체 카드를 누른 뒤 `Alt+Space`를 눌러 창 메뉴를 열고 **닫기**를 고릅니다. 작업 표시줄의 리체 단추를 `Shift`를 누른 채 오른쪽 클릭해도 같은 창 메뉴가 열립니다.
- 꺼지지 않으면 작업 관리자(`Ctrl+Shift+Esc`)의 **세부 정보**에서 `a001_Cartoon.exe`를 골라 **작업 끝내기**를 누릅니다.
- 대화창 프로그램 `LizeInput.exe`는 리체가 꺼지면 함께 꺼집니다.

## 5. 화면 보호기와 자동 잠금

리체가 켜져 있는 동안 화면 보호기와 자동 잠금이 오지 않을 수 있습니다. 자리를 비울 때는 Windows 키와 L을 함께 눌러 잠가 주십시오.

## 6. 제거하기

리체는 설치 프로그램이 없어서 **설정 › 앱** 목록에는 나오지 않습니다. 폴더째 지웁니다.

1. 리체를 끄고 압축을 풀었던 폴더를 통째로 지웁니다.
2. 필요한 파일을 먼저 복사한 뒤 아래 데이터 폴더를 지웁니다. **지운 대화와 직접 만든 파일은 되돌릴 수 없습니다.**

| 위치 | 들어 있는 것 |
| --- | --- |
| `%LOCALAPPDATA%\LizeWidget` | 대화 기록과 첨부, 저장한 연결, 화면·알림 설정, 카드 위치, 로그 |
| `문서\LizeWidget` | 위젯 설정 `settings.json`과 오류 기록 |
| `문서\Lize` | 지침과 에이전트 작업 파일. 직접 만든 파일이 있는지 먼저 확인합니다 |
| `%LOCALAPPDATA%\a001_Cartoon` | 엔진(Unreal Engine)의 설정과 기록이 남아 있다면 |

`Win+R`에서 `%LOCALAPPDATA%`를 입력하면 해당 폴더가 열립니다. **문서**는 탐색기 왼쪽의 문서 폴더이며 OneDrive 안에 있을 수도 있습니다.

연결한 에이전트는 별도 프로그램이어서 리체를 지워도 그 프로그램과 데이터는 남습니다.

## 다음 단계

- [처음 실행](first-run.md)
- [문제 해결](troubleshooting.md)
