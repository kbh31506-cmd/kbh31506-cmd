# 개발 노트 | 데이터와 파일의 경계

## 01. 처리 상태를 변경해도 사진을 잃지 않는 수정 조건

### 상황
A/S 접수에서 증상 사진의 역할은 상태와 다릅니다. 처리 중에서 처리완료로 바꾸더라도 고장 상황의 근거인 원래 사진은 남아 있어야 합니다. 수정 폼에서 파일을 다시 지정하지 않을 수 있으므로, 새 파일이 없다는 상태와 기존 사진을 제거하는 요청은 같은 것으로 취급하면 안 됩니다.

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

조회 결과가 없다면 목록으로 이동합니다. 사진이 있으면 파일 저장에 성공한 경로를 사용하고, 없으면 조회한 경로를 UPDATE 파라미터에 넣습니다. 원본에는 별도의 사진 제거 동작이 없습니다.

![수정 분기 도식](docs/diagrams/as-update-branch.png)

### 실제 검증
테스트 접수의 상태만 변경하고 상세 화면에서 동일 사진을 확인했습니다. 저장된 이미지 경로와 파일의 SHA-256 값도 수정 전후 같았습니다.

![검증 당시 전후 상세 비교](docs/demo/runtime-20261230/retention-compare.png)

[실제 시연](docs/demo/runtime-20261230/02-status-retention.mp4) · [코드](https://github.com/kbh31506-cmd/moonProject1/blob/9fa0fa1991fe1192530a2b52025bcf6b31dddcc9/moon/views.py#L75-L108)

## 02. 상태 이름에 공백이 들어오는 경우

원본 `statis` 함수는 목록을 모두 조회하고, 문자열이 있으면 `str(status_val).strip()`을 실행한 후 `처리완료` 및 `처리중` 포함 여부로 분류합니다. 이번에는 뒤 공백이 있는 상태를 포함해도 전체 3건, 처리중 1건, 처리완료 2건으로 표시됐습니다.

![실제 결과](docs/demo/runtime-20261230/07-status-summary.png)

포함 여부 검사만으로도 뒤 공백을 허용할 수 있으므로, 공백 제거 하나가 모든 문제를 해결했다거나 독립적인 성능 개선을 증명했다고 해석하지 않습니다. 알 수 없는 상태와 순서가 엇갈리는 복합 문자열은 향후 명시적인 상태 선택값·검증·DB 제약으로 보완할 수 있습니다.

## 03. 초기 발표자료와 현재 구현을 대조하며 확인한 사항

초기 발표자료에는 수정 화면에서 `member.job`을 읽는 문제와 상세 화면의 스키마 불일치가 기술되어 있습니다. 현재 코드에서는 status를 읽고 고객명, 연락처, 제품 분류, 사진, 의견을 조회합니다. 초기 오류 자체를 이번 테스트에서 재현한 것은 아니므로, 현재 바인딩이 정상 동작한다는 검증과 과거 문제 설명을 구분했습니다.

## 04. 남은 작업

- 파일과 DB 저장은 하나의 원자적 트랜잭션이 아닙니다. DB 실패 시 고아 파일이 남을 수 있습니다.
- 삭제된 접수의 파일 청소는 구현되지 않았습니다. 파일 공유 여부 및 참조를 먼저 확인하는 정책이 필요합니다.
- 관리 화면은 인증·권한 제어를 추가해야 합니다. 현재 CSRF 토큰 검증은 인증과 별개입니다.
- 상태값을 정해진 집합으로 제한하고, 검색·페이징·DB 집계 및 MySQL 기반 검증을 보강할 수 있습니다.
- 원본 MySQL 접속은 이번 클라우드에서 실패했습니다. SQLite 호환 테스트는 동일 SQL 및 UI 흐름을 확인한 것이며 MySQL 동작을 보증하지 않습니다.

[프로젝트 개요](README.md) · [실행 화면](docs/demo/README.md) · [소스](https://github.com/kbh31506-cmd/moonProject1)
