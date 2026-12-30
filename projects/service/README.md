# A/S 접수 및 이력 관리

> **개인 프로젝트 · Python / Django / Raw SQL / MySQL**  
> 접수, 증상 사진, 처리 상태와 의견을 한 건의 기록으로 연결한 웹 학습 프로젝트입니다.

[소스 저장소](https://github.com/kbh31506-cmd/moonProject1) · [실제 실행 화면](docs/demo/README.md) · [포트폴리오 PDF](docs/portfolio/portfolio.pdf) · [개발 노트](NOTES.md)

## 어떤 일을 구현했나요?

| 기능 | 구현한 동작 |
| --- | --- |
| 접수 관리 | 고객·제품·증상 정보를 등록하고 최신순 목록, 상세 조회, 수정, 삭제로 연결 |
| 사진 기록 | 업로드한 파일을 파일 저장소에 저장하고 반환된 URL을 DB의 접수 행에 기록 |
| 수정 시 사진 보존 | 새 파일이 없으면 기존 URL을 유지하고 새 파일이 있을 때만 교체 |
| 상태 확인 | 전체 목록 조회 후 처리중, 처리완료 키워드를 기준으로 건수를 집계 |

![실제 접수 목록](docs/demo/runtime-20261230/03-list.png)

2026.12.30 실제 Chromium 실행 화면입니다. 고객 정보와 첨부 사진은 모두 가상 테스트 데이터입니다.

## 접수부터 상세 조회까지

![신규 접수 입력 실제 화면 · 가상 데이터](docs/demo/runtime-20261230/02-create.png)

![신규 접수 실제 시연](docs/demo/runtime-20261230/01-register.gif)

[MP4 보기](docs/demo/runtime-20261230/01-register.mp4) · 파일 첨부 등록 → 목록 → 상세 확인

사용자가 작성한 폼을 POST로 제출하면 `request.POST`에서 일반 값을, `request.FILES`에서 사진을 받습니다. 파일을 저장한 뒤 `fs.url(filename)`을 DB 값으로 전달합니다. `INSERT`의 값은 SQL 문자열로 직접 이어 붙이지 않고 파라미터로 전달합니다. 등록 후 목록으로 이동하며 최신 ID 순으로 표시합니다.

![데이터 흐름: 실제 코드에 근거해 직접 작성한 설명 그림](docs/diagrams/as-data-flow.png)

## 상태 변경에서 사진을 잃지 않도록 처리했습니다

![수정 폼의 실제 화면 · 기존 첨부 유지 조건](docs/demo/runtime-20261230/05-update.png)

![상태 수정과 기존 사진 유지 실제 시연](docs/demo/runtime-20261230/02-status-retention.gif)

[MP4 보기](docs/demo/runtime-20261230/02-status-retention.mp4)

수정하기 전에 기존 행의 `profile_image`를 조회합니다. 새 파일이 들어온 경우 새 파일을 저장하고, 그렇지 않으면 원래 경로를 UPDATE에 전달합니다. 테스트 중 상태만 처리완료로 변경한 뒤, 동일한 사진 URL과 파일 바이트(SHA-256)가 유지됐습니다.

![수정 전후 실제 상세 캡처 비교](docs/demo/runtime-20261230/retention-compare.png)

기존 파일을 상황에 맞게 유지하는 분기입니다. 파일 삭제·교체 후 정리까지 구현했다는 의미는 아닙니다.

## 처리 현황 집계

![격리 실행의 실제 상태 집계](docs/demo/runtime-20261230/07-status-summary.png)

전체 건수는 조회된 행 수, 처리중/처리완료 건수는 각각 상태값 키워드로 분류합니다. `strip()`으로 외곽 공백을 제거합니다. 이번 테스트 데이터는 총 3건, 처리중 1건, 처리완료 2건입니다. 공백이 포함된 상태도 확인했습니다. 알 수 없는 상태는 두 세부 카운트에 포함되지 않을 수 있습니다.

## 설계와 코드

| 구현 | 소스 |
| --- | --- |
| SQL 파라미터와 dict 변환 | [views.py L7–25](https://github.com/kbh31506-cmd/moonProject1/blob/9fa0fa1991fe1192530a2b52025bcf6b31dddcc9/moon/views.py#L7-L25) |
| 등록·파일 URL | [L30–53](https://github.com/kbh31506-cmd/moonProject1/blob/9fa0fa1991fe1192530a2b52025bcf6b31dddcc9/moon/views.py#L30-L53) |
| 사진 유지 분기 | [L75–108](https://github.com/kbh31506-cmd/moonProject1/blob/9fa0fa1991fe1192530a2b52025bcf6b31dddcc9/moon/views.py#L75-L108) |
| 상태 집계 | [L120–149](https://github.com/kbh31506-cmd/moonProject1/blob/9fa0fa1991fe1192530a2b52025bcf6b31dddcc9/moon/views.py#L120-L149) |
| 테이블 구조 | [schema.sql](https://github.com/kbh31506-cmd/moonProject1/blob/main/sql/schema.sql) |

## 실행 검증과 한계

- 원본은 MySQL 및 Django SQL cursor 기반입니다. 이번 클라우드 재실행은 MySQL 연결 실패 후 Python 3.12 / Django 5.2.20 / 별도 SQLite 테스트 스키마에서 진행했습니다. 원본 소스는 변경하지 않았습니다.
- 신규 등록/조회, 사진 경로·바이트 유지, 처리 현황, 테스트 행 삭제, 미존재 ID의 목록 리다이렉트, CSRF 없는 삭제 요청 403을 확인했습니다.
- 삭제 시 사진 파일은 자동 제거되지 않으며, 인증·권한 및 운영 환경은 미구현 또는 미검증입니다. 실제 고객 데이터와 운영 서비스 실적은 아닙니다.
- [전체 실행 증거](docs/demo/README.md) · [로컬 MySQL 실행 가이드](https://github.com/kbh31506-cmd/moonProject1/blob/main/README.md)
