# 영화 목록 웹 | 실제 실행 화면

2026.12.30 원본 코드로 새 JAR를 빌드하고 격리된 JDK 25·H2 테스트 환경에서 브라우저로 실행했습니다. 원본 코드와 DB는 변경하지 않았으며 가상의 영화 정보와 테스트용 포스터를 사용했습니다.

## 영화 등록과 상세 조회

![등록 후 상세 조회](runtime-20261230/01-register.gif)

[MP4 영상](runtime-20261230/01-register.mp4)

## 영화 수정 및 페이지 이동

![장르와 설명 수정, 기존 포스터 유지, 2페이지 조회](runtime-20261230/02-update-pagination.gif)

[MP4 영상](runtime-20261230/02-update-pagination.mp4)

## 목록 및 모바일 조회

![영화 목록](runtime-20261230/01-list.png)

[2페이지 실제 화면](runtime-20261230/06-page2.png) · [모바일 390×844](runtime-20261230/07-mobile.png)

기존 CI에서 생성된 JAR도 실행했습니다. 클라우드에서 새로 빌드했으며 원본 JUnit 테스트 2개 모두 통과했습니다. 포스터 URL과 누락 경로의 문제는 [프로젝트 상세](../../README.md#확인한-개선점)에 별도 기록했습니다.

[프로젝트 상세](../../README.md) · [원본 코드](https://github.com/kbh31506-cmd/4stepProject)

## 실제 검증 화면별 설명

| 실제 파일 | 검증 내용 |
|---|---|
| [01-list.png](runtime-20261230/01-list.png) | 목록 화면에 영화 카드와 테스트 포스터 표시 |
| [03-detail.png](runtime-20261230/03-detail.png) | 신규 등록 데이터 상세 조회 |
| [05-updated.png](runtime-20261230/05-updated.png) | 영화 정보 변경 뒤 기존 포스터 유지 |
| [06-page2.png](runtime-20261230/06-page2.png) | 전체 6건 중 두 번째 페이지의 1건 |
| [07-mobile.png](runtime-20261230/07-mobile.png) | 390px 모바일 화면 목록 표시 |

[페이징 원리와 개발 노트](../../NOTES.md) · [개별 PDF](../portfolio/portfolio.pdf)
