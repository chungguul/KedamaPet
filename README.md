# Kedama Pet v0.1

Windows 바탕화면에서 걷고, 창 위에 앉고, 음악에 맞춰 춤추는 데스크톱 펫입니다.

**[Windows x64 다운로드](https://github.com/chungguul/KedamaPet/releases/download/v0.1/KedamaPet-v0.1.0-win-x64.zip)** · [v0.1 릴리즈](https://github.com/chungguul/KedamaPet/releases/tag/v0.1)

[![Made with Slint](https://raw.githubusercontent.com/slint-ui/slint/master/logo/MadeWithSlint-logo-whitebg.png)](https://slint.dev/)

## 모션 미리보기

| 쓰다듬기 | 삐짐과 화해 | 창 위로 기어오르기 | 아미야 댄스 |
| :---: | :---: | :---: | :---: |
| <img src="motions/pet.webp" width="180" alt="쓰다듬으면 눈을 감고 웃는 케다마"> | <img src="motions/sulk.webp" width="180" alt="등을 돌리고 앉았다가 슬쩍 돌아보는 케다마"> | <img src="motions/climb.webp" width="180" alt="양손으로 창 윗변을 잡고 올라오는 케다마"> | <img src="motions/dance.webp" width="180" alt="음악에 맞춰 양팔을 흔들며 춤추는 케다마"> |

## 설치 및 실행

1. 릴리즈의 **Assets**에서 `KedamaPet-v0.1.0-win-x64.zip`을 다운로드합니다.
2. 사용할 폴더에 ZIP 전체를 압축 해제합니다. 실행 파일과 `KedamaPet_Data`, DLL 등은 같은 폴더 구조로 유지합니다.
3. `KedamaPet.exe`를 실행합니다. 별도 설치 과정은 없습니다.
4. 작업 표시줄 알림 영역에서 **Kedama Pet 아이콘을 좌클릭**하면 설정 창이 열립니다. 아이콘이 보이지 않으면 숨겨진 아이콘 목록을 확인합니다.

> [!IMPORTANT]
> **Windows 실행 경고**  
> 이 버전은 코드 서명이 없어 [Microsoft Defender SmartScreen](https://learn.microsoft.com/ko-kr/windows/apps/package-and-deploy/smartscreen-reputation) 경고가 표시될 수 있습니다.  
> 이 저장소의 [공식 릴리즈](https://github.com/chungguul/KedamaPet/releases/tag/v0.1)에서 받은 ZIP의 SHA-256이 게시된 값과 일치하고 출처를 신뢰하는 경우에만 **추가 정보 → 실행**을 선택합니다. 실행 버튼이 없으면 보안 설정을 해제하지 말고 실행을 중단합니다.

설정 창은 Rust + Slint로 구현했습니다. WebView2 설치가 필요하지 않습니다.

기존 v0.1에서 업데이트할 때는 펫을 종료한 뒤 새 폴더에 압축을 해제합니다. 기존 설정은 유지됩니다. 자동 실행을 사용하는 경우 새 위치에서 다시 등록합니다.

## 기본 조작

| 조작 | 동작 |
| --- | --- |
| 클릭 / 더블 클릭 | 찌르기 / 점프 |
| 길게 누르기 | 납작하게 누르기 |
| 드래그 후 놓기 | 들어 올리기, 이동, 던지기 |
| 머리 위에서 커서를 좌우로 움직이기 | 쓰다듬기 |
| 3초 안에 네 번 찌르기 | 등을 돌리고 앉기. 쓰다듬거나 12초가 지나면 해제 |
| 커서를 좌우로 빠르게 흔들기 | 커서 위치로 부르기 |
| 펫 또는 트레이 아이콘 우클릭 | 춤, 창 이동, 숨바꼭질, 재우기, 깨우기, 종료 |

### 창 위에서 놀기

- **창 위에 앉기** — 최대화하지 않은 창의 윗변에 펫을 올려놓습니다.
- **창 뒤에서 빼꼼** — 넓은 창 위에서 우클릭 메뉴의 **창 뒤에서 빼꼼**을 선택합니다. 커서가 가까워지면 숨고 멀어지면 고개를 내밉니다.
- **매달려서 기어오르기** — 펫의 얼굴을 창 윗변에 맞춰 놓습니다. 우클릭 메뉴에서도 실행할 수 있습니다.

## 설정

변경 즉시 적용하고 저장합니다. 설정 창을 닫아도 펫은 계속 실행됩니다.

| 탭 | 항목 | 기능 |
| --- | --- | --- |
| 기본 설정 | 크기 | 작게 75% · 보통 100% · 크게 135% |
| 기본 설정 | 댄스 | 음악 재생 시 아미야 댄스와 앉아서 빙글을 번갈아 실행 |
| 기본 설정 | 창 건너뛰기 | 가까운 창으로 자동 점프 |
| 기본 설정 | 회피 | 가끔 클릭을 피해 이동 |
| 고급 | 최대 프레임 | 자동 · 30 · 60 · 120 FPS. 수면 등에서는 상한보다 낮게 동작 |
| 고급 | Windows 시작 시 자동 실행 | 현재 사용자 로그인 시 실행. 기본값은 꺼짐 |

음악 인식은 Windows 미디어 세션을 사용합니다. 재생 상태를 제공하지 않거나 동영상으로 분류되는 앱에서는 반응하지 않을 수 있습니다. 춤의 자동 실행 간격은 최소 75초입니다.

## 종료 및 삭제

- **종료** — 설정 창의 **펫 종료** 또는 트레이 아이콘 우클릭 메뉴의 **종료**를 선택합니다.
- **삭제** — 자동 실행을 끄고 펫을 종료한 뒤 압축을 해제한 폴더를 삭제합니다.
- **설정 초기화** — 펫 종료 후 `%USERPROFILE%\AppData\LocalLow\KedamaPet\Kedama Pet\settings.json`을 삭제합니다. Windows 자동 실행은 별도로 관리됩니다.

## 크레딧

비공식 팬 제작물입니다. COVER Corp.와 관련이 없습니다.

- 캐릭터 — 이누가미 코로네 © COVER Corp. / hololive production
- 3D 모델 — [Kedama Korone](https://sketchfab.com/3d-models/none-1a43bd00027e44bda572bd86056cc42a) by KirbyDX · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) · 메시, 재질, 표정 및 동작 수정
- 텍스처 — Fabric068 by [ambientCG](https://ambientcg.com) · CC0 1.0

세부 출처는 배포 파일의 `CREDITS.txt`에 기재되어 있습니다.
