# A/S 접수 및 이력 관리

> **개인 프로젝트 · Python / Django / Raw SQL / MySQL**  
> 고장 접수 내용과 사진, 처리 상태, 의견을 한 건으로 관리하는 개인 학습 프로젝트입니다.

[소스 저장소](https://github.com/kbh31506-cmd/moonProject1) · [실제 실행 화면](docs/demo/README.md) · [포트폴리오 PDF](docs/portfolio/portfolio.pdf) · [개발 노트](NOTES.md)

## 어떤 일을 구현했나요?

| 기능 | 구현한 동작 |
| --- | --- |
| 접수 관리 | 고객·제품·증상 정보 등록, 최신순 목록 조회, 상세 조회, 수정 및 삭제 |
| 사진 기록 | 첨부 사진을 저장하고 반환된 URL을 해당 접수 기록에 저장 |
| 수정 시 사진 보존 | 새 파일이 없으면 기존 URL을 유지하고 새 파일이 있을 때만 교체 |
| 상태 확인 | 전체 목록 조회 후 처리중, 처리완료 키워드를 기준으로 건수를 집계 |

![실제 접수 목록](docs/demo/runtime-20261230/03-list.png)

2026.12.30 Chromium에서 직접 실행한 화면입니다. 고객 정보와 사진은 모두 테스트용입니다.

## 접수부터 상세 조회까지

![신규 접수 입력 실제 화면 · 가상 데이터](docs/demo/runtime-20261230/02-create.png)

![신규 접수 실제 시연](docs/demo/runtime-20261230/01-register.gif)

[MP4 보기](docs/demo/runtime-20261230/01-register.mp4) · 파일 첨부 등록 → 목록 → 상세 확인

등록 폼을 POST로 제출하면 `request.POST`로 입력값을 받고 `request.FILES`로 사진을 받습니다. 사진을 저장한 뒤 `fs.url(filename)`으로 반환된 URL을 DB에 기록합니다. `INSERT`에는 값을 SQL 문자열에 직접 붙이지 않고 파라미터로 전달합니다. 등록 후 목록으로 이동하며 접수 ID 내림차순으로 표시합니다.

![데이터 흐름: 실제 코드에 근거해 직접 작성한 설명 그림](docs/diagrams/as-data-flow.png)

## 상태 변경에서 사진을 잃지 않도록 처리했습니다

![수정 폼의 실제 화면 · 기존 첨부 유지 조건](docs/demo/runtime-20261230/05-update.png)

![상태 수정과 기존 사진 유지 실제 시연](docs/demo/runtime-20261230/02-status-retention.gif)

[MP4 보기](docs/demo/runtime-20261230/02-status-retention.mp4)

수정 요청에서 사진을 다시 첨부하지 않아도 기존 사진이 남아 있어야 합니다. 먼저 `profile_image`를 조회한 뒤, 새 파일이 있을 때만 저장하고 경로를 교체합니다. 상태만 처리완료로 바꾼 테스트에서는 수정 전후 사진 URL과 파일의 SHA-256 해시가 일치했습니다.

![수정 전후 실제 상세 캡처 비교](docs/demo/runtime-20261230/retention-compare.png)

기존 사진을 유지하는 조건은 구현했지만 삭제·교체 시 남는 파일을 정리하는 기능은 구현하지 않았습니다.

## 처리 현황 집계

![격리 실행의 실제 상태 집계](docs/demo/runtime-20261230/07-status-summary.png)

전체 건수는 조회된 행 수로 계산합니다. 상태값에 `strip()`을 적용해 앞뒤 공백을 제거한 후 처리중·처리완료 키워드의 포함 여부를 확인합니다. 공백이 포함된 상태값으로도 테스트한 결과 전체 3건, 처리중 1건, 처리완료 2건이 표시됐습니다. 알 수 없는 상태는 두 집계에서 제외될 수 있습니다.

## 설계와 코드

| 구현 | 소스 |
| --- | --- |
| SQL 파라미터와 dict 변환 | [views.py L7–25](https://github.com/kbh31506-cmd/moonProject1/blob/9fa0fa1991fe1192530a2b52025bcf6b31dddcc9/moon/views.py#L7-L25) |
| 등록·파일 URL | [L30–53](https://github.com/kbh31506-cmd/moonProject1/blob/9fa0fa1991fe1192530a2b52025bcf6b31dddcc9/moon/views.py#L30-L53) |
| 사진 유지 분기 | [L75–108](https://github.com/kbh31506-cmd/moonProject1/blob/9fa0fa1991fe1192530a2b52025bcf6b31dddcc9/moon/views.py#L75-L108) |
| 상태 집계 | [L120–149](https://github.com/kbh31506-cmd/moonProject1/blob/9fa0fa1991fe1192530a2b52025bcf6b31dddcc9/moon/views.py#L120-L149) |
| 테이블 구조 | [schema.sql](https://github.com/kbh31506-cmd/moonProject1/blob/main/sql/schema.sql) |

## 실행 검증과 한계

- 원본은 MySQL과 Django SQL cursor를 사용합니다. 클라우드에서 MySQL 연결에 실패해 원본 소스는 그대로 두고 Python 3.12 / Django 5.2.20 / 별도 SQLite 테스트 스키마에서 실행했습니다.
- 신규 등록/조회, 사진 경로·바이트 유지, 처리 현황, 테스트 행 삭제, 미존재 ID의 목록 리다이렉트, CSRF 없는 삭제 요청 403을 확인했습니다.
- 접수 삭제 시 사진 파일은 남습니다. 인증·권한 및 운영 환경은 미구현 또는 미검증이며, 실제 고객 데이터나 운영 서비스 실적과는 무관합니다.
- [전체 실행 증거](docs/demo/README.md) · [로컬 MySQL 실행 가이드](https://github.com/kbh31506-cmd/moonProject1/blob/main/README.md)
