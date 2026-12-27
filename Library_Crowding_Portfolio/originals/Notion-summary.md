## 도서관 혼잡도 안내 서비스 · Excel ETL 및 안전한 갱신·롤백

**핵심 팀 프로젝트** · Python · FastAPI · Excel ETL · JSON

Excel 출입 집계 데이터의 정규화·검증과 JSON 갱신, 로컬 서버 정상 버전 보존·롤백을 담당했습니다.

- **대표 검증** · #20 동일 고정 커밋의 기존 테스트를 합성 입력으로 재현해 Windows 71 PASS / 31 예상 SKIP, WSL2 ext4 전체 102 PASS를 확인했습니다. 실제 운영·물리 장애는 미검증입니다.

[Notion 상세](https://app.notion.com/p/43f3062ddc5c818fbcc8d6c0c695a88b) · [개인 PR #20](https://github.com/kangseok0427/library-congestion-service/pull/20) · [개인 ETL 고정 README](https://github.com/psy0635-ctrl/library-crowding-etl/blob/4f83434272cccf52bbb1a603efcc20a857037f92/README.md)