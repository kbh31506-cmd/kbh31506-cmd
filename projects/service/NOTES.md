# A/S 접수 관리 | 개발 노트

## 상태만 변경할 때 기존 첨부 유지

**상황:** 신규 사진 없이 처리 상태만 수정하는 경우 기존 이미지 경로를 빈 값으로 덮어쓰지 않아야 합니다.

**해결:** 수정 요청에 새 파일이 있을 때만 저장 및 경로를 교체하고, 새 파일이 없으면 기존 경로를 유지합니다.

**검증:** 예시 접수 건에서 새 파일을 첨부하지 않고 처리 완료로 변경한 뒤 상세 화면의 기존 이미지가 유지되는 것을 확인했습니다.

![상태 수정 후 첨부 유지 확인](docs/demo/attachment-retention.png)

## 집계 상태 공백

DB에서 읽은 상태값의 앞뒤 공백을 제거한 뒤 집계하여 '처리중'과 '처리중 '을 같은 상태로 처리합니다.

[관련 구현](https://github.com/kbh31506-cmd/moonProject1/blob/main/moon/views.py) · [실행 안내](https://github.com/kbh31506-cmd/moonProject1/blob/main/README.md)
