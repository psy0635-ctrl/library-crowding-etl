# 도서관 혼잡도 안내 서비스 · Excel ETL

이 저장소에는 도서관 출입 집계 Excel을 검증해 SQLite에 저장하고 JSON으로 내보내는 초기 개인 모듈(T02·T08)과, 후속 팀 프로젝트의 담당 기능을 소개하는 포트폴리오가 들어 있습니다.

## 포트폴리오 열기

**[포트폴리오 ZIP 다운로드](https://github.com/psy0635-ctrl/library-crowding-etl/archive/refs/heads/main.zip)**

1. ZIP을 내려받고 **모두 압축 풀기**를 선택합니다. GitHub 저장소에서도 **Code → Download ZIP**으로 다운로드할 수 있습니다.
2. 압축을 푼 폴더에서 `Library_Crowding_Portfolio/START-HERE.html`을 브라우저로 엽니다.
3. 메뉴에서 프로젝트 안내, 기술 사례와 검증, 포트폴리오 원고와 면접 문구를 볼 수 있습니다.

브라우저에서 포트폴리오를 읽는 데 Python 설치는 필요 없습니다. `Library_Crowding_Portfolio` 폴더 전체를 유지하면 CSS와 페이지 링크가 함께 열립니다. 다운로드 ZIP에는 초기 ETL 코드도 들어 있습니다. 코드를 실행하려면 [Windows에서 실행](#windows에서-실행)을 참고하세요.

## 후속 팀 프로젝트 · 도서관 혼잡도 안내 서비스

후속 팀 프로젝트에서는 Excel을 공용 JSON으로 변환하는 ETL, 안전한 갱신 및 로컬 서버의 JSON 버전 관리를 담당했습니다.

- [#4 · Excel ETL 및 공용 JSON 안전 갱신](https://github.com/kangseok0427/library-congestion-service/pull/4)
- [#20 · 로컬 JSON 버전 관리 및 장애 복구](https://github.com/kangseok0427/library-congestion-service/pull/20) · [당시 검증 기준 소스](https://github.com/kangseok0427/library-congestion-service/tree/928a337bfa2e9f84549df876156f931033bdfc75)
- [#8 · Windows 업로더 구현](https://github.com/kangseok0427/library-congestion-service/pull/8)
- [#21 · 설치형 도구 퇴역 및 서버 중심 전환](https://github.com/kangseok0427/library-congestion-service/pull/21)

[공식 팀 저장소 develop](https://github.com/kangseok0427/library-congestion-service/tree/develop)에서 팀 서비스의 후속 구조를 확인할 수 있습니다.

박수용 담당 작업. Python 3.11 이상. Linear 공통 데이터/API 규격 v1(2026-09-14)을 기준으로 구현한 독립 모듈입니다.
초기 모듈의 작업 번호는 T02(ADE-6)와 T08(ADE-12)입니다. 팀 통합 이후 구현은 위 팀 저장소에서 확인할 수 있습니다.

## 초기 개인 모듈의 구현 범위

- T02: 실제 XLSX 읽기, 요약행 제외, 08~23시 세로 변환, 공통 12개 필드 출력, 오류/중복 검증.
- T08: XLSX 경로로 수동 갱신, SQLite 저장, 날짜·게이트 단위 교체, 기존 기간 유지, 반복 실행 중복 방지.
- 재계산 함수를 연결하는 `rebuild` 인자와 결과를 함께 읽는 `read_current` 제공.
- 통계(T03), 혼잡 판정(T04), 예측(LEAD), HTTP API(T06), 업로드 화면은 각 담당자 코드와 연결해야 합니다. 현재 해당 기능의 완성품이 아닙니다.

## Windows에서 실행

ZIP 압축을 푼 뒤 `requirements.txt`, `library_etl/`, `tests/`가 함께 있는 저장소 루트(`library-crowding-etl-main/`)를 VS Code로 엽니다.
VS Code 메뉴의 터미널 → 새 터미널에서 다음 명령을 실행합니다. PowerShell 가상환경 활성화 없이 실행할 수 있습니다.

```powershell
py -3.11 -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
.\.venv\Scripts\python.exe -m unittest discover -s tests -v
```

아래 `C:\data\방문자수-20260910_114341.xlsx`는 실제 파일 위치로 바꿉니다.

```powershell
.\.venv\Scripts\python.exe -m library_etl preprocess "C:\data\방문자수-20260910_114341.xlsx" --partial-date 2026-09-10 --output output_first
.\.venv\Scripts\python.exe -m library_etl refresh "C:\data\방문자수-20260910_114341.xlsx" --partial-date 2026-09-10 --database data/library.sqlite3 --output output_refresh
.\.venv\Scripts\python.exe -m library_etl export data/library.sqlite3 --output output_export
```

출력 폴더에는 `records.json`, `report.json`이 생성됩니다. 기존 폴더 덮어쓰기를 막으므로 재실행 시 새 출력 폴더명을 사용합니다.
검증 실패 시 종료코드 2, `errors.json`에 행/필드별 오류가 기록됩니다. 파일 I/O 실패는 종료코드 3입니다.
새 파일을 갱신할 때 원본 파일명은 무엇이든 사용할 수 있으며, 파일 내용의 컬럼 구조를 검사합니다.
여러 시트가 있으면 `--sheet Data`처럼 시트를 명시합니다. 현재 `.xlsx`만 지원합니다.

## 출력 규격

`records.json`은 아래 필드만 가진 객체의 배열입니다. 숫자는 JSON 정수, `is_partial`은 JSON boolean입니다.

| 필드 | 타입 | 의미 |
| --- | --- | --- |
| date | string | YYYY-MM-DD |
| day_of_week | string | Mon/Tue/Wed/Thu/Fri/Sat/Sun |
| gate | string | front/back |
| gate_name | string | 자료실.정문/자료실.후문 |
| passage_id | string | 원본 통로ID |
| hour | integer | 8~23 |
| in_count | integer | 해당 시간대 IN |
| out_count | integer | 해당 시간대 OUT |
| total_in | integer | 원본 날짜·게이트 전체_IN |
| total_out | integer | 원본 날짜·게이트 전체_OUT |
| is_partial | boolean | 부분 수집 날짜 여부 |
| source_file | string | 원본 파일명 |

`report.json`과 SQLite 내부 상태는 진단/저장용입니다. 공통 API 응답으로 그대로 반환하는 규격이 아닙니다.
월은 T03에서 date로부터 계산합니다. 표준 12개 필드에 임의로 month 같은 필드를 추가하지 않았습니다.

## 초기 개발 당시 실제 파일로 확인한 사항

검증 파일: 방문자수-20260910_114341.xlsx, 시트 Data.

- 헤더 1행, 합계·평균 2행, 정상 데이터 1,836행.
- 2022-10-07~2026-09-10 중 기록이 존재하는 918일. 연속된 매일 데이터라는 뜻이 아닙니다.
- 정문 918행, 후문 918행. 시간대 변환 후 29,376행.
- 원본 필수값 누락 0, 날짜·게이트 중복 0.
- 전체_IN과 08~23시 합계 불일치 1,815행, OUT 불일치 1,811행.
- 총 3,626개의 불일치 경고를 기록하고 원본값은 변경하지 않습니다. 센서 집계 구간 차이 등 원인은 T01/도서관 확인이 필요합니다.

**total_in/total_out은 시간대마다 반복되는 날짜·게이트 전체값입니다. 16개 시간대를 합산하면 16배 중복 집계됩니다.**
T03은 날짜·게이트별 전체값을 한 번만 사용하거나, 시간대 수치 합계를 별도 지표로 계산해야 합니다.
시간대 합계가 일별 전체와 같다고 가정하면 안 됩니다. 누락된 날짜를 휴관일/0명으로 추정하지 않습니다.

## 부분 데이터와 오류 처리

- 이 샘플은 2026-09-10 오전 추출 자료이므로 실행 예제에서 `--partial-date 2026-09-10`을 명시합니다.
- 수집 중인 날짜의 뒤 시간대 0은 원본대로 보존하되 해당 날짜 전체를 partial로 표시합니다. 미래 시간대의 확정 0명으로 해석하면 안 됩니다.
- 파일명이나 실행 날짜만으로 수집 완료 여부를 확정하지 않습니다.
- 부분 날짜를 명시하지 않으면 최신 날짜를 보수적으로 partial 처리하고 `PARTIAL_DATE_UNCONFIRMED` 경고를 남깁니다. 이는 확인 전 기본 처리이며 실제 완료 여부의 판정이 아닙니다.
- 모든 날짜가 완료되었다고 확인한 경우에만 `--all-complete`를 사용합니다.
- 같은 날짜·게이트의 중복은 다른 통로ID여도 중복 오류로 처리합니다. 규격의 키가 date+gate+hour이기 때문입니다.
- 빈 값, 음수, 소수, 비수치, 수식, 알 수 없는 게이트, 잘못된 날짜가 있으면 해당 파일 전체를 반영하지 않습니다. 오류 목록을 보존합니다.
- 원본 합계/평균 행은 정확한 `전체/그룹/합계` 또는 `전체/그룹/평균` 조합만 제외합니다.
- 완료된 날짜를 부분 데이터로 덮어쓰는 갱신은 차단합니다.
- 수집시각이 공통 필드에 없으므로 같은 완결성의 신구 파일을 자동 판별하지 못합니다. 운영자는 최신 파일인지 확인해야 합니다.

## 팀 코드 연결

T02 함수는 `(list[dict], report)`를 반환합니다. `list[dict]`가 공통 전처리 출력입니다.

```python
from library_etl import preprocess, refresh, read_current

records, report = preprocess(
    "new.xlsx",
    partial_dates=["2026-09-10"],
    source_name="방문자수-20260910_114341.xlsx",
)

# T03/LEAD 함수가 준비되면 팀 통합 코드에서 연결합니다.
# 함수 이름/모듈 경로는 아직 합의되지 않았으므로 아래는 연결 구조 예시입니다.
def rebuild(records):
    stats = team_statistics(records)  # 팀 T03 함수
    predictions = team_prediction(stats)  # 팀 LEAD 함수
    return {"stats": stats, "predictions": predictions}

state = refresh("new.xlsx", "data/library.sqlite3",
                partial_dates=["2026-09-10"], rebuild=rebuild)
records, state = read_current("data/library.sqlite3")
```

위 team_statistics/team_prediction은 실제 코드에 포함된 함수가 아닙니다. 팀 함수로 교체해야 합니다.
`rebuild`는 JSON으로 저장 가능한 값을 반환하고 외부 DB/API/파일을 직접 수정하지 않는 순수 계산 함수로 작성합니다.
SQLite 트랜잭션은 외부 부수효과까지 되돌릴 수 없습니다. 장시간 계산은 쓰기 잠금을 길게 유지하므로 MVP에서는 가벼운 계산을 연결합니다.

- 재계산 성공 시 원본 전처리 데이터와 파생 결과를 하나의 트랜잭션으로 반영합니다.
- 재계산 실패 시 데이터/파생 결과 모두 이전 상태를 유지합니다.
- 재계산 미연결 시 `integration_status=pending_downstream`, `derived=null`입니다. 이전 예측을 최신 결과처럼 반환하지 않습니다.
- API 담당자는 `read_current`로 같은 시점의 데이터와 파생 결과를 읽고 기존 공통 JSON 구조로 변환합니다. 캐시가 있다면 갱신 처리도 연결해야 합니다.
- `DataError.as_dict()`는 공통 `{error: {code, message}}` 구조입니다. 행별 오류는 별도 `issues` 속성에 있습니다.
- 통합 검증: 새 파일 갱신 → 통계 재계산 → 예측 재계산 → 실제 API 값 변경 확인. 마지막 API 확인은 팀 서버가 준비된 후 수행해야 합니다.

## Git 인수인계

팀 저장소의 기존 디렉터리 구조를 확인한 뒤 `library_etl/` 패키지와 테스트를 넣습니다.
팀 requirements가 있으면 openpyxl 요구사항을 병합하고 기존 파일을 통째로 덮어쓰지 않습니다.
프로젝트별 공통 규격 원문은 `docs/common_contract_v1.md`에 보관했습니다.

권장 순서: develop 기준 기능 브랜치 생성 → 코드/테스트 추가 → feature에서 develop으로 PR → 팀장 검토.
원본 XLSX, SQLite DB, 실행 결과, 가상환경은 Git에 커밋하지 않습니다.
예시 브랜치: `feature/ADE-6-ADE-12-excel-pipeline`.

## 검증 기록

- Windows·Python 3.11에서 이 저장소의 기본 테스트를 실행해 13개 통과와 실제 XLSX 의존 테스트 1개 건너뜀을 확인했습니다.
- 별도로 만든 합성 XLSX로 `preprocess`, `refresh`, `export` 명령을 실행해 같은 16개 레코드가 출력되는 것을 확인했습니다.
- 초기 개발 당시에는 실제 XLSX를 포함해 14개 테스트가 통과했다고 기록했습니다. 같은 파일을 두 번 갱신한 뒤 29,376행과 내용이 유지됐습니다.
- 후속 팀 서비스의 API와 운영 배포는 위 Windows 실행 확인의 범위 밖입니다.

원본 XLSX는 ZIP에 포함되어 있지 않습니다. 기존 실제 파일 테스트는 위에 기록한 2026-09-10 워크북과 행 수를 기준으로 하므로, 해당 파일을 확보한 경우에 다음처럼 경로를 지정합니다.

```powershell
$env:LIBRARY_SAMPLE_XLSX = "C:\data\방문자수-20260910_114341.xlsx"
.\.venv\Scripts\python.exe -m unittest discover -s tests -v
```
