# 제3자 고지

[안내서 처음으로](../README.md) · [English](../en/legal/third-party-notices.md)

Agent Liche에는 다른 회사와 개인이 만든 소프트웨어, 글꼴, 엔진이 들어 있습니다. 리체 자체(프로그램, 캐릭터, 그림과 그 밖의 콘텐츠)는 판매자의 것이며 아래 라이선스로 배포하지 않습니다. 리체의 사용 조건은 [최종 사용자 사용권 계약 (EULA)](eula.md)에 있고, 각 구성 요소에는 그 구성 요소의 라이선스가 적용됩니다.

## 고지 파일

전체 목록과 라이선스 전문은 패키지에 들어 있는 고지 파일이 기준입니다. 이 페이지는 그 파일을 찾는 방법과 주요 구성 요소를 요약합니다. 이 페이지와 고지 파일이 다르면 고지 파일이 우선합니다.

| 플랫폼 | 고지 파일의 위치 |
| --- | --- |
| Windows | 압축을 푼 폴더 맨 위의 `NOTICES.txt`, 그리고 `a001_Cartoon\Binaries\Win64`의 글꼴 안내 `Pretendard-OFL.txt`와 `Liche-Font-Sources.md` |
| macOS | `GUJO Agent Liche.app/Contents/Resources/THIRD_PARTY_NOTICES`와 `NOTICE` (Finder에서 앱을 오른쪽 클릭 › **패키지 내용 보기**) |

Mac 판에서는 **설정 › 정보 › 제3자 고지**에서 이 파일을 봅니다.

## Mac 판 고지 파일의 구성

1. **패키지:** 작업 창, 서비스, 명령줄 도구, 위젯이 쓰는 Rust와 npm 패키지의 이름, 버전, 라이선스
2. **Unreal Engine:** Unreal® Engine 사용권의 표시 문구, 3D 리체 프로그램에 들어 있는 엔진의 제3자 소프트웨어와 글꼴, KawaiiPhysics 플러그인
3. **라이선스 전문:** 위 구성 요소의 라이선스 글

3D 리체 프로그램 안의 `GUJO Agent Liche.app/Contents/Helpers/LicheCharacter.app/Contents/UE/NOTICES.txt`에도 엔진의 고지가 있습니다.

## 주요 구성 요소

| 구성 요소 | 권리자 | 비고 |
| --- | --- | --- |
| Unreal® Engine | Epic Games, Inc. | 3D 리체를 그리는 엔진입니다 |
| KawaiiPhysics | pafuhana1213 | 머리카락과 옷의 흔들림을 계산하는 플러그인입니다. MIT 라이선스 |
| NEXON Lv.1 Gothic | NEXON Korea | 3D 리체 카드의 글꼴입니다. 앱 안에 포함해서만 씁니다 |
| Roboto, Droid Sans, Noto | Google | 엔진이 3D 리체 프로그램에 함께 넣는 글꼴입니다. Apache License 2.0(Roboto, Droid Sans), SIL Open Font License 1.1(Noto) |
| Rust와 npm 패키지 | 각 패키지의 저작자 | 각자의 라이선스를 따릅니다 |
| Microsoft Visual C++ 재배포 패키지 | Microsoft Corporation | Windows 패키지에만 들어 있습니다. 필요한 PC에서만 시작 파일이 설치를 묻습니다 |

Agent Liche uses Unreal® Engine. Unreal® is a trademark or registered trademark of Epic Games, Inc. in the United States of America and elsewhere.

Unreal® Engine, Copyright 1998 – 2026, Epic Games, Inc. All rights reserved.

Portions of this software are copyright © The FreeType Project (http://www.freetype.org). All rights reserved.

## 함께 쓰는 바깥 서비스

여러분이 연결한 AI 에이전트(Claude Code, Codex, OpenClaw, Hermes 등)와 그 AI 서비스는 리체에 들어 있지 않습니다. 각 서비스의 약관을 따릅니다.
