# A/S 접수 및 이력 관리

**개인 프로젝트 · Django / MySQL**

수리 접수 정보와 사진, 처리 상태를 한곳에서 확인하는 개인 웹 프로젝트입니다. 접수부터 처리 완료까지의 흐름을 연결했습니다. 실제 고객사 운영 서비스가 아닌 로컬 학습 프로젝트입니다.

[소스 저장소](https://github.com/kbh31506-cmd/moonProject1) · [실행 화면](docs/demo/README.md) · [포트폴리오 PDF](docs/portfolio/portfolio.pdf) · [개발 노트](NOTES.md)

![접수 및 처리 현황 실제 화면](docs/demo/status-summary.png)

기존 로컬 실행 기록의 예시 데이터 (전체 3건, 처리중 2건, 처리완료 1건)입니다.

## 주요 기능

- 접수 목록·상세 조회
- 신규 접수 및 고장 사진 첨부
- 상태 수정과 처리 현황 집계

## 구조 및 기술

Python / Django / Django Template / MySQL. 사진 파일은 파일 저장소에 두고 DB에는 이미지 경로를 기록합니다.

## 문제 해결

- 처리 상태만 수정하고 새 파일을 올리지 않으면 기존 이미지 경로를 유지합니다. 새 파일이 있을 때만 경로를 교체합니다.
- 상태값 앞뒤 공백을 제거한 뒤 집계하여 같은 상태가 서로 다른 값으로 분리되지 않도록 했습니다.

## 코드와 로컬 실행

[조회·등록·수정·집계 구현](https://github.com/kbh31506-cmd/moonProject1/blob/main/moon/views.py) · [설치·실행 안내](https://github.com/kbh31506-cmd/moonProject1/blob/main/README.md)

공개 코드는 개발용 DB 설정을 사용합니다. 원본 DB 접속 정보, 실제 고객 데이터 및 첨부파일은 공개 저장소에 포함하지 않았습니다. 실행 화면은 예시 데이터입니다.

