# Trapper

> 2인 네트워크 협동 디펜스 게임 · Unreal Engine 5 / C++

몬스터가 지나가는 길에 함정을 설치하고 활로 사격해, 두 명의 플레이어가 함께 타워를 지키는 협동 디펜스 게임입니다.
이 저장소는 게임 클라이언트의 C++ 모듈(`TrapperProject`) 소스입니다.

## 프로젝트 정보

| 항목 | 내용 |
| --- | --- |
| 장르 | 2인 네트워크 협동 디펜스 |
| 엔진 / 언어 | Unreal Engine 5, C++ |
| 제작 인원 | 11명 (기획 3 · 아트 3 · 프로그래머 5) |
| 제작 기간 | 2024.04.01 ~ 2024.11.13 |
| 담당 | 프로그래밍 팀장, 게임 클라이언트, 몬스터 |
| 플레이 영상 | [YouTube](https://www.youtube.com/watch?v=j8W2ywaVRY0) |

## 게임 흐름

`Title` → `Main`(로그인·방 참가) → `Lobby`(방 목록·친구·초대) → `Opening`(오프닝 시퀀스) → `Trapper`(본 게임) → `Ending`

본 게임은 `TrapperGameState::EGameProgress` 기준으로 **튜토리얼 → 정비 → 웨이브 → 보스 웨이브 → 보너스 웨이브 → 각성 → 클리어/게임오버** 순서로 진행되며, 1P·2P의 몬스터/함정 점수와 협동 점수를 따로 집계합니다.

## 담당 구현

### 몬스터 AI

- `AIController` + Behavior Tree 조합으로 몬스터별 AI를 구성 (`Monster/AI`)
  - BT Task 14종: 몬스터/보스별 공격, 스폰, 페이즈 전환, 기둥 이동, 자기장 활성화, 액터 파괴 등
  - BT Service 4종: 사망 확인, 플레이어 주시, 화살 스폰, 상태 확인
  - 몬스터별 AI 컨트롤러: ADC · CDC · Debuffer · Detected · Golem · Boss Phase1/2
- 모든 몬스터는 스포너에서 스폰되어 길을 따라 타워로 이동하며, 함정과 플레이어의 화살에 데미지를 받습니다. 플레이어를 감지하면 일정 거리 안에서 공격합니다.

### 애니메이션 이벤트 처리

- 몬스터별 `AnimInstance`(`ADCAnimInstance`, `CDCAnimInstance`, `DebufferAnimInstance`, `DetectedAnimInstance`, `BossAnimInstance`)와 `AnimNotify` 20여 종으로 공격 판정, 스폰, 콤보, 스턴/다운 루프, 페이즈 전환, 사망 연출을 처리
- 이동·공격·피격·사망 같은 몬스터 상태를 UI와 연동해 표시

### 최적화 / 디버깅

- Unreal Insights로 프레임을 프로파일링해 병목 구간을 찾고 최적화

## 주요 시스템

| 영역 | 위치 | 내용 |
| --- | --- | --- |
| 함정 | `Trap/` | 공통 베이스 `ATrapBase`와 함정 8종(가시·곰덫·판자·길로틴·화약통·기름주머니·박수·말뚝). 설치 위치(바닥/벽/천장), 발동 방식(일반 화살/자기 화살/자동), 상태 이상(다운·넉백·스턴·슬로우)을 enum으로 정의하고, 설치 비용·개수 제한·철거·다중 킬 판정까지 처리 |
| 활 | `Bow/` | 차지·조준·발사 메커니즘(`UBowMechanics`), 일반 화살과 자기 화살, 조준/사격 시 FOV·카메라 암 오프셋 타임라인 연출 |
| 자기 이동 | `GameElement/`, `Character/` | 자기 기둥(`AMagneticPillar`)과 자기 화살로 이동하는 `MagneticMoving` 상태. 기둥 활성화 상태(1P/2P 준비·활성·쿨타임·파손)를 복제해 동기화 |
| 업그레이드 | `Upgrade/` | 데이터 테이블 기반 업그레이드 항목·수치(`FUpgradeTable`, `FPillarUpgradeTable`), 정비 단계의 업그레이드 모드 |
| 퀘스트 | `Quest/` | 퀘스트 매니저·월드 서브시스템, 상호작용 액터·이동 트리거 박스·퀘스트 이펙트, 퀘스트/퀘스트 액터 데이터 테이블 |
| 대화 | `Dialog/` | 대화 매니저와 대화 HUD(음성 재생 포함) |
| 웨이브/연출 | `Sequence/` | 첫 웨이브·보스 등장·보너스 웨이브·엔딩 시퀀스 매니저(레벨 시퀀스·미디어 연동) |
| 핑/마커 | `Ping/` | 플레이어 핑·퀘스트 핑, 맵 마커(맵·트랩), 피격·방향 피해 인디케이터 |
| 타워/포탑 | `Tower/`, `Turret/` | 방어 목표 타워와 포탑, 투사체 |
| 맵 | `Map/` | 월드맵·미니맵과 연동되는 맵 메커니즘 |
| HUD/UI | `Widget/` | 체력바·보스바·미니맵·월드맵·트랩 선택·업그레이드·핑 선택·점수·결과·멀티킬·옵션(그래픽/사운드/조작) 등 |
| 데이터 | `Data/` | 캐릭터·몬스터·튜토리얼 몬스터·웨이브·퀘스트·대화·이벤트 코드 데이터 테이블 구조체 |
| 사운드/옵션 | `Sound/`, `Options.h` | 사운드 매니저(SoundMix·SoundClass), 그래픽·사운드·조작 설정 구조체 |
| 프레임워크 | `Framework/` | GameMode·GameState(진행 상태·점수)·PlayerController·PlayerState |
| 상태/데미지 | `Component/Stats/`, `DamageType/` | 체력 컴포넌트, 다운·넉백·스턴 데미지 타입 |

## 네트워크 구조

- **로그인/로비**: TCP 소켓 클라이언트. `FSocket` 위에 `RecvWorker`/`SendWorker` 스레드를 두고 수신·송신 큐로 패킷을 처리합니다 (`Network/`)
- **패킷**: 4바이트 헤더(`PacketSize`, `PacketID`) + Protobuf 메시지(`Network/Protocol.pb.*`, `Struct.pb.*`, `Enum.pb.*`)를 `ServerPacketHandler`의 핸들러 테이블(`PKT_C_*` / `PKT_S_*`)에서 디스패치합니다.
- **흐름**: 계정 생성·중복 확인·로그인, 친구 추가·요청, 방 생성/목록/참가/초대, 채팅, 게임 입장까지 서버 패킷으로 처리하고, 게임 입장 시 방 정보(방 번호·방 IP)로 게임 서버에 접속합니다.
- **인게임 동기화**: 언리얼 리플리케이션(`Replicated`, `ReplicatedUsing`)과 RPC(`Server`, `Client`, `NetMulticast`)로 캐릭터 상태·데미지, 함정 설치/발동, 몬스터 AI 이벤트, 핑, 시퀀스 재생을 동기화합니다.
- **전역 상태**: `TrapperGameInstance`가 서버 접속, 방·친구 정보, 그래픽·사운드·조작 옵션의 저장/불러오기를 담당합니다.

## 디렉터리 구조

```
.
├─ TrapperProject.Build.cs      모듈 의존성 설정
├─ TrapperProject.h/.cpp        모듈 진입점, 패킷 헤더·SendBuffer
├─ TrapperGameInstance.*        서버 접속·패킷 처리·방/친구·옵션 저장
├─ ServerPacketHandler.*        패킷 ID 정의와 핸들러 테이블
├─ Options.h                    그래픽/사운드/조작 설정 구조체
├─ Character/                   플레이어 캐릭터, 애니메이션 인스턴스, 카메라 매니저, 이동 컴포넌트
├─ Bow/                         활·화살(일반/자기), 조준·발사 메커니즘
├─ Trap/                        함정 베이스와 8종, 설치·발동·상태이상 정의, 애니메이션·이펙트
├─ Monster/                     몬스터 종류, AI(BT Task·Service), 애니메이션·AnimNotify, 무기, 보스
├─ GameElement/                 자기 기둥, 아이템, 스포너, 스플라인, 경로 표시
├─ Tower/ Turret/               방어 목표 타워와 포탑
├─ Upgrade/                     업그레이드 데이터·메커니즘
├─ Quest/ Dialog/ Sequence/     퀘스트, 대화, 웨이브·보스·엔딩 연출
├─ Ping/ Map/                   핑·마커, 맵 메커니즘
├─ Framework/                   GameMode·GameState·PlayerController·PlayerState
├─ Title/ Main/ Lobby/ Opening/ 레벨별 GameMode·GameState·PlayerController와 UI
├─ Widget/                      HUD·UI 위젯
├─ Data/                        데이터 테이블 구조체
├─ Network/                     PacketSession, 송수신 워커 스레드, Protobuf 생성 코드
├─ Sound/                       사운드 매니저
└─ TP_ThirdPerson/              언리얼 기본 3인칭 템플릿 클래스
```

## 실행 환경

- Unreal Engine 5 프로젝트의 C++ 모듈 소스입니다. `.uproject`, `Config/`, `Content/`(블루프린트·에셋)는 이 저장소에 포함되어 있지 않아 소스만으로는 빌드·실행되지 않습니다.
- 빌드에는 `ProtobufCore` 플러그인이 필요합니다(`PrivateDependencyModuleNames`).
- 사용 모듈: `Core`, `CoreUObject`, `Engine`, `InputCore`, `EnhancedInput`, `AIModule`, `UMG`, `Niagara`, `NavigationSystem`, `Sockets`, `Networking`, `AdvancedWidgets`, `MovieScene`, `LevelSequence`, `AnimGraphRuntime`, `RHI`, `Slate`, `MediaAssets`, `Json`, `AudioMixer`

## 참고

- 프로젝트 정보(장르·인원·기간·담당)와 플레이 영상 링크는 작성자의 공개 포트폴리오를 기준으로 정리했습니다.
