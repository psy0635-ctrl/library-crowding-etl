# 용산꿈나무도서관 이용 통계 서비스

학생 5명이 함께 만든 방문 안내 서비스입니다. 과거 여러 해의 같은 날짜 출입 기록을 바탕으로 시간대별 이용 통계를 보여줍니다. 저는 **Python Excel ETL, 공용 JSON 안전 갱신, 로컬 정상 버전 복구**를 맡았습니다.

![2026년 10월 8일 운영 화면. 10월 10일 과거 출입 기록을 시간대별 막대와 여유·보통·혼잡 범례로 표시합니다.](assets/yongsan-library-actual-screen-2026-10-08.png)

*출처는 SEMICOLON · 용산꿈나무도서관 운영 화면 자료입니다. 2026년 10월 8일 운영 사이트에서 10월 10일을 조회한 화면입니다. 막대는 과거 출입 기록을 바탕으로 계산한 참고 통계입니다.*

<a name="후속-팀-프로젝트--도서관-혼잡도-안내-서비스"></a>

## 제가 맡은 일

- **Excel 검증과 공용 JSON 갱신** · 필수 열, 날짜, 출입구, 집계값과 중복을 검사했습니다. 날짜와 출입구 단위로 병합하며, 수집이 끝난 데이터가 일부 집계로 덮이는 것을 막았습니다. [팀 PR #4](https://github.com/kangseok0427/library-congestion-service/pull/4)
- **로컬 서버 버전 보관과 복구** · 새 JSON을 검사하고 교체하는 과정에 파일 잠금과 복구 기록을 적용했습니다. 검증된 정상 버전을 최대 4개 등록하고 보관한 버전으로 롤백할 수 있게 했습니다. [팀 PR #20](https://github.com/kangseok0427/library-congestion-service/pull/20)
- **운영 방식 변경 대응** · 초기에는 Windows 설치형 업로더를 구현했습니다. 관리자 웹으로 게시 방식이 바뀌면서 업로더를 제거하고 공용 ETL을 유지했습니다. [도입 PR #8](https://github.com/kangseok0427/library-congestion-service/pull/8) · [제거 PR #21](https://github.com/kangseok0427/library-congestion-service/pull/21)

<a name="부분-데이터와-오류-처리"></a>

## 갱신 도중 멈춰도 정상 데이터를 지키는 방법

**문제** · 새 Excel에 일부 집계만 들어오거나 JSON 갱신 중 프로세스가 종료되면 기존 정상 데이터와 버전 정보가 어긋날 수 있습니다.

**해결** · #4에서는 날짜·출입구 단위 검증과 병합으로 완료 데이터의 부분 덮어쓰기를 막고, 임시 JSON을 검사한 뒤 원자적으로 교체했습니다. #20에서는 로컬 서버의 복구 기록과 파일 잠금으로 중단된 작업을 정리하고, 검증된 보관본을 다시 활성화하는 경로를 추가했습니다.

**검증** · #20의 기존 테스트를 합성 입력으로 재현했습니다. WSL2 ext4에서는 테스트 프로세스 강제 종료, 파일 잠금 경합, 디렉터리 동기화 실패를 포함한 복구 경로를 확인했습니다. [기술 사례와 검증](Library_Crowding_Portfolio/technical-case.html)

<a name="초기-개발-당시-실제-파일로-확인한-사항"></a>

## 검증 기록

| 대상 | 결과 | 근거와 범위 |
| --- | --- | --- |
| 초기 ETL · 당시 Excel 변환 | **1,836행 → 29,376 records** | 날짜·출입구별 1행을 16개 시간대 레코드로 변환한 과거 집계. [초기 ETL 기록](https://github.com/psy0635-ctrl/library-crowding-etl/blob/4f83434272cccf52bbb1a603efcc20a857037f92/README.md#초기-개발-당시-실제-파일로-확인한-사항) |
| 초기 ETL · 품질 검사 | **합계 불일치 경고 3,626건** | IN 1,815건 + OUT 1,811건의 경고 이벤트. 변환 중 원본값을 유지했습니다. |
| #20 · 2026-12-22 합성 재현 | **Windows NTFS 71 PASS / 31 예상 POSIX SKIP** · **Ubuntu WSL2 ext4 102 PASS** | [#20 고정 소스](https://github.com/kangseok0427/library-congestion-service/tree/928a337bfa2e9f84549df876156f931033bdfc75)의 기존 테스트 6개 파일에서 같은 102개 노드를 두 환경에서 검증했습니다. |

초기 Excel 수치는 당시 입력의 변환·품질 기록입니다. #20의 합성 검증은 로컬 복구 범위입니다. 현재 배포 상태와 클라우드 장애 복구는 확인하지 않았습니다.

<a name="초기-개인-모듈의-구현-범위"></a>
<a name="팀-코드-연결"></a>

## 코드와 데이터 흐름

| 시점 | 구성 |
| --- | --- |
| 이 저장소의 초기 개인 ETL | Excel → Python·openpyxl 전처리 → SQLite 갱신 → JSON 내보내기 |
| 팀 PR #20의 개인 구현 | 서버 Excel 검증·병합 → 로컬 활성 JSON → 정상 버전 보관 및 롤백 |
| 최종 팀 통합 | Vercel 이용자·관리자 웹과 Python API → Neon의 세션·버전 관리 정보 및 비공개 파일 저장소의 Excel·JSON. [팀 통합 소스](https://github.com/kangseok0427/library-congestion-service/tree/76f8312cf622ab6fedc7a3eaae630a4aed743388) |

## Windows에서 실행

이 저장소에서 실행할 수 있는 것은 초기 개인 ETL CLI입니다. Python 3.11 이상에서 명령과 옵션을 확인할 수 있습니다.

```powershell
python -m pip install -r requirements.txt
python -m library_etl --help
```

별도 실행용 Excel 예제는 포함되어 있지 않습니다. [초기 ETL 테스트](tests/test_pipeline.py)는 테스트 코드에서 합성 입력을 구성합니다. 위 명령은 소스와 의존성 목록을 기준으로 적었습니다. 이번 개편 검수에서는 CLI와 테스트를 실행하지 않았습니다.

<a name="포트폴리오-열기"></a>

## 협업과 상세 자료

전국매일신문은 2026년 12월 24일 18:59에 도서관과 학생 5명의 협업, 웹 배포 및 현장 적용을 보도했습니다. 화면의 기능은 과거 기록 기반의 방문 참고 통계입니다. [전국매일신문 · 백인숙 기자](https://www.jeonmae.co.kr/news/articleView.html?idxno=1326147)

- **GitHub 상세 파일** · [기술 사례와 검증](Library_Crowding_Portfolio/technical-case.html) · [포트폴리오 안내](Library_Crowding_Portfolio/START-HERE.html)
- **오프라인에서 보기** · [저장소 ZIP](https://github.com/psy0635-ctrl/library-crowding-etl/archive/refs/heads/main.zip)을 풀고 `Library_Crowding_Portfolio/START-HERE.html`을 브라우저에서 엽니다. 같은 폴더의 CSS와 상세 페이지를 함께 유지하세요.
- **이전 README** · [2026-12-30 검수 기준의 전체 개발·검증 기록](https://github.com/psy0635-ctrl/library-crowding-etl/blob/3c0d4d4071a92935c9ec504616f11c83712da39c/README.md)

<a name="출력-규격"></a>
<a name="git-인수인계"></a>

이전 문서의 [출력 규격](https://github.com/psy0635-ctrl/library-crowding-etl/blob/3c0d4d4071a92935c9ec504616f11c83712da39c/README.md#출력-규격)과 [Git 인수인계](https://github.com/psy0635-ctrl/library-crowding-etl/blob/3c0d4d4071a92935c9ec504616f11c83712da39c/README.md#git-인수인계)를 고정 커밋에서 볼 수 있습니다.
