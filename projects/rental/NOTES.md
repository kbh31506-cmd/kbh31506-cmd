# 동네 빌림 | 개발 노트

## 요청 순서와 응답 순서가 다른 경우

**문제:** 최근 30일을 선택한 직후 최근 6개월을 선택하면 네트워크 지연으로 30일의 응답이 나중에 도착할 수 있습니다.

**해결:** 요청별 순번을 저장하고 마지막으로 선택한 요청과 일치하는 응답만 평균 평점, 후기 건수 및 목록에 반영합니다. 이전 응답은 무시합니다.

[응답 순서 설명도 (실행 캡처가 아닌 예상 상황 설명)](docs/demo/review-request-order.png)

![내가 작성한 후기 실제 화면](docs/demo/cover.jpg)

위 실제 화면은 작성한 후기 목록이며, 비동기 응답 지연 장애가 재현된 화면은 아닙니다.

### 응답 순서 재현 (2026.12.30)

실제 30일 응답을 테스트에서 1.4초 지연시킨 다음 6개월을 선택했습니다. 늦은 30일 응답이 도착한 뒤에도 마지막 선택값이 유지됐습니다.

![실제 Chromium 녹화: 이전 응답 도착 이후 마지막 선택 유지](docs/demo/runtime-20261230/review-race.gif)

[MP4 화면 녹화](docs/demo/runtime-20261230/review-race.mp4) · 테스트 데이터 사용

## 기간 조회 기준

물품 상태가 시간에 따라 바뀔 수 있으므로 후기 작성일 대신 실제 대여 반납일을 기준으로 조회합니다.

## 후기 중복과 권한

반납 완료된 대여 건과 작성자를 서버에서 확인합니다. 대여 식별자를 기준으로 후기 1개만 허용하는 DB 제약으로 중복을 방지합니다.

## 결제

소유자 대여 승인 이후 결제를 진행합니다. 실제 승인 흐름에서는 서버가 주문 정보와 금액을 확인해 토스페이먼츠 승인 API를 호출하며, 이미 처리된 주문은 재승인을 요청하지 않습니다. 시연 모드는 실제 카드 승인 대신 완료 요청으로 대여 상태를 변경합니다.

[후기 PR](https://github.com/CBY000724/share-platform/pull/144) · [찜 PR](https://github.com/CBY000724/share-platform/pull/130) · [결제 관련 커밋](https://github.com/CBY000724/share-platform/commit/2cedd10691e97a613911fcdbfed301684208cb06)

## 담당 코드 바로 보기

- [후기 서비스](https://github.com/CBY000724/share-platform/blob/feature/review-new/project/src/main/java/com/example/project/review/service/ReviewService.java)
- [기간별 조회 JavaScript](https://github.com/CBY000724/share-platform/blob/feature/review-new/project/src/main/resources/static/js/review/review-summary.js)
- [테스트 결제 서비스](https://github.com/CBY000724/share-platform/blob/feature/review-new/project/src/main/java/com/example/project/payment/service/RentalPaymentService.java)
- [담당 브랜치](https://github.com/CBY000724/share-platform/tree/feature/review-new)

## 2026.12.30 실제 클라우드 재검증

develop 원본을 Java 25, Spring Boot 4.1.2, Gradle 9.8.2로 빌드하여 H2 메모리 테스트 환경에서 실행했습니다. 후기 기간별 수치, 후기 작성·수정·삭제 및 중복 요청, 타인 요청 차단, 찜 등록·해제 및 본인 물품 차단, 로컬 결제 완료와 금액 위조 거절을 확인했습니다. 테스트 브라우저에서 실제 최근 30일 조회 응답만 지연시킨 후 최근 6개월로 조건을 바꿔도 마지막 선택 결과가 유지됐습니다. 이는 통제된 재현이며 운영 장애 발생 이력이나 성능 개선 수치가 아닙니다. [기능별 시연](docs/demo/README.md)

원본 테스트 80개는 최초 50개가 통과했고, 공식 Mockito 에이전트를 격리 환경에 설정한 재실행에서 54개 통과·26개 실패였습니다. 결제 관련 테스트 6개는 별도 실행에서 모두 통과했습니다. 전체 테스트 성공을 의미하지 않으며, 기존 기대값과 현재 시드·경로 간 불일치 등의 실패는 그대로 남겨뒀습니다.

## 설계 판단 1. 평점과 이용 시점을 일치시키기

![작성과 조회 데이터 흐름 설명도](docs/portfolio/diagrams/review-data.png)

후기는 반납 이후 작성되지만 작성일까지의 간격은 이용자마다 다를 수 있습니다. 따라서 ReviewPeriod에서 전체·30일·6개월 조건을 계산하고, ReviewRepository에서 rental.returnedAt을 기준으로 COUNT와 AVG를 계산합니다. 동일 기간 목록도 그 조건을 사용하므로 화면의 평점과 후기 집합이 일치하도록 구성했습니다.

- [ReviewPeriod.java](https://github.com/CBY000724/share-platform/blob/47bb994518833472413a65fc5598ebfe2b4dd292/project/src/main/java/com/example/project/review/dto/ReviewPeriod.java#L10-L15)
- [ReviewRepository.java](https://github.com/CBY000724/share-platform/blob/47bb994518833472413a65fc5598ebfe2b4dd292/project/src/main/java/com/example/project/review/repository/ReviewRepository.java#L16-L37)

## 설계 판단 2. 두 응답 경로의 순서 문제

![실제 지연 조건을 바탕으로 만든 순서 도식](docs/portfolio/diagrams/review-race.png)

요약 응답은 JSON이고 상세 후기 목록은 서버 렌더링 HTML입니다. 두 브라우저 처리 코드에 요청 번호를 두고, 이전 요청의 성공·실패가 마지막 선택 결과를 바꾸지 않도록 했습니다. 독립 검증에서는 실제 30일 HTTP 200 응답을 1.4초 지연했으며 JSON과 HTML 각각 6개월 선택이 유지됐습니다. 통제된 동작 검증이지 운영 응답시간 또는 성능 개선 주장으로 해석해서는 안 됩니다.

## 설계 판단 3. 중복 데이터와 권한 경계

[ReviewService](https://github.com/CBY000724/share-platform/blob/47bb994518833472413a65fc5598ebfe2b4dd292/project/src/main/java/com/example/project/review/service/ReviewService.java#L41-L92)는 대여자/현재 사용자, 반납 상태, 입력 조건을 확인합니다. [ReviewEntity](https://github.com/CBY000724/share-platform/blob/47bb994518833472413a65fc5598ebfe2b4dd292/project/src/main/java/com/example/project/review/entity/ReviewEntity.java#L11-L34)의 rental_id UNIQUE로 동시 요청의 중복 저장도 제한합니다. 독립 시연에서는 등록 후 동일 rentalId 요청 시 같은 ID로 이동했고 타인 요청은 403을 반환했습니다. 찜에는 사용자·물품 복합 UNIQUE와 자기 소유 물품 제한을 함께 사용합니다.

## 설계 판단 4. 결제 상태를 화면 버튼이 아닌 서버에서 판단

![결제 흐름 설명도](docs/portfolio/diagrams/payment-state.png)

준비 요청부터 현재 대여 상태와 권한을 검증하고, 서버가 보관한 주문 및 금액을 대조합니다. 승인 요청의 결제 완료 여부를 확인하여 재승인을 방지하며, 불확실한 승인 결과의 조회 경로도 코드에 있습니다. 실제 시연은 H2 로컬 결제에서 6,000원 정상 요청과 위조 요청(409)을 비교했습니다. 외부 API를 호출한 결과나 실결제 성공을 주장하지 않습니다.

![기존 시연의 실제 토스 테스트 결제창](docs/demo/original-presentation/toss-test-payment-window.png)

2026.12.31 원본 재실행에서 결제 전 확인창과 6,000원 주문 준비(HTTP 200)는 확인했지만 외부 토스 SDK/API 연결 오류로 결제수단 선택창을 새로 캡처하지 못했습니다. 위 이미지는 기존 발표자료 49쪽의 실제 테스트 결제창이며, 새 실행이나 실제 결제 성공으로 해석하지 않습니다.

[결제 서비스](https://github.com/CBY000724/share-platform/blob/47bb994518833472413a65fc5598ebfe2b4dd292/project/src/main/java/com/example/project/payment/service/RentalPaymentService.java#L50-L159)
