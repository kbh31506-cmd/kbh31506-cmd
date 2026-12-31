# 개발 노트 | 데이터와 파일의 경계

## 01. 처리 상태를 변경해도 사진을 잃지 않는 수정 조건

### 상황
처리 상태를 변경하더라도 고장 증상을 보여 주는 기존 사진은 남아 있어야 합니다. 수정 폼에서 파일을 다시 지정하지 않는 경우를 고려해 새 파일 미첨부와 기존 사진 삭제를 구분할 필요가 있었습니다.

### 원본 구현
```python
member = _fetch_one("SELECT profile_image FROM members WHERE id = %s", [member_id])
if member is None:
    return redirect("moons:list")

if profile_image:
    fs = FileSystemStorage()
    filename = fs.save(profile_image.name, profile_image)
    image_url = fs.url(filename)
else:
    image_url = member['profile_image']
```

해당 접수 행이 없으면 목록으로 이동합니다. 새 사진이 있으면 저장 후 반환된 URL을 사용하고, 없으면 기존 URL을 UPDATE 파라미터에 전달합니다. 별도의 사진 제거 기능은 구현하지 않았습니다.

![수정 분기 도식](docs/diagrams/as-update-branch.png)

### 실제 검증
테스트 접수의 상태만 변경한 뒤 상세 화면에서 사진이 유지되는지 확인했습니다. 수정 전후 이미지 URL과 저장 파일의 SHA-256 해시도 일치했습니다.

![검증 당시 전후 상세 비교](docs/demo/runtime-20261230/retention-compare.png)

[실제 시연](docs/demo/runtime-20261230/02-status-retention.mp4) · [코드](https://github.com/kbh31506-cmd/moonProject1/blob/9fa0fa1991fe1192530a2b52025bcf6b31dddcc9/moon/views.py#L75-L108)

## 02. 상태 이름에 공백이 들어오는 경우

`statis` 함수에서 전체 목록을 조회한 뒤 상태값이 있으면 `str(status_val).strip()`으로 앞뒤 공백을 제거하고 `처리완료` 또는 `처리중`이 포함됐는지 확인합니다. 뒤에 공백이 있는 상태값을 포함한 테스트에서는 전체 3건, 처리중 1건, 처리완료 2건이 표시됐습니다.

![실제 결과](docs/demo/runtime-20261230/07-status-summary.png)

키워드 포함 여부만 검사해도 뒤 공백이 있는 값은 분류되므로, 공백 제거만으로 집계 오류를 해결했다고 단정할 수 없습니다. 알 수 없는 상태값이나 두 키워드가 섞인 문자열은 정해진 상태 선택값과 유효성 검사, DB 제약을 추가해 보완할 수 있습니다.

## 03. 초기 발표자료와 현재 구현을 대조하며 확인한 사항

초기 발표자료에서는 수정 화면의 `member.job` 참조와 상세 화면의 스키마 불일치를 문제로 기록했습니다. 현재 코드는 status를 참조하고 고객명, 연락처, 제품 분류, 사진, 의견을 조회합니다. 이번 테스트에서는 과거 오류를 다시 재현하지 않았으며 현재 데이터가 화면에 정상 표시되는지 확인했습니다.

## 04. 남은 작업

- 사진 저장과 DB 갱신은 하나의 트랜잭션으로 묶여 있지 않아 DB 처리 실패 시 참조되지 않는 파일이 남을 수 있습니다.
- 접수 삭제 시 파일을 정리하는 기능은 미구현입니다. 파일을 삭제하기 전에 공유 여부와 다른 접수에서 참조하는지 확인해야 합니다.
- 관리 화면은 인증·권한 제어를 추가해야 합니다. 현재 CSRF 토큰 검증은 인증과 별개입니다.
- 상태값을 정해진 집합으로 제한하고, 검색·페이징·DB 집계 및 MySQL 기반 검증을 보강할 수 있습니다.
- 클라우드에서 원본 MySQL에 연결하지 못했습니다. SQLite로 동일 SQL과 화면 동작을 확인했지만 MySQL에서 정상 실행되는지는 아직 검증하지 못했습니다.

[프로젝트 개요](README.md) · [실행 화면](docs/demo/README.md) · [소스](https://github.com/kbh31506-cmd/moonProject1)
