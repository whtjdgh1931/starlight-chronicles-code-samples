# Starlight Chronicles

**게임 클라이언트 개발 포트폴리오**  |  조성호 · 개인 프로젝트 · Unity 6000.4.8f1 / C# · Windows

몬스터를 사냥해 얻은 장비를 강화하고, 혼자 또는 다른 플레이어와 보스에 도전하는 2D 횡스크롤 액션 RPG입니다. 메이플스토리의 이동과 성장 방식을 참고했습니다.

| 포트폴리오 | 주요 내용 | PDF | PowerPoint |
| --- | --- | --- | --- |
| **클라이언트 개발** | 로비 연결, 캐릭터 복원, 협동 전투의 입력 처리와 서버 판정 | [보기 · 21쪽](docs/portfolio/Starlight_Chronicles_Client_Portfolio.pdf) · [다운로드 · 7.2 MB](docs/portfolio/Starlight_Chronicles_Client_Portfolio.pdf?raw=true) | [PPTX 35.5 MB · GIF 5개](docs/portfolio/Starlight_Chronicles_Client_Portfolio.pptx?raw=true) |
| **통합 포트폴리오** | Starlight Chronicles 1–21쪽 · Project Nemesis 22–40쪽 · 출격! 용병단 41–55쪽 | [보기 · 55쪽](docs/portfolio/Jo_Seongho_Combined_Portfolio.pdf) · [다운로드 · 9.7 MB](docs/portfolio/Jo_Seongho_Combined_Portfolio.pdf?raw=true) | — |

클라이언트 포트폴리오의 목차는 3쪽입니다. PDF를 내려받으면 목차와 상단 메뉴에서 원하는 장으로 이동할 수 있습니다. GIF는 PowerPoint 슬라이드 쇼에서 재생됩니다.

[플레이 영상](https://youtu.be/G9FgYX6wWyw) · [Windows 빌드](#게임-실행) · [Unity 데모](#unity-데모-실행) · [C# 소스 300개](Source/Assets) · [AI 활용 사례](https://github.com/whtjdgh1931/starlight-chronicles-ai-portfolio#ai-활용-사례) · [게임 QA 포트폴리오와 보고서](https://github.com/whtjdgh1931/starlight-chronicles-ai-portfolio#게임-qa)

<p align="center">
  <a href="https://youtu.be/G9FgYX6wWyw"><img src="docs/portfolio/Title.png" width="640" alt="Starlight Chronicles 타이틀 화면을 누르면 YouTube 플레이 영상이 열립니다"></a>
</p>

## 핵심 구현

클라이언트 포트폴리오 **5쪽**에서 캐릭터 선택부터 보상 저장까지 각 단계의 담당 클래스를 확인할 수 있습니다. 표의 링크는 해당 코드로 연결됩니다.

| 쪽 | 기능 | 구현과 코드 |
| --- | --- | --- |
| 6–7 | 로비 참가와 취소 | Unity Lobby에 참가한 뒤 Relay에 연결합니다. [로비 참가 직후와 Relay 응답 직후에 취소 여부를 확인](Source/Assets/01_Scripts/Network/InternetRoomService.cs#L126-L157)합니다. 요청이 취소됐다면 방 등록을 중단하고 로비에서 나갑니다. |
| 8 | 사냥터 몬스터 수 제한 | [현재 몬스터 수와 상한](Source/Assets/01_Scripts/Map/MonsterSpawner.cs#L181-L188)을 비교합니다. 최대 7마리 중 5마리가 살아 있으면 다음 생성 시점에 2마리만 추가합니다. |
| 9–11 | 캐릭터 복원과 장비 교체 | [저장 데이터를 복원](Source/Assets/01_Scripts/Save/SaveDataRestorer.cs#L10-L30)할 때 [1레벨 능력치부터 다시 계산](Source/Assets/01_Scripts/Player/Stat/PlayerStat.cs#L317-L325)합니다. 장비 교체 시 [기존 장비를 가방에 넣은 뒤 착용 슬롯을 변경](Source/Assets/01_Scripts/Item/EquipmentTransferService.cs#L18-L42)합니다. |
| 12–13 | 몬스터 행동과 보스 공격 | [몬스터 상태 전환](Source/Assets/01_Scripts/Monster/MonsterFSM/MonsterFSM.cs#L93-L147)을 관리하고, 보스의 [최종 예고선과 투사체](Source/Assets/01_Scripts/Monster/Attack/Boss/Attack/BossFanProjectileAttack.cs#L33-L68)가 같은 발사점과 방향을 사용합니다. |
| 14–16 | 협동 보스전 | 서버가 [보스의 현재 HP와 최대 HP를 함께 전송](Source/Assets/01_Scripts/Network/NetworkBossController.cs#L276-L278)합니다. 참가자 화면에서는 [기본 공격 준비 자세](Source/Assets/01_Scripts/Network/NetworkPlayerController.cs#L733-L741)를 먼저 보여 주고, 실제 공격과 피해는 서버가 판정합니다. |
| 17 | 이동·점프 반응 시간 | [참가자 본인의 위치 보간 상한](Source/Assets/01_Scripts/Network/NetworkPlayerController.cs#L228-L235)을 0.10초와 0.04초로 설정해 입력 후 캐릭터가 0.1유닛 움직일 때까지 걸린 시간을 비교했습니다. |
| 18 | 전투 보상 저장 | [결과 ID로 중복 지급을 차단](Source/Assets/01_Scripts/Save/LocalBattleResult.cs#L44-L90)합니다. 파일 저장이 실패하면 같은 세션에서 기존 결과를 그대로 다시 저장합니다. |
| 19–20 | 검사 도구와 저장 재시도 | Unity 인스펙터에서 [골드](Source/Assets/01_Scripts/Editor/GoldTesterEditor.cs#L17-L26), [아이템 수량](Source/Assets/01_Scripts/Editor/ItemTesterEditor.cs#L45-L47), [레벨](Source/Assets/01_Scripts/Editor/ExpTesterEditor.cs#L15-L25)을 조정합니다. [퀘스트 보상 지급 직후의 저장 실패](Source/Assets/01_Scripts/Debug/QuestValidation/Editor/QuestValidationRunner.cs#L729-L773)는 별도 자동 검사로 재현했습니다. |

**17쪽 · 이동과 점프 반응 시간**　같은 PC에서 방장과 참가자를 따로 실행하고 참가자 본인의 위치 보간 상한만 0.10초에서 0.04초로 낮췄습니다. 설정별로 3회씩 측정한 중앙값은 이동이 **127 → 98 ms**, 점프가 **66 → 53 ms**였습니다. 키보드와 모니터에서 발생하는 지연은 제외했습니다.

**구현 해설**　[참가자 입력과 서버 판정](01-coop-input.md) · [보스 공격 예고](02-boss-telegraph.md) · [보상 저장과 재시도](03-battle-result-save.md)

## 검증 기록

<a id="부채꼴-공격의-피해-판정--qa-1516쪽"></a>
<a id="협동-보스전에서-두-화면을-비교한-시점"></a>
<a id="ai-활용과-검증-도구"></a>

[AI 활용과 검증 도구](https://github.com/whtjdgh1931/starlight-chronicles-ai-portfolio#ai-활용-사례) · [투사체 피해 판정](https://github.com/whtjdgh1931/starlight-chronicles-ai-portfolio#부채꼴-공격의-피해-판정--qa-1516쪽) · [방장과 참가자의 체력 표시 비교](https://github.com/whtjdgh1931/starlight-chronicles-ai-portfolio#협동-보스전에서-두-화면을-비교한-시점) · [QA 통합 보고서](https://github.com/whtjdgh1931/starlight-chronicles-ai-portfolio/blob/main/docs/portfolio/Starlight_Chronicles_QA_Report.pdf)

## 게임 실행

[Windows ZIP 다운로드](https://github.com/whtjdgh1931/starlight-chronicles-code-samples/releases/download/portfolio-demo-v1/Starlight-Chronicles-Windows.zip) · [릴리스 portfolio-demo-v1](https://github.com/whtjdgh1931/starlight-chronicles-code-samples/releases/tag/portfolio-demo-v1)

1. ZIP 파일 전체를 압축 해제합니다.
2. 압축을 푼 폴더에서 `Starlight Chronicles.exe`를 실행합니다.

외부 리소스와 글꼴 라이선스 고지는 ZIP의 `THIRD-PARTY-NOTICES.txt`를 참고하세요.

## Unity 데모 실행

1. 이 저장소를 내려받아 Unity Hub에 [UnityDemo](UnityDemo) 폴더를 추가합니다.
2. Unity **6000.4.8f1**에서 `Assets/Scenes/PortfolioDemo.unity`를 열고 Play를 누릅니다.
3. **Start boss attack**을 눌러 조준을 시작합니다. 분홍색 예고가 플레이어 위치를 추적하고 금색으로 바뀌면 경로가 확정됩니다. **Lane** 버튼으로 경로를 벗어나 회피할 수 있습니다.

이 데모는 보스의 조준과 회피만 따로 실행할 수 있도록 Unity 기본 GUI로 제작했습니다. 전체 게임은 위 Windows 빌드에서 플레이할 수 있습니다.

[Source](Source/Assets)에는 게임의 C# 파일을 원래 폴더 구조로 공개했습니다. 운영용 시트 식별자가 들어간 업로더는 제외했습니다. Unity Hub에서는 독립 프로젝트인 `UnityDemo`를 열어 주세요.

## 외부 리소스 및 라이브러리

외부 에셋의 원본 그래픽·음원·라이브러리는 직접 제작한 부분에 포함하지 않습니다.

| 리소스 | 제작자 | 적용 범위 |
| --- | --- | --- |
| [Hero Editor 4D](https://github.com/hippogamesunity/HeroEditor4DHub/wiki) | Hippo Games | 캐릭터 외형·애니메이션·장비 이미지 |
| [Sunny Land](https://assetstore.unity.com/packages/2d/characters/sunny-land-103349) | Ansimuz | 맵 환경과 배경 소품 |
| [Fantasy Wooden GUI: Free](https://assetstore.unity.com/packages/2d/gui/fantasy-wooden-gui-free-103811) | Black Hammer | UI 패널과 버튼 |
| [Free - Casual & Relaxing Game Music Pack](https://assetstore.unity.com/packages/audio/music/free-casual-relaxing-game-music-pack-262740) | SLD Audio | Happy·Forest·Mystery·Darkness 배경음악 |
| [RPG Essentials SFX – Free!](https://leohpaz.itch.io/rpg-essentials-sfx-free) | Leohpaz | 베기·부활 효과음 설정 |
| [배민 연성체](https://www.woowahan.com/fonts) | 우아한형제들 | 화면 텍스트의 원본 글꼴 |
| [DOTween](https://dotween.demigiant.com/) | Demigiant | UI와 게임 오브젝트 트윈 연출 |
| [Google Sheets To Unity](https://assetstore.unity.com/packages/tools/utilities/google-sheets-to-unity-73410) | Greener Games | Google Sheets 연동 |

`Casual Game Sounds`도 프로젝트에 포함돼 있습니다. 제작자는 Dustyroom이며 동봉된 문서에는 CC0로 명시돼 있습니다. 현재 확인한 게임 씬·프리팹·설정에서는 직접 참조를 찾지 못해 사용 목록과 구분했습니다.

각 리소스의 이용 조건은 원본 배포처와 동봉된 라이선스를 따릅니다. 배민 연성체의 이용 조건은 [공식 폰트 라이선스](https://www.woowahan.com/fonts/license)에서 확인할 수 있습니다.

## 주요 패키지

| 패키지 | 버전 |
| --- | --- |
| Universal Render Pipeline | 17.4.0 |
| Input System | 1.19.0 |
| Cinemachine | 2.10.7 |
| Netcode for GameObjects | 2.13.2 |
| Multiplayer Services | 2.1.3 |
| Unity Transport | 2.7.2 |
| Unity Test Framework | 1.6.0 |
