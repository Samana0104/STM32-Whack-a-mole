# STM32 Whack-a-Mole Game

STM32F411RE 보드로 만든 두더지 잡기 게임기입니다. 불이 켜진 LED와 같은 번호의 버튼을 눌러 두더지를 잡고, 콤보를 이어 가며 Top 100 순위에 도전합니다.

[🎬 시연 영상](https://youtu.be/5UklkCm0q4E?si=eT6humq3JWGSjwEj)

[📄 발표자료 PDF](pdf/STM32Game%20프리젠테이션.pdf)

| 항목 | 내용 |
|---|---|
| 기간 | 2026.08.24 ~ 2026.08.28 (5일) |
| 인원 | 4명 |
| 언어·도구 | C, STM32 HAL, STM32CubeMX, CMake, GNU Arm GCC |
| 사용 기능 | GPIO, ADC, PWM 타이머, UART DMA, SysTick, 내부 Flash |

## 팀

| 이름 | 역할 |
|---|---|
| **Hanbit Byeon** | **Team Lead** |
| Sunho Kim | Member |
| Minsik Kim | Member |
| GiBeom Nam | Member |

## 주요 기능

- **5개 스테이지**: 뒤로 갈수록 두더지가 더 빨리 사라지고, 한 번에 최대 7마리까지 나오며, Life는 줄어듭니다.
- **콤보 보너스**: 연속으로 맞히면 Good → Nice → Great → Perfect 순으로 타격 점수가 커집니다.
- **영구 순위표**: 전원을 꺼도 Top 100 점수가 남습니다.
- **배경음악과 효과음**: 부저 2개로 동시에 재생합니다.

## 게임 방법

메뉴는 조이스틱으로 조작합니다. 오른쪽은 다음, 왼쪽은 이전, 위쪽은 선택, 아래쪽은 뒤로 가기입니다.

1. `GameStart`를 선택하면 카운트다운 후 게임이 시작됩니다.
2. 켜진 LED와 같은 번호의 버튼을 누릅니다.
3. 두더지를 놓치거나 잘못 누르면 Life와 점수가 줄고 콤보가 끊깁니다.
4. 제한시간을 버티면 다음 스테이지로 넘어갑니다. Life가 0이 되거나 Stage 5를 마치면 게임이 끝납니다.

| Stage | 제한시간 | 두더지가 켜져 있는 시간 | 최대 동시 등장 | Life |
|---:|---:|---:|---:|---:|
| 1 | 20초 | 1.5초 | 1 | 10 |
| 2 | 25초 | 1.0~1.2초 | 2 | 8 |
| 3 | 30초 | 0.8~1.1초 | 3 | 7 |
| 4 | 60초 | 0.7~1.1초 | 5 | 6 |
| 5 | 180초 | 0.6~1.0초 | 7 | 5 |

## 하드웨어

| 구분 | 구성 |
|---|---|
| 보드 | NUCLEO-F411RE |
| 입력 | 버튼 7개, 아날로그 조이스틱 |
| 표시 | LED 7개(두더지), LCD1602(메뉴·결과), 7-Segment(스테이지·점수) |
| 소리 | 부저 2개 |
| 출력 확장 | 74HC595 시프트 레지스터 |

## 소프트웨어 설계

### 화면 상태 머신

모든 화면은 `Enter`, `Update`, `Exit` 함수를 가진 독립된 상태입니다. 메인 루프는 현재 상태의 `Update`만 호출하므로 화면끼리 코드가 섞이지 않고, 새 화면을 추가하기 쉽습니다.

```mermaid
stateDiagram-v2
    [*] --> Title
    Title --> Record
    Record --> Title
    Title --> Credit
    Credit --> Title
    Title --> Ready: GameStart
    Ready --> Playing: 카운트다운 종료
    Playing --> Ready: 다음 스테이지
    Playing --> Result: Life 0 또는 Stage 5 완료
    Result --> Title
```

| 상태 | 하는 일 | 다음 상태 |
|---|---|---|
| **Title** | 메뉴 선택, 기록 초기화 | Ready, Record, Credit |
| **Record** | Top 100 순위 조회 | Title |
| **Credit** | 팀원 소개 | Title |
| **Ready** | 스테이지 번호와 카운트다운 표시 | Playing |
| **Playing** | 두더지 등장, 타격 판정, 점수·콤보·Life 계산 | Ready, Result |
| **Result** | 점수 저장, 최종 점수와 최고 콤보 표시 | Title |

### 구현 포인트

- **시간 기반 처리**: 버튼 디바운싱, 두더지 등장, 음표 재생을 모두 경과 시간으로 판단해 하나의 메인 루프에서 함께 처리합니다.
- **적은 핀으로 많은 출력 제어**: 74HC595로 LED 7개를 GPIO 3개만 써서 제어합니다. 7-Segment 5자리는 1ms마다 번갈아 켭니다.
- **기록 보호**: Flash의 마지막 섹터를 기록 전용으로 분리하고, 부팅할 때 체크섬으로 손상 여부를 검사합니다.
- **디버그 콘솔**: Debug 빌드에서는 UART 명령으로 GPIO와 LED를 직접 제어하고 메인 루프 FPS를 확인할 수 있습니다.

## 팀이 함께 해결한 문제

### 7-Segment 표시 주기가 흔들리는 문제

- **원인**: 메인 루프에서 자릿수를 전환해, 다른 작업이 길어지면 표시 주기도 함께 밀렸습니다.
- **해결**: 자릿수 전환을 1ms SysTick 인터럽트로 옮겨 주기를 고정했습니다. 점수를 바꾸는 동안에는 인터럽트를 잠시 막아 일부 자리만 바뀐 값이 보이지 않게 했습니다.

### LCD를 다시 연결하는 동안 게임이 멈추는 문제

- **원인**: 재연결 과정에서 초기화 대기와 화면 전체 출력을 한 번에 처리해 메인 루프가 멈췄습니다.
- **해결**: 장치 탐색, 초기화, 출력을 상태 머신으로 나누어 루프마다 한 단계씩 진행합니다. 다시 연결되면 보관해 둔 마지막 화면을 복원합니다.

## 코드 구조

```text
STM32Game/
├── App/        # 메인 루프, 스테이지 설정, 순위, 사운드 재생
├── State/      # 화면별 상태와 게임 규칙
├── Driver/     # LCD, 7-Segment, 조이스틱, 부저
├── Bsp/        # 버튼, LED, 타이머, UART
├── Res/Sound/  # 배경음악과 효과음 데이터
└── Utils/      # Flash 저장, 디버그 명령
```

## 빌드

CMake 3.22 이상, Ninja, GNU Arm Embedded Toolchain이 필요합니다.

```sh
cmake --preset Release
cmake --build --preset Release
```

생성된 `build/Release/STM32-Game.elf`를 STM32CubeProgrammer 등으로 보드에 업로드합니다.
