**핵심 팀 프로젝트 · Python · FastAPI · Excel ETL · JSON · 파일 기반 장애 복구**

과거 시간대별 출입 집계 데이터를 이용자의 방문 참고 정보로 제공하는 팀 서비스에서 데이터 갱신·검증과 로컬 장애 복구를 담당했습니다.

- **개인 역할** · Excel 전처리·유효성 검증, 공용 JSON 갱신, 로컬 서버 정상 버전 최대 4개 관리·롤백, Windows 업로더 도입과 요구 변경에 따른 퇴역.
- **대표 검증** · #20 고정 커밋의 기존 6개 파일, 동일 테스트 노드 102개를 합성 입력으로 재현했습니다. Windows NTFS 71 PASS / 31 예상 SKIP, WSL2 Ubuntu ext4 102 PASS. POSIX 전용 31개까지 통과했습니다. 실제 운영·물리 장애·클라우드 복구는 미검증입니다.

[개인 ETL 공개 README](https://github.com/psy0635-ctrl/library-crowding-etl/blob/4f83434272cccf52bbb1a603efcc20a857037f92/README.md) · [개인 PR #20](https://github.com/kangseok0427/library-congestion-service/pull/20) · [공식 팀 고정 소스](https://github.com/kangseok0427/library-congestion-service/tree/76f8312cf622ab6fedc7a3eaae630a4aed743388)

<toggle heading="h2">
프로젝트 문제와 개인 담당 범위

출입 집계 Excel의 형식과 누락을 검증하고, 정상 데이터 갱신이 실패해도 이전 유효 상태를 유지할 수 있는 처리가 필요했습니다. 팀 서비스는 과거 관측을 활용해 방문 참고 정보를 제공합니다.

개인 담당은 Excel 처리와 JSON 갱신, 로컬 파일 버전 복구, 설치형 도구의 도입 및 퇴역이었습니다. 공식 개인 PR의 병합 기록은 2026년 9월 21일, 9월 23일, 10월 7일이며 10월 9일은 당시 팀 인수인계 기록의 날짜입니다.

AI 도구의 코드 분석·구현 보조·테스트/검증·문서 작성 지원을 활용했습니다. 담당 변경과 설계 판단은 PR 및 코드 근거를 중심으로 설명합니다.

[개인 PR #4](https://github.com/kangseok0427/library-congestion-service/pull/4) · [개인 PR #8](https://github.com/kangseok0427/library-congestion-service/pull/8) · [개인 PR #20](https://github.com/kangseok0427/library-congestion-service/pull/20) · [개인 PR #21](https://github.com/kangseok0427/library-congestion-service/pull/21)
</toggle>

<toggle heading="h2">
Excel 데이터 품질 및 공용 JSON 갱신 (#4)

초기 개인 ETL은 Excel을 정규화·검증한 뒤 SQLite를 갱신하고 JSON을 출력했습니다. 팀 통합에서는 #4를 통해 공용 JSON 중심으로 전환했습니다.

- 필수 열, 날짜, 게이트, 0 이상 정수, 중복을 검사했습니다.
- 날짜·게이트 그룹 단위 병합으로 완료 데이터가 부분 데이터로 덮이는 것을 차단했습니다.
- 임시 JSON을 재검증하고 rebuild를 거쳐 안전하게 교체했습니다. 결측과 실제 0을 구분했습니다.

#4 당시 OUT_11 값은 신뢰성 문제로 null 처리했습니다. 이후 팀장 커밋에서 검증된 원본값 보존 정책으로 변경했습니다.

[전처리 검증](https://github.com/kangseok0427/library-congestion-service/blob/341bda60e8237b383728f182e92cf503bd2ed751/library_etl/pipeline.py#L53-L155) · [그룹 병합](https://github.com/kangseok0427/library-congestion-service/blob/341bda60e8237b383728f182e92cf503bd2ed751/library_etl/refresh.py#L32-L37) · [JSON 갱신](https://github.com/kangseok0427/library-congestion-service/blob/341bda60e8237b383728f182e92cf503bd2ed751/library_etl/refresh.py#L40-L88) · [팀장 정책 변경](https://github.com/kangseok0427/library-congestion-service/blob/7647808014d1ba8c5db45d14a5cd083ddd9d83ce/library_etl/pipeline.py#L53-L155)
</toggle>

<toggle heading="h2">
핵심 기술 — 정상 JSON 버전 관리와 장애 복구 (#20)

게시 실패, 프로세스 중단, 잠금 충돌에서 기존 유효 데이터를 보호하는 것이 목표였습니다.

팀장 리뷰를 반영해 중간 설계의 별도 SQLite 권위 저장소를 제거하고, 기존 정상본 최초 등록과 복구 정합성 검증을 보강했습니다.

- **파일 교체** · 같은 파일시스템에서 임시 파일을 기록·검증하고 file fsync와 os.replace를 사용했습니다. POSIX에서는 디렉터리 fsync도 수행했습니다.
- **동시성** · 서버 경로의 OS 파일 잠금으로 게시·롤백 및 읽기 전 복구의 경합을 제어했습니다.
- **복구 판단** · 검증된 후보와 활성 상태를 구분했습니다. journal prepared/committed 결정에 따라 이전 또는 다음 상태를 복구하며 현재 metadata의 generation, transaction ID, intent digest 등 복구 identity의 불일치를 거부했습니다.

정상 등록 버전은 최대 4개입니다. 깨끗한 시작에서 새 후보 또는 삭제 실패 잔여를 포함한 VersionId JSON 물리 파일은 조건부 최대 5개입니다. 활성 records·metadata·journal·lock·임시 파일을 제외한 집계로, 전체 파일 수나 디스크 용량 상한은 아닙니다.

복구 상태가 불완전하거나 손상됐다면 오류를 반환하고 정상 응답·게시를 제한합니다. 추가 후보 생성 전 정리에 실패하면 게시를 차단합니다. 롤백은 검증된 기존 정상 버전을 활성화합니다.

[원자적 파일 기록](https://github.com/kangseok0427/library-congestion-service/blob/928a337bfa2e9f84549df876156f931033bdfc75/library_etl/versions.py#L41-L68) · [OS 잠금](https://github.com/kangseok0427/library-congestion-service/blob/928a337bfa2e9f84549df876156f931033bdfc75/library_etl/locking.py#L17-L49) · [복구 identity 검증](https://github.com/kangseok0427/library-congestion-service/blob/928a337bfa2e9f84549df876156f931033bdfc75/library_etl/versions.py#L269-L322) · [잔여 파일 정리](https://github.com/kangseok0427/library-congestion-service/blob/928a337bfa2e9f84549df876156f931033bdfc75/library_etl/versions.py#L248-L259) · [롤백](https://github.com/kangseok0427/library-congestion-service/blob/928a337bfa2e9f84549df876156f931033bdfc75/library_etl/versions.py#L455-L465)
</toggle>

<toggle heading="h2">
요구사항 변화 — Windows 업로더 도입과 퇴역 (#8 → #21)

#8에서 Tkinter UI와 worker·queue, 공용 ETL을 활용한 Excel 선택·변환·JSON 검사·모의 전송 및 재시도, Windows Credential Manager와 PyInstaller 패키징을 담당했습니다.

업로더의 로컬 백업 기준은 20개였습니다. #20의 서버 정상 JSON 버전 4개 관리는 별도의 저장 위치와 흐름입니다.

관리자 웹으로 운영 요구가 바뀌면서 #21에서 설치형 도구와 전용 의존성·테스트를 제거하고 공용 ETL과 기존 서버 계약을 유지했습니다. 팀장 #10 인증 API와 관리자 웹 운영 통합은 팀 범위입니다. 실제 현장 PC 및 운영 전송은 미검증입니다.

[변환·모의 전송](https://github.com/kangseok0427/library-congestion-service/blob/c7423df08a5fdba5e9abb50dc27ce48272789893/windows_uploader/core.py#L13-L43) · [로컬 백업](https://github.com/kangseok0427/library-congestion-service/blob/c7423df08a5fdba5e9abb50dc27ce48272789893/windows_uploader/storage.py#L67-L98) · [퇴역 문서](https://github.com/kangseok0427/library-congestion-service/blob/d99eaed965befffd1b3a2dfad996736f6ae14ac8/docs/windows-uploader.md#L1-L7) · [팀장 인증 PR #10](https://github.com/kangseok0427/library-congestion-service/pull/10)
</toggle>

<toggle heading="h2">
구조 변화와 최종 팀 적용 경계

**개인 ETL과 로컬 버전 관리 흐름**

Excel → 정규화·검증
→ 초기 SQLite 갱신 / JSON 출력
→ #4 공용 JSON 갱신
→ #20 로컬 VersionStore
→ 활성 JSON / 정상 버전 복구

**최종 팀 고정 develop의 클라우드 흐름**

관리자 게시 → CloudVersions
→ 기존 preprocess·merge_records 재사용
→ 비공개 파일 저장소 + Neon 관리 정보
→ CloudProvider 활성 JSON
→ 이용자 조회·통계

최종 구조에는 Vercel 웹·Python API, Neon의 버전 metadata·활성 포인터·세션 등 관리 정보와 비공개 파일 저장소의 Excel/JSON이 사용됩니다. FastAPI 서비스 및 클라우드 통합은 팀 범위이며, 최종 클라우드 게시·조회 경로는 #20 로컬 VersionStore와 별도 구현입니다. 현재 배포 SHA와 실서비스 동작은 미확인입니다.

[최종 팀 고정 소스](https://github.com/kangseok0427/library-congestion-service/tree/76f8312cf622ab6fedc7a3eaae630a4aed743388) · [CloudVersions 게시](https://github.com/kangseok0427/library-congestion-service/blob/76f8312cf622ab6fedc7a3eaae630a4aed743388/backend/cloud_versions.py#L60-L120) · [CloudProvider 조회](https://github.com/kangseok0427/library-congestion-service/blob/76f8312cf622ab6fedc7a3eaae630a4aed743388/backend/cloud_versions.py#L134-L150) · [조회·통계 연결](https://github.com/kangseok0427/library-congestion-service/blob/76f8312cf622ab6fedc7a3eaae630a4aed743388/backend/service.py#L76-L120)
</toggle>

<toggle heading="h2">
합성 재현과 검증 한계

2026-12-22 동일한 #20 head의 기존 6개 테스트 파일에서 동일한 102개 parameterized nodeid를 수집해 합성 입력으로 실행했습니다.

- **Windows NTFS** · 71 PASS / 31 예상 POSIX SKIP / 실패 0
- **WSL2 Ubuntu ext4** · 102 PASS / 0 SKIP / 실패 0

Windows와 공통인 71개, POSIX 전용 31개가 Linux에서 모두 통과했습니다. 동일 테스트 집합이며 개인 작성 테스트 개수는 확인되지 않았습니다.

검증 사례

- 테스트 소유 자식 프로세스의 SIGKILL로 게시·롤백 중단 및 반복 복구 경계를 시험했습니다.
- flock 경합으로 프로세스 간 잠금 동작을 확인했습니다.
- 디렉터리 fsync 오류 주입과 journal identity 불일치에서 복구 결정 및 정상 응답 차단을 확인했습니다.

과거 PR CI 및 최종 팀 검사 기록은 이 재현과 별도입니다. 실제 전원 차단·물리 디스크 손상·운영 롤백·클라우드 복구·현재 배포 상태는 검증되지 않았습니다.

[재현 기준 #20 고정 소스](https://github.com/kangseok0427/library-congestion-service/tree/928a337bfa2e9f84549df876156f931033bdfc75) · [개인 PR #20](https://github.com/kangseok0427/library-congestion-service/pull/20)
</toggle>

<toggle heading="h2">
팀 협업과 PR 근거

- [#4 Excel ETL](https://github.com/kangseok0427/library-congestion-service/pull/4) · 공용 JSON 전환, 데이터 검증 및 안전한 갱신 (9/21 병합).
- [#8 Windows 업로더](https://github.com/kangseok0427/library-congestion-service/pull/8) · 변환·검증·모의 전송 클라이언트 (9/23 병합).
- [#20 로컬 버전 관리](https://github.com/kangseok0427/library-congestion-service/pull/20) · 팀장 리뷰 반영, 정상 버전 보존·잠금·복구 (10/7 팀 통합 병합).
- [#21 운영 전환](https://github.com/kangseok0427/library-congestion-service/pull/21) · 설치형 도구 제거 및 공용 ETL 유지 (10/7 팀 통합 병합).

네 PR의 작성자는 psy0635-ctrl이며 공식 팀 develop에 병합됐습니다. 인증 API, 관리자 UI, 최종 클라우드 구조와 운영 통합은 팀 협업 범위입니다.

[개인 ETL 고정 README](https://github.com/psy0635-ctrl/library-crowding-etl/blob/4f83434272cccf52bbb1a603efcc20a857037f92/README.md) · [공식 팀 고정 develop](https://github.com/kangseok0427/library-congestion-service/tree/76f8312cf622ab6fedc7a3eaae630a4aed743388)
</toggle>

<toggle heading="h2">
회고와 개선 가능성

파일 기반 갱신에서는 정상 후보와 활성 상태, 확정 결정과 정리 작업을 구분하는 설계가 중요했습니다. 운영체제별 장애 주입 가능 범위가 달라 공통 테스트와 POSIX 전용 테스트를 나눠 검증했습니다.

향후 실제 운영 저장소의 일관성 모델에 맞는 복구 설계와 관측성을 보강하고, 운영 환경에서 별도 장애 복구 시나리오와 복구 시간 측정을 검토할 수 있습니다. 이는 개선 제안이며 구현·시험 결과는 아직 없습니다.
</toggle>