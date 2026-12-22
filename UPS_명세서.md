# LiB-UPS PMS 명세서

> **문서 우선순위와 작업 흐름 (사용자 결정 2026-12-16, v2.108): PMS-STD > 명세(원본) → PRD → AI**
> 1. **PMS-STD가 가장 위다** (회사 코어 지침 PMS_STD.md, 저장소 사본 `code\UPS-P\PMS_STD.md`와 STD PRD 본문). 코드를 어떻게 만드나(모듈 방식, 장비 쓰기 한 곳, 보호 틀, 기록은 FB_EventLog, 코어 수정 금지)는 PMS-STD를 따른다. 이 명세가 PMS-STD와 부딪히면 PMS-STD가 이기고, 명세를 PMS-STD에 맞게 고친다.
> 2. **이 명세서가 UPS 현장 동작의 원본이다.** 현장 동작(무엇을 언제 하나)은 이 명세가 정하고, 사람이 고친다.
> 3. **PRD**(`C:\gil\UPS\PMS STD PRD`: STD 절 끝 "U. UPS 현장" 부분, UPS 추가 절 P17~P19, 색인 TBD-U)는 이 명세를 PRD 틀로 옮긴 것이다. 명세가 바뀌면 PRD를 먼저 맞춘다. 명세와 PRD가 다르면 명세가 맞고 PRD를 고친다.
> 4. **AI(Claude)는 PRD와 장비 맵·인터페이스(아래 '인터페이스 기준')만 보고 코드를 만든다.** 무엇을 하나는 PRD를, 어떻게 만드나는 PMS-STD를 따른다. PRD에 없는 동작은 코드에 넣지 않고, 필요하면 명세 → PRD를 먼저 고친다. 코드가 PRD와 다르면 PRD를 따른다.
> 5. 코드 문서 중에서는 `code\UPS-P\PMS_STD.md`(코어 지침 + UPS 현장 설명)가 우선한다.

| 항목 | 내용 |
|---|---|
| 판 | **v2.125** |
| 대상 코드 | `C:\gil\UPS\code\UPS-P\PmsStd.sln` (이 폴더만 고침. 이중화 P·S 두 제어기에 같은 프로그램을 올림) |
| 작성 | 에너지기술부 길범석 |
| 인터페이스 기준 | **모든 인터페이스(MQTT 레코드·명령·설정)와 이벤트 맵(UPS·BAT eventMap)은 구글 드라이브 대건 인터페이스 폴더를 본다** (사용자 지시 2026-12-16, v2.107): https://drive.google.com/drive/folders/157yO4H6_uDlge99rGfKBFkTAQA8aBiaa?usp=drive_link . 로컬 `인터페이스\*.xlsx`는 내보내기본(시험 도구가 읽음)이고, 다르면 구글 드라이브가 맞다. |

## 0. 원칙

| ID | 상태 | 요구사항 |
|---|---|---|
| P-01 | 확정 | 운전 명령(설정값 쓰기 + 시작·정지·충방전 모드)은 UPS에만 한다. |
| P-02 | 확정 | BMS에는 충·방전 운전 명령을 보내지 않는다. BMS에 쓰는 것은 EMS BAT 명령(컨택터·비상정지·초기화, WR-BAT-01), 사고·고장 대응의 컨택터 열기·ESD 비상정지(SQ-05), 시각 동기뿐이다. |
| P-03 | 확정 | 1차 보호(차단·정지)는 BMS·UPS가 스스로 한다. PMS는 사고·고장 단계를 판정하고, 백업 대응으로 UPS·BMS에 직접 명령한다 (C안, SQ-05). 복귀는 사람이 한다. |
| P-04 | 확정 | 알람 칸에는 장비 맵 워드의 비트를 회사 eventMap 자리대로 담는다 (RD-UPS-02, RD-BAT-01). |

## 1. 장치와 통신

| ID | 상태 | 요구사항 |
|---|---|---|
| DV-01 | 확정 | UPS: 세방전기, Modbus TCP, 맵 v3.2 (2026-10-22) |
| DV-02 | 확정 | BMS: 이솔루션, Modbus TCP, 맵 v1.3 (2026-10-23). 명령 40001~40031과 컨택터 상태 30026·30027은 v1.4 |
| DV-03 | 확정 | 랙 8개, 랙당 모듈 9개, 모듈당 셀 14개 (BAT 질의 Q5 답변) |
| DV-04 | 확정 | **읽기 주기 (사용자 결정): UPS 1초, BMS 1초, 랙 상세 100 ms.** UPS는 1초마다 4개 요청(FC4 I0~I34·I38~I53, FC3 H0~H11·H50~H66)을 연달아 읽어 전체 값이 1초마다 갱신. UPS 쓰기는 레지스터 하나씩 100 ms 간격(`i_tWriteGap`) (v2.120: 코드·PRD·기능목록에 있던 값을 적음). BMS는 1초마다 시스템·랙 아날로그·랙 상태 3개를 연달아 읽고, 그 사이 100 ms마다 랙 상세 한 조각(125 레지스터)을 읽음 (8랙 한 바퀴 약 3.2초). BMS는 장비 쓰기를 읽기보다 먼저 한다. UPS는 연결 하나를 나눠 써서, 읽기 회차(4요청)가 도는 중이거나 같은 스캔에 시작되면 쓰기는 그 회차가 끝난 뒤 나간다 (2026-12-16 사용자 확정). |
| DV-06 | 확정 | **현장 IP (사용자 지정, 192.168.10.x 대역, 마지막 자리):** 221 web1, 222 web2, 223 middleware1, 224 middleware2, 225 db1, 226 db2, 227 pms1, 228 pms2, 229 ups. PMS 두 대(227·228)가 이중화 P·S, UPS는 192.168.10.229 포트 502 (Modbus TCP, v2.124: 코드·PRD 값을 적음). BMS 현장 IP·포트는 아직 정하지 않았다 (지금 GVL_SITE 값은 시험용). |

### DV-07 PMS-STD 장비 드라이버(STD P16)와 다른 점 — 확정 (2026-12-16 사용자, 코드 그대로)

- **명령을 담아 둠:** STD는 "드라이버가 지금 못 받는 상태 명령은 담아 두지 않고 버림"이다. UPS 드라이버는 쓰기 대기 칸 4개(사고 대응·EMS 명령·온도보상 복구·설정)에 담아 두고 하나씩 쓴다. EMS UPS·BAT 명령은 쓰기 칸이 차 있으면 5초(`i_tCmdTimeout`) 동안 다시 시도하고, 못 넣으면 시간 초과로 끝낸다(WR-UPS-01, WR-BAT-01). 사고 대응 요청은 사고 대응 FB가 스캔마다 다시 넣는다.
- **통신 끊김 때 보고:** STD는 "보고 레코드 전부 0"이다. 이 현장은 그 토픽 Status 통신 비트(b0)만 켜고 나머지 칸은 마지막으로 읽은 값을 보낸다. 한 번도 못 읽었으면 Status = 1이고 번호 칸만 채운다 (RD-MQTT-01 '통신 끊김 공통').
- **쓰기 실패 알람:** STD는 "잇달아 3번 실패하면 장비 쓰기 실패 알람"이다. BMS는 그대로 코어 "BMS 쓰기 실패" 알람이 뜬다. UPS는 드라이버가 상태 `bWriteFail`은 채우지만 코어 알람이 없고, 실패는 명령·설정마다 PmsUps 기록(CmdNotSent "쓰기 실패 (오류 번호)", CfgNotApplied)으로만 남는다.
- **들어 있는 드라이버:** STD의 "BMS·계측기 실제 드라이버는 없음"과 달리, 이 현장은 실제 UPS 드라이버(`FB_SebangUps`)와 BMS 드라이버(`FB_EsolutionBms`)를 쓴다. 플라스포 PCS 드라이버는 등록하지 않는다.

### DV-05 현장 설정값 — 잠정

사람이 현장에 맞춰 정하는 값입니다. 지금 값은 시험 기준이며 시운전 때 정합니다. 바꾸면 다시 빌드·다운로드합니다 (사고 대응 스위치만 온라인).

| 구분 | 값 | 지금 | 위치 |
|---|---|---|---|
| 태스크 주기 | PlcTask·MqttTask·FastTask·RedundancyTask | 각 10 ms (우선순위 20·30·2·1) | `PmsStd.tsproj` |
| 장비 읽기 | UPS·BMS 한 바퀴 / 랙 상세 한 조각 / 센서 | 1 s / 100 ms / 1 s (DV-04) | `GVL_SITE` 인스턴스 |
| 통신 끊김 판정 | 정상 응답 없음 (UPS: 4요청이 모두 성공한 회차, BMS: 3요청이 모두 성공한 회차. BMS는 하트비트 30001이 10초 동안 안 바뀌어도 끊김, `i_tHeartbeatTimeout`) | 10 s | `FB_DeviceBase.i_tCommTimeout` |
| 장비 주소 | IP·포트·국번, 사이트 번호, 브로커 주소·계정 | 시험값 (사이트 5) | `GVL_SITE` |
| UPS 설정 | 비교·다시 쓰기 주기 | **1 s** | `FB_SebangUps.i_tCfgRecheck` |
| UPS 설정 표현 한도 | 임의 운전 상한 없음 (사용자 지시). U16/I16에 들어가는 값만 허용 | 0.1 A·V: 6553.5 / H62 0.01 V: 655.35 / 분·초·횟수·일·셀 수: 65535 / H64: -32768~32767 | `GVL_PARAM.UPS_CFG_*`, `FB_SebangUps` |
| 사고 대응 | 대응 켜짐 / 다시 보내기 / 오류 판정 / 이미 그 상태 확인 | 켬 / 2 s / 10 s / 3 s (과전류 지연 없음, UPS가 기다림) | `GVL_PERSIST`, `FB_UpsSafetyResponse`, `FB_UpsSafetyStage` |
| 저장·기록 | PERSISTENT 주기 저장 / 켜진 뒤 기록 안 하는 시간 | 60 s / 15 s | `GVL_SITE.LOG_SET`, `FB_UpsSafetyLog` |
| MQTT | 발행 주기 / 브로커 끊김 알람 | 1 s (PLC 시계 매초 0.5 s 뒤, 시계 없으면 989 ms) / 30 s (Local) | `FB_MqttPublish`, `GVL_PERSIST.g_stBrokerWatch` |
| BMS 시각 동기 | 주기 | 1시간 | `FB_EsolutionBms.i_tTimeSync` |
| 이중화 | 사용·Net ID / EAP·접점 끊김 / 절체 지연 / 복귀 안정 / 넘겨받기 제한 / 쓰기 대기 / 시작 유예 | 켬 (현장 P·S Net ID) / 0.5 s·0.5 s / 0.5 s / 10 s / 3 s / 1 s / 3 s | `GVL_SITE.RED_SET` |
| 장비 쓰기 관문 | `DEVICE_WRITE`, `UPS_CONTROL_ENABLED` | 커밋 값 켬 (WR-GATE-01) | `GVL_SITE`, `GVL_PARAM` |

## 1-1. 데이터 흐름 — 확정 (코어 지침 `PMS_STD.md` 구조를 UPS에 적용)

이 구조는 코어 지침 `PMS_STD.md`가 정한 것이고, 명세는 이 틀에 UPS 현장 내용(맵·칸·동작)을 채워 넣습니다. 틀이 명세와 부딪히면 지침이 이깁니다. 장치 맵에서 회사 EMS까지 단계마다 하는 일이 하나씩 정해져 있습니다. 읽기와 명령은 방향만 반대이고 같은 단계를 지납니다. 장비를 바꿔도 MAIN과 MQTT 쪽은 고치지 않고 드라이버·보고 매핑만 바꿉니다.

**읽기 (장치 → EMS)**

| 단계 | 하는 일 | UPS | BMS |
|---|---|---|---|
| 1. 장치 맵 | 제조사 프로토콜 맵 (Modbus TCP 레지스터·비트) | 세방 맵 v3.2 (DV-01) | 이솔루션 맵 v1.3 (DV-02) |
| 2. 드라이버 | 장비를 읽어 원시값을 상태로 풀기. 장비 하나당 FB 하나, 제조사별 폴더 (`20_Module/Driver`) | `FB_SebangUps` → `ST_UpsRaw` → `F_DecodeSebangUps` → `ST_UpsState` | `FB_EsolutionBms` → `ST_EsolutionRaw` → `ST_EsolutionState` |
| 3. 보고 매핑 | 장치 상태를 EMS 인터페이스 칸에 맞춰 옮기기 (`20_Module/Report`). 보고 전용이고 제어는 이 값을 읽지 않음 (코어 R6) | `FB_RptSebangUps` → `ST_UpsPublish_V1` | `FB_RptEsolutionBat` → `ST_BatPublish_V1`·`ST_RackPublish_V1`·모듈 |
| 4. 공통 인터페이스 | 회사 EMS 인터페이스 양식(구글 드라이브 대건 인터페이스, 머리 표 "인터페이스 기준")의 칸 구조. 장비가 달라도 EMS가 보는 모양은 같음 | `08.UPS.xlsx` (RD-UPS-01·02) | `03.BAT`·`04.Rack`·`10. Module` (RD-BAT-01~03) |
| 5. 모으기 | MAIN 액션 `A_Report`가 장치 칸마다 받아 `GVL_IF.g_stReport`에 씀. 칸이 비면 건드리지 않음 | `abUpsMapped`·`astUps` | `abBatMapped`·`astBat`·`astRack`·`astModule` |
| 6. MQTT 발행 | `PRG_Mqtt`가 복사해 발행 구조체에 담고 장치 번호(DeviceIndex, 1부터)를 채움. `FB_MqttPublish`가 1초마다 발행 (RD-MQTT-01) | `GVL_MQTT.g_stUpsPublish` → 토픽 `ups` | `g_stBatPublish` 등 → 토픽 `bat`·`rack`·`module` |
| 7. 회사 EMS | 브로커로 받아 화면·판단에 씀 | | |

**명령·설정 (EMS → 장치)**

`command/ups`·`command/bat`·`config/*` (MQTT) → `FB_EmsCmdGate`·`PRG_Mqtt` (받아서 걸러 `GVL_IF`에 넣음) → MAIN이 드라이버 입력에 넣음 → 드라이버 (`FB_SebangUps`·`FB_EsolutionBms`)가 쓰기 대기열로 장비에 씀 (WR-GATE-01) → 장치. 장비에 쓰는 곳은 드라이버 한 곳입니다 (P-01·P-02). 자세한 규칙은 3·4절.

**사고·고장 대응**은 같은 읽기 경로의 UPS·BMS 상태로 단계를 판정하고(`FB_UpsSafetyStage`), 대응 명령도 드라이버를 거쳐 나갑니다 (`FB_UpsSafetyResponse`, SQ-05). 기록은 현장 예외로 `FB_UpsSafetyLog`가 FB_LogAlarm·FB_LogMsg로 직접 남깁니다 (RD-LOG-01, v2.123: 옛 'FB_EventLog' 문장 고침).

## 2. 읽기 (PMS → EMS)

### RD-UPS-01 UPS 상태 칸 — 잠정 (인터페이스 `08.UPS.xlsx`)

레코드 앞부분 10칸(UDINT): DeviceIndex, SystemOperationMode, OperationMode, Status, UPS_ModeStatus, MCCB_Status, RectStatus, BBCStatus, InverterStatus, BypassStatus. 맵 워드: I45 정류부, I46 BBC, I48 인버터, I50 STATUS1, I51 STATUS2.

| 칸 | 비트·값 | 채우는 값 |
|---|---|---|
| SystemOperationMode | enum 0 수동, 1 모드스케줄 | **0 고정** (PMS는 모드를 나누지 않음) |
| OperationMode | enum 0 수동, 1 자동 | **UPS 명령 101→0, 102→1** (사용자 지시). 시작 기본값 1. 장치 명령·사고 대응 허용 조건은 그대로 |
| Status | b0 통신에러 / b1 경고 있음 / b2 고장 있음 / b3 e-stop / b4 충전 중 | 통신 끊김 / Warning1~3 ≠ 0 / Fault1~3 ≠ 0 / I50 b0 / I50 b13 |
| UPS_ModeStatus | b0~b5 부동·균등·대기·주기적 방전·펄스 방전·간헐충전 | I50 b8~b10 BAT Mode 값 0~5를 비트로 나눔 (6·7이면 b0~b5 모두 0) |
| | b6 비상 방전 / b7 온도보상 / b8 ECO / b9 PRLT / b10 Droop / b11 VSM / b12 Regen | I45 b8 / I51 b2 / I48 b7 / I50 b12 / I50 b11 / I45 b15 / I45 b8 |
| MCCB_Status | b0 바이패스 M/C / b1 인버터 M/C / b2 입력 Pre M/C / b3 입력 M/C / b4 MBS C/B (b0~b4는 1 = 닫힘) / b5 Out C/B (**1 = 개방**) / b6 배터리 MCCB Trip (**1 = Trip**) | b0~b5: I50 b1~b6, b6: H11 OP-CODE b3 |
| RectStatus | b0 기동 / b1 정상 / b2 Regen | I45 b11 / b12 / b8 |
| BBCStatus | b0 기동 / b1 정상 | I46 b12 / b13 |
| InverterStatus | b0 기동 / b1 정상 / b2 인버터 출력 | I48 b6 / b14 / b13 |
| BypassStatus | b0 바이패스 출력 | I48 b12 |

- UPS_ModeStatus b6 비상 방전, b12 Regen, RectStatus b2는 모두 같은 맵 비트(I45 b8 Regen mode)입니다 (인터페이스 표 그대로).
- **배터리 MCCB (세방 회신):** 배터리 MCCB 개폐 상태는 H11 OP-CODE b3 (Batt CB Trip)으로 봅니다. H11은 Read Only라 PMS는 쓰지 않고, UPS가 Trip한 결과만 MCCB_Status b6으로 EMS에 보냅니다. H11은 이미 읽는 설정값 묶음(H0~11)에 들어 있습니다.

**측정 칸 (상태 10칸 뒤, REAL, v2.105에 코드 그대로 적음):** 출처는 세방 맵 Input 주소(I n = 레지스터 n), 모두 × 0.1. U16 = 부호 없음, S16 = 부호 있음.

| 칸 | 맵 | 형식·단위 |
|---|---|---|
| LineInputVoltage_R/S/T, InputFrequency | I0~I2, I3 | U16 V, Hz |
| InputCurrent_R/S/T | I4~I6 | U16 A |
| InverterVoltage_R/S/T, InverterCurrent_R/S/T | I7~I9, I10~I12 | U16 V, A |
| BypassLineVoltage_R/S/T, BypassFrequency | I13~I15, I16 | U16 V, Hz |
| LineOutputVoltage_R/S/T, FrequencyOutput | I17~I19, I20 | U16 V, Hz |
| OutputCurrent_R/S/T | I21~I23 | U16 A |
| DcLinkVoltage, DcLinkVoltage_High, DcLinkVoltage_Low | I24, I25, I26 | S16 V |
| BatteryVoltage, BatteryCurrent | I27, I28 | S16 V, A |
| MPI_A/B/C_Current | I29~I31 | S16 A |
| InputApparentPower, OutputApparentPower, OutputActivePower | I32, I33, I34 | S16 kVA, kVA, kW |
| Temp1~Temp5, Temp6 | I38~I42, I43 (온도 6 = 배터리실) | S16 ℃ |

- I35~I37과 버전(I52·I53)은 보고하지 않습니다. 통신이 끊기면 측정 칸도 마지막 값 그대로입니다 (아래 시험 기준과 같음).

**시험 기준**
- I46 b0 = 1 (배터리 저전압) → Warning1 b5 = 1 (0x20), Status b1 = 1, b2 = 0
- I50 b0 = 1 (긴급정지) → Fault2 b13 = 1 (0x00002000), Status b2 = 1, b3 = 1
- I50 = 0x3D60 (b8~b10 BAT Mode 5), I45 b8 = 1, I48 b7 = 1, 온도보상 = 1 → Status = 0x10, UPS_ModeStatus = 0x17E0, MCCB_Status = 0x30
- 위 상태에 H11 = 0x0008 (Batt CB Trip) → MCCB_Status = 0x70. H11 = 0x0007 (b3 아님) → b6 = 0
- SystemOperationMode는 언제나 0. OperationMode는 시작 1, UPS 명령 101 → 0, 102 → 1
- 통신 끊김 → Status b0 = 1, 나머지 칸은 마지막 값 그대로. 한 번도 못 읽었으면 Status = 1, 나머지 0

### RD-UPS-02 UPS Warning·Fault 배치 — 확정 (회사 eventMap)

회사 eventMap `인터페이스\001. 세방전기.xlsx`(시트 세방전기_V1, 옛 이름 '001.UPS 경고장비트맵'·G2Power_V1, v2.120)와 같은 자리로 보냅니다. EMS는 이 파일로 비트 이름을 띄웁니다. 공유 드라이브에는 같은 내용을 배터리 eventMap 양식(세방 맵 출처·설명·워드 열 추가)으로 바꾼 구글 시트 '001.UPS 경고장비트맵'이 있습니다 (줄 위치는 같음).

- 세방 맵 Alarm Flag의 경고장(노랑)·중고장(주황) 비트만 씁니다. 마스크 밖 비트(운전 상태·예약)는 버립니다.
- 채우는 순서: 맵 워드 순서(I44 → I51), 워드 안에서는 비트 번호 순서로 **b0부터 빈칸 없이** 채웁니다.

| 칸 | 내용 | 비트 |
|---|---|---|
| Warning1 | 경고장 30개: I44 입력 (b0~2) → I45 정류부 (b3~4) → I46 BBC (b5~7) → I47 출력 (b8~15) → I49 바이패스 (b16~25) → I51 STATUS2 (b26 DSP 통신 이상, b27 AC SPD, b28 DC SPD, b29 BMS Minor) | b0~b29 |
| Warning2·3 | 쓰지 않음 | 0 |
| Fault1 | 중고장 30개: I44 입력 (b0~12) → I45 정류부 (b13~21) → I46 BBC (b22~29) | b0~b29 |
| Fault2 | 중고장 19개: I47 출력 (b0~5) → I48 인버터 (b6~12) → I50 (b13 Emergency Stop, b14 MBS C/B Fail) → I51 (b15 BMS Major, b16 RCD 1단계, b17 RCD 2단계, b18 화재) | b0~b18 |
| Fault3 | 쓰지 않음 | 0 |

- 마스크(맵의 색)가 바뀌면 그 뒤 비트 자리가 모두 밀립니다. 그때는 eventMap 파일도 같이 고칩니다.

**시험 기준**
- I47 = 0xFFFF → Warning1 = 0x0000FF00, Fault2 = 0x0000003F
- I51 b14 = 1 (화재) → Fault2 = 0x00040000, Warning1 = 0
- I48~I51 = 0xFFFF → Warning1 = 0x3FFF0000, Fault2 = 0x0007FFC0, 나머지 칸 0
- I44~I51 = 0xFFFF → Warning1 = 0x3FFFFFFF, Fault1 = 0x3FFFFFFF, Fault2 = 0x0007FFFF
- I51 b10 (BMS Minor) → Warning1 b29. I46 b9 (BBC PWM Fail) → Fault1 b27

### RD-UPS-03 UPS 운전 모드 — 확정

UPS_ModeStatus 칸으로 보냅니다 (RD-UPS-01 표).

**시험 기준:** BAT Mode = 5 → UPS_ModeStatus b5 = 1, b0~b4 = 0

### RD-BAT-01 RACK Warning·Fault 배치 — 잠정 (배터리 eventMap v2 + Warning2)

배터리 eventMap 공유 드라이브 구글 시트 **'002.이솔루션'**(시트 '이솔루션 1.4v' 하나: BAT A~F열, RACK H~M열, 같은 줄. 사용자 수정본이 기준. 로컬 `인터페이스\002.이솔루션.xlsx`는 그 내보내기본, 시험 도구가 읽음)과 같은 자리로 보냅니다. EMS는 이 파일로 비트 이름을 띄웁니다.

S = 랙 상태 영역 시작(랙 1 = I90, 랙마다 +9), D = 랙 상세 영역 시작(랙 1 = I500, 랙마다 +500)

- **칸 하나(32비트)에 BMS 워드 2개**: 첫 워드는 b0부터, 둘째 워드는 b16부터. **각 워드 안에서는 정의된 비트만 비트 번호 순서로 이어서** 채웁니다 (Reserved 뺌). 각 워드의 남는 자리는 항상 0. eventMap 양식: 출처 칸 = 원래 비트와 주소(예 `b10  [30513 + 500(n-1)]`), 비고 칸 = 워드 16줄을 합쳐 원래 맵 워드 이름.

| 칸 | b0~15 | b16~31 |
|---|---|---|
| Warning1 | S+2 System Warning Status (b0~9) | S+0 System Alarm (b0~8) |
| **Warning2** | b0 = S+4 b9 Cell V Imbalance Warning, b1~4 = S+8 b0 UV·b2 OV·b4 OT·b6 UT Warning | (없음, 항상 0) |
| Fault1 | S+3 System Error Status (b0~13) | S+4 Module Error Status: b16~25 = 원래 b0~8·10 (b9 경고는 Warning2) |
| Fault2 | S+7 Fire Alarm: b0 연기 센서, **b1** = 원래 b15 화재·연기 감지기 | S+8 Module Status: b16~20 = 원래 b1·3·5·7·8 (UV·OV·OT·UT Error, AFE Error. 경고는 Warning2) |
| Fault3 | D+11 System Lock Status 1: b0~8 = 원래 b0·1·3·6~11 | D+12 System Lock Status 2: b16~29 = 원래 b0·1·4~15 |
| Fault4 | S+5 Error Code 1 (b0~15) | S+6 Error Code 2 (b0~7) |
| Fault5 | D+13 Self Test Status 1 (b0~8) | D+14 Self Test Status 2: b16~30 = 원래 b0~10·12~15 |
| Warning3~10, Fault6~10 | | 쓰지 않음 (항상 0) |

- **(사용자 결정)** Module Error b9(Cell V Imbalance Warning)와 Module Status 경고 비트(b0·2·4·6)는 Warning2에 둡니다. 이 비트만 켜지면 RACK Status b5(경고)만 켜지고 b6(고장)은 켜지지 않습니다. Warning2는 '워드 2개' 규칙의 예외로, 두 워드의 경고 비트를 b0부터 이어 붙입니다.
- 랙 상세(D+11~14)는 그 랙 상세를 받은 뒤부터 채웁니다 (랙 상세는 100 ms마다 한 조각, 8랙 한 바퀴 약 3.2초라 최대 그만큼 늦음, DV-04).
- RACK Status b5 / b6 = 그 랙의 Warning / Fault 칸 중 하나라도 0이 아님.
- BMS Minor / Major 판단은 이 칸으로 하지 않고 UPS 비트로 합니다 (SQ-01).
- 이솔루션 답변: Lock 2 b10 CT1·CT2 전류 편차, b11 CT1 기준 전압 없음, b12 CT1·CT2 커넥터 체결 불량 (Current Sensor Fail), b13 Relay Off 명령 없이 Aux High, b14 RBMS ON 때 Aux Low 유지, b15 Relay Off 명령에도 Aux High 유지 (PRA Fail). Fire Alarm b15 = 화재·연기 감지기.

**시험 기준**
- 랙 3의 S+3 = 0x2000 → RACK[3] Fault1 = 0x00002000, RACK[3] Status b6 = 1, 다른 랙 영향 없음
- 랙 1의 S+0 = 0xFFFF → Warning1 = 0x01FF0000, Status b5 = 1, b6 = 0. S+2 = 0xFFFF → Warning1 = 0x000003FF
- 랙 1의 S+3 = S+4 = 0xFFFF → Fault1 = 0x03FF3FFF, Warning2 = 0x00000001. S+7 = S+8 = 0xFFFF → Fault2 = 0x001F0003, Warning2 = 0x0000001E
- 랙 1의 S+4 = 0x0200만 → Fault1 = 0, Warning2 = 0x00000001, Status b5 = 1, b6 = 0. S+4 = 0x0400 (AFE) → Fault1 = 0x02000000 (b25)
- 랙 1의 S+8 = 0x0040 (UT Warning)만 → Warning2 = 0x00000010 (b4), Fault2 = 0, Status b5 = 1, b6 = 0. S+8 = 0x0080 (UT Error) → Fault2 = 0x00080000 (b19), Status b6 = 1
- 랙 1 상세 받음, D+11 = D+12 = 0xFFFF → Fault3 = 0x3FFF01FF. D+13 = D+14 = 0xFFFF → Fault5 = 0x7FFF01FF
- 랙 1 상세 받음, D+12 = 0x0400 (b10 CT1·CT2 전류 편차) → Fault3 = 0x01000000 (b24). S+7 = 0x8000 (화재) → Fault2 = 0x00000002 (b1)
- 랙 1의 S+5 = S+6 = 0xFFFF → Fault4 = 0x00FFFFFF
- 랙 2 상세 안 받음, D+11~14 = 0xFFFF → Fault3 = Fault5 = 0

### RD-BAT-02 BAT Warning·Fault·Status — 잠정

- BAT Warning1·Warning2 / Fault1~5 = 8개 랙의 같은 칸을 OR로 합친 값 (배치는 RD-BAT-01과 같음, 구글 시트 '002.이솔루션' A~F열)
- BAT Status b6 / b7 = BAT Warning / Fault 중 하나라도 0이 아님
- BAT Status b9 Emergency = 어느 랙이든 System Lock(S+0 b8 또는 S+3 b13) = 1
- BAT b8 Balancing, b10 E-stop, RACK b8 Precharge, b9 Balancing = 항상 0 (미지원)
- BAT Status b11 = 충전 컨택터 붙음 (Input 30026 b0), b12 = 방전 컨택터 붙음 (30026 b1). RACK Status b10 = 그 랙 컨택터 붙음 (Input 30027 b(n−1)). 레코드 크기는 그대로
- **위치:** BAT Max·MinCellVoltageLocationFromRack/Module, Max·MinModuleTempLocationFromRack/Module = BMS 30011·30012·30016·30017 [RRMM] (예: 0512 = 랙 5 모듈 12). Max·MinCellVoltageLocationFromCell = 그 랙(RR)의 RACK 최대·최소 셀 위치(모듈이 MM과 같을 때). Max·MinModuleTempLocationFromCell = 0 (온도는 모듈 단위)
- BAT Status b13 = 랙 컨택터 닫힘: 30027 ≠ 0 (랙 하나라도 닫히면 1, 전부 열리면 0). EMS 단선도의 DC 컨택터 표시용. 어느 랙인지는 RACK Status b10

- **BAT 측정·개수 칸 (v2.105에 코드 그대로 적음):** BMS 시스템 영역(30001~) 값입니다.

  | 칸 | 출처 | 형식·단위 |
  |---|---|---|
  | TotalRackCount / OnlineRackCount | 설치 랙 수(설정 8) / RACK Status b7(Online)인 랙 수 | 개 |
  | Heartbeat | 30001 | 그대로 |
  | DcVoltage, DcCurrent | 30002, 30003 | U16 × 0.1 V, S16 × 0.1 A |
  | Soc, Soh | 30004, 30005 | × 0.1 %, × 1 % |
  | MaxCellVoltage, MinCellVoltage | 30008, 30009 | mV → V |
  | MaxModuleTemperature, MinModuleTemperature | 30013, 30014 (맵 이름 Cell Temperature) | S16 × 0.1 ℃ |
  | ChargePowerLimit, DischargePowerLimit | 30022, 30023 (BMS 충전·방전 허용 전력) | × 1 kW |
  | ChargeCurrentLimit, DischargeCurrentLimit | 30024, 30025 (BMS 충전·방전 허용 전류) | × 1 A |

- **BAT Status b1~b5:** b1 Initializing = 어느 랙이든 운전 상태(S+1) b0 = 0, b2 Standby = 초기화 아님 AND Online 랙 0, b3 Ready = Online 랙 ≥ 1 AND 충전·방전 중인 랙 없음, b4 Charge / b5 Discharge = 어느 랙이든 S+1 b1 / b2.
- **RACK 측정 칸:** A = 랙 아날로그 시작(랙 1 = 30051, 랙마다 +4). (상세) 표시는 그 랙 상세를 받은 뒤부터 채우고, 받기 전에는 0입니다.

  | 칸 | 출처 | 형식·단위 |
  |---|---|---|
  | DeviceIndex / BatIndex / ModuleCount | 전체 랙 순번 (BMS−1)×8 + n / BMS 번호 / 설정 9 | |
  | DcVoltage, DcCurrent | A+0, A+1 | U16 × 0.1 V, S16 × 0.1 A |
  | Soc, Soh | A+2, A+3 | × 0.1 %, × 1 % |
  | Max·Min·AvgModuleTemp (상세) | D+0~2 | S16 × 0.1 ℃ |
  | Max·Min·AvgCellVoltage (상세) | D+3~5 | mV → V |
  | Max·MinCellVoltageLocationFromModule·FromCell (상세) | 그 랙 셀 전압(RD-BAT-03) 중 최대·최소 위치 | 번호 1부터 |
  | Max·MinModuleTempLocationFromModule (상세) | 그 랙 모듈 온도(RD-BAT-03) 중 최대·최소 위치 | 번호 1부터 |

- **RACK Status b1~b4, b7:** 운전 상태 S+1에서 b1 Initializing = S+1 b0 = 0, b2 Ready = S+1 b3 (Idle RELAY ON), b3 Charge = S+1 b1, b4 Discharge = S+1 b2, b7 Online = S+1 b1·b2·b3 중 하나.

**시험 기준**
- 30026 = 0x0001, 30027 = 0x0085 → BAT b11 = 1, b12 = 0, RACK 1·3·8 b10 = 1, RACK 2 b10 = 0
- 30027 = 0x0085 → BAT b13 = 1. 30027 = 0x0000 → BAT b13 = 0. BMS를 한 번도 못 읽었으면 → BAT Status = 1 (b13 = 0). 읽은 뒤 끊기면 마지막 Status에 b0만 켬 (RD-MQTT-01 공통 규칙, v2.120)
- 랙 1 S+2 = 0x0001, 랙 2 S+2 = 0x0002 → BAT Warning1 = 0x0003
- 랙 3 D+11 = 0x0400 (상세 받음) → BAT Fault3 = 0x00000080 (b7). 랙 4 S+6 = 0x0004 → BAT Fault4 = 0x00040000 (b18)
- 랙 1 S+8 = 0x0001, 랙 2 S+4 = 0x0200 → BAT Warning2 = 0x00000003, BAT Status b6 = 1, b7 = 0
- 30011 = 0809, 랙 8 상세 최대 셀이 모듈 9 셀 6 → BAT MaxCellVoltageLocationFromRack 8, Module 9, Cell 6. 30011의 모듈과 랙 상세 최대 셀 모듈이 다르면 Cell 0

### RD-IMD-01 IMD 보고 — 잠정

토픽 `imd`, 레코드 `ST_ImdPublish_V1` 32 B (인터페이스 `22. IMD.xlsx` V1 그대로). 장치 LS IMD1000 (DV-11). 사용자 결정: 저항이 높은 경보부터 Status에 배치.

| 필드 | 값 | IMD1000 출처 (프로토콜 주소) |
|---|---|---|
| DeviceIndex | 1부터 | |
| Status b0 | 통신에러 (나머지 칸은 마지막 값. 한 번도 못 읽었으면 0) | 응답 10초 없음 |
| Status b1 Pre-Warning | Pre Alarm#3 동작 (초기값 100 kΩ) | IR 210 b3 |
| Status b2 Warning | Pre Alarm#1 OR #2 동작 (초기값 40·70 kΩ) | IR 210 b1·b2 |
| Status b3 Fault | 자가진단 오류(메모리·RTC·교정) OR Device 이상 | IR 209 b0~2, IR 211 b1 |
| Status b4 Alarm | Ins. Alarm 동작 (초기값 10 kΩ) | IR 210 b0 |
| Status b5 Internal test | Self Test 진행 중 | IR 215 = 1 |
| Status b6 External test | 버튼·DI Self Test 입력 | IR 206 b0·b1 |
| InsulationResistance | 절연저항 kΩ | IR 224~225 FLOAT32 |
| DeviceErrorLocation | 0 (Bender 항목) | 없음 |
| InsulationResistanceFaultLocation | 0 (Bender 항목) | 없음 |
| PreAlarmSettingValue | Pre Alarm#1 Pick-up kΩ | HR 46~47 UINT32 |
| MainAlarmSettingValue | Ins. Alarm Pick-up kΩ | HR 40~41 UINT32 |
| Fault1 | b0 System 연결 이상, b1 PE(접지) 연결 이상 | IR 211 b2, b0 |

- 설정 영역(HR)은 측정 10번에 한 번 읽는다. 못 읽었으면 설정값 칸은 0.
- 32비트 값의 워드 순서(앞 = 상위)는 맵에 적혀 있지 않다. MESSIS 현장값이 상위 워드를 224로 읽고 맞았으므로 앞 = 상위로 봄 (현장 확인).

시험 기준
- 통신 이상 → Status b0 = 1, 나머지 칸은 마지막 값 그대로. 한 번도 못 읽었으면 Status = 1, 나머지 0
- IR 210 = 0x0008 → Status = 0x02 / 0x0002 또는 0x0004 → 0x04 / 0x0F0F → 0x16 (Pick-up 비트 b8~11은 무시)
- IR 209 b1 또는 IR 211 b1 → Status b3. IR 211 = 0x0007 → Fault1 = 0x03
- IR 215 = 1, IR 206 b1 → Status 0x60. IR 215 = 2, IR 206 b2(Stand-By)만 → 0

### RD-BAT-03 MODULE 모듈 전압 — 잠정

- BAT 질의 Q6 답변: 모듈은 전압·온도를 표시, 셀 전압은 별도 창. 저장 주기는 총괄 결정 (업체는 대기 1분, 충방전 중 1초로 기록)
- **칸 순서 (인터페이스 `10. Module.xlsx`):** BatIndex, RackIndex, DeviceIndex → **ModuleVolatge1~3** (FLOAT32, V, `Volatge` 철자는 인터페이스 원본대로) → ModuleTemp1~3 → CellVoltage1~20. 레코드 **116 B**
- ModuleVolatge2·3은 BMS 맵에 대응 값이 없어 0
- **ModuleTemp1** = 랙 상세 D+32+m (모듈 최고 온도, S16 × 0.1 ℃), ModuleTemp2·3 = 0. **CellVoltage1~14** = D+66+20m+(c−1) (mV → V, c = 셀 번호 1~14), CellVoltage15~20 = 0 (모듈당 셀 14개). 상세가 유효하지 않은 랙은 모두 0 (v2.105에 코드 그대로 적음)
- 출처: ModuleVolatge1 = 랙 상세 Module Voltage (D+15+m, m = 맵 Module 번호 0~, uint16 0.01 V. 첫 랙 첫 모듈은 30516). 상세가 유효하지 않은 랙은 0
- **발행 주기 (Q6 저장 주기):** module 토픽도 다른 토픽과 같이 **무조건 1초**마다 보냅니다 (대기·충방전 구분 없음, 사용자 결정). EMS는 받은 것을 저장하므로 저장 주기도 1초가 됩니다.

**시험 기준:** 랙 2 상세 D+15 = 5180 → 랙 2 첫 모듈 ModuleVolatge1 = 51.80 V, ModuleVolatge2·3 = 0. 랙 1 상세 무효 → 랙 1 모듈 ModuleVolatge1 = 0. 레코드 크기 116 B. 수신기에서 module 간격이 대기 중에도 1 s

### RD-FIRE-01 화재감지기 보고 — 잠정

토픽 `fire_detector` (이름 잠정, EMS 확인). 인터페이스 `20. OffGas` 양식: DeviceIndex + Status 8 B.

| DeviceIndex | 장비 | Status |
|---|---|---|
| 1 | 가스디엔에이 TS-60 연기 접점 (EtherCAT DI 1) | b0 통신 이상(EtherCAT 단자 상태), b1 연기 알람, b2 고장(알 수 없어 0) |
| 2 | 가스디엔에이 ASD-57 (RTU) | b0 통신 이상, b1 연기 또는 온도 알람, b2 고장(0) |

**시험 기준:** TS-60 DI 1 = 1 → Status 0x02 / ASD-57 통신 끊김 → Status 0x01

**지금 코드:** 코어 11-26 합치기(f1ac14a)에서 MAIN의 보고 매핑이 빠져, fire_detector는 두 대 모두 Status = 1(통신 이상)로만 나갑니다 (O-32).

### RD-TMP-01 온습도 보고 — 잠정

토픽 `temperature_sensor` (인터페이스 `07. Temperature Sensor`). 칸: DeviceIndex, status, location, temperature(℃), humidity(%). 장비 ITGuard IE-SX (DV-10), location 2 = 배터리실 (잠정). EMS가 이 값으로 배터리실 온·습도를 직접 판정합니다 (CF-PRT-01). 지금 코드는 보고 매핑이 빠져(f1ac14a) 번호 칸만 채운 빈 값으로 나갑니다 (O-32).

**시험 기준:** 온도 24.18 ℃, 습도 35.45 % → temperature 24.18, humidity 35.45, location 2 / 통신 끊김 → status b0, 온도·습도는 마지막 값

### RD-MQTT-01 MQTT 공통 — 확정

- **보내는 주소:** `dgspms/ups/{사이트}/{토픽}`, 받은 설정 되돌려 주기 `dgspms/ups/{사이트}/config/{장치}`, 이벤트 로그 `dgspms/ups/{사이트}/pms_log` (이벤트가 생길 때 1건씩).
- **받는 주소:** `dgsems/ups/{사이트}/command/{장치}`, `dgsems/ups/{사이트}/config/{장치}`. 레코드의 DeviceIndex는 모든 토픽 **1부터**.
- **형식:** 바이너리 (장치 헤더 40 B + 레코드, config는 헤더 64 B). JSON 아님.
- **config/bat 레코드 (v2.96, 구글 시트 101.Config Project BAT_CONFIG):** DeviceId UDINT, SocMin·SocMax `REAL_FIELD`(값 REAL + is_available UDINT, COMMON_VALUE_TYPE). BMS 한 대 20 B (이전 REAL만 12 B였던 것을 회사 STD 형식으로 되돌림). is_available 0이면 하한 0 %·상한 100 %로 봄. echo는 적용값, is_available 1. PCS가 없는 현장이라 값은 검사·보관·echo만 합니다. **지금 코드:** 받은 값은 SOC 한계 `GVL_PERSIST.g_stModuleSet.stSocLimit`(PERSISTENT)에 들어가 재시작해도 남고, 한 번도 받지 않았으면 기본 5·95 %입니다(`ST_SocLimitSet`). 메모리에만 둘지(재시작하면 0)는 미결 O-33 (2026-12-16 기능목록 대조).
- **발행 주기:** 모든 장치 토픽 **1초** (대기·충방전 구분 없음).
  - **보내는 때 (v2.125, 2026-12-22):** 타이머로 1초를 세지 않고 **PLC 현지 시각(`FB_LocalSystemTime`) 기준으로 매초 0.5초가 지난 뒤 첫 스캔에 한 번** 보냅니다 (`FB_MqttPublish`, `FB_MqttMain`이 시각을 넘김). 0.5초는 받는 쪽 초 경계에서 가장 먼 때입니다. PLC 시각을 얻지 못하면 TON 989 ms로 대신 보냅니다.
  - **바꾼 이유:** 회사 표준 코드는 TON 1초를 발행 다음 스캔에 다시 켜서 실제 간격이 1.01초(10 ms 태스크)라 1시간에 약 36개가 빠졌습니다. TON 989 ms로 줄여도 시험 제어기 태스크 타이머가 0.23 % 느려 1시간에 약 8개가 빠졌습니다.
  - EMS가 받은 시각이 아니라 메시지 TimeStamp로 초를 세면 네트워크가 잠깐 멈춰 여러 개가 한꺼번에 들어와도 빠지지 않습니다 (12-22 측정에서 TCP가 10.5초 멈춘 뒤 10개가 한꺼번에 들어온 일이 있었음, QoS 0).
- **보내는 토픽:** `ups`, `bat`, `rack`, `module`, `imd`, `fire_detector`, `temperature_sensor`, config echo. `pms` 토픽은 EMS가 쓰지 않습니다. 코어 발행 표의 `pms`·`pv_meter`·`ess_meter`·`airconditioner` 토픽도 값 0인 레코드로 1초마다 나갑니다 (EMS가 쓰지 않음, 대수 상수가 1).
- **통신 끊김 공통:** 장비 응답이 10초 없으면 그 토픽 Status b0를 켜고 나머지 칸은 마지막 값을 보냅니다 (fire_detector는 Status = 1만). 한 번도 못 읽었으면 Status = 1이고 번호·개수·location 칸만 채우고 나머지는 0입니다 (ups OperationMode도 0).
- **브로커:** Cloud·Local·Azure 세 칸 중 쓰는 것만 (`GVL_SITE.MQTT_SET`, 지금 Local). 고른 브로커 접속이 30초 넘게 끊기면 이벤트 로그 알람 '브로커 끊김' (`GVL_PERSIST.g_stBrokerWatch`). **알람만** 띄우고 운전 모드는 바꾸지 않습니다. 접속 = 구독·발행 클라이언트가 둘 다 붙어 있음.
- **이중화 (RED-02):** 동작 중인 PLC만 발행하고, 두 PLC 모두 구독합니다. 접속 이름(ClientId)에 -P / -S를 붙여 서로 끊지 않습니다.
- `pms_log`에는 PMS 코어 이벤트(RD-LOG-01)가 갑니다. 사고·고장 기록(PmsUps 클래스)은 보내지 않습니다 (SQ-01).

**시험 기준:** 사이트 5 → `dgspms/ups/5/ups` 1초마다 / `dgsems/ups/5/command/ups` DeviceIndex 1 → UPS 1 명령, 0 → 버림 / 1시간 EMS 초 단위 기록에서 토픽마다 누락 **5개 이하** (2026-12-22 시험 PLC: ups 3,600 / 3,600, 누락 0)

### RD-LOG-01 PMS 이벤트 로그 — 확정

TwinCAT 이벤트 로거(XAE Error List)에 남깁니다. 사고·고장 관련(PmsUps)은 SQ-01 표, 그 밖의 코어 이벤트(클래스 PmsSystem·PmsProt·PmsOutput·PmsSeq, 모두 pms_log로 감)는 아래입니다. PmsUps 기록은 FB_EventLog를 거치지 않고 FB_UpsSafetyLog(사고·고장·대응), FB_SebangUps(UPS 명령·설정), FB_EsolutionBms(BAT 명령)가 FB_LogAlarm·FB_LogMsg로 직접 남깁니다. PMS-STD의 "기록은 FB_EventLog"에 대한 이 현장 예외로 사용자가 확정했습니다 (2026-12-16).

| 종류 | 이벤트 |
|---|---|
| 알람 | 설정 저장 실패, 설정 오류로 장비 제어 중지, 장비(BMS) 쓰기 실패, 상대 PLC 끊김, 이중화 통신 한쪽 고장, 동기화 값 못 받음, 이중화 설정 오류 (이상 PmsSystem), MQTT 브로커 끊김 (PmsOutput), 보호 규칙 발생 (PmsProt, 규칙 1~7, 모두 알람만) |
| 메시지 | PMS 시작(마지막 동작 시각·꺼져 있던 시간), 설정 오류 문구(ConfigError), 운영 설정 바뀜·되돌림, 이중화 시작·절체·복귀·양보·이어짐·동기화로 맞춤 |

- 이중화 대기 중에도 장비를 읽으므로 장비 통신 끊김 알람(보호 규칙 4, PmsUps CommLost)을 띄웁니다 (RED-02).

### RD-X-01 표기하지 않는 항목 — 확정

모듈별 Module Status, 랙 상세 D+6~D+10 (D+11~14는 Fault3·Fault5로 보고). (BMS 충방전 제한값 I21~I24는 v2.106부터 보고함, RD-BAT-02 사용자 결정 2026-12-16)

## 3. 쓰기 (EMS → PMS 명령)

### WR-CMD-01 command 레코드 공통 — 버전 2

command 레코드(pcs·bat·ups 공통, 16 B)는 **DeviceIndex · CommandType · Value · Delay** 순서입니다. CommandVersion은 2이며, 헤더 64 B와 명령 1건의 전체 길이는 80 B입니다.

- **SequenceNumber 없음:** 같은 명령을 다시 보내도 처리합니다. PLC 내부의 태스크 전달용 nSeq는 그대로 사용하며 통신 레코드에는 넣지 않습니다. 디스크의 `100.Command.xlsx`는 'Command V2' 시트가 맞고(SequenceNumber 없음), 옛 SequenceNumber 행은 'Command V1' 시트에만 남아 있습니다. V2 시트 UPS 칸에는 27(원격 비상정지)이 빠져 있어 구글 드라이브본과 맞춰 다시 내보내야 합니다 (v2.120 점검).
- **Delay (ms):** 이만큼 기다렸다가 실행합니다. 0이면 바로. 기다리는 동안 같은 장치에 새 명령이 오면 기다리던 명령은 버리고 새 명령을 따릅니다. 1시간(3 600 000 ms)을 넘으면 버립니다. 재시작하면 기다리던 명령은 실행하지 않습니다. Delay 단계에서 버린 명령(새 명령에 밀림, 1시간 넘음, 재시작)은 이벤트를 남기지 않고 `FB_EmsCmdGate` 카운터에만 셉니다. 1시간 넘는 새 명령이 와도 기다리던 명령은 버립니다.
- **위치:** `FB_EmsCmdGate`가 PRG_Mqtt에서 명령 핸들러(FB_EmsCommand, UPS 칸)보다 먼저 처리합니다. `F_MqttDistribute`는 DeviceIndex를 레코드 맨 앞에서 읽습니다(`nIndexOffset = 0`).

**시험 기준:** 같은 명령 두 번 → 둘 다 처리 / 충전 컨택터 닫기 80 B → 장치 1·명령 7로 해석 / Delay 600 000 → 보관, 핸들러에 안 보임 / 기다리는 중 새 명령 → 새 명령 바로 / Delay 3 600 001 → 버림

### WR-UPS-01 UPS 명령 — 잠정

**보고 운전 모드 (사용자 지시):** `command/ups`의 CommandType 101은 OperationMode=0(수동), 102는 OperationMode=1(자동)으로 반영합니다. 값은 UPS 드라이버 출력 `q_nOperationMode`에 유지하며 시작 기본값은 1입니다. 장비 쓰기 허가가 필요하고, UPS 통신 상태와 무관한 PMS 보고 모드이므로 UPS 레지스터에는 쓰지 않습니다. 실제 장치 Auto ON/OFF인 13·14와 별개이며, 장치 명령·보호 동작을 이 모드로 차단하지 않습니다.

**CommandType은 번호 1~27**이고 Value는 0입니다. 번호 n이면 세방 맵 H(99+n)에 0x55를 씁니다. 사고·고장 대응 중에도 보냅니다.

| 번호 | 명령 | 맵 | 번호 | 명령 | 맵 |
|---|---|---|---|---|---|
| 1 | 리셋 | H100 | 14 | Auto OFF | H113 |
| 2 | 버저 정지 | H101 | 15 | 비상 방전 시작 | H114 |
| 3 | 정류부 ON | H102 | 16 | 주기적 방전 시작 | H115 |
| 4 | 정류부 OFF | H103 | 17 | 펄스 방전 시작 | H116 |
| 5 | 인버터 ON | H104 | 18 | 비상·주기적·펄스 방전 취소 | H117 |
| 6 | 인버터 OFF | H105 | 19 | 간헐충전 시작 | H118 |
| 7 | BBC ON | H106 | 20 | 간헐충전 취소 | H119 |
| 8 | BBC OFF | H107 | 21 | 온도보상충전 시작 | H120 |
| 9 | 인버터로 절체 | H108 | 22 | 온도보상충전 취소 | H121 |
| 10 | 바이패스로 절체 | H109 | 23 | ECO 시작 | H122 |
| 11 | 부동충전 | H110 | 24 | ECO 취소 | H123 |
| 12 | 균등충전 | H111 | 25 | PRLT 시작 | H124 |
| 13 | Auto ON | H112 | 26 | PRLT 취소 | H125 |
|  |  |  | 27 | **원격 비상정지 (Emergency stop)** | H126 |

- **일괄 기동 (UPS 보드 시험):** 13 Auto ON 하나로 정류부·BBC·인버터가 모두 기동한다. 3·5·7(정류부·인버터·BBC ON)을 하나씩 보낼 필요가 없다.
- **다시 확인:** 명령을 받을 때뿐 아니라 드라이버가 바빠 기다리는 동안에도 매 스캔 다시 본다. 기다리는 중에 쓰기 허가가 꺼지면 취소(Disabled)하고, UPS 통신이 끊기면 "UPS 통신 불가"(CommUnavailable)로 끝낸다. e-stop·고장이 생겨도 취소하지 않는다.
- **거부 조건:** 통신이상(아직 못 읽었거나 10초 넘게 응답 없음)이면 모두 거부. **UPS 고장(b2)·e-stop(b3) 중에도 막지 않고 모두 보냅니다** (사용자 결정, 막을지는 EMS가 정함). 1~27·101·102 말고는 모르는 명령으로 셉니다. CommandType 0은 빈 칸이라 버리고 기록하지 않습니다. Value와 CommandVersion은 보지 않습니다.
- **명령 바꾸기:** 드라이버가 바빠 기다리는 명령이 있는데 보낼 수 있는 새 명령(1~27, 허가·통신 정상)이 오면 앞 명령은 버리고 새 명령을 보냅니다(마지막 명령이 우선). 새 명령이 101·102이거나 거절되면 앞 명령은 계속 기다립니다. 이때 드라이버 대기 5초(`FB_SebangUps.i_tCmdTimeout`)는 새 명령부터 다시 셉니다. 버린 앞 명령은 '새 명령으로 바뀜'으로 기록합니다.
- **보관값:** 19·20이면 간헐충전, 21·22이면 온도보상 켜짐 상태를 저장합니다(CF-UPS-03). UPS 쓰기가 성공한 뒤에 저장합니다.
- **명령 기록 (사용자 결정):** EMS 명령마다 끝 결과를 PMS 이벤트 로그(클래스 PmsUps, EMS로는 안 감)에 1번 남깁니다. `CmdSent` "UPS1 EMS 명령 n(이름) UPS로 보냄 (H주소 ← 0x55)" = UPS가 쓰기에 응답함. `CmdMode` = 101·102 보고 모드만 바꿈. `CmdNotSent` "UPS1 EMS 명령 n(이름) 안 보냄: 이유". 이유: **쓰기 허가 없음: 조건**(UPS 드라이버 꺼짐 (i_bEnable) / UPS 제어 꺼짐 (UPS_CONTROL_ENABLED) / PMS 설정 점검 오류 / 대기 PLC (이중화 Standby) / 장비 쓰기 스위치 꺼짐 (DEVICE_WRITE) / UPS 설정 오류 (주소·UPS_BMS)), **UPS 통신 불가**, **시간 초과** (5초 안에 쓰기를 시작 못 함), **쓰기 실패 (오류 번호 n)**, **모르는 명령 번호**, **새 명령으로 바뀜: m**. 결과 코드는 드라이버 출력 `q_eCmdResult`(Busy 보내는 중·새 명령으로 바뀜, Accepted 보냄, Disabled, CommUnavailable 통신 불가·시간 초과·쓰기 실패, BadRequest) (v2.121: 코드 `FB_SebangUps`와 PRD P03 FR-U09에 있던 짝을 적음)·`q_sCmdResult`에도 남습니다.
- **Fault 확인:** EMS가 합니다.
- **결과 확인:** PMS는 명령(예: 14 Auto OFF)을 UPS에 쓰기만 하고, 그 뒤 UPS 동작(바이패스로 넘어가는지 등)은 판단하지 않습니다. 결과는 상태 칸(BypassStatus, InverterStatus, MCCB_Status)으로 EMS에 보고합니다.
- **경로:** EMS `command/ups`(DeviceIndex 1~`UPS_COUNT`, 지금 1. 그 밖은 기록 없이 버림) → PRG_Mqtt(FB_EmsCmdGate → GVL_IF.g_astUpsCmd) → MAIN이 UPS 드라이버 입력(`i_stCmd`)에 넣음 → UPS 드라이버 `FB_SebangUps`(PlcTask, FB 하나) → 드라이버 쓰기 대기열 → UPS. 실제 쓰기는 `UPS_CONTROL_ENABLED`와 쓰기 허가가 모두 켜져야 나갑니다 (드라이버가 한 번만 봄).

**시험 기준**
- 18 → H117 요청 1회
- e-stop 중 19 → 보냄. 이어서 18 → 보냄 (요청 2회, 거부 0)
- 1, 10, 26 → H100, H109, H125
- 28 → 요청 없음, CmdNotSent "모르는 명령 번호" / 0 → 빈 칸이라 버림, 기록 없음
- 27 → H126 = 0x55 요청 1회 (UPS를 아직 못 읽었으면 "UPS 통신 불가", 모르는 번호 아님)
- 쓰기 허가 없음(대기 PLC) 중 3 → Disabled, 기록 "쓰기 허가 없음: 대기 PLC (이중화 Standby)". UPS를 아직 못 읽음 → "UPS 통신 불가"
- 13 Auto ON을 드라이버가 바빠 기다리는 중 e-stop 발생 → 그대로 보냄, 거부 0
- 18 방전 취소를 기다리는 중 고장 발생 → 그대로 보냄 (H117)
- 드라이버가 바빠 13을 기다리는 중 14가 옴 → 13은 버리고 14를 기다림. 5초 타이머는 14부터 다시 셈 (앞에서 기다린 시간 때문에 바로 실패하지 않음)

### WR-BAT-01 BAT 명령 — 잠정 (BMS 맵 v1.4)

command 레코드는 WR-CMD-01 버전 2 (DeviceIndex · CommandType · Value · Delay)이고, **CommandType은 번호**입니다 (인터페이스 `100.Command.xlsx` BAT).

| CommandType | 명령 | PMS 처리 (BMS 레지스터) |
|---|---|---|
| 1 | 닫기 (일괄, EMS 배터리 릴레이 On) | **바로** BMS 드라이버 → **40013(랙 전체) = 1 → 응답 정상 → 40014·40015(충전·방전) = [1, 1] FC16 한 번** |
| 2 | 열기 (일괄, EMS 배터리 릴레이 Off) | **바로** BMS 드라이버 → **40014·40015 = [0, 0] FC16 → 응답 정상 → 40013 = 0** (닫기의 반대) |
| 3 | Estop | **BMS 드라이버 → 40012 Emergency Shutdown = 1** (코어 순서 거치지 않고 바로) |
| 4 | 초기화 | **BMS 드라이버 → 40031 Reset System = 1** (코어 순서 거치지 않고 바로). BMS 비상차단 해제만, 컨택터는 다시 붙이지 않음 |
| 11 | 랙 컨택터 닫기 | BMS 드라이버 `M_SetRack` → 40001 랙 비트에서 그 랙만 켬 |
| 12 | 랙 컨택터 열기 | BMS 드라이버 `M_SetRack` → 40001 랙 비트에서 그 랙만 끔 |
| 5 / 6 | 시스템 연결 / 차단 | BMS 드라이버 → 40013 Rack Contactor Control = 1 / 0 (랙 8개 한꺼번에) |
| 7 / 8 | 충전 컨택터 닫기 / 열기 | BMS 드라이버 → 40014 = 1 / 0 |
| 9 / 10 | 방전 컨택터 닫기 / 열기 | BMS 드라이버 → 40015 = 1 / 0 |

- **11·12의 Value = 랙 번호 1~8** (정수). 예: 1번 BAT 6번 랙 닫기 = DeviceIndex 1, CommandType 11, Value 6 (DeviceIndex는 모든 command·config 토픽 1부터).
- 랙 선택표(비트 n-1 = 랙 n)는 PERSISTENT(`GVL_PERSIST.g_awBmsRackMask`), 저장값이 없으면 설치된 랙 전부. 명령마다 표 전체를 다시 씀. 표 계산·실제 상태 바탕·랙 번호 범위·마지막 랙 열기 거절은 BMS 드라이버(`M_SetRack`)가 함.
- **BMS 쓰기는 드라이버 한 곳:** 1~12는 BMS 드라이버(`FB_EsolutionBms`)가 직접 받아 쓰고, 사고 대응(SQ-05)은 드라이버를 바로 부릅니다. 드라이버 쓰기 칸은 하나라 한 스캔에 하나만 넣습니다. 순서 = 일괄 닫기·열기 2단계 > 사고 대응 > 1~10 > 11·12 > 시각 동기 (코어 디스패처는 그 뒤). 2단계를 쓰기 전에 다른 BMS 컨택터·비상정지·초기화 쓰기(EMS 2~10, 사고 대응)가 오면 남은 2단계는 취소합니다. 11·12와 시각 동기는 취소하지 않습니다. 못 넣은 명령은 5초 동안 다시 시도하고, 그래도 못 넣으면 Busy로 끝냅니다. 쓰기 허가 없음·통신 불가·잘못된 번호는 그 결과로 바로 끝냅니다. 대응 중에도 EMS 닫기 명령을 거절하지 않습니다.
- BMS 데이터가 유효하면 실제 랙 컨택터 상태(Input 30027)를 바탕으로 그 랙 비트만 바꿔 씀. 40013으로 전 랙이 붙은 뒤 옛 표로 다른 랙을 떼는 일을 막음. 데이터가 없으면 기억한 표.
- **40013과 40001:** 40013 = 1이면 40001과 상관없이 랙 8개가 다 붙음(맵 v1.4 이름 Rack Contactor Control). 40001은 랙 하나씩 (사용자 설명).
- **컨택터 상태 (Input, 읽기 전용):** 30026 System Contactor State b0 충전·b1 방전, 30027 Rack Contactor State b0~b9 랙 1~10. 맵의 RW 표기는 틀림(사용자 확정). PMS는 System 데이터를 30001~30027(27칸)로 읽음.
- **1·2는 코어 경로를 쓰지 않습니다.** 아래 코어 피드백은 코어 순서(기동·보호 개방)용으로만 남습니다. **코어 피드백:** 컨택터 붙음 = 설치 랙 중 하나라도 붙음 AND (충전 또는 방전 컨택터 붙음). 그래서 하나라도 붙어 있으면 2 열기가 나가고, 열기 확인은 다 떨어져야 됨.
- 1~10·11·12는 코어 순서(유닛 정지 확인)를 거치지 않고 바로 씀. BMS 비상정지 해제(4 초기화)는 EMS 원격으로도 함 (사용자 결정). 컨택터 재투입은 1·5~10 등 따로 명령.
- **CommandType 0은 빈 칸이라 처리하지 않습니다** (UPS 명령 WR-UPS-01과 같음, v2.124: 코드·PRD대로 적음). 13 이상은 모르는 명령으로 버리고 개수만 셉니다.
- **거절:** 랙 번호 범위 밖·정수 아님, 마지막 남은 랙 열기(전체 열기는 2번). 드라이버가 바쁘면 5초 동안 다시 시도.
- 실제 쓰기는 `GVL_PARAM.UPS_CONTROL_ENABLED`와 쓰기 허가(설정 정상, 이중화 Active)가 있어야 함.
- 충·방전 명령은 BMS로 보내지 않음.
- **명령 기록 (사용자 결정, v2.95):** EMS BAT 명령 1~12마다 끝 결과를 PMS 이벤트 로그(클래스 PmsUps, EMS로는 안 감)에 1번 남깁니다 (UPS '명령 기록'과 같은 꼴, BMS 드라이버 `M_CmdEnd`). `BatCmdSent` "BMS1 EMS BAT 명령 n(이름) BMS로 보냄 (레지스터 = 값)" = 쓰기 칸에 넣음 (UPS `CmdSent`는 UPS가 쓰기에 응답한 뒤라 시점이 다름). 1·2는 1단계를 넣을 때 BatCmdSent를 남기고, 그 뒤 실패·취소는 따로 기록하지 않습니다(Modbus 쓰기 실패는 코어 "BMS 쓰기 실패" 알람). 1~10과 11·12는 따로 기다려 서로를 "새 명령이 와서 버림"으로 밀지 않습니다. command/bat 13 이상은 명령 핸들러(`FB_EmsCommand`)가 버리고 개수만 셉니다(`q_nUnknownCount`, 기록 없음). `BatCmdNotSent` "BMS1 EMS BAT 명령 n(이름) 안 보냄: 이유". 이유: **BMS 드라이버 꺼짐 (i_bEnable)** / **제어 꺼짐 (UPS_CONTROL_ENABLED)** / **쓰기 허가 꺼짐**, **BMS 통신 불가**, **쓰기 칸이 계속 바쁨 (시간 초과)**, **모르는 명령 번호** (드라이버를 직접 부를 때만. EMS 경로의 13 이상은 위처럼 핸들러가 버려 기록 없음, v2.120), **랙 번호가 설치 랙 밖이거나 마지막 남은 랙 열기**, **새 명령이 와서 버림**. 결과 글은 드라이버 출력 `q_sCmdResult`에도 남습니다. 사고 대응(SQ-05)이 보낸 BMS 명령은 여기서 남기지 않고 대응 기록(RespCmd·RespDone·RespFail)이 남깁니다.

**시험 기준 (`FB_Test_EsolutionBmsCmd` 명령 기록)**
- 쓰기 허가 없음 7 → BatCmdNotSent 1건 "쓰기 허가 꺼짐", 같은 번호는 다시 남기지 않음
- 드라이버를 직접 부르는 시험에서 13 → "모르는 명령 번호", BMS 데이터 없음 3 → "BMS 통신 불가", 랙 9 → "랙 번호가 설치 랙 밖이거나 마지막 남은 랙 열기"

**시험 기준 (`FB_Test_BmsRackCommand`)**
- 저장값 없음 → 선택표 0x00FF (8랙)
- 랙 3 열기 → 쓰기 0x00FB, 드라이버가 받은 뒤 선택표 0x00FB
- 랙 9·랙 0·마지막 랙 열기 → BadRequest, 쓰기 없음
- 드라이버 Disabled → 결과 Disabled로 끝, Busy → 계속 요청
- command/bat 11, Value 5 → BMS 1 랙 5 닫기 / Value 2.5 → 랙 0(거절)
- 기억한 표 0x00FB, 실제 상태 0x03FF에서 랙 5 열기 → 쓰기 0x00EF (실제 상태 바탕이라 랙 3은 닫힘 그대로, 설치 밖 랙 9·10 비트는 뺌)

**시험 기준 (`FB_Test_BmsContactorCommand`)**
- 5 → 40013 닫기, 6 → 40013 열기, 8 → 40014 열기, 9 → 40015 닫기
- 3 → 40012 비상정지 (EmergencyShutdown, 켜기). command/bat 3 → astBatCtl 번호 3, 코어 명령(astBat)은 그대로
- 4 → 40031 초기화 (ResetSystem, 1). command/bat 4 → astBatCtl 번호 4, 코어 명령(astBat)은 그대로
- command/bat 1·2 → astBatCtl 번호 1·2, 코어 명령(astBat)은 그대로 (보내지 않음)
- 1 → 40013 = 1 (FC06), 그 쓰기 응답이 정상이면 40014·40015 = [1, 1] (FC16 2칸). 2 → 40014·40015 = [0, 0] (FC16), 응답 정상이면 40013 = 0
- 1단계 쓰기 응답이 오류 → 2단계 쓰기 없음. 닫기 2단계를 쓰기 전에 2(열기)가 오면 → 닫기 2단계 취소, 열기 순서 시작
- 11(Value 0) → BadRequest, 쓰기 없음. 같은 번호 다시 → 쓰기 없음
- 드라이버 Busy → 계속 요청, Disabled → 결과 Disabled로 끝
- command/bat 7 → astBatCtl 번호 7, 모르는 명령 아님 / 13 → 명령 핸들러가 버림(`q_nUnknownCount`), 기록 없음

**BMS 시각 동기:** PMS 현지 시각(FB_LocalClock)을 BMS Holding 40005~40007에 **FC16 한 번**으로 씁니다. 값은 바이트마다 숫자 그대로 (40005 = 연도 끝 두 자리·월, 40006 = 일·시, 40007 = 분·초. 예: 2026-11-23 10:05:09 → 16#1A0B, 16#170A, 16#0509). PLC 시작 뒤 처음 쓸 수 있을 때(BMS 데이터 유효·시각 유효·쓰기 관문) 한 번, 그 뒤 PLC 시작 기준 1시간마다(통신이 다시 붙었다고 바로 다시 쓰지 않음, 못 쓰면 다음 스캔에 다시 씀)(`i_tTimeSync`, T#0S = 끔). 쓰기 관문(UPS_CONTROL_ENABLED, 쓰기 허가)을 따르고, 쓰지 못하면 다음 스캔에 다시.

### WR-GATE-01 장비 쓰기 관문 — 확정

PMS가 장비(UPS·BMS)에 쓰는 모든 것(EMS 명령, 설정 쓰기·복구, 사고 대응, BMS 시각 동기)은 아래가 **모두** 켜져야 나갑니다.

| 관문 | 뜻 | 바꾸는 법 |
|---|---|---|
| `GVL_PARAM.UPS_CONTROL_ENABLED` | UPS·BMS 쓰기 전체 | 코드 상수 (다시 다운로드) |
| `GVL_SITE.DEVICE_WRITE` | 장비 쓰기 전체 | 코드 상수 (다시 다운로드) |
| 설정 정상 | 설정 점검(`FB_ConfigCheck`)과 UPS 설정 점검(UPS 드라이버 주소·주기, `GVL_SITE.UPS_BMS`가 1~BMS_COUNT) 모두 통과. 하나라도 틀리면 UPS·BMS 쓰기가 모두 막힘 | 자동 |
| 이중화 쓰기 권한 | 이중화를 쓰면 동작 중인 PLC만 (RED-02) | 자동 |
| (사고 대응만) `GVL_PERSIST.g_bUpsSafetyRespEnable` | 사고·고장 대응 켜짐 (기본 켬) | 운영자 (온라인) |

- 커밋 값은 `UPS_CONTROL_ENABLED`, `DEVICE_WRITE` 모두 TRUE입니다 (v2.109, 현장실사·시험 PLC에서 이 값으로 운전). 새 현장에 처음 붙일 때는 FALSE로 시작해 읽기를 확인한 뒤 켭니다.

**시험 기준:** 관문 하나라도 FALSE → UPS·BMS 쓰기 없음, 읽기·보고는 그대로

## 4. 설정 (EMS → PMS)

### CF-UPS-01 UPS 설정 — 잠정

- 설정 쓰기는 UPS 드라이버 `FB_SebangUps`가 직접 합니다 (따로 부르는 FB 없음). 사고·고장 대응 중에도 씁니다.
- **설정 기록:** 실제로 쓴 칸이 있으면 `CfgApplied` "UPS1 EMS 설정 적용: H 주소 n개 써서 확인함" (복구로 다시 쓴 것은 "복구: …"). 못 쓰고 끝나면 `CfgNotApplied` "UPS1 설정 적용 안 됨: 이유" — 쓰기 허가 없음: 조건 / H주소부터 못 씀, 허가 없음: 조건 / 잘못된 값 (H주소) / 쓰기 실패 (H주소, 오류 번호) / 시간 초과: 못 보냄 (H주소) / UPS가 받지 않음: 되읽은 값이 다름 (H주소). 복구 중 실패는 처음 1번만 "복구 중 …"으로 남김
- **운전 모드와 상관없이 씀 (사용자 결정):** 부동충전이 아니어도(대기·균등충전·방전·간헐충전) 받으면 바로 씁니다. 운전 중 설정을 막을지는 EMS가 정하고, UPS가 받지 않으면 되읽기 실패로 셉니다 (10초 → 재시도, 기록만). UPS 데이터 무효 동안은 기다립니다 (UPS 고장·e-stop 중에는 씀).
  - 시험 기준: BAT Mode 2(대기) 또는 3(주기적 방전)에서 H10 = 33 A를 받음 → 바로 H10 = 330 씀. 되읽는 중 BAT Mode가 바뀌어도 기다리지 않고 Accepted
- **기울기전압 MQTT 형식 (사용자 지시):** `SlopeVoltagePerCell`만 `DINT_FIELD` (`ST_CommonConfig_DINT`: value DINT + is_available UDINT, 8 B)로 수신·실제값 echo한다. H64에 쓰기 전 S16 범위를 확인하고 정수 변환하며 소수는 받지 않는다. 다른 필드의 형식·순서와 UPS 설정 레코드 164 B는 그대로다. EMS도 이 필드만 부호 있는 32비트 정수로 맞춘다. 스위치 `GVL_MQTT.UPS_SLOPE_WIRE_REAL` = FALSE (DINT).

**PMS 임의 운전 상한 없음 (사용자 지시):** H10·H50·H52·H53 전류, H7·H58·H59 전압, H51·H54~H56·H60·H61 시간·횟수, H62~H64 온도보상 설정은 U16/I16 표현 범위로만 상한 검사한다. 양수(H64 기울기는 부호 있는 값이라 I16 범위만)·전압 시작<종료 조건은 검사한다. UPS 자체 허용 범위와 보호 기능은 UPS가 판단하며 PMS 보호·비상정지 조건은 변경하지 않는다.

| 항목 | 레지스터 | 단위 (스케일) |
|---|---|---|
| FloatChargeSetVoltage | H7 Batt 부동 충전 전압 | V (0.1) |
| ChargeSetCurrentLimit | H10 Batt 충전 전류 (제한값) | A (0.1) |
| TrickleChargeSetParameter | H57 | **1 전압 / 2 SOC만 씀**. EMS 0·범위 밖 → 1, 안 보냄 → UPS 지금 값(1·2) 유지, 아니면 1. 0(Disable)은 쓰지 않음. **해석: 0·1 = 전압, 2 = SOC** |
| TrickleChargeSetStartVoltage / EndVoltage | H58 / H59 (H57 = 1일 때) | V (0.1) |
| TrickleChargeSetStartSoc / EndSoc | H58 / H59 (H57 = 2일 때) | % (× `UPS_CFG_SOC_SCALE`, 기본 1 %, O-14). 0 초과 100 이하 |
| TrickleChargeSetEndTime | H60 간헐충전 종료시간 | 분 |
| TrickleChargeSetReStartDay | H61 | 일 |
| PeriodicTrickleDischargeSetCurrent / Time | H50 / H51 | A (0.1) / 분 |
| PulseDischargeSetCurrent / PulseChargeSetCurrent | H52 / H53 | A (0.1) |
| PulseDischargeSetTime / PulseChargeSetTime / PulseChargeDischargeSetCycle | H54 / H55 / H56 | 초 / 초 / 회 (레코드 순서는 충전 먼저, 레지스터는 방전 먼저) |
| TempCompBaseVoltage25C / BatterySeriesCellCount / SlopeVoltagePerCell | H62 / H63 / H64 | V (**0.01**, 세방 확인) / 셀 / mV/℃ (부호 있음) |
| TempCompAppliedChargeVoltage | H65 온도보상 적용 충전전압 | V (0.1). **받으면 한 번 씀**: 되읽기·복구·보관 안 함 (UPS가 다시 계산하는 값). 이번 설정의 마지막 칸이라 앞 칸이 실패해 멈추면 쓰지 않고 다시 시도하지도 않음 (EMS가 다시 보내야 함, 2026-12-16 사용자 확정). echo는 UPS 값 |

- **레코드 순서:** DeviceId → FloatChargeSetVoltage → ChargeSetCurrentLimit → TrickleChargeSetParameter … (구글 시트 UPS_V1 순서). SlopeVoltagePerCell은 DINT_FIELD, 기준·시간·횟수·셀 수 칸(H57·H51·H54~H56·H60·H61·H63)은 UDINT_FIELD, 나머지는 REAL_FIELD이고 모두 8 B(값 + is_available UDINT), UPS 한 대 레코드는 164 B입니다.
- **H62~H64 쓰기:** H62 = 값 × 100 (0.01 V), H63 = 셀 수 그대로, H64 = mV/℃ 부호 있는 정수. 임의 운전 상한은 없음 (사용자 지시). 표현 한도는 H62 0 초과 655.35 V, H63 1~65535, H64 -32768~32767. 유한 실수 확인 뒤 변환하며, 범위 밖이면 이번 UPS 설정 전체 거부. 쓰는 순서는 아래 '간헐충전 쓰기 규칙'의 마지막 줄.
- **H7·H10 쓰기:** 값 × 10. PMS 임의 운전 상한은 없음 (사용자 지시): 표현 가능한 범위는 H7 0 초과 6553.5 V, H10 0 초과 6553.5 A. 이는 장비의 허용 운전 범위가 아니다. 보호·쓰기 허가 조건과 보관·실제값 echo는 그대로 (운전 모드 조건 없음).

**간헐충전 쓰기 규칙**
- **H57은 1(전압)·2(SOC)만 씁니다 (사용자 결정).** EMS가 1·2를 보내면 그대로, 0이나 범위 밖 값이면 1, 안 보내면 UPS 지금 H57이 1·2면 그대로·아니면 1. 기준 1이면 H58·H59 = 시작·종료 전압 × 10, 기준 2면 시작·종료 SOC(0 초과 100 이하 %) × SOC 단위. 시작·종료 중 하나만 와도 온 칸만 씀, 둘 다 오면 시작 < 종료.
- UPS는 H58·H59 한 쌍을 시작·종료 값으로 씁니다. H57이 1이면 전압, 2이면 SOC입니다. EMS 칸은 4개(전압 2, SOC 2) 그대로 두고 PLC가 고릅니다.
- 기준은 받은 TrickleChargeSetParameter를 씁니다. 이번에 없으면 UPS에서 읽은 H57, UPS를 아직 못 읽었으면 보관값(CF-UPS-02)의 H57을 씁니다. 그것도 없고 H58·H59도 쓰지 않으면 H57은 건드리지 않습니다.
- 기준 1: StartVoltage·EndVoltage × 10 → H58·H59. 기준 2: StartSoc·EndSoc × SOC 단위(`GVL_PARAM.UPS_CFG_SOC_SCALE`, 기본 1) → H58·H59.
- 시작 ≥ 종료 또는 0 이하인 설정은 거부한다. 시작 ≥ 종료는 **레지스터 단위로 바꾼 값(× 10, × SOC 단위)**으로 비교한다. 전압은 ×10 후 U16, H60·H61은 1~65535의 표현 범위만 검사한다. H57은 1·2만(0 없음), SOC는 0 초과 100 이하. 단위로 바꿔 반올림한 값이 0이 되는 칸(H64 빼고)도 거부하고, H65는 0 초과 6553.5 V만 받는다. H57은 검사하지 않고 1·2로 바꾼다. 한 항목이라도 실패하면 이번 UPS 설정 전체를 거부한다. 거부된 설정과 쓰기 허가가 없을 때 받은 설정은 보관값에 남기지 않고 버린다(나중에 허가가 나도 쓰지 않음).
- 쓰는 순서는 칸 순서대로 하나씩(FC06, 되읽어 맞으면 다음 칸): H50 → H51 → … → H56 → H57 → H58 → H59 → H60 → H61 → H7 → H10 → H62 → H63 → H64 → H65(받았을 때). UPS 값과 이미 같은 칸은 건너뛰고, 한 칸이 실패하면 남은 칸은 쓰지 않고 다음 비교(1초) 때 다시 본다. 운전 모드와 상관없이 씁니다. UPS 드라이버 쓰기 칸에서 설정은 가장 늦은 차례다 (사고 대응 > EMS UPS 명령 > 온도보상 복구 > 설정).

**시험 기준**
- ChargeSetCurrentLimit = 10.0 수신 → H10 = 100. FloatChargeSetVoltage = 545.0 → H7 = 5450
- ChargeSetCurrentLimit=150 A 등 큰 값도 표현 가능하면 전달한다. H7=0, 전류>6553.5 A, H62>655.35 V, H63>65535, H64가 I16 범위 밖인 값과 NaN·무한대는 거부한다.
- 기준 1, 시작 510.0 V, 종료 530.0 V → H57 = 1, H58 = 5100, H59 = 5300
- EMS 기준 2 + SOC 70·80 + 전압 500·520 → H57 = 2, H58 = 70, H59 = 80
- 기준 없이, UPS H57 = 1, 시작 전압 510만 → H57 = 1, H58 = 5100. 기준 없이, UPS H57 = 2, SOC 60·75 → H57 = 2, H58 = 60, H59 = 75
- EMS 기준 2 + StartSoc 70만 → H57 = 2, H58 = 70, H59 안 씀. EMS 기준 0 + 시작 전압 510 → H57 = 1, H58 = 5100. EMS 기준 2 + 종료 SOC 101 → 거부 (H59)
- 기준 1, 시작 530.0 V ≥ 종료 510.0 V → 거부
- 기준 1, 시작 510.01 V, 종료 510.04 V → 바꾸면 둘 다 5100 → 거부 (H58)
- H60 = 120, H61 = 30 수신 → H60 = 120, H61 = 30

### CF-PRT-01 보호 기준 — 보류 (안 씀)

**결정 (사용자):** PMS는 `config/protection` 값을 판정에 쓰지 않습니다. 받고 되돌려 주기(echo)만 합니다.
- **받은 값은 저장하지 않습니다** (메모리에만 둠, v2.124: 코드·PRD대로 적음). PMS가 다시 켜지면 0이고 echo도 0으로 나가며, EMS가 다시 보내면 그 값을 echo합니다. UPS 설정(CF-UPS-02 보관값)과 다릅니다.
- 배터리 온도(BatWarrning·BatFault): BMS가 직접 판정하는 Level 1(Minor)·2(Major)·3과 같은 기준(SafetyLevel 41·43 ℃)을 베낀 것이라, 사고·고장 단계(SQ-01)로 대체합니다. PMS가 같은 판정을 한 번 더 하면 기준이 둘이 되어 어긋날 수 있습니다.
- 배터리실 온·습도: 넘었을 때 PMS가 할 동작(차단·팬 등)이 없고 알람만이면 되므로, EMS가 `temperature_sensor` 토픽 값(온습도계, location 2 = BAT실)으로 직접 판정합니다.
- PMS가 배터리실 온·습도로 동작(충전 정지, 공조·팬 켜기 등)을 해야 하게 되면 그때 다시 살립니다 (아래는 그때 쓸 기준).
- BAT Warning10·Fault10은 0으로 둡니다.

| 항목 | 기본값 | 비교 대상 | 결과 위치 |
|---|---|---|---|
| BatWarrning / BatFault | 41 / 43 ℃ | BMS I12 Cell Temperature Max | BAT Warning10 b0 / Fault10 b0 |
| BatRoomTempWarrning / Fault | 현장 기준 | UPS I43 온도6 | BAT Warning10 b1 / Fault10 b1 |
| BatRoomHum… | — | 측정원 없음 | 보류 |

입력 범위 (되살릴 때 기준, 지금은 보류라 검사하지 않고 echo만, v2.122): 경고 < 고장, 고장 ≤ 43 ℃. 범위를 벗어나는 값은 거부하고 이전 값을 유지합니다.

**시험 기준 (되살릴 때, 지금은 Warning10·Fault10 = 0, v2.122):** BatWarrning 41, 셀 최고 온도 41.5 ℃ → BAT Warning10 b0 = 1

**처리 흐름 (코드 위치, 2026-12-16):** UPS 설정은 아래 8단계로 처리합니다.

| 단계 | 하는 일 | 코드 위치 | 요구 |
|---|---|---|---|
| 1. 받기 | EMS `config/ups`를 받아 둠 (적용은 안 함) | `FB_MqttSubscribe`·`F_MqttDistribute` → `GVL_MQTT.g_astUpsConfig` → `PRG_Mqtt` → `GVL_IF.g_stUpsConfigRx` | RD-MQTT-01 |
| 2. 넘기기 | 받은 설정을 깨지지 않게 복사해 UPS 드라이버에 넘김 | `MAIN` 본문 (`g_nUpsConfigSeq` 확인) → 드라이버 입력 `i_stConfig` | CF-UPS-01 |
| 3. 검사·적용 | 칸마다 범위 검사 → 레지스터 값으로 바꿈. 하나라도 틀리면 전체 거부 | `FB_SebangUps.A_Config` → `M_CfgLoad` | CF-UPS-01 |
| 4. 보관 | EMS가 보낸 값을 보관 (정전 뒤에도 남음) | `GVL_PERSIST.g_astUpsDesired` (`A_Config`가 넣고 `MAIN.fbPersistSave`가 저장) | CF-UPS-02 |
| 5. 비교·다시 쓰기 | 1초마다 UPS 값과 보관값을 비교해 다른 칸을 FC06으로 다시 씀 | `FB_SebangUps.A_Config`(1초 비교) → `A_WriteQueue`(FC06 쓰기) → `M_CfgEnd`(결과 기록) | CF-UPS-01, CF-UPS-03 |
| 6. 온도보상 복구 | 온도보상이 꺼져 있으면 10초마다 H120 시작 명령 | `FB_SebangUps.A_TempCompRestore` | CF-UPS-03 |
| 7. echo | UPS 실제 설정값을 `config/ups` echo로 보냄 | `FB_SebangUps.A_Config`(`q_stCfgActual`) → `PRG_Mqtt` → `FB_MqttMain`(`g_stUpsConfigEcho`) | CF-UPS-01 |
| 8. 이중화 | 보관값을 상대 PLC와 맞춤 | `FB_RedSync`, `ST_RedSyncCfg` | RED-01 |

### CF-UPS-02 설정 보존 — 확정

- EMS에서 받은 UPS 설정값과 기능 켜짐 상태(간헐충전, 온도보상)를 PMS 유지 변수(GVL_PERSIST)에 보관합니다.
- 저장은 FB_PersistSave로 합니다. UPS 보관값이 바뀌면 같은 스캔에 바로 저장을 요청하고(1초 기다림 없음), 60초마다 주기 저장합니다. 사고 대응 스위치·BMS 랙 선택표도 FB_PersistSave 비교 목록에 넣지 않고 MAIN이 바뀜을 보고 바로 저장을 요청합니다. 그래서 이 둘을 바꿔도 "운영 설정 바뀜" 기록은 남지 않습니다.
- **전원 장애 저장 (사용자 결정):** 제어기(CX5130)의 내장 1초 UPS가 전원 장애를 알리면(`FB_S_UPS_CX51x0`, `eSUPS_CheckPowerStatus`, 라이브러리 `Tc2_SUPS`) 바로 저장합니다. HELIOS `FB_PmsStatus`와 같은 방식입니다. 1초 UPS가 버티는 동안 저장을 마칩니다. 윈도우 종료는 하지 않습니다(상태 확인 모드). 내장 UPS가 없는 제어기(로컬 런타임 등)에서는 신호가 안 들어올 뿐 동작은 같습니다.

**시험 기준:** EMS 설정을 받으면 보관값에 남고, 같은 스캔에 바로 저장 요청이 나갑니다(H50 = 12.0 A → 120).
- 제어기 전원을 끊음 → 전원 장애 감지 → 바로 저장 요청 (저장 횟수 +1). 다시 켜면 끊기 직전 값으로 시작 (예: 마지막 주기 저장 30초 뒤 전원을 끊으면, 다시 켤 때 "PMS 시작" 메시지의 직전 동작 시각이 끊기 직전 시각). 실제 CX5130에서만 확인 가능

**구현 범위:** 보관값은 17칸입니다: 칸 0~11 = H50~H61(주기적·펄스 방전, 간헐충전), 칸 12 = H7, 13 = H10, 14 = H62, 15 = H63, 16 = H64. 보관값 칸 수가 바뀐 프로그램을 PLC에 처음 올리면 예전 보관값이 지워질 수 있습니다 (EMS가 설정을 한 번 다시 보내면 됨).

### CF-UPS-03 설정 복구 — 확정

- **보관값을 다시 씁니다 (사용자 결정 2026-12-16, v2.102. 예전 'UPS 값 받아들이기'를 바꿈).** PMS는 UPS 설정 레지스터를 **1초마다** 보관값(EMS가 마지막으로 보낸 설정, CF-UPS-02)과 비교해, 다른 칸이 있으면 **보관값을 UPS에 다시 씁니다.** UPS HMI·현장에서 바꾼 값, UPS가 재기동해 돌아간 기본값, PMS 재시작 뒤 달라진 값 모두 보관값으로 되돌립니다. 보관값은 EMS가 새 설정을 보낼 때만 바뀝니다. EMS가 한 번도 보내지 않은 칸은 쓰지 않습니다. 예외: H57은 EMS가 보내지 않아도 설정을 받을 때마다 정한 값(1·2)을 보관값에 넣고 복구합니다 (2026-12-16 사용자 확정). 다시 쓴 결과는 echo(UPS 실제값)로 EMS에 보입니다.
- **기록:** 다시 써서 맞추면 `CfgApplied` "복구: …"를 남깁니다. 쓰다가 실패하면(쓰기 실패, 한 칸 10초 `i_tCfgTimeout` 안에 못 보냄, 되읽기 불일치) 비교 때마다 계속 다시 쓰고, 실패는 CfgNotApplied로 처음 1번만 기록합니다.
- **echo:** config/ups echo는 UPS 실제 설정값입니다. H7·H10 ÷10, H50·H52·H53 ÷10, H51·H54~H56·H60·H61·H63 그대로, H57 그대로, H58·H59는 H57이 2면 SOC 칸(÷SOC 단위), 그 밖(0·1 등)이면 전압 칸(÷10), H62 ÷100, H64 부호 있는 정수, H65 ÷10. UPS 데이터가 무효(통신 끊김)면 모든 칸 is_available = 0. 이중화면 Active만 보냄.
- 켜져 있어야 하는 기능이 꺼져 있으면 시작 명령을 다시 보냅니다. 온도보상은 STATUS2 b2(I51 b2 = UPS_ModeStatus b7)로 판단합니다 (v2.119: 옛 'Status b17' 표기 고침). 간헐충전은 UPS 상태로 켜짐을 확인할 칸이 없어 복구하지 않고, 켜짐 보관값만 남깁니다.
- **UPS 고장·e-stop 중에도 씁니다.** 쓰기 요청을 기다리는 중에 데이터가 무효(통신 끊김)가 되면 쓰지 않고, 실패로 세지 않고 돌아올 때까지 기다립니다. 온도보상 켜짐 자동 복구(시작 명령 H120 다시 보내기)만 e-stop(I50 b0) 중 쉽니다. 이 복구는 UPS 데이터 유효·쓰기 허가일 때만 보내고, EMS UPS 명령을 기다리거나 보내는 중에도 쉬며, EMS 21·22가 오면 기다리던 복구는 버립니다.
- 다시 쓰기 실패에 횟수 제한·알람은 없습니다 (사용자 결정). 온도보상 자동 복구도 횟수 제한 없이 10초마다 다시 보냅니다.

**시험 기준**
- UPS H50 읽은 값 100, 보관값 120 → H50 = 120을 다시 씀, 보관값 120 그대로, CfgApplied "복구: …" (UPS HMI 변경·UPS 재기동 기본값·PMS 재시작 뒤 모두 같음)
- 보관값에 없는 칸(EMS가 보낸 적 없음)은 UPS 값이 달라도 쓰지 않음
- UPS H7 = 5000, H57 = 1, H58 = 5100 → echo FloatChargeSetVoltage 500.0, TrickleChargeSetStartVoltage 510.0 (SOC 칸 is_available 0). UPS 통신 끊김 → echo 모든 칸 is_available 0
- 온도보상 보관값 ON, STATUS2 b2 = 0, e-stop 아님 (고장은 보지 않음) → H120에 0x55 쓰기 1회. 켜짐 상태는 시작 명령이 정합니다
- e-stop 중 설정 보관값 ≠ UPS 값 → 그대로 씀 (쓰기 1회). 온도보상 자동 복구는 e-stop 중 보내지 않음
- 실패 → CfgNotApplied 기록 1번, 다음 비교 때 다시 씀

## 4-1. 사고·고장 대응

**C안:** PMS가 단계를 판정하고(SQ-01), 7쪽 표의 UPS·BMS 동작을 직접 명령합니다(SQ-05). 대응 전체는 스위치로 켜고 끕니다(기본 켬). 꺼져 있으면 단계 판정·표시·기록만 합니다 (v2.122: PRD P18 FR-06·코드와 맞춤).

### SQ-01 단계 판정 — 잠정

**판정 입력은 장비 상태입니다.** UPS 맵 알람 칸(I44~I51, 아래 표의 맵 비트)을 세방 드라이버가 판정용 값으로 뽑은 것**만** 봅니다. **BMS 상태(System Lock 등)는 판정에 쓰지 않습니다** (사용자 결정 2026-12-17, v2.118). BMS Level 3은 UPS 맵에 비트가 추가되면 그 비트로 판정하고, 그때까지는 판정하지 않습니다 (O-22). EMS로 보내는 보고 칸(아래 'EMS가 보는 칸')은 보지 않습니다 (회사 코어 지침 R6). 판정은 장비를 읽은 바로 뒤에 하고, 대응(SQ-05)은 같은 스캔의 원인을 씁니다.

| 단계 | 상태표시 | 조건 (맵) |
|---|---|---|
| 0 | 정상 | 아래 조건 없음 |
| 1 | Warning | AC·DC SPD (I51 b8·b9), UPS 경고장 (나머지 경고장 비트) |
| 2 | Warning | BMS Minor (I51 b10) |
| 3 | Warning | BMS Major (I51 b11), 입력·정류부·출력·인버터 중고장 (I44·I45, I47, I48), 배터리 DC 전로 지락 1단계 = RCD 1단계 (I51 b12, 세방 회신) |
| 4 | Fault | 배터리 컨버터 중고장 (I46), 배터리 DC 전로 지락 2단계 = RCD 2단계 (I51 b13). DC 전로 단락은 신호 위치를 몰라 칸만 둠 (O-09) |
| 5 | Fault | BMS Level 3 (**UPS 맵에 비트가 추가되면 그 비트로 판정, 그때까지 판정 안 함**, v2.118, O-22. BMS System Lock은 보지 않음), 화재 (I51 b14) |
| 6 | Fault | ESD (I50 b0) |

**EMS가 보는 칸 (RD-UPS-02 eventMap 자리):**

| 원인 | EMS 칸·비트 |
|---|---|
| AC·DC SPD | Warning1 b27·b28 |
| UPS 경고장 | Warning1 b0~b26 |
| BMS Minor | Warning1 b29 |
| BMS Major | Fault2 b15 |
| 입력·정류부 중고장 | Fault1 b0~b21 |
| 출력 중고장 | Fault2 b0~b5 |
| 인버터 중고장 | Fault2 b6~b12 |
| 지락(RCD) 1단계 / 2단계 | Fault2 b16 / b17 |
| 배터리 컨버터 중고장 | Fault1 b22~b29 |
| BMS Level 3 | (UPS 맵 비트 추가 뒤 정함, O-22). BAT Status b9 Emergency(System Lock)는 보고만 하고 PMS 판정에는 쓰지 않음 (v2.118) |
| 화재 | Fault2 b18 |
| ESD | Fault2 b13 |
| (단계 없음) MBS C/B Fail | Fault2 b14 |

- 여러 조건이 동시에 걸리면 **높은 단계 순서로 모두** 보여 줍니다. 대표 단계는 가장 높은 단계입니다.
- **복귀:** PMS 안 계산에서는 Warning(1~3)과 Fault(4~6) 모두 원인이 해소되면 바로 내립니다. Fault를 운영자 확인까지 붙잡는 일은 EMS가 합니다. PMS에는 확인 신호가 오지 않으므로 PMS가 붙잡으면 재시작 전까지 풀리지 않기 때문입니다 (사용자 결정).
- **기록:** 단계·원인의 발생과 해소를 **PMS 이벤트 로그(TwinCAT 이벤트 로거, XAE Error List)에만** 남깁니다. **EMS(pms_log 토픽)로는 보내지 않습니다** (사용자 결정. 로거 리스너 `FB_MqttLoggerListener`가 `PmsUps` 클래스를 받지 않음). EMS는 비트로 단계를 직접 계산합니다. 이벤트 클래스 `PmsUps`, `FB_UpsSafetyLog` (UPS n ↔ BMS n 짝마다 하나). 대응 동작(SQ-05)의 명령·완료·10초 오류도 같은 클래스로 남깁니다 (아래 표 RespCmd·RespDone·RespFail).

  | 이벤트 | 종류 | 문구 |
  |---|---|---|
  | CauseActive | 알람 (원인마다 발생·해소) | UPS n 사고·고장 k단계: 원인. 심각도 1~3 Warning, 4~5 Error, 6 Critical |
  | StageChange | 메시지 (Info) | UPS n 사고·고장 단계 a → b |
  | CommLost | 알람 (Warning) | UPS n 통신장애 - 끊긴 동안 사고·고장 판정은 마지막 값 유지 (한 번이라도 통신이 됐던 UPS만). **BMS 통신 끊김은 여기서 남기지 않고 코어 보호 4번 칸(BmsComm, FB_EventLog)만 남김** |
  | RespCmd | 메시지 | UPS n 대응: 동작(명령) 명령 보냄. 그 동작을 처음 보낼 때 1번 (2초마다 다시 보내는 것은 남기지 않음) |
  | RespDone | 메시지 | UPS n 대응: 동작(명령) 완료 (보낸 횟수 n / 이미 그 상태였음) |
  | RespFail | 알람 (Error) | UPS n 대응 오류: 동작(명령) 10초 넘게 안 됨, 계속 보내는 중. 되면 해소 |
  | BypassBlocked | 알람 (Error) | UPS n 대응: 바이패스 이상으로 바이패스 절체 안 함 - 인버터 유지 (바이패스가 정상이 되면 절체). 해소되면 해소 |
  | CfgNotApplied (드라이버가 남김) | 메시지 (Warning) | UPS1 설정 적용 안 됨: 이유 (CF-UPS-01 '설정 기록'). 설정 쓰기가 못 쓰고 끝날 때 1번 |
  | CfgApplied | 메시지 (Info) | UPS1 EMS 설정 적용: H 주소 n개 써서 확인함 / 복구: … 다시 씀. 실제로 쓴 칸이 있을 때만 |
  | CmdSent·CmdMode·CmdNotSent | 메시지 (Info·Info·Warning) | EMS UPS 명령마다 끝 결과 1번 (WR-UPS-01 '명령 기록'). UPS 드라이버가 남김 |
  | BatCmdSent·BatCmdNotSent | 메시지 (Info·Warning) | EMS BAT 명령마다 끝 결과 1번 (WR-BAT-01 '명령 기록'). BMS 드라이버가 남김 |

  PMS가 켜진 뒤 15초 동안은 이 표의 기록(FB_UpsSafetyLog: 원인·단계·UPS 통신장애·대응)을 하지 않습니다 (통신이 붙기 전 값으로 기록하지 않기 위해). 15초가 지나면 그때 걸려 있는 원인·통신장애·대응 오류를 알람으로 띄우고, 그동안의 단계 바뀜과 대응 명령·완료는 남기지 않습니다. UPS·BAT 명령과 UPS 설정 기록은 쉬지 않습니다.
- **통신장애:** 단계와 별도 상태로 띄웁니다. UPS 통신이 끊긴 동안에는 UPS 조건으로 단계를 내리지 않습니다 (BMS 상태는 판정에 쓰지 않음, v2.118).
- **맵에 없는 조건:** DC 전로 단락, Off-gas, 소화설비는 칸만 둡니다. 배터리 DC 전로 지락 1·2단계는 RCD 1·2단계입니다.
- **DC Link 단락 (세방 회신):** 전용 비트가 없고 배터리 저전압, 배터리 과전류·과전류 정지, 출력 R·S·T 저전압·과전류·과전류 정지, 입력 휴즈 단선 정지 알람이 뜹니다. **따로 판정하지 않습니다 (사용자 결정).** 세방은 비트만 띄우고 PMS는 뜬 비트마다 정해진 단계·대응을 수행합니다 (1·3·4단계: BBC·정류부 정지, 인버터 바이패스 절체 뒤 정지, 충전 컨택터 열기). 알람이 매번 함께 뜨지 않으므로 조합이나 DC Link 전압으로 7쪽 표의 5단계를 만들지 않습니다.
- **출력 (FB_UpsSafetyStage, UPS n ↔ BMS n 짝마다 하나):**

  | 출력 | 뜻 |
  |---|---|
  | 대표 단계 (0~6) | 걸린 단계 중 가장 높은 것 |
  | 단계 목록 (WORD) | bit n = n단계. 높은 순서로 모두 보여 줄 때 사용 |
  | 원인 비트 (UDINT) | b0 SPD, b1 UPS 경고장, b2 BMS Minor, b3 BMS Major, b4 입력·정류부 중고장, b5 출력 중고장, b6 인버터 중고장, b7 지락(RCD) 1단계, b8 BBC 중고장, b9 지락(RCD) 2단계, b10 BMS Level 3 (UPS 맵 비트 추가 전까지 늘 0, v2.118), b11 화재, b12 ESD. 대응 원인(`q_nRespCause`)은 같되 b4를 I44 b7 입력 상회전·I45 b9 Pre Magnet Fail을 뺀 I44·I45 중고장으로 다시 정하고, b13 MBS C/B Fail(I50 b7)을 더함 |
  | UPS 통신장애 (BOOL) | 단계와 별도 상태 (BAT 통신장애 출력은 없앰, v2.118: BMS 상태를 판정에 쓰지 않음. BMS 통신 끊김은 코어 보호 4번 칸) |

- **EMS 표시:** 단계는 **EMS가 `ups` 비트로 직접 계산해 표시**합니다 (v2.118부터 판정표에 `bat` 비트 없음, v2.120). 이 표(조건과 비트)가 EMS에 주는 판정표입니다. PMS 안 계산(`FB_UpsSafetyStage`)은 EMS 표시와 비교하고, 그 원인으로 대응(SQ-05)을 움직입니다 (v2.123: 옛 '비교용으로만' 고침. PMS 백업 대응은 P-03·SQ-05로 이미 함).
- **지락(RCD) (세방 회신):** 7쪽 표의 배터리 DC 전로 지락 1·2단계는 STATUS2 b12·b13 (Building Alarm 5·6, RCD 1·2단계)입니다. 단계·대응은 1단계 = 3단계, 2단계 = 4단계, BBC 정지입니다.
- MBS C/B Fail(I50 b7)은 7쪽 표에 없어 단계를 만들지 않고 대응만 합니다 (대응 원인 b13, SQ-05. v2.123: 옛 '확인 필요' 문장 고침).

**시험 기준**
- I51 b10 = 1 → 대표 단계 2, 목록 [2]
- I51 b10 = 1이고 I48 b1 = 1 (인버터 이상 정지) → 대표 단계 3, 목록 [3, 2]
- I46 b9 = 1 (BBC PWM Fail) → 단계 4. 그 비트가 0이 되면 단계 0
- 입력 정전 (I44 b6 = 1) → 단계 3. 0이 되면 단계 0
- UPS 통신 끊김 → 통신장애 = 1. 마지막 단계 유지
- I51 b8 (AC SPD)만 → 단계 1, 원인은 SPD만 (UPS 경고장 아님)
- I51 b12 (지락 1단계, RCD1) → 3, 해소되면 0. I51 b13 (지락 2단계, RCD2) → 4, 해소되면 0
- I51 b14 (화재) → 5
- 4단계 중 UPS 통신 끊김 → 4 유지 (마지막 값). 통신 복구 뒤 원인이 없으면 0
- BMS System Lock(어느 랙이든) = 1만, UPS 알람 없음 → 단계 0, 원인 0, 대응 원인 0 (v2.118: BMS 상태로 판정하지 않음)

### SQ-02 정전 처리 — 확정

- 입력 정전(I44 b6 Input Phase Loss)은 3단계 Warning으로 알리고 기록을 남깁니다. 기록은 "UPS n 사고·고장 3단계: 입력·정류부 중고장" 알람.
- 복전 후 UPS는 auto boot로 자동 재기동합니다(UPS 설정). 자동 재기동 여부는 O-06 답 전 가정입니다 (v2.120).

### SQ-03 PMS 재시작 후 운전 — 확정

- PMS가 다시 켜지면 Manual로 시작하지 않습니다. 저장된 값(CF-UPS-02)을 읽어 자동으로 운전을 이어 갑니다.
- 헬리오스 기본 정책인 `GVL_SITE` `bKeepOnRestart = FALSE`(재시작 시 Manual)와 반대입니다.

**시험 기준:** 저장된 설정이 있는 상태에서 PMS 재시작 → 운영자 조작 없이 CF-UPS-03 복구가 실행됩니다.

**구현:** UPS 설정은 보관값(GVL_PERSIST)을 기준으로 1초마다 비교해 맞추므로, 재시작 후 자동으로 이어집니다. `bKeepOnRestart`는 PCS 유닛 운전 모드용이라 바꾸지 않습니다(이 현장에는 PCS 없음).

### SQ-05 사고·고장 대응 동작 — 잠정

**스위치:** `GVL_PERSIST.g_bUpsSafetyRespEnable` (기본 TRUE, PMS를 다시 켜도 유지. 이미 돌던 PLC는 저장된 값 그대로). 장비 쓰기 관문(`DEVICE_WRITE`, `UPS_CONTROL_ENABLED`, 쓰기 허가)도 모두 켜져야 명령이 나갑니다.

**원인 → 동작 (7쪽 표).** 원인은 대응 원인(`q_nRespCause` = SQ-01의 지금 걸린 원인 `q_nActiveCause` + 단계 없는 대응 원인 b13 MBS C/B Fail)입니다 (v2.119: 아래 '비트별 동작' 문단과 MAIN 연결에 맞춤). 여러 원인이면 동작을 합칩니다.

| 원인 (SQ-01 원인 비트) | 단계 | 동작 |
|---|---|---|
| b2 BMS Minor | 2 | 충전 컨택터 열기 |
| b3 BMS Major | 3 | BBC 정지 → **BBC 정지가 된 뒤** 충전·방전 컨택터 열기 (BMS 40014·40015 = 0 한 번에. 랙 전체 연결 40013은 열지 않음). 다른 동작 없음 (사용자 결정 v2.100) |
| b7 지락(RCD) 1단계 | 3 | BBC 정지 |
| b4 입력·정류부 중고장 | 3 | 정류부 정지 + 충전 컨택터 열기 |
| b5 출력 중고장, b6 인버터 중고장 | 3 | 바이패스 절체 → 확인되면 인버터 정지. 출력 과전류 R/S/T(I47 b8~10)도 바로 |
| b8 BBC 중고장, b9 지락(RCD) 2단계 | 4 | BBC 정지 |
| b10 BMS Level 3 (UPS 맵 비트 추가 전까지 늘 0, v2.118) | 5 | 바이패스 절체 → **확인되면 인버터 정지**, BBC 정지, 정류부 정지, BMS 컨택터 전부 열기 |
| b11 화재 | 5 | 인버터 정지, BBC 정지, 정류부 정지, BMS 컨택터 전부 열기 (앞 동작을 기다리지 않고 연달아). **바이패스 절체는 하지 않음** (다른 원인이 요구해도) |
| b12 ESD | 6 | **BMS 비상정지(40012 = 1)** 하나만 (사용자 결정, v2.99: 세방 회신에 따라 UPS 원격 비상정지 H126은 보내지 않음). ESD가 걸려 있으면 다른 원인의 동작(바이패스 절체, 인버터·BBC·정류부 정지, 컨택터 열기)은 하지 않음 |
| b0 SPD, b1 UPS 경고장 | 1 | 없음 (경보만) |

**세방 맵 Alarm Flag 비트별 동작 (사용자 결정).** 7쪽 표는 중요한 것만 모은 것이고, 맵 Alarm Flag의 정류부·배터리컨버터·인버터 칸에 적힌 동작도 모두 수행합니다. **단계는 새로 만들지 않습니다** (SQ-01 그대로). 대응에는 단계용 원인(`q_nActiveCause`)과 따로 만든 대응 원인(`q_nRespCause`)을 씁니다. 위 표의 동작과 합칩니다.

| 맵 동작 | 맵 비트 | PMS 동작 |
|---|---|---|
| 정류부 정지 | I44·I45 중고장 (아래 '기동 안 됨' 2개 빼고) | 정류부 정지 (+ 7쪽 표의 충전 컨택터 열기) |
| 기동 안 됨 | I44 b7 입력 상회전, I45 b9 Pre Magnet Fail | **명령 없음** (이미 켜지지 않는 상태). 3단계 알람은 그대로 |
| BBC 정지 | I46 중고장 (b4 빼고), I51 b11~13 (BMS Major, 지락(RCD) 1·2) | BBC 정지 (BMS Major는 위 표대로 BBC 정지 뒤 충전·방전 컨택터 열기도 함) |
| 10분 후 정지 | I46 b4 배터리 과전류 | **바로** BBC 정지 (10분은 UPS가 기다린 뒤 비트를 띄움) |
| 인버터 정지 To Bypass | I47 b11~13 출력 과전류 Trip, I48 인버터 중고장 전부(b0~5·b15), I50 b7 MBS C/B Fail | 바이패스 절체 → **확인되면** 인버터 정지 |
| (화재) 정류부·BBC 정지, 인버터 정지 To Bypass | I51 b14 화재 | 위 표 화재: 인버터·BBC·정류부 정지 + BMS 전부 열기 (바이패스 절체 안 함, 맵과 다름, 사용자 결정) |
| 15분 후 인버터 정지 To Bypass | I47 b8~10 출력 과전류 R/S/T | **바로** 바이패스 절체 → 확인되면 인버터 정지 (15분은 UPS가 기다림) |
| 정류부·BBC·인버터 정지, 출력 차단 | I50 b0 ESD | 위 표 ESD: BMS 비상정지(40012)만. UPS는 보내지 않음 (UPS가 스스로 처리). 출력 차단은 하드웨어 |
| 충전 정지 / 방전 가능 | I51 b10 BMS Minor | 충전 컨택터 열기 (그대로) |
| (경고장, 노랑) | 나머지 | 없음 (맵: 모두 정상 운전) |

- **인버터 정지는 바이패스 절체가 확인(BypassStatus b0 = 1)된 뒤에만** 보냅니다. 절체가 안 되면 인버터를 끄지 않습니다(부하 유지). 한 번 시작하면 원인이 사라질 때까지 유지합니다 (사람이 바이패스↔인버터를 바꿔도 다시 싸우지 않음). 화재·ESD는 이 규칙 대신 아래 화재·ESD 규칙.
- **원격 비상정지 H126:** 사고·고장 대응(ESD 포함)은 보내지 않습니다 (세방 회신 Q2, v2.99). EMS 명령 27로만 쓰입니다. 화재·감전·수해/침수처럼 PMS 센서로 아는 사고에서 보낼 조건은 O-21.
- **MBS C/B Fail (I50 b7):** 단계 없음(SQ-01 그대로), 대응만 합니다 (`q_nRespCause` b13).
- **시간 지연 없음:** 세방 답: 맵의 시간 대기는 UPS가 스스로 하고 그 뒤 비트를 띄움. PMS는 비트가 뜨면 바로 대응합니다.

**동작 → 명령과 확인 신호**

| 동작 | 명령 | 됐다고 보는 조건 |
|---|---|---|
| 충전 컨택터 열기 | BMS 40014 = 0 | 30026 b0 = 0 (컨택터 상태를 읽고 있을 때) |
| 충전·방전 컨택터 열기 (BMS Major) | BMS 40014·40015 = 0 (FC16 한 번) | 30026 b0·b1 = 0 (v2.120: 본문·코드 `ACT_DC_OPEN`에 맞춰 줄 추가) |
| BMS 컨택터 전부 열기 | BMS 40014·40015 = 0 (FC16) → 응답 정상 → 40013 = 0 (BAT 2와 같음) | 30026 = 0 그리고 30027 = 0 |
| 바이패스 절체 | UPS H109 To Bypass | I48 b12 Load On Bypass = 1 (보고 BypassStatus b0) |
| BBC 정지 | UPS H107 BBC OFF | I46 b12 BBC Mode = 0 (보고 BBCStatus b0) |
| 정류부 정지 | UPS H103 정류부 OFF | I45 b11 Rect Mode = 0 (보고 RectStatus b0) |
| 인버터 정지 (화재, To Bypass 뒤) | UPS H105 인버터 OFF | I48 b6 인버터 기동 = 0 (보고 InverterStatus b0) |
| BMS 비상정지 (ESD) | BMS 40012 Emergency Shutdown = 1 | System Lock (어느 랙이든 S+0 b8 또는 S+3 b13) = 1. **한 번은 꼭 보낸 뒤** 확인 (실장비 확인 필요) |

UPS 동작은 UPS 통신 정상일 때, BMS 동작은 BMS 통신 정상(컨택터 상태를 읽을 때)일 때만 됨으로 봅니다. 확인은 장비 맵 비트로 합니다 (EMS 보고 칸은 보지 않음, 코어 R6).

**확인·재시도**
- 먼저 확인해서 이미 그 상태면 명령하지 않습니다 (UPS가 스스로 바이패스로 넘어간 경우 등).
  - **3초 확인:** 원인이 생길 때 (아직 명령을 보낸 적 없는데) 이미 그 상태면 **3초 계속 그대로**일 때 '됨'으로 둡니다. 그 사이 상태가 바뀌면(직전 켜기 명령이 늦게 반영됨 등) 바로 명령합니다. 이 3초 동안 명령은 보내지 않고, 뒤 UPS 동작도 막지 않습니다. 명령을 보낸 뒤 그 상태가 되면 기다리지 않고 바로 '됨'입니다.
  - **비상정지(ESD)는 예외:** 이미 그 상태여도 한 번은 보냅니다. 보낸 뒤 그 상태면 '됨'. (v2.99: ESD가 보내는 것은 BMS 40012뿐. UPS H126은 보내지 않음)
- **계속 보내기 (데스틴 PCS 통신 방식):** 명령 → **2초**(응답 대기 1초 + 쉼 1초) 뒤에도 안 됐으면 다시 명령. **될 때까지 멈추지 않고** 보냅니다.
  - **10초**(그 동작을 처음 보내려 한 때부터 될 때까지, 드라이버가 받지 않았어도. 3초 먼저 확인 동안은 세지 않음) 넘게 안 되면 그 동작에 오류를 띄웁니다(`q_wFailed`). 오류가 떠도 계속 보내고, 되면 오류는 꺼집니다. 오류를 EMS로 보내는 칸은 두지 않습니다 (PLC 안에서만, 사용자 결정). EMS가 단계와 상태 비트로 직접 판단해 띄웁니다. 예: 4단계인데 `BBCStatus` b0 = 1이 10초 넘게 계속 → 'BBC 정지 안 됨'. PMS는 그동안 계속 보냅니다.
  - 드라이버가 못 받은 명령(바쁨·통신 끊김)은 2초를 기다리지 않고 다음 스캔(10 ms)에 다시 시도합니다. 보낸 횟수(`q_anTry`)는 드라이버가 받은 것만 셉니다.
  - 시간 값: `i_tResend` 2초, `i_tFail` 10초, `i_tConfirm` 3초 (FB 입력 기본값).
- 된 동작은 원인이 사라졌다가 다시 생길 때까지 다시 하지 않습니다. 사람이 현장에서 다시 켠 것을 PMS가 되돌려 끄지 않기 위해서입니다.
- **이중화 절체 때도 이 기억을 이어받습니다** (RED-01). 넘겨받은 PLC는 상대가 이미 한 동작을 '됨'으로 두고 다시 보내지 않습니다.
- UPS 명령은 스캔마다 하나씩, 흐름도 순서대로 보냅니다: 바이패스 절체 → 인버터 정지(절체 확인 뒤) → BBC 정지 → 정류부 정지. **앞 동작이 되거나 오류(10초)가 뜨면** 다음 동작을 보냅니다. 오류가 뜬 앞 동작도 계속 보냅니다. BMS는 '전부 열기'가 필요하면 '충전 컨택터 열기'는 따로 하지 않습니다.
- BMS 동작(충전 열기·전부 열기·비상정지)은 UPS 순서를 기다리지 않고 원인이 생긴 스캔부터 보냅니다(BMS도 스캔마다 하나). 예외는 BMS Major의 충전·방전 열기(BBC 정지 뒤)뿐이고, 입력·정류부 중고장(b4)·BMS Level 3·화재가 같이 걸리면 그 원인의 충전 열기·전부 열기는 BBC 정지를 기다리지 않습니다.
- **쓰기 차례:** 쓰기는 드라이버 안에서 고릅니다. UPS 드라이버는 대기 칸 4개 중 사고 대응 > EMS UPS 명령 > 온도보상 복구(H120) > 설정 순서로 하나를 골라 FC06으로 한 칸씩 씁니다. BMS 드라이버는 일괄 닫기·열기 2단계 > 사고 대응 > EMS BAT 1~10 > 11·12 > 시각 동기 순이고 코어 디스패처는 그 뒤입니다. 사고 대응은 MAIN이 드라이버 주기 뒤에 불러 요청을 넣고, 다음 스캔 드라이버 주기에서 나갑니다.
- 스위치를 끄거나 쓰기 관문이 닫히면 진행 중인 동작을 모두 멈추고 처음 상태로 돌립니다. 단 지금 코드는 BMS Major 컨택터 열기 기억(`_bMajorDcArmed`)을 지우지 않아, 다시 켜면 BBC 정지 전에 충전·방전 컨택터 열기가 먼저 나갑니다 (2026-12-16 사용자 확정, 코드 그대로).
- **ESD (사용자 결정, v2.99 개정):** UPS에는 아무 명령도 보내지 않습니다. 세방 회신(Q2): "UMS는 ESD를 제어하지 않고 상태만 모니터링, 바이패스 포함 출력 차단은 UPS 자체 ESD 동작 사양". PMS는 I50 b0로 ESD를 6단계로 보고 기록만 하고, BMS에만 비상정지(40012 = 1)를 보냅니다. 인버터·BBC·정류부를 하나씩 끄거나 컨택터를 여는 명령도 보내지 않습니다 (다른 원인이 요구해도). BMS 명령은 위 표의 확인 신호가 될 때까지 2초마다 다시 보내고, 10초 넘으면 오류를 띄웁니다. (BMS 비상정지는 세방 답변 범위 밖이라 유지, 사용자가 다시 정하면 바꿈)
- **화재 (사용자 결정):** 바이패스 절체를 하지 않고(다른 원인이 요구해도), 인버터 → BBC → 정류부를 앞 동작을 기다리지 않고 연달아 보내고, BMS 컨택터를 전부 엽니다. 단계는 5 그대로.
  - 앞 동작이 되거나 오류가 뜨기를 기다리지 않고, 드라이버가 받아 주는 대로 다음 명령을 보냅니다. 순서는 인버터 → BBC → 정류부입니다.
  - 각 동작은 위와 같이 2초마다 계속 보내고, 10초 넘으면 오류를 띄웁니다.
- **바이패스 이상:** UPS 경고 I49(바이패스 저·고전압, 저·고주파, 정전, 상회전 = Warning1 b16~25)가 하나라도 있고 아직 바이패스가 아니면, 바이패스 절체(H109)를 보내지 않습니다(맵: 'To Bypass 절체 안 됨'). 인버터 정지 To Bypass도 절체가 확인되지 않으니 하지 않습니다(부하 유지). 이 동안 이벤트 로그 알람 `BypassBlocked`를 띄웁니다. 바이패스가 정상으로 돌아오면 그때 절체 → 인버터 정지. 이미 바이패스로 운전 중이면 해당 없음.
- **바이패스 회로 차단:** UPS에는 바이패스를 끊는 통신 명령이 없습니다(H108 인버터로 절체, H109 바이패스로 절체뿐). 화재·ESD 때 바이패스까지 여는 출력 완전 차단은 하드웨어(EPO 접점 등)가 필요합니다. UMS는 ESD를 제어하지 않고 상태만 보며, 바이패스 포함 출력 차단 여부는 UPS 자체 ESD 동작 사양입니다 (세방 회신). PMS는 UPS에 정지 명령을 보내지 않습니다 (ESD 때).

**BMS 쓰기:** 대응은 BMS 드라이버도 바로 부릅니다 (충전 컨택터 열기 = 40014 = 0, 전부 열기 = 40014·40015 = 0 → 40013 = 0, 비상정지 = 40012 = 1). 드라이버가 못 받으면(바쁨·통신 끊김·쓰기 허가 없음) 다음 스캔에 다시 보내고 보낸 횟수에 넣지 않습니다. 받은 뒤에는 UPS 동작처럼 2초 기다려 안 됐으면 다시 보냅니다.

**UPS 쓰기:** 대응은 UPS 드라이버를 바로 부릅니다. 드라이버 쓰기 칸은 하나라 사고 대응 > EMS UPS 명령 > 온도보상 복구 > 설정 순서로 하나를 골라 보내고, 못 들어간 요청은 다음 스캔에 다시 시도합니다. 세기·대응 중 막음은 없습니다.

**대응 중 EMS 명령:** 대응 중에도 EMS BAT 닫기 명령을 거절하지 않고 보냅니다.

**기록:** 동작마다 처음 보낸 명령, 완료, 10초 오류(알람)를 PMS 이벤트 로그에만 남깁니다 (SQ-01 기록 표 RespCmd·RespDone·RespFail). 2초마다 다시 보내는 것은 남기지 않습니다. 동작 이름에 명령을 함께 적습니다 (예: "BBC 정지(H107)", "충전 컨택터 열기(BMS 40014=0)"). EMS로는 보내지 않습니다.

**ESS 공통 코어 보호 규칙 (사용자 결정):** `GVL_PERSIST.g_astRuleCfg` 1~5번(PCS 고장, PCS 통신 끊김, BMS 고장, BMS 통신 끊김, 접속점 계측 무효)은 **조치 없음, 알람만**입니다. 배터리를 UPS에서 떼는 일은 이 SQ-05만 합니다. PERSISTENT 값이라 이미 돌던 PLC에는 새 기본값이 들어가지 않으니, 온라인으로 1~5번 조치를 None으로 바꾸거나 보관값을 초기화해야 합니다.

**보호 칸 구성 (v2.110, 코드 그대로):** 칸은 7개입니다(`GVL_PARAM.RULE_COUNT = 7`). STD 6번 칸 "PCS 보호 상태"(`FB_ProtPcsProt`)는 PCS가 없어 쓰지 않고, 6·7번은 현장 연기 감지입니다. **모든 칸이 알람만**(조치 None)이고, 장비 명령은 SQ-05 사고·고장 대응만 냅니다.

| 칸 | 조건 모듈 (ID) | 범위 | 조치 | 비고 |
|---|---|---|---|---|
| 1 | `FB_ProtPcsFault` (901) | Pcs | None (알람만) | PCS 없음: 걸리지 않음 |
| 2 | `FB_ProtPcsComm` (902) | Pcs | None | PCS 없음: 걸리지 않음 |
| 3 | `FB_ProtBmsFault` (903) | Bms | None (배터리 조치도 None) | BMS 컨택터 열기는 SQ-05만 |
| 4 | `FB_ProtBmsComm` (904) | Bms | None | BMS 통신 끊김 기록은 이 칸만 (RD-LOG-01) |
| 5 | `FB_ProtPccInvalid` (905) | Pcc | None | 접속점 계측점 없음: 걸리지 않음 |
| 6 | `FB_RuleBit` `g_fbSmoke1` (205) | Site | None, 대응 칸 비움 | TS-60 연기 접점 (DI 1, DV-18) |
| 7 | `FB_RuleBit` `g_fbSmoke2` (206) | Site | None, 대응 칸 비움 | ASD-57 연기 알람 (DV-19) |

- 연기 감지(6·7번)는 PMS 사고·고장 단계(SQ-01 표)에 넣지 않습니다. PMS는 알람과 fire_detector 토픽(RD-MQTT-01)만 내고, 연기를 몇 단계로 볼지는 EMS가 그 토픽으로 판단합니다. 화재 단계(5단계)는 UPS 맵 I51 b14만 봅니다.
- 아날로그 센서 값 판정(`FB_RuleValue`: 온습도·IMD·지락 누설전류 등)은 등록하지 않았습니다. 등록하면 `RULE_COUNT`와 `GVL_PERSIST.g_astRuleCfg`(PERSISTENT) 크기가 바뀝니다.

**하지 않는 것:** 복귀(다시 켜기)는 사람이 합니다. ESD 비상정지 해제(UPS, BMS 40031 초기화)도 사람이 합니다. 2단계(BMS Minor)로 연 충전 컨택터, 3단계(BMS Major)로 연 충전·방전 컨택터도 원인이 풀린 뒤 사람이 닫습니다. 입력 정전 등(원인 b4)으로 연 충전 컨택터도 복전 뒤 사람이 닫습니다 (사용자 결정). ESD 때 바이패스 절체는 하지 않습니다. MCCB Trip은 명령이 없어(세방 3차 Q8) 하지 않습니다. UPS가 Trip한 결과만 MCCB_Status b6으로 봅니다. 바이패스까지 끊는 출력 완전 차단(6단계)은 통신 명령이 없어 ESD 하드웨어(사람) 몫입니다. BMS 비상정지(40012)는 ESD 때만 씁니다. **랙 고장(RACK Fault 비트) 때 그 랙만 떼는 것도 하지 않습니다**: 랙 분리는 BMS 자체 보호에 맡기고 PMS는 보고만 합니다 (사용자 결정. 사람이 떼려면 BAT 명령 12). Level 3은 3.1/3.2를 나누지 않습니다.

**시험 기준**
- 스위치 OFF, BMS Minor → 명령 없음
- 스위치 ON, BMS Minor, 충전 컨택터 닫힘 → BMS 40014 = 0 요청 1회. 2초 안에 30026 b0 = 0 → 성공, 더 보내지 않음
- 인버터 중고장인데 이미 Load On Bypass = 1, 인버터도 꺼짐 → 명령 없이 성공 (인버터가 켜져 있으면 H105) (3초 계속 그대로면)
- BMS Major, BBC 켜짐, 충전·방전 컨택터 닫힘 → H107만. 컨택터 열기는 BBC Mode = 0 (정지 확인 3초 규칙 포함) 뒤에 BMS 40014·40015 = 0을 한 번에 요청 1회 (40013은 쓰지 않음, 충전만 열기·전부 열기는 따로 없음). 컨택터 확인 신호가 둘 다 열림이 되면 성공
- BMS Major, H107이 10초 넘게 안 먹혀 오류가 켜짐 → 그때부터 충전·방전 컨택터 열기도 보냄 (BBC 정지 오류가 뒤 동작을 막지 않는 기존 규칙)
- BMS Major와 BMS Minor가 같이 → BBC 정지 전에는 충전만 열기도 보내지 않음. BBC 정지 뒤 40014·40015 = 0 한 번만
- 지락(RCD) 1·2단계, BBC 중고장 → H107만, 컨택터 열기 없음
- BMS Major, BBC Mode가 계속 1 → H107을 2초마다 계속 보냄. 10초 뒤 오류 표시, 그 뒤에도 계속. BBC Mode = 0이 되면 성공, 오류 꺼짐, 더 보내지 않음
- 화재 → H105, H107, H103을 기다리지 않고 연달아 (H109 없음), BMS 컨택터 전부 열기 1회 (충전만 열기는 따로 없음)
- 성공 뒤 사람이 BBC를 다시 켜도 원인이 그대로면 다시 끄지 않음. 원인이 사라졌다가 다시 생기면 다시 함
- ESD, 인버터·BBC·정류부 모두 켜짐 → BMS 40012 1회. UPS 명령(H126 포함) 없음. H105·H107·H103·H109·컨택터 열기 없음
- ESD와 화재가 함께 → 40012만 (H126·H109·H105·H107·H103·컨택터 열기 없음)
- ESD, BMS System Lock이 안 켜짐 → 40012를 2초마다 계속, 10초 뒤 오류. System Lock = 1 → 성공
- 기록: BMS Major, BBC Mode 1 → "BBC 정지(H107) 명령 보냄" 1번 (다시 보내도 더 안 남김). 10초 넘으면 대응 오류 알람. BBC Mode = 0 → "완료" 1번, 오류 알람 해소
- 기록: 이미 Load On Bypass = 1 → 명령 기록 없이 "바이패스 절체(H109) 완료 (이미 그 상태였음)"
- ESD, UPS가 이미 비상정지(I50 b0 = 1) → UPS에는 아무것도 보내지 않음 (BMS 40012만)
- ESD, 드라이버가 바쁨 → 횟수 0 유지, 받으면 그때 1회. ESD가 아니어도 같음
- 인버터 중고장, 인버터 켜짐, 바이패스 아직 → H109만 (H105 없음). 바이패스 확인 → H105. 인버터 꺼짐 → 완료 (바이패스·인버터 정지 둘 다 됨)
- 인버터 중고장, 바이패스가 끝내 확인 안 됨 → 10초 뒤 바이패스 오류, H105는 보내지 않음
- 화재와 인버터 중고장이 함께 → H109 없음, H105 → H107 → H103
- 바이패스 이상(Warning1 b16) + 인버터 중고장, 인버터 켜짐 → H109·H105 없음, BypassBlocked = 1. 바이패스 이상 해소 → H109 → 확인 → H105, BypassBlocked = 0
- 바이패스 이상 + 이미 Load On Bypass → BypassBlocked = 0 (해당 없음)
- 바이패스 이상 + ESD → BypassBlocked = 0 (ESD는 원래 절체 안 함)
- MBS C/B Fail (I50 b7, Fault2 b14)만 → 단계 0, 대응 원인 b13, H109 → 바이패스 확인 → H105
- 입력 상회전 (I44 b7, Fault1 b7)만 → 단계 3, 대응 원인에 b4 없음 → 명령 없음. Pre Magnet Fail (I45 b9, Fault1 b18)도 같음
- 출력 과전류 R (I47 b8, Fault2 b0) → 바로 대응 원인 b5 (H109). 출력 과전류 Trip R (I47 b11, Fault2 b3) → 바로 b5
- 배터리 과전류 (I46 b4, Fault1 b23) → 바로 대응 원인 b8 (H107). 배터리 종지전압 정지 (Fault1 b22) → 바로 b8
- 인버터 정지 완료 뒤 사람이 인버터를 다시 켬, 원인 그대로 → 다시 끄지 않음. 원인이 사라졌다가 다시 생기면 다시 함. 스위치를 끄면 해제
- 출력 중고장 대응 원인 b5 → H109
- (대응 원인 b10을 직접 넣어) BMS Level 3, 인버터·BBC·정류부 켜짐, 바이패스 아직 → H109만 (H105 없음), BMS 전부 열기 필요. 바이패스 확인 → H105
- BMS Major, 원인이 생길 때 BBC Mode = 0 (켜기 명령이 아직 안 보임) → 바로 성공으로 보지 않고 명령도 없음. 3초 안에 BBC Mode = 1 → H107. 3초 계속 0 → 명령 없이 성공
- 인버터 중고장, 이미 Load On Bypass = 1, 인버터 켜짐 → 바이패스 3초 확인을 기다리지 않고 H105
- 쓰기 차례: 사고 대응 명령과 UPS 설정 쓰기(또는 BMS 일반 명령)가 같이 쓰기 칸을 기다리면 사고 대응이 먼저 나감 (시험 PLC·모드심 확인)

## 4-2. 이중화

PMS 제어기 2대(수집장치, 3차년도 구입)를 **프라이머리·세컨더리**로 씁니다. 평소에는 프라이머리가 동작하고(코어 상태 Active), 세컨더리는 대기합니다(Standby). 프라이머리가 죽으면 세컨더리가 넘겨받아 동작하고, 프라이머리가 돌아오면 다시 넘겨줍니다(코어 Handover). 아래 '동작 중인 쪽' = 지금 Active인 PLC입니다. 코어 이중화(`10_Core/90_Redundancy`, `PRG_Redundancy`)를 씁니다. **이중화 장비가 연결되어 `GVL_SITE.RED_SET.bUse = TRUE`**이고, Net ID는 프라이머리 10.1.177.153.1.1, 세컨더리 5.49.245.140.1.1입니다 (사용자 확인 2026-12-16, v2.109). 역할은 PLC 자신의 AMS Net ID로 정하므로 P·S에 같은 프로그램을 올립니다.

### RED-01 설정 동기화 — 잠정

- 동작 중인 쪽이 운영 설정을 매 스캔 EAP 변수 하나(`ST_RedSyncCfg`)로 보내고, 대기 중인 쪽은 상대가 동작 중이고 통신이 정상일 때 **다른 값만** 덮어씁니다 (코어 `FB_RedSync`).
- **UPS 항목:** UPS 설정 보관값(`g_astUpsDesired`: EMS 설정 칸, 온도보상·간헐충전 켜짐)과 사고 대응 스위치(`g_bUpsSafetyRespEnable`). 형식 번호(`nProtoVer`, 지금 6. 다르면 받은 값·된 동작 기억을 쓰지 않고 5초 뒤 "동기화 값 못 받음" 알람, 프라이머리는 복귀하지 않음. 사이트 비상정지·정지 기억(STD P11 FR-08)은 PCS가 없어 동기화하지 않음)가 다르면(두 PLC 프로그램이 다르면) 받은 값을 낡은 것으로 보고 쓰지 않습니다.
- 받은 값으로 설정을 바꾸면 바로 PERSISTENT 저장을 요청합니다 (CF-UPS-02와 같은 '바로 저장').
- BMS 랙 선택표(`g_awBmsRackMask`)는 동기화하지 않습니다. 랙 명령은 BMS의 실제 랙 컨택터 상태(Input 30027)를 바탕으로 쓰기 때문입니다 (WR-BAT-01).
- 모듈 설정 묶음(`g_stModuleSet`)은 코어 규칙대로 동기화하지 않습니다 (HMI가 두 PLC에 씀).
- **사고 대응 '된 동작' 기억 (사용자 결정):** 동작 중인 쪽이 UPS마다 된 동작 비트(`FB_UpsSafetyResponse.q_wDone`: b0 충전 컨택터 열기, b1 BMS 컨택터 전부 열기, b2 바이패스 절체, b3 BBC 정지, b4 정류부 정지, b5 인버터 정지, b6 UPS 원격 비상정지 H126 (v2.99부터 사고 대응에서 안 보내 켜지지 않음), b7 BMS 비상정지 40012 (ESD), b8 충전·방전 컨택터 열기 (BMS Major, v2.100). 9개(16#01FF) 모두 넘기고 이어받음)를 함께 보냅니다. 대기 중인 쪽은 상대가 동작 중이고 통신이 정상일 때 받은 값을 기억해 둡니다 (설정이 아니므로 저장·동기화 횟수에 넣지 않음).
  - 이 PLC가 동작 중이 되는 순간(절체·복귀) 기억한 비트를 이어받습니다. 그 동작의 원인이 새로 읽은 값으로 다시 잡히면 '됨'으로 두고 명령을 보내지 않습니다. 인버터 정지(b5)를 이어받으면 바이패스 확인을 기다리지 않습니다. 충전·방전 컨택터 열기(b8)를 이어받으면 BBC 정지 확인을 기다리지 않습니다.
  - 이어받은 비트는 장비 쓰기가 허가되고 UPS를 읽기 시작한 뒤 3초 동안 원인이 안 잡히면 버립니다. 어떤 경우든 동작 중이 된 뒤 30초가 지나면 버립니다 (옛 기억이 나중에 새 고장을 막지 않게).
  - 판정 값(SQ-01)은 넘기지 않습니다.
- **크기 고정:** 동기화 변수는 **512 B로 고정**하고 끝에 남는 자리(`abSpare`, 지금 8 B. STD의 크기 점검 RED_SYNC_BYTES_MAX는 이 현장에 없으니 칸을 바꾸면 빌드 결과 tmc에서 512 B인지 사람이 확인)를 둡니다. 칸이 늘어도 512 B 안이면 XAE EAP 변수를 다시 바꾸지 않습니다. XAE의 RedSyncCfg(Publisher·Subscriber)는 `ARRAY [0..511] OF BYTE`이고, 두 PLC에 같은 프로그램을 올립니다.

**시험 기준 (시험 PLC 2대 필요):** 프라이머리(동작 중) 보관값 H50 = 120, 세컨더리(대기) = 100 → 세컨더리 120으로 바뀌고 동기화 횟수 +1, 바로 저장 요청 / 같은 값 → 덮어쓰지 않음 / 프라이머리 스위치 FALSE → 세컨더리도 FALSE / 상대 형식 번호가 다름(옛 프로그램) → 받은 값 낡음, 덮어쓰지 않음

**시험 기준 (된 동작 이어받기)**
- 프라이머리: 인버터 중고장(원인 b6) → 바이패스 절체 됨 → 사람이 인버터로 되돌림(원인 그대로). 프라이머리 정지 → 세컨더리가 넘겨받음 → 바이패스 절체 명령을 보내지 않음 (q_wDone b2 = 1)
- 이어받은 비트가 있어도 넘겨받은 뒤 원인이 없음(3초) → 버림. 그 뒤 원인이 생기면 → 명령을 보냄
- 이어받을 기억이 없음(상대가 아무것도 안 함) → 지금처럼 원인대로 명령

### RED-02 대기 중인 쪽 장비 읽기 — 확정 (사용자 결정)

- **두 PLC 모두 장비를 읽습니다. 장비에 쓰는 것은 동작 중(Active)인 쪽만입니다.** PMS_STD 코어의 기본 방식입니다. 대기 중인 쪽도 늘 최신 값을 갖고 있어 절체 순간 통신 공백이 없습니다.
- 대상: UPS, BMS, IMD, 온습도계 2종, 원격 I/O, 지락계전기, ASD-57 전부. RS-485(RTU) 장비는 지금 ASD-57 연기감지기·지락계전기(EL6022)를 읽습니다(`i_bEnable` TRUE, v2.111 코드 그대로). 두 PLC가 같은 RS-485 줄을 읽으면 마스터가 둘이 되므로, 줄을 PLC마다 따로 둘지 Active만 읽게 할지 정해야 합니다 (O-29).
- 쓰기 막기: UPS·BMS 드라이버의 쓰기 허가, UPS 설정·명령·사고 대응은 모두 쓰기 허가(PMS 설정 점검 정상 AND `g_bRedWrite` AND `DEVICE_WRITE` AND UPS 설정 점검 정상, UPS·BMS 쓰기는 `UPS_CONTROL_ENABLED`도)에 묶여 있습니다. `g_bRedWrite`는 Active가 된 뒤 쓰기 대기(1초)가 지나야 켜집니다.
- 대기 PLC도 EMS 명령·설정을 받으므로, 쓰지 않고 CmdNotSent·BatCmdNotSent·CfgNotApplied(이유 "대기 PLC")로 남깁니다. 설정값은 동기화로 맞춥니다 (이 기록을 줄일지는 RED-04).
- **대기 중에도 사고·고장 판정(SQ-01)을 합니다.** 표시·기록만 하고 명령은 쓰기 막기로 나가지 않습니다. 넘겨받으면 이미 읽던 값으로 바로 대응하고, 상대가 이미 한 동작은 RED-01 기억으로 다시 보내지 않습니다.
- **대기 중에도 장비 통신장애 알람**(PmsUps CommLost, 보호 규칙 4 'BMS 통신 끊김')을 띄웁니다. 자기 접속이 끊긴 것이기 때문입니다.
- 장비는 같은 포트에 Modbus TCP 접속 2개를 동시에 받습니다 (사용자 확인 2026-12-16, v2.101: UPS·BMS 모두 다중 접속 가능, 옛 O-20). 시뮬레이터도 받습니다.

**시험 기준:** bUse = TRUE, 대기 중 → 설치된 장비 i_bEnable = 선언값 그대로(읽음), UPS·BMS 쓰기 없음 / 대기 중 인버터 고장 → 3단계 판정·표시, 명령 없음 / 넘겨받음 → 쓰기 대기 1초 뒤 대응 명령 (상대가 이미 한 동작은 보내지 않음) / 대기 중 UPS 통신 끊김 → CommLost 알람

### RED-03 상대 감시·절체 — 확정 (코어)

- 두 길로 봅니다: 네트워크 하트비트(EAP)와 하드와이어 접점(EL1004 DI·EL2004 DO, ch1 살아 있음, ch2 동작 중). 두 PLC 배선은 서로 엇갈립니다 (A EL2004 ch1·2 → B EL1004 ch1·2, 반대도).
- **접점은 신호 두 개(살아 있음, Active)만 나릅니다. 설정 값은 접점으로 보낼 수 없고 네트워크(EAP, RED-01)로 보냅니다.**
- 두 길이 모두 끊기면 대기 중인 쪽(평소 세컨더리)이 동작합니다. 둘 다 동작 중으로 보이면 세컨더리가 물러납니다 (프라이머리 우선). 장비가 오면 XAE에서 EtherCAT 단자를 스캔하고 링크합니다.

- **역할 못 정함 알람:** 이중화를 쓰는데(`RED_SET.bUse`) 역할이 10초 넘게 Reading이면 설정 점검(`FB_ConfigCheck`, PlcTask)이 설정 오류 메시지 "설정 오류: RED_SET: 10초 넘게 역할을 못 정함 (Net ID 읽기·RedundancyTask)"와 알람 "설정 오류로 장비 제어 중지 (1건)"을 띄우고 이벤트 로그에 남깁니다. Reading 동안에는 MQTT가 접속하지 않고(ClientId의 -P/-S를 못 정함) 장비에 쓰지도 않으므로, 원인(Net ID 읽기 `PRG_Redundancy.fbGetNetId` 오류, RedundancyTask 정지)을 바로 알 수 있게 합니다. RedundancyTask가 멈춰도 알람이 나오도록 PlcTask에서 봅니다.

**시험 기준:** bUse = TRUE, 역할 Reading 9초 → 알람 없음 / 10초 넘음 → 설정 오류 1건 / 역할이 Primary가 되면 바로 없어짐 / bUse = FALSE → 알람 없음

### RED-04 대기 중 동작 점검 — 예정

- 대기 중인 쪽에서 UPS 설정 다시 쓰기(CF-UPS-03), UPS·BAT 명령, 사고 대응(SQ-05)이 쓰기 막힘 때문에 실패·거부·알람으로 세지지 않는지, 절체 직후 새로 동작하는 쪽이 이어서 하는지 확인합니다.

### RED-05 접점·MQTT — 예정

- 연기 접점(TS-60)과 나중에 넣을 Minor·Major·ESD 접점은 두 PLC에 모두 배선합니다.
- 두 PLC 모두 EMS 명령을 구독합니다. 버전 2에는 SequenceNumber가 없으므로, 절체 직후 중복 명령을 방지할 별도 정책은 아직 정하지 않았습니다.

## 5. 시험 환경

| 항목 | 내용 |
|---|---|
| 시험 묶음 (TcUnit) | `tests\` 아래 ReadMapping(보고 매핑), Command(UPS·BAT 명령), ConfigRecover(설정 복구), Safety(사고·고장 단계·대응·기록), AuxDevice(보조 장비). 입력은 맵 원시값을 직접 넣어 결과 확인 |
| 사고·고장 시뮬레이터 | `tests\UPS Simulator\safety_stage_gui.py`: UPS(포트 2323)·BMS(1502) 가짜 장비. 단계별 고장 비트 넣기, PMS 명령을 받아 상태 바꾸기, 기대 동작과 비교, BMS 악화 자동(2단계 Minor → 3단계 Major → BMS System Lock, 7초씩. v2.118부터 System Lock으로는 3단계 그대로) |
| 시험 EMS 화면 | `tests\mqtt\ems_test` (http://127.0.0.1:8080): MQTT로 받은 ups·bat·rack·module 보기, EMS 방식 단계 계산, UPS 설정·UPS 명령·BAT 명령 보내기 |
| 검증 | Claude: 정적 검사·연결 검사·시험 손 추적. 사람: XAE 사본 빌드·시험 빌드·로컬 런타임·시험 PLC 실행 (사용자 결정 2026-11-27, 저장소 CLAUDE.md. v2.121: 옛 문장과 없는 경로 `명세작업\검증기준.md` 고침) |

## 5-1. 앞으로 추가할 장치 읽기 — 예정

출처: LiB-UPS 통합안전관리시스템 보도참고자료(2026-11-05, 대건소프트). 이 자료는 과제의 **최대 범위**를 보여 주는 것이고, 지금 원칙(P-01~P-03)은 그대로 둡니다. 우선 **장비 읽기만** 추가합니다.

| ID | 장치 | 연결 | 쓰임 | 필요한 것 |
|---|---|---|---|---|
| DV-10 | 온습도계 | Modbus TCP (ITGuard IE-SX, 지금 연결) / Modbus RTU EL6022 (오토닉스 THD, 꺼짐) (v2.119) | 배터리실 온습도 → CF-PRT-01 습도 항목의 측정원 | 장비 맵 |
| DV-11 | IMD (절연 감시) | Modbus TCP | 절연·지락 → SQ-01 지락 조건 보강 | 장비 맵 |
| DV-12 | Off-gas 감지기 | 미정 | SQ-01 4단계 Off-gas 조건 | 장비 맵 |
| DV-13 | 화재감지기 | 접점 | 화재 접점 (단계에 넣을지는 붙일 때 SQ-01을 고쳐 정함) | 입력 점 |
| DV-14 | 연기감지기 | RS-485 | 연기 알람 (보호 칸 알람만, 단계 아님. EMS가 fire_detector로 판단, SQ-05 '보호 칸 구성') | 장비 맵 |
| DV-15 | Minor·Major·ESD 접점 | 접점 입력 | BMS Minor·Major·ESD를 PMS가 직접 받음 (지금은 UPS 맵으로만 읽음: Minor·Major는 STATUS2 I51, ESD는 STATUS1 I50 b0, v2.123) | 입력 점 |
| DV-16 | 공조기 (공조·냉방) | 미정 | 운전 상태·설정 온도·실내 온도·고장 읽기. 배터리실 온도 관리 상태 확인 | 장비 맵 |

**선행 구현:** 맵이 없어 Helios에서 쓰던 기종으로 읽기 드라이버를 먼저 넣었다. 모두 보조 장비(`I_AuxDevice`, `GVL_SITE.g_aipAux`)다. 지금 켬(`i_bEnable` TRUE): IE-SX·지락검출계전기·ASD-57 (벡호프 DI는 단자라 항상). 끔: 오토닉스 THD(기종 미정), LS IMD1000(게이트웨이 IP 모름), ACURA3700(IP 모름). 실제 기종이 정해지면 드라이버를 바꾸거나 주소만 고친다.

| ID | 드라이버 | Helios 기반 | 점 | 남은 것 |
|---|---|---|---|---|
| DV-10 | `FB_AutonicsThd` (오토닉스 THD) | `FB_ThdAutonics_Chain` | AI 2n-1 온도, 2n 습도, DI n 센서 통신 이상 | 기종 확정, EL6022 채널 I/O 연결 |
| DV-10 | `FB_ItGuardIeSx` (ITGuard IE-SX, TCP) | MESSIS `FB_IE_SX` | AI 1 온도, 2 습도 (IR 1·2 ×0.01), DI 1 프로브 값 이상(32767). 보고 토픽 `temperature_sensor` | location 확정 |
| DV-11 | `FB_LsImd1000` (LS IMD1000, RS485-TCP 게이트웨이) | MESSIS `FB_LsIMD1000` + LS 맵 | AI 1 절연저항, 2·3 경보 설정값. DI 1 경고, 2 절연 경보(Ins. Alarm), 3 시험 중, 4 사전경고, 5 기기 고장, 6 계통·7 PE 연결 이상. EMS 보고는 RD-IMD-01 | 게이트웨이 IP·국번, 32비트 워드 순서, 경보 릴레이를 DI로도 받을지 |
| DV-13·14 | `FB_RootechAcuraIo` (루텍 ACURA3700 원격 I/O) | `FB_ACURA3700` | DI 1..8 접점, AI 1..6 | IP, 감지기 결선(Helios는 DI로 화재(열)·연기·가스). 연기감지기가 RS-485 장비면 별도 드라이버 |
| DV-12 | 없음 | 없음 (Helios에도 Off-gas 장비 드라이버 없음, 가스는 접점만) | | 장비 맵 |
| DV-17 | `FB_WoonyoungGfr` (운영 WYGF-D08/12/16NC 지락검출계전기, RTU EL6022) | 없음 (신규, 맵 `프로토콜 맵 v4\지락검출 계전기.pdf`) | AI n 회로 n 누설전류 A, DI n 회로 n 지락, DI 17 시험 모드. **AC 회로만** (ZCT 방식, 배터리 DC 전로 지락은 IMD) | 감시할 AC 회로·회로 수. **현장 시험:** 통신·IR 0 상태(278, 시험 모드 b8)는 확인, Circuit Test 때 IR 1 지락 비트는 0 (실제 누설 시험 또는 제조사 확인 필요). 보고 `보고\2026-11-10_v2.6.md` |
| DV-18 | 드라이버 없음: `FB_AuxIo` `g_fbIo1` (벡호프 EL1xxx DI) + `FB_RuleBit` `g_fbSmoke1` | 매뉴얼 `프로토콜 맵 v4\TS-60_매뉴얼.pdf` (가스디엔에이 TS-60, 통신 없음, 릴레이 A접점 2개) | DI 1 = 연기 접점 (흰 NO·초록 COM, 경보 때 닫힘). 결선: 빨강 +24V, 검정 GND, 노랑·파랑 온도 접점(안 씀). 보호 칸 6: 조치 None = **알람만** (PMS 사고·고장 단계에 넣지 않음, EMS가 fire_detector로 판단, SQ-05 '보호 칸 구성') | XAE에서 `g_fbIo1._abDi[1]`을 DI 단자 채널에 링크. 연기 시험(시험 스프레이)으로 DI·알람 확인. 온도 경보 설정 DIP (매뉴얼 출하값 50℃/65℃ 서로 다름) |
| DV-19 | `FB_GasdnaAsd57` (가스디엔에이 ASD-57, RTU EL6022) | 없음 (신규, 맵 `프로토콜 맵 v4\ASD-5x(모드 버스 프로토콜)_ver1.1(22_0922).pdf`, 결선 `ASD-57_매뉴얼.pdf`) | FC3 HR 0~8. AI 1 연기1 %, 2 연기2, 3 온도 ℃. DI 1 연기 알람, 2 온도 알람 (HR 3: 1 연기, 2 온도). 설정(알람값·딜레이·국번)은 읽기만. 연기 알람은 보호 칸 7(`g_fbSmoke2`, 알람만). 결선: 빨강 +24V, 검정 0V, 초록 FG, 흰 TX+, 파랑 TX-, 주황·갈색·노랑 릴레이(안 씀) | EL6022 채널 9600·8N1·half duplex (지락계전기 19200과 다른 채널). PC 프로그램으로 HR 읽힘 확인 (온도 25.2 ℃, 연기 시험 때 HR 3 = 1). PLC에서도 HR 0~8 읽힘 확인. 보고 `보고\2026-11-10_v2.8.md` |

- 보호 판정은 연기 감지 2개(`FB_RuleBit`, 보호 칸 6·7, 알람만)만 등록했고, 아날로그 판정(`FB_RuleValue`)은 아직 하지 않았다. 등록 예는 `GVL_SITE` "보조 장비·규칙 예" 주석에 있다. 등록하면 `RULE_COUNT`와 `GVL_PERSIST.g_astRuleCfg`(PERSISTENT) 크기가 바뀐다.
- EMS 보고(MQTT)는 인터페이스를 정한 뒤 한다. IMD는 넣었음 (RD-IMD-01).

**최대 범위 (지금은 하지 않음):** 연동 설비(공조·냉방·소화) **제어**(공조기는 읽기만 DV-16), AI 이상탐지 결과를 단계 판정 입력으로 받기, 열화상 카메라(AI 서버 쪽).

**자료와 다른 점:** 자료에는 배터리 세트당 10랙으로 되어 있으나, 이 현장은 8랙입니다 (DV-03, BAT 질의 답변).

## 5-2. 2026년(3차년도) 과제 요구 — 연구개발계획서에서 옮김

출처: 연구개발계획서(3세부, 대건소프트 3차년도 개발 목표·내용·성능지표). PMS(PLC)에서 할 것만 요구사항으로 두고, 서버 쪽 일은 아래 표에 적어 둡니다.

| ID | 상태 | 요구사항 | 근거 (계획서) |
|---|---|---|---|
| PF-01 | 예정 | **데이터 갱신 ≤ 1초**: UPS·BMS 값이 바뀌고 EMS(MQTT)에 반영되기까지 1초 이하 | 성능지표 14 (3차년도 ≤ 1 s, 공인 시험성적서) |
| PF-02 | 예정 | **데이터 취득 ≤ 1초**: 장비 읽기 주기 1초 이하. 랙 상세처럼 나눠 읽는 데이터도 포함해 확인 | 성능지표 15 |
| PF-03 | 예정 | **데이터 취득률 ≥ 99.8 %**: 읽기 성공 횟수와 실패 횟수를 세어 취득률을 계산·보고 | 성능지표 16 |
| PF-04 | 예정 | 통합안전관리 프로그램 신뢰도 ≥ 90 % (다음 해 ≥ 95 %) | 성능지표 17 (연차 칸 확인 필요) |
| TM-01 | 예정 | **시간 동기화**: PLC 시계를 GPS(또는 NTP) 기준에 맞추고, MQTT 헤더 TimeStamp가 그 시계를 따름 | 데이터 처리 모듈 "GPS 시간동기화 장치로 시간 동기화" |
| SQ-04 | 예정 | **동작 시퀀스 정의·편집**: 단계 판정 조건과 단계별 동작을 사용자 설정으로 바꿀 수 있게 함. PLC(고정 판정)와 서버(REST 사고 판단·편집) 중 어디서 할지 정해야 함 | 동작 시퀀스 개발 "사용자 설정 입력에 따른 알고리즘 편집", "시퀀스 수정·편집" |
| TS-01 | 예정 | **재현성 시험 — 가상 데이터 입력**: CSV 등 정상·비정상·비상 UPS·BMS 가상 데이터를 PMS에 넣어 실제 장비 없이 운전·판정을 재현 | 재현성 시험 "CSV 가상 데이터 입력·운영 모듈" |
| TS-02 | 예정 | **시퀀스 단위·연계 시험**: 결함 유형·심각도별 시퀀스 단위 시험과 영역 간 연계 시험 (TcUnit 32개가 출발점) | 재현성 시험 "유효성 검증" |
| DP-01 | 예정 | **실증 설치**: 제주글로벌연구센터 사고 모의 시뮬레이터와 연계해 설치·시운전, 과제 종료까지 운영 | 실증설비 구축방안 (3차년도) |

**대건소프트 서버 쪽 일 (PMS 범위 밖, 참고)**

| 과제 | 내용 |
|---|---|
| 데이터 처리 모듈 | 전처리(누락 보완·이상치 제거·형식 변환), 실시간 스트림, 고장·이벤트·통계 배치, 정형·비정형 이상 감지, 초·분 단위와 이벤트 저장 |
| 메모리 기반 DB·DB 인터페이스 | MongoDB capped / time-series collection, 샤딩, RAID, 인덱싱·쿼리 최적화, RESTful API |
| 사고 판단 인터페이스 | REST API 기반 정상·비정상·비상 사고 판단 인터페이스 (SQ-04와 나눌 범위 확인) |

## 6. 범위 밖

- **PCS·계량기·운전 모드 (사용자 결정):** 이 현장에는 PCS가 들어가지 않습니다. ESS 공통 코어의 PCS(Plaspo)·계량기는 등록하지 않아 통신하지 않고, 제어 모드 칸 7개(`GVL_PARAM.CTRL_MODE_COUNT`)에 아무것도 등록하지 않아 HMI에서 골라도 거절됩니다(BadSlot). 코드(FB와 설정)는 지우지 않고 남겨 둡니다.
- 실제 장비 통신 타이밍과 연결 확인 (현장 확인)
- EMS 화면과 백엔드

## 7. 미결 사항

| 번호 | 내용 | 관련 요구사항 | 기다리는 답 |
|---|---|---|---|
| O-02 | 랙 상세에서 Lock 1·2만 표기하는지 | RD-BAT-01 | BAT Q5 |
| O-03 | Status b8~b10 추가 여부 | RD-UPS-01 | 차장님 / UPS Q5 |
| O-04 | BAT 명령 레지스터 연결 → **답변:** System Contactor(40013)가 랙 DC 컨택터 전체를 동작. 충전·방전 컨택터(40014·40015)는 평소 동시 투입, 충전 차단 때만 충전 컨택터 개방. 랙 개별·일괄 제어 모두 구현 권장. BMS 시각 동기화(HR 40005~40007) 1시간 또는 하루 1회 권장. Lock 2 b10~15 의미는 답변 받음(RD-BAT-01, v2.120). **투입 3개·시각 동기화 코드 반영** | WR-BAT-01 | EMS 명령 비트 협의(랙 개별·일괄) |
| O-05 | 재시작 후 설정값을 다시 써야 하는지 (v2.102: PMS가 보관값을 다시 써서 코드에서 보장, 답은 참고용) | CF-UPS-03 | UPS Q1 |
| O-06 | Auto ON(H112)이 복전 후 자동 재기동인지, 시운전 때 켜 두면 되는지 → **일부 확인 (UPS 보드 시험):** Auto ON(명령 13)을 보내면 정류부·BBC·인버터가 한 번에 기동한다. 복전 후 자동 재기동 여부는 아직 모름 | SQ-02 | 세방전기 (3차 Q9) |
| O-07 | PMS 제어기 전원이 UPS 출력에서 나오는지 | SQ-03 | 현장 배선 |
| O-09 | **일부 해결 (세방 회신):** 배터리 DC 전로 지락 1·2단계 = RCD 1·2단계 (I51 b12·b13). DC Link 단락은 전용 비트 없음 → 따로 판정 안 하고 비트별 단계로 대응. 남은 것: DC 전로 단락 신호 위치 (2026-12-09 새 맵 V2 261202에도 없음을 확인, EMS에 질문 보냄 — 시퀀스 비교_수정.md), MBS C/B Fail은 단계 없음·대응만으로 정함(SQ-05, v2.123). DC Link 단락은 더 묻지 않음 | SQ-01 | EMS / 세방전기 / 사용자 |
| O-11 | UPS 설정 레지스터 스케일: 맵 기본값(H10 100 "0.1A", H58 504 "0.1V", H62 2.22 등)이 원시값인지 공학값인지 → **일부 확인 (UPS 보드):** 맵 기본값은 공학값이고 레지스터는 ×10 (H1 3800 = 380.0 V, H58 5100 = 510.0 V). H62는 222 = 2.22 V라 **0.01 V로 확정 (사용자 결정)** (맵 표기 0.1V와 다름). H50·H52·H53은 맵 "0.1A"인데 보드 화면은 "kW"로 표시 | CF-UPS-01·03 | 세방전기 (3차 Q10, H50 단위) |
| O-13 | EMS가 command/ups 레코드의 DeviceIndex를 1~`UPS_COUNT`(지금 1)로 보내는지 (config/ups와 같다고 가정, 옛 '1~3' 표기 고침 v2.120) | WR-UPS-01 | EMS 협의 |
| O-14 | 간헐충전 SOC 기준(H57 = 2)일 때 H58·H59 SOC 단위 (1 % 또는 0.1 %). 맵 설명은 "SOC : 70 %". 보드 화면에서 SOC로 바꿔 읽어 확인 예정. 지금 기본 1 % (`UPS_CFG_SOC_SCALE`) | CF-UPS-01 | UPS 보드 확인 / 세방전기 |
| O-08 | UPS가 BMS를 차단한 결과(컨택터 실제 상태)를 확인할 항목이 있는지 | SQ-01 | 이솔루션 (다시 물을지 결정 필요) |
| O-16 | 배터리 eventMap 확인 → **일부 정함**: 사용자 v1 파일에서 System Alarm = 경고, Module Status·Error Code·Self Test 다시 넣음. 이솔루션 최종 확인은 남음 | RD-BAT-01·02 | 이솔루션 (Q3 Lock 2 b10~15·Q4 Fire b15 답변 받음) |
| O-21 | PMS 센서 사고(화재·감전·수해/침수)에서 **H126 원격 비상정지**를 보낼 조건: 어떤 센서(접점·I/O), 단계, 다른 대응(BMS 컨택터 열기 등)과 순서, 복귀 방법. ESD(b12)는 정함: BMS 40012만, H126은 안 보냄 (SQ-05, 세방 회신 Q2) | SQ-01, SQ-05 | 센서 목록·판단 기준 (사용자) |
| O-22 | **BMS Level 3 비트 (UPS 맵 추가 대기):** 사용자 결정 2026-12-17(v2.118): PMS는 BMS System Lock으로 Level 3를 판정하지 않고 사고·고장 판정·대응은 UPS 맵만 봄. 세방 UPS 맵에 BMS Level 3 비트가 추가되면 그 비트로 5단계 판정·대응(SQ-01·SQ-05 원인 b10). 그때까지 b10은 늘 0이라 BMS Level 3 대응(바이패스 절체 → 인버터 정지, BBC·정류부 정지, BMS 컨택터 전부 열기)은 나가지 않음. (옛 내용: System Lock = Level 3인지, ESD 비상정지로 켜진 Lock이 Level 3로 남는 문제 → 이 결정으로 없어짐) | SQ-01, SQ-05 | 세방전기 (UPS 맵 추가) |
| O-23 | **BMS 쓰기 순서:** 지금은 EMS 일괄 닫기·열기 2단계 > 사고 대응 > 1~10 > 11·12 (WR-BAT-01). 사고 대응이 컨택터를 열려는 순간 EMS 일괄 닫기 2단계(40014·40015 = 1)가 먼저 나갈 수 있음. 사고 대응을 2단계보다 앞에 둘지. 답이 오기 전에는 지금 순서 유지 (2026-12-16 PRD 검토) | WR-BAT-01, SQ-05 | 사용자 |
| O-24 | **입력 정전 때 대응:** 입력 정전(I44 b6)은 원인 b4(입력·정류부 중고장)라 3단계 알림과 함께 정류부 정지(H103) + 충전 컨택터 열기(40014 = 0)도 나감. 복전 뒤 컨택터는 사람이 닫음(SQ-05 복귀는 사람). 정전 때 알림·기록만 할지, 지금처럼 대응할지. UPS auto boot가 PMS가 끈 정류부를 다시 켜는지도 확인 필요. 답이 오기 전에는 지금 동작 유지 (2026-12-16 PRD 검토) | SQ-02, SQ-05 | 사용자, 세방전기 |
| O-25 | **보고 운전 모드(101·102)와 이중화:** OperationMode는 쓰기 허가가 있어야 바뀌고 동기화 항목(RED-01)이 아님. 대기 PLC는 받지 못하므로 절체하면 새 동작 PLC는 시작 기본값 1(자동)로 보고함. 동기화에 넣을지(형식 번호가 바뀜). 답이 오기 전에는 지금 동작 유지 (2026-12-16 PRD 검토) | WR-UPS-01, RED-01 | 사용자 |
| O-29 | **RS-485 장비와 이중화:** ASD-57·지락계전기(RTU, EL6022)를 두 PLC가 모두 읽음. 같은 줄이면 마스터가 둘. 현장 결선(PLC마다 따로인지)과 방법(따로 배선 / Active만 읽기)을 정해야 함 (2026-12-16 PRD 검토) | RED-02, DV-17, DV-19 | 사용자 |
| O-32 | **화재감지기·온습도 보고 빠짐:** 코어 11-26 합치기(f1ac14a)에서 MAIN의 fire_detector·temperature_sensor 매핑이 빠져, fire_detector Status 늘 1, temperature_sensor 빈 값. 합치기 전 코드로 되살릴지 (2026-12-16 PRD 검토) | RD-FIRE-01, RD-TMP-01 | 사용자 |
| O-33 | **config/bat SOC 한계 저장:** 명세는 '메모리만, 재시작하면 0, 저장하지 않음'이었으나 코드는 PERSISTENT `g_stModuleSet.stSocLimit`에 써서 재시작해도 남고, 처음 기본값은 5·95 %. 코드대로 둘지(저장), 메모리만으로 바꿀지 (2026-12-16 기능목록 대조) | RD-MQTT-01, CF-UPS-02 | 사용자 |
| O-34 | **설정 쓰기 중 통신 끊김 (코드 ≠ 명세, 2026-12-17 점검):** CF-UPS-03은 '쓰기 요청을 기다리는 중 데이터가 무효가 되면 쓰지 않고 실패로 세지 않고 기다림'. 지금 코드(`FB_SebangUps.A_Config`)는 20단계(쓰기 칸에 넣기 전)에서만 무효를 보고 10단계로 돌아감. 쓰기 칸에 넣은 뒤(25 응답 기다림·30 되읽기)에 끊기면 무효를 보지 않아 10초 뒤 '시간 초과: 못 보냄' 또는 'UPS가 받지 않음'으로 실패(900)하고 CfgNotApplied를 남김. 코드를 명세대로 고칠지(25·30에서도 무효면 10단계로), 명세를 코드대로 '쓰기 칸에 넣기 전만'으로 좁힐지 | CF-UPS-03 | 사용자 |
