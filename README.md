# 유니티를 활용한 RPG 게임 개발 [유니티 엔진 개발자가 알려주는]

<p align="center">
<a href="https://ronniej.sfuhost.com/unity-rpg-game-development-book/"><img src="https://contents.kyobobook.co.kr/sih/fit-in/458x0/pdt/9791161757230.jpg" alt="유니티를 활용한 RPG 게임 개발 표지" width="300"></a>
</p>
<p align="center">
저자: 장세윤 | 출판사: 에이콘출판사
</p>
<p align="center">
<a href="https://ronniej.sfuhost.com/unity-rpg-game-development-book/"><b>책 안내 페이지</b></a> ·
<a href="https://product.kyobobook.co.kr/detail/S000218682118">교보문고</a> ·
<a href="https://www.yes24.com/product/goods/167476896">YES24</a> ·
<a href="https://www.aladin.co.kr/shop/wproduct.aspx?ItemId=379009863">알라딘</a>
</p>

<p align="center">
<a href="https://youtu.be/Q7_wX7qL4ZU"><img src="https://img.youtube.com/vi/Q7_wX7qL4ZU/maxresdefault.jpg" alt="유니티를 활용한 RPG 게임 개발 소개 영상" width="560"></a><br>
<a href="https://youtu.be/Q7_wX7qL4ZU">▶ 소개 영상 보기 (1분 29초)</a>
</p>

「유니티를 활용한 RPG 게임 개발」의 예제 프로젝트 저장소입니다.
플레이어 이동부터 전투, 몬스터 AI, 인벤토리, 퀘스트, 보스전, 빌드까지 액션 RPG 한 편을 하나의 프로젝트로 완성합니다.

## 빠른 시작

`main` 브랜치에는 빈 프로젝트만 있습니다. **예제는 장별 브랜치(`Chapter1`~`Chapter15`)에 있습니다.**

### 1. 예제 받기

**Git을 사용하는 경우**

```bash
git clone https://github.com/hamtol2/Book_UnityActionRPG.git
cd Book_UnityActionRPG
git checkout Chapter15
```

다른 장을 보려면 `Chapter15` 대신 원하는 장의 브랜치 이름을 입력합니다.

**Git을 사용하지 않는 경우**

저장소 화면 왼쪽 위의 브랜치 메뉴에서 원하는 장을 고른 뒤, **Code > Download ZIP**으로 받습니다.

> 브랜치 하나의 프로젝트 크기는 약 560MB입니다.

### 2. 유니티에서 열기

1. 유니티 허브에서 유니티 6.0(`6000.0.23f1`)을 설치합니다.
2. 유니티 허브의 프로젝트 추가 메뉴에서 받은 폴더를 선택해 엽니다.
3. `Assets/RPGGame/Scenes` 폴더에서 아래 씬을 열고 플레이합니다.

| 브랜치 | 실행할 씬 |
| --- | --- |
| `Chapter1`~`Chapter13` | `Prototype` |
| `Chapter14` | `Game` |
| `Chapter15` | `GameStart` (게임 시작 화면에서 `Game` 씬으로 이어집니다) |

## 조작 방법

| 동작 | 키보드 / 마우스 | 게임패드 |
| --- | --- | --- |
| 이동 | WASD 또는 방향키 | 왼쪽 스틱 |
| 카메라 회전 | 마우스 이동 | 오른쪽 스틱 |
| 점프 | Space | 아래쪽 버튼 (A / ×) |
| 공격 | 마우스 왼쪽 버튼 또는 Enter | 왼쪽 버튼 (X / □) |

공격은 무기 아이템을 획득한 뒤에 할 수 있습니다. 위 표는 완성 프로젝트(`Chapter15`) 기준이며, 앞쪽 장에는 아직 구현되지 않은 동작이 있습니다.

## 장별 브랜치

각 브랜치에는 해당 장까지 구현한 프로젝트가 들어 있습니다. 실습하다 막히면 그 장의 브랜치와 비교해 보세요.

| 장 | 브랜치 | 내용 |
| --- | --- | --- |
| 1장 | [`Chapter1`](https://github.com/hamtol2/Book_UnityActionRPG/tree/Chapter1) | 개발 환경 설정 |
| 2장 | [`Chapter2`](https://github.com/hamtol2/Book_UnityActionRPG/tree/Chapter2) | 플레이어 이동 기능 구현 |
| 3장 | [`Chapter3`](https://github.com/hamtol2/Book_UnityActionRPG/tree/Chapter3) | 점프 및 공격 기능 구현 |
| 4장 | [`Chapter4`](https://github.com/hamtol2/Book_UnityActionRPG/tree/Chapter4) | 무기 아이템 및 공격 스테이트 업데이트 |
| 5장 | [`Chapter5`](https://github.com/hamtol2/Book_UnityActionRPG/tree/Chapter5) | 게임 데이터 (CSV, Scriptable Object) |
| 6장 | [`Chapter6`](https://github.com/hamtol2/Book_UnityActionRPG/tree/Chapter6) | 몬스터 제작 |
| 7장 | [`Chapter7`](https://github.com/hamtol2/Book_UnityActionRPG/tree/Chapter7) | 몬스터의 추격 및 공격 기능 구현 |
| 8장 | [`Chapter8`](https://github.com/hamtol2/Book_UnityActionRPG/tree/Chapter8) | 전투 및 대미지 시스템 |
| 9장 | [`Chapter9`](https://github.com/hamtol2/Book_UnityActionRPG/tree/Chapter9) | 사용자 인터페이스 |
| 10장 | [`Chapter10`](https://github.com/hamtol2/Book_UnityActionRPG/tree/Chapter10) | 인벤토리 시스템 |
| 11장 | [`Chapter11`](https://github.com/hamtol2/Book_UnityActionRPG/tree/Chapter11) | 퀘스트 시스템과 NPC |
| 12장 | [`Chapter12`](https://github.com/hamtol2/Book_UnityActionRPG/tree/Chapter12) | 레벨 시스템 |
| 13장 | [`Chapter13`](https://github.com/hamtol2/Book_UnityActionRPG/tree/Chapter13) | 보스 몬스터 제작 |
| 14장 | [`Chapter14`](https://github.com/hamtol2/Book_UnityActionRPG/tree/Chapter14) | 스테이지와 게임의 완성 |
| 15장 | [`Chapter15`](https://github.com/hamtol2/Book_UnityActionRPG/tree/Chapter15) | 게임 시작 씬 및 빌드 |

## 폴더 구성

완성 프로젝트(`Chapter15`)의 `Assets/RPGGame` 폴더 구성입니다.

```text
Assets/RPGGame
├─ Animation Controllers   애니메이터 컨트롤러
├─ Art                     모델, 텍스처, 폰트 등 그래픽 리소스
├─ Audio                   배경 음악과 효과음
├─ Data                    CSV 원본 데이터와 아이템 데이터
├─ Prefabs                 프리팹
├─ Resources               실행 중에 불러오는 리소스
├─ Scenes                  GameStart, Game, Prototype 씬
├─ Scripts                 C# 스크립트
│  ├─ Items                아이템
│  ├─ Monsters             몬스터와 보스
│  ├─ NPC                  NPC
│  ├─ Player               플레이어
│  ├─ Quest                퀘스트
│  ├─ UI                   사용자 인터페이스
│  └─ Utility              공용 기능
└─ Shaders                 셰이더
```

## 이 책에서 다루는 주요 내용

- 유한 상태 기계(FSM)로 구현하는 플레이어 이동, 점프, 공격
- 시야를 기반으로 플레이어를 추격하고 공격하는 몬스터 AI
- 공격 판정과 대미지 처리 등 전투 시스템
- Scriptable Object를 활용한 플레이어, 몬스터, 퀘스트, NPC 데이터 관리
- 사용자 인터페이스(UI)와 인벤토리 시스템
- 퀘스트, NPC, 경험치와 레벨 시스템
- 근접 공격과 범위 공격을 하는 보스 몬스터
- 게임 시작 씬 구성과 최종 빌드

## 대상 독자

- RPG 게임 개발에 입문하려는 학생과 개발자
- RPG 게임의 구조와 구현 과정을 체계적으로 배우고 싶은 분
- 캐릭터, 전투, UI 등 유니티의 다양한 기능을 하나의 프로젝트로 익히고 싶은 분
- Scriptable Object를 활용한 게임 데이터 관리를 배우고 싶은 분

유니티 설치부터 다루지만 C# 문법을 따로 설명하는 장은 없으므로, C# 기초를 먼저 익히고 시작하시면 수월합니다.

## 유니티 버전

- 이 저장소의 프로젝트는 유니티 6.0(`6000.0.23f1`)을 기준으로 제작되었습니다.
- **완성 프로젝트를 유니티 6.3 LTS(`6000.3.31f1`)와 6.7 LTS(`6000.7.1f1`)로 업그레이드해, 처음부터 게임 클리어까지 플레이되는 것을 확인했습니다. 6.7 LTS에서는 윈도우 빌드와 실행도 확인했습니다.** (2026년 12월)
- 6.7 LTS에서는 일부 API가 사용 중단 예정이라는 경고가 표시되지만, 플레이와 빌드에는 영향이 없습니다.
- 이후 버전에서 열면 프로젝트 변환이 진행되므로, 열기 전에 복사본을 만들어 두시길 권합니다.
- 렌더 파이프라인은 Built-in을 사용합니다. 사용한 3D Game Kit 애셋이 URP와 HDRP를 지원하지 않기 때문입니다.

## 라이선스

이 README 및 관련 저장소의 모든 내용은 저작권이 보호됩니다.
비상업적 학습, 참고 목적으로는 자유롭게 사용 가능하지만, 무단 복제나 상업적 재배포는 금지됩니다.

본 프로젝트에서는 Unity Asset Store에서 무료로 제공되는 [**3D Game Kit**](https://assetstore.unity.com/packages/templates/tutorials/unity-learn-3d-game-kit-115747) ([**Standard Unity Asset Store EULA 적용**](https://unity.com/kr/legal/as-terms)) 에셋을 사용하였습니다.
해당 에셋은 Unity 라이선스 하에, 게임 빌드 결과물에 포함하여 사용할 수 있으며, 상업용 또는 비상업용 프로젝트 모두에 사용이 가능합니다.
