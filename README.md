# Starlight Chronicles

**조성호 | 개인 프로젝트 · 기획, 개발, QA | Unity 6000.4.8f1 / C# · Windows**

몬스터를 사냥해 얻은 장비를 강화하고, 혼자 또는 다른 플레이어와 보스에 도전하는 2D 횡스크롤 액션 RPG입니다. 메이플스토리의 이동과 성장 방식을 참고했습니다.

| 포트폴리오 | 주요 내용 | PDF | PowerPoint |
| --- | --- | --- | --- |
| **클라이언트 개발** | 로비 연결, 캐릭터 복원, 협동 전투의 입력 처리와 서버 판정 | [보기 · 21쪽](docs/portfolio/Starlight_Chronicles_Client_Portfolio.pdf) · [다운로드 · 7.2 MB](docs/portfolio/Starlight_Chronicles_Client_Portfolio.pdf?raw=true) | [PPTX 35.5 MB · GIF 5개](docs/portfolio/Starlight_Chronicles_Client_Portfolio.pptx?raw=true) |
| **게임 QA** | 저장 복원 오류 재현, 투사체 회피·피격 비교, 보스 체력 표시 재검사 | [보기 · 23쪽](docs/portfolio/Starlight_Chronicles_QA_Portfolio.pdf) · [다운로드 · 7.3 MB](docs/portfolio/Starlight_Chronicles_QA_Portfolio.pdf?raw=true) | [PPTX 11.2 MB · GIF 1개](docs/portfolio/Starlight_Chronicles_QA_Portfolio.pptx?raw=true) |
| **QA 통합 보고서** | 저장 복원, 보스 투사체, 협동 보스 체력 표시의 재현 절차와 결과 | [보기 · 7쪽](docs/portfolio/Starlight_Chronicles_QA_Report.pdf) · [다운로드](docs/portfolio/Starlight_Chronicles_QA_Report.pdf?raw=true) | — |

**[통합 포트폴리오 보기 · 55쪽](docs/portfolio/Jo_Seongho_Combined_Portfolio.pdf)** · [PDF 다운로드 · 9.7 MB](docs/portfolio/Jo_Seongho_Combined_Portfolio.pdf?raw=true)

**1–21쪽** Starlight Chronicles · **22–40쪽** Project Nemesis · **41–55쪽** 출격! 용병단

PDF를 내려받으면 목차와 상단 메뉴에서 원하는 장으로 이동할 수 있습니다. 목차는 **클라이언트 3쪽**, **QA 2쪽**에 있습니다. 프로젝트 개요의 YouTube와 GitHub 로고를 누르면 플레이 영상과 소스 코드가 열립니다. PDF에는 GIF가 정지 화면으로 표시됩니다. 움직임은 PowerPoint 슬라이드 쇼에서 확인할 수 있습니다.

[플레이 영상](https://youtu.be/G9FgYX6wWyw) · [Windows 빌드](#게임-실행) · [Unity 데모](#unity-데모-실행) · [C# 소스 300개](Source/Assets) · [QA 검사 결과](#검증-기록) · [AI 활용 포트폴리오](https://github.com/whtjdgh1931/starlight-chronicles-ai-portfolio)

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
| 19–20 | 검사 도구와 저장 재시도 | Unity 인스펙터에서 [골드](Source/Assets/01_Scripts/Editor/GoldTesterEditor.cs#L17-L26), [아이템 수량](Source/Assets/01_Scripts/Editor/ItemTesterEditor.cs#L45-L47), [레벨](Source/Assets/01_Scripts/Editor/ExpTesterEditor.cs#L15-L25)을 조정합니다. [퀘스트 보상 지급 직후의 저장 실패](#ai-활용과-검증-도구)는 별도 자동 검사로 재현했습니다. |

**17쪽 · 이동과 점프 반응 시간**　같은 PC에서 방장과 참가자를 따로 실행하고 참가자 본인의 위치 보간 상한만 0.10초에서 0.04초로 낮췄습니다. 설정별로 3회씩 측정한 중앙값은 이동이 **127 → 98 ms**, 점프가 **66 → 53 ms**였습니다. 키보드와 모니터에서 발생하는 지연은 제외했습니다.

**구현 해설**　[참가자 입력과 서버 판정](01-coop-input.md) · [보스 공격 예고](02-boss-telegraph.md) · [보상 저장과 재시도](03-battle-result-save.md)

## 검증 기록

개인 프로젝트에서 진행 기록과 보상에 영향을 주는 오류, 화면 표시와 실제 전투 판정의 차이를 우선 확인했습니다. [QA 통합 보고서](docs/portfolio/Starlight_Chronicles_QA_Report.pdf?raw=true)에 세 사례의 재현 절차와 검사 로그를 모았습니다.

| 검사 대상 | 확인한 결과 | QA 포트폴리오 | 통합 보고서 |
| --- | --- | --- | --- |
| 동일 캐릭터에 저장 데이터 반복 적용 | 장비가 없는 5레벨 캐릭터의 최대 HP가 저장 직전 550에서 2회차 950, 3회차 1,350으로 늘었습니다. 수정 후 장비 조건 3가지에서 2·3회차를 비교한 6건 모두 저장 직전 능력치와 일치했습니다. | 5–8쪽 | 1–2쪽, 6쪽 |
| 보스 부채꼴 공격 | 투사체 5발의 발사 방향이 각각 최종 예고선과 일치했습니다. 예고 중에는 HP가 유지됐고, 발사 0.504초 뒤 투사체가 처음 닿았을 때 HP가 줄었습니다. | 13–17쪽 | 3–4쪽, 7쪽 |
| 협동 보스전 체력 표시 | 테스트를 위해 방장 쪽에서만 보스 최대 HP를 낮추자 두 화면의 체력 비율이 달라졌습니다. [서버가 보낸 현재 HP와 최대 HP로 계산](Source/Assets/01_Scripts/Network/NetworkBossController.cs#L334-L337)하도록 수정한 뒤 다섯 시점을 두 차례씩 비교했습니다. 화면이 안정된 뒤 **10회 모두 비율과 막대 수가 일치**했습니다. | 18–21쪽 | 5쪽 |

### 부채꼴 공격의 피해 판정 · QA 15–16쪽

| 검사 방법 | 확인 조건 | 결과 |
| --- | --- | --- |
| 직접 플레이 · 16쪽 상단 | 투사체를 피한 경우와 맞은 경우를 서로 다른 공격에서 확인 | 회피 시 HP 2,430 유지 · 피격 시 2,040 → 1,933 (피해 107) |
| Unity 자동 검사 · 15쪽 | 캐릭터를 탄도 밖에 고정하고 투사체 5발이 생성돼 모두 회수될 때까지 관찰 | 충돌 0회 · HP 1,000 유지 |
| Codex 조작·촬영 · 16쪽 하단 | 1레벨 캐릭터로 보스와의 거리를 같게 맞춘 뒤 점프 회피와 제자리 피격을 각각 시연 | 회피 시 HP 1,000 유지 · 피격 시 1,000 → 888 (피해 112) |

16쪽 하단의 두 장면은 판정 방식을 보여 주기 위해 별도로 촬영했습니다. 수동 검사 결과에는 직접 플레이한 기록만 포함했습니다.

### 협동 보스전에서 두 화면을 비교한 시점

수정 후 재검사에서는 같은 PC에서 Unity Main Editor와 Player 2를 실행했습니다. 보스의 최대 HP를 방장 쪽은 500, 참가자 쪽은 2,000으로 설정했습니다. 아래는 각 시점에 화면이 안정된 뒤 읽은 값입니다.

| 화면 | 입장 | 방장 공격 | 참가자 공격 | 연속 공격 | 재접속 후 재입장 |
| --- | ---: | ---: | ---: | ---: | ---: |
| 방장 | 100% | 83% | 65% | 30% | 100% |
| 참가자 | 100% | 83% | 65% | 30% | 100% |

방장 공격 직후의 HP는 412.5 / 500입니다. 게임에서 82.5%를 올림해 83%로 표시합니다. 외부망에서의 동작과 전송 직후 두 화면 사이의 지연은 측정하지 않았습니다.

## AI 활용과 검증 도구

Codex를 활용해 퀘스트 보상 수령 직전까지 진행할 수 있는 Unity 에디터 도구를 만들었습니다. ‘숲길의 첫걸음’ 퀘스트에서 [달팽이 처치 8회를 모의 실행](Source/Assets/01_Scripts/Debug/QuestValidation/Editor/QuestValidationRunner.cs#L566-L571)해 진행도가 8/8로 바뀌고 보상 수령 버튼이 활성화되는지 확인했습니다.

별도 자동 검사에서는 10골드에 보상 7골드를 더한 직후 [파일 쓰기를 한 번 막았습니다](Source/Assets/01_Scripts/Debug/QuestValidation/Editor/QuestValidationRunner.cs#L729-L773). 메모리에는 17골드, 파일에는 10골드가 남았습니다. 같은 보상을 다시 요청해도 추가 지급은 없었고, 저장만 재시도하자 파일에 17골드와 수령 기록이 남았습니다.

[AI 포트폴리오 13–14쪽](https://github.com/whtjdgh1931/starlight-chronicles-ai-portfolio/blob/main/docs/portfolio/Starlight_Chronicles_Portfolio.pdf)에는 검사 도구의 동작과 자동 검사 방법이, [QA 포트폴리오 9–10쪽](docs/portfolio/Starlight_Chronicles_QA_Portfolio.pdf)에는 재현 절차와 검사 결과가 담겨 있습니다.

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
