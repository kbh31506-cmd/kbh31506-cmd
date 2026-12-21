<p align="center">
  <img src="assets/profile-banner.png" alt="Moon Seunghyeon · Developer Portfolio" width="100%">
</p>

# 문승현 · Moon Seunghyeon

Java와 Spring Boot로 웹 서비스를 만드는 신입 개발자입니다. 팀 프로젝트에서는 브라우저에서 보이는 화면부터 서버가 요청을 처리하고 데이터를 저장하는 과정까지 연결해 개발했습니다.

## 대표 프로젝트 · 동네 빌림

캠핑용품이나 공구처럼 가끔 필요한 물건을 이웃에게 빌리는 4인 팀 프로젝트입니다. 팀은 **물품 등록·검색 → 대여 신청·승인 → 결제 → 반납 → 후기 작성** 흐름을 만들었습니다. 저는 이 가운데 **후기·평점 조회, 찜 목록, 토스페이먼츠 테스트 결제 연동**을 맡았습니다.

[![Team repository](https://img.shields.io/badge/Team_repository-243B5A?style=for-the-badge&logo=github)](https://github.com/CBY000724/share-platform)
[![My implementation](https://img.shields.io/badge/My_implementation-13747D?style=for-the-badge)](https://github.com/CBY000724/share-platform/blob/feature/review-new/README.md)

| 내가 맡은 기능 | 핵심 구현 | 변경 기록 |
| --- | --- | --- |
| 기간별 후기·평점 | 실제 반납일을 기준으로 전체·최근 30일·최근 6개월의 평균 별점과 후기 수를 조회 | [후기·평점 PR #144](https://github.com/CBY000724/share-platform/pull/144) |
| 토스페이먼츠 테스트 결제 | 서버에서 주문번호와 금액을 검증하고, 이미 완료된 승인 요청은 저장된 결과를 반환 | [결제 연동 커밋](https://github.com/CBY000724/share-platform/commit/2cedd10691e97a613911fcdbfed301684208cb06) |
| 회원별 찜 목록 | 내가 찜한 물건을 카테고리별로 조회하고, 직접 등록한 물건은 찜하지 못하도록 처리 | [찜 화면 PR #130](https://github.com/CBY000724/share-platform/pull/130) |

### 문제 해결 01 · 선택한 기간과 다른 평점이 보이지 않도록

이용자가 **최근 30일 → 최근 6개월** 버튼을 빠르게 누르면, 먼저 보낸 30일 요청의 결과가 더 늦게 도착할 수 있습니다. 결과를 도착 순서대로 화면에 그리면 선택 버튼은 6개월인데 별점과 후기 수는 30일 기준으로 바뀝니다. 그래서 요청마다 번호를 붙이고, **마지막으로 보낸 요청의 결과만** 화면에 반영했습니다. 기간 자체는 후기 작성일이 아니라 실제 반납일을 기준으로 계산합니다.

### 문제 해결 02 · 결제가 끝난 주문을 다시 승인하지 않도록

같은 주문을 두 탭에 열어두면 한 탭에서 결제를 끝낸 뒤에도 다른 탭에 결제 버튼이 남아 있을 수 있습니다. 서버는 화면의 버튼이 아니라 **저장된 주문 상태**를 확인합니다. 이미 결제한 주문의 새 결제 요청은 막고, 같은 승인 요청이 다시 들어오면 결제사에 재요청하지 않고 처음 저장한 완료 결과를 반환합니다.

> 토스페이먼츠 테스트 환경에서 연동했으며, 실제 카드 청구는 하지 않았습니다.

## 개인 프로젝트 · A/S 접수 관리

Django와 MySQL로 A/S 접수 내용을 등록하고, 첨부 사진과 처리 상태를 관리하는 웹 화면을 만들었습니다. 접수 상태만 수정할 때 새 사진을 첨부하지 않아도 **기존 사진을 유지**하도록 처리했습니다.

- [DogTest](https://github.com/kbh31506-cmd/DogTest) · HTML, CSS, JavaScript로 만든 반려견 디지털 카드. 모바일 화면과 운영체제의 동작 줄이기 설정을 고려했습니다.

## 사용 기술

| 구분 | 기술 |
| --- | --- |
| 동네 빌림 | Java · Spring Boot · Spring Data JPA · Thymeleaf · JavaScript · H2(개발·테스트) |
| A/S 접수 관리 | Python · Django · MySQL |
| 협업 | Git · GitHub |

