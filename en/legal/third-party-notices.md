# Third-party notices

[Guide home](../README.md) · [한국어](../../legal/third-party-notices.md)

Agent Liche includes software, fonts, and an engine made by other companies and individuals. Liche herself (the program, character, artwork, and other content) belongs to the seller and is not distributed under the licenses below. Liche's terms of use are in the [End User License Agreement (EULA, Korean)](../../legal/eula.md). Each component is subject to its own license.

## Notice file

The notice files in the package are the authoritative source for the full list and license texts. This page explains where to find them and summarizes the major components. If this page differs from a notice file, the notice file takes precedence.

| Platform | Notice file location |
| --- | --- |
| Windows | `NOTICES.txt` at the top of the extracted folder, and the font notices `Pretendard-OFL.txt` and `Liche-Font-Sources.md` under `a001_Cartoon\Binaries\Win64` |
| macOS | `GUJO Agent Liche.app/Contents/Resources/THIRD_PARTY_NOTICES` and `NOTICE` (right-click the app in Finder › **Show Package Contents**) |

On the Mac version, see this file under **Settings › About › Third-party notices**.

## Contents of the Mac notice file

1. **Packages:** The names, versions, and licenses of the Rust and npm packages used by the work window, the service, the command line tool, and the widget
2. **Unreal Engine:** The Unreal® Engine license attribution, the third-party software and fonts of the engine in the 3D Liche program, and the KawaiiPhysics plugin
3. **License texts:** The license texts of these components

The engine's notices are also in `GUJO Agent Liche.app/Contents/Helpers/LicheCharacter.app/Contents/UE/NOTICES.txt`, inside the 3D Liche program.

## Major components

| Component | Rights holder | Notes |
| --- | --- | --- |
| Unreal® Engine | Epic Games, Inc. | Engine that renders the 3D Liche |
| KawaiiPhysics | pafuhana1213 | Plugin that calculates hair and clothing movement. MIT License |
| NEXON Lv.1 Gothic | NEXON Korea | Font on the 3D Liche card. Used only inside the app |
| Roboto, Droid Sans, and Noto | Google | Fonts that the engine puts into the 3D Liche program. Apache License 2.0 (Roboto and Droid Sans), SIL Open Font License 1.1 (Noto) |
| Rust and npm packages | The authors of each package | Each under its own license |
| Microsoft Visual C++ Redistributable | Microsoft Corporation | Included only in the Windows package. The launcher asks to install it only on PCs that need it |

Agent Liche uses Unreal® Engine. Unreal® is a trademark or registered trademark of Epic Games, Inc. in the United States of America and elsewhere.

Unreal® Engine, Copyright 1998 – 2026, Epic Games, Inc. All rights reserved.

Portions of this software are copyright © The FreeType Project (http://www.freetype.org). All rights reserved.

## External services used with Liche

The AI agents you connect (Claude Code, Codex, OpenClaw, Hermes, and others) and their AI services are not included in Liche. The terms of each service apply.
