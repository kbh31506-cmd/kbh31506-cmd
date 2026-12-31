# 동네 빌림 | 개발 노트

## 요청 순서와 응답 순서가 다른 경우

**문제:** 최근 30일을 선택한 직후 최근 6개월로 바꾸면 네트워크 지연으로 먼저 보낸 30일 조회 응답이 나중에 도착할 수 있습니다.

**해결:** 요청마다 순번을 저장하고 최신 요청과 순번이 일치할 때만 평균 평점, 후기 건수, 목록을 갱신합니다. 이전 응답은 반영하지 않습니다.

[응답 순서 설명도 (실행 캡처가 아닌 예상 상황 설명)](docs/demo/review-request-order.png)

![내가 작성한 후기 실제 화면](docs/demo/cover.jpg)

위 화면은 실제 작성 후기 목록입니다. 응답 지연 상황을 재현한 화면은 아닙니다.

### 응답 순서 재현 (2026.12.30)

테스트 환경에서 30일 조회 응답을 1.4초 늦추고 6개월을 선택했습니다. 먼저 보낸 응답이 나중에 도착하더라도 6개월 조회 결과가 유지되는 것을 확인했습니다.

![실제 Chromium 녹화: 이전 응답 도착 이후 마지막 선택 유지](docs/demo/runtime-20261230/review-race.gif)

[MP4 화면 녹화](docs/demo/runtime-20261230/review-race.mp4) · 테스트 데이터 사용

## 기간 조회 기준

물품 상태는 시간에 따라 달라질 수 있습니다. 후기 작성일보다 실제 이용 시점에 가까운 반납일을 조회 기준으로 삼았습니다.

## 후기 중복과 권한

서버에서 작성자와 대여 건의 반납 완료 여부를 확인합니다. DB는 대여 ID별로 후기를 한 개만 허용해 중복 저장을 막습니다.

## 결제

소유자가 대여를 승인한 뒤 결제를 진행할 수 있습니다. 실제 연동 코드에서는 서버가 주문 정보와 금액을 검증한 후 토스페이먼츠 승인 API를 호출하며 이미 처리된 주문은 다시 승인하지 않습니다. 시연 모드는 카드 승인 없이 완료 요청만으로 대여 상태를 바꿉니다.

[후기 PR](https://github.com/CBY000724/share-platform/pull/144) · [찜 PR](https://github.com/CBY000724/share-platform/pull/130) · [결제 관련 커밋](https://github.com/CBY000724/share-platform/commit/2cedd10691e97a613911fcdbfed301684208cb06)

## 담당 코드 바로 보기

- [후기 서비스](https://github.com/CBY000724/share-platform/blob/feature/review-new/project/src/main/java/com/example/project/review/service/ReviewService.java)
- [기간별 조회 JavaScript](https://github.com/CBY000724/share-platform/blob/feature/review-new/project/src/main/resources/static/js/review/review-summary.js)
- [테스트 결제 서비스](https://github.com/CBY000724/share-platform/blob/feature/review-new/project/src/main/java/com/example/project/payment/service/RentalPaymentService.java)
- [담당 브랜치](https://github.com/CBY000724/share-platform/tree/feature/review-new)

## 2026.12.30 실제 클라우드 재검증

develop 원본을 Java 25, Spring Boot 4.1.2, Gradle 9.8.2 환경에서 빌드하고 별도 H2 메모리 DB로 실행했습니다. 기간별 조회 수치, 후기 작성·수정·삭제 및 중복 요청, 타인의 요청 차단, 찜 등록·해제 및 본인 물품 차단, 로컬 결제 완료와 금액 변조 요청 거절을 검증했습니다. 테스트 브라우저에서 최근 30일 응답을 늦춘 뒤 6개월을 선택해도 마지막 조회 결과가 유지됐습니다. 의도적으로 지연을 만든 테스트로, 운영 장애 이력이나 성능 개선 수치는 아닙니다. [기능별 시연](docs/demo/README.md)

원본 테스트 80개 중 최초 50개가 통과했습니다. 격리 환경에 공식 Mockito 에이전트를 설정하고 재실행한 결과는 54개 통과, 26개 실패였습니다. 결제 관련 테스트 6개는 별도로 실행해 모두 통과했습니다. 전체 테스트가 통과한 것은 아니며, 기존 기대값과 현재 초기 데이터·경로의 불일치 등 남은 실패는 수정하지 않았습니다.

## 설계 판단 1. 평점과 이용 시점을 일치시키기

![작성과 조회 데이터 흐름 설명도](docs/portfolio/diagrams/review-data.png)

반납이 끝나도 실제 후기 작성까지 걸리는 시간은 이용자마다 다릅니다. ReviewPeriod에서 전체·30일·6개월 조건을 계산하고 ReviewRepository에서 rental.returnedAt을 기준으로 COUNT와 AVG를 조회합니다. 목록에도 같은 기간 조건을 적용해 표시 평점과 후기 집합이 일치하도록 했습니다.

- [ReviewPeriod.java](https://github.com/CBY000724/share-platform/blob/47bb994518833472413a65fc5598ebfe2b4dd292/project/src/main/java/com/example/project/review/dto/ReviewPeriod.java#L10-L15)
- [ReviewRepository.java](https://github.com/CBY000724/share-platform/blob/47bb994518833472413a65fc5598ebfe2b4dd292/project/src/main/java/com/example/project/review/repository/ReviewRepository.java#L16-L37)

## 설계 판단 2. 두 응답 경로의 순서 문제

![실제 지연 조건을 바탕으로 만든 순서 도식](docs/portfolio/diagrams/review-race.png)

평점·건수 요약은 JSON, 상세 후기 목록은 서버에서 렌더링한 HTML을 받습니다. 두 처리 코드에서 요청 순번을 비교해 이전 요청의 응답이나 오류가 마지막 선택 결과를 바꾸지 않도록 했습니다. 별도 테스트에서는 30일 HTTP 200 응답을 1.4초 늦췄으며 JSON과 HTML 모두 6개월 선택이 유지됐습니다. 응답 순서를 의도적으로 바꾼 기능 테스트이며 운영 서버의 응답 시간이나 성능 개선을 측정한 것은 아닙니다.

## 설계 판단 3. 중복 데이터와 권한 경계

[ReviewService](https://github.com/CBY000724/share-platform/blob/47bb994518833472413a65fc5598ebfe2b4dd292/project/src/main/java/com/example/project/review/service/ReviewService.java#L41-L92)는 대여자/현재 사용자, 반납 상태, 입력 조건을 확인합니다. [ReviewEntity](https://github.com/CBY000724/share-platform/blob/47bb994518833472413a65fc5598ebfe2b4dd292/project/src/main/java/com/example/project/review/entity/ReviewEntity.java#L11-L34)의 rental_id UNIQUE로 동시 요청의 중복 저장도 제한합니다. 독립 시연에서는 등록 후 동일 rentalId 요청 시 같은 ID로 이동했고 타인 요청은 403을 반환했습니다. 찜에는 사용자·물품 복합 UNIQUE와 자기 소유 물품 제한을 함께 사용합니다.

## 설계 판단 4. 결제 상태를 화면 버튼이 아닌 서버에서 판단

![결제 흐름 설명도](docs/portfolio/diagrams/payment-state.png)

결제 준비 요청부터 현재 대여 상태와 권한을 확인하고 서버에 저장된 주문 및 금액을 대조합니다. 이미 완료한 결제는 다시 승인하지 않으며, 승인 결과가 불확실할 때 조회하는 경로도 구현되어 있습니다. H2 로컬 결제 시연에서는 6,000원 정상 요청과 변조 요청(HTTP 409)을 비교했습니다. 외부 승인 API나 실결제 결과는 검증하지 않았습니다.

![기존 시연의 실제 토스 테스트 결제창](docs/demo/original-presentation/toss-test-payment-window.png)

2026.12.31 원본을 다시 실행해 결제 전 확인창과 6,000원 주문 준비(HTTP 200)를 확인했습니다. 다만 외부 토스 SDK/API 연결 오류로 결제 수단 선택창은 새로 캡처하지 못했습니다. 위 화면은 기존 발표 자료 49쪽에 수록된 실제 테스트 결제창이며 이번 실행 결과나 실결제 성공 화면은 아닙니다.

[결제 서비스](https://github.com/CBY000724/share-platform/blob/47bb994518833472413a65fc5598ebfe2b4dd292/project/src/main/java/com/example/project/payment/service/RentalPaymentService.java#L50-L159)
