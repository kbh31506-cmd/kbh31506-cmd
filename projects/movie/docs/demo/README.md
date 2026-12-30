# 영화 목록 웹 | 실제 실행 화면

2026.12.30 원본 소스로 새 JAR를 빌드하여 격리된 JDK 25·H2 테스트 환경에서 실제 브라우저로 확인했습니다. 원본 코드와 DB는 변경하지 않았으며 가상의 영화 정보와 테스트용 포스터를 사용했습니다.

## 영화 등록과 상세 조회

![등록 후 상세 조회](runtime-20261230/01-register.gif)

[MP4 영상](runtime-20261230/01-register.mp4)

## 영화 수정 및 페이지 이동

![장르와 설명 수정, 기존 포스터 유지, 2페이지 조회](runtime-20261230/02-update-pagination.gif)

[MP4 영상](runtime-20261230/02-update-pagination.mp4)

## 목록 및 모바일 조회

![영화 목록](runtime-20261230/01-list.png)

[2페이지 실제 화면](runtime-20261230/06-page2.png) · [모바일 390×844](runtime-20261230/07-mobile.png)

기존 CI의 JAR도 구동했으며, 신규 클라우드 빌드 및 원본 JUnit 2개 통과를 확인했습니다. 포스터 URL 및 누락 경로 관련 기존 결함은 [프로젝트 상세](../../README.md#확인한-개선점)에 별도 기록했습니다.

[프로젝트 상세](../../README.md) · [원본 코드](https://github.com/kbh31506-cmd/4stepProject)
