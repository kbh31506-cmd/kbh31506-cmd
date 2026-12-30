# A/S 접수 및 이력 관리

**개인 프로젝트 · Django / MySQL**

수리 접수 정보와 사진, 처리 상태를 한곳에서 확인하는 개인 웹 프로젝트입니다. 접수부터 처리 완료까지의 흐름을 연결했습니다. 실제 고객사 운영 서비스가 아닌 로컬 학습 프로젝트입니다.

[소스 저장소](https://github.com/kbh31506-cmd/moonProject1) · [실행 화면](docs/demo/README.md) · [포트폴리오 PDF](docs/portfolio/portfolio.pdf) · [개발 노트](NOTES.md)

![접수 및 처리 현황 실제 화면](docs/demo/status-summary.png)

기존 로컬 실행 기록의 예시 데이터 (전체 3건, 처리중 2건, 처리완료 1건)입니다.

## 주요 기능

### 신규 접수·사진 첨부 및 상세 조회

고장 정보와 사진을 등록하면 목록에서 새 접수를 찾고 상세 정보를 확인할 수 있습니다.

![신규 접수 실제 시연](docs/demo/runtime-20261230/01-register.gif)

[MP4](docs/demo/runtime-20261230/01-register.mp4) · 테스트 데이터, 격리 SQLite

### 처리 상태 수정과 현황 집계

새 파일 없이 처리 상태만 바꾸면 기존 사진이 유지됩니다. 수정한 결과는 상세 및 집계 화면에 반영됩니다.

![상태 수정과 기존 사진 유지 실제 시연](docs/demo/runtime-20261230/02-status-retention.gif)

[MP4](docs/demo/runtime-20261230/02-status-retention.mp4) · 테스트 데이터, 격리 SQLite

## 구조 및 기술

Python / Django / Django Template / MySQL. 사진 파일은 파일 저장소에 두고 DB에는 이미지 경로를 기록합니다.

## 문제 해결

- 처리 상태만 수정하고 새 파일을 올리지 않으면 기존 이미지 경로를 유지합니다. 새 파일이 있을 때만 경로를 교체합니다.
- 상태값 앞뒤 공백을 제거한 뒤 집계하여 같은 상태가 서로 다른 값으로 분리되지 않도록 했습니다.

## 코드와 로컬 실행

[조회·등록·수정·집계 구현](https://github.com/kbh31506-cmd/moonProject1/blob/main/moon/views.py) · [설치·실행 안내](https://github.com/kbh31506-cmd/moonProject1/blob/main/README.md)

공개 코드는 개발용 DB 설정을 사용합니다. 원본 DB 접속 정보, 실제 고객 데이터 및 첨부파일은 공개 저장소에 포함하지 않았습니다. 실행 화면은 예시 데이터입니다.


## 클라우드 재실행 검증 (2026.12.30)

원본 MySQL 연결은 클라우드에서 실패하여 분리된 SQLite 테스트 DB로 호환성 실행을 진행했습니다. 원본 Django 코드를 변경하지 않고 신규 접수·조회·상태 변경·집계·삭제를 확인했습니다. 사진 경로와 저장한 파일의 SHA-256 해시가 상태 변경 전후에 일치했습니다. 삭제 후 첨부 파일이 남는 한계도 확인했습니다. [전체 실행 기록](docs/demo/README.md)을 참고하세요.
