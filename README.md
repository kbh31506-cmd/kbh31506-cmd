# 문승현 · Moon Seunghyeon

**Java · Spring Boot 웹 개발**

[대표 프로젝트](#대표-프로젝트) · [사용 기술](#사용-기술)

---

## 대표 프로젝트

### 🏕️ 동네 빌림

이웃에게 캠핑용품이나 공구를 빌리는 4인 팀 프로젝트입니다. **후기·평점 조회, 토스페이먼츠 테스트 결제 연동, 찜 화면 개선**을 맡았습니다.

[**팀 전체 저장소**](https://github.com/CBY000724/share-platform) · [**내 구현 상세 README**](https://github.com/CBY000724/share-platform/blob/feature/review-new/README.md)

#### ⭐ 실제 반납일로 나눠 보는 평점

대여 물품은 여러 사람이 돌려 쓰기 때문에 같은 물건도 시간이 지나며 상태가 달라질 수 있습니다. 후기 작성일 대신 **실제 반납일**을 기준으로 전체·최근 30일·최근 6개월의 평균 별점과 후기 수를 조회하도록 만들었습니다.

- **서버:** 선택한 기간을 반납일 조건으로 적용해 평점과 후기 수를 집계합니다.
- **화면:** 30일 버튼을 누른 직후 6개월을 눌러도, 먼저 보낸 응답이 나중에 도착해 최신 결과를 덮지 않도록 요청 번호를 비교합니다.

[병합된 PR #144](https://github.com/CBY000724/share-platform/pull/144) · [평점 조회 화면 코드](https://github.com/CBY000724/share-platform/blob/feature/review-new/project/src/main/resources/static/js/review/review-summary.js#L29-L56)

#### 💳 승인 요청이 반복돼도 결제사에는 한 번만

토스페이먼츠 승인에 **서버에 저장된 주문번호와 확정 금액**을 사용합니다. 같은 주문의 승인 요청이 다시 들어오면, 저장된 결제 완료 시각을 확인해 성공 결과를 반환하고 결제사에 다시 요청하지 않습니다.

- 테스트 코드에는 같은 승인 요청을 두 번 보낸 뒤, **결제사 승인 호출이 한 번인지** 확인하는 사례를 넣었습니다. 실제 카드 청구는 하지 않았습니다.

[결제 연동 커밋](https://github.com/CBY000724/share-platform/commit/2cedd10691e97a613911fcdbfed301684208cb06) · [승인 처리 코드](https://github.com/CBY000724/share-platform/blob/feature/review-new/project/src/main/java/com/example/project/payment/service/RentalPaymentService.java#L131-L152) · [중복 승인 테스트 코드](https://github.com/CBY000724/share-platform/blob/feature/review-new/project/src/test/java/com/example/project/payment/RentalPaymentTests.java#L120-L126)

**함께 작업한 기능:** [찜 목록 화면 개선 PR #130](https://github.com/CBY000724/share-platform/pull/130)

---

### 🧰 개인 작업 · A/S 접수 관리

Django와 MySQL로 접수 내역과 첨부 사진을 관리하는 화면을 만들었습니다. 처리 상태만 바꿀 때는 사진을 다시 올리지 않아도 기존 첨부가 유지되도록 했습니다.

---

## 사용 기술

**동네 빌림**  
![Java](https://img.shields.io/badge/Java-B74629?style=flat-square&logo=openjdk&logoColor=white)
![Spring Boot](https://img.shields.io/badge/Spring_Boot-386C24?style=flat-square&logo=springboot&logoColor=white)
![Spring Data JPA](https://img.shields.io/badge/Spring_Data_JPA-256A4B?style=flat-square&logo=spring&logoColor=white)
![Thymeleaf](https://img.shields.io/badge/Thymeleaf-175E4B?style=flat-square&logo=thymeleaf&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=28231A)
![H2](https://img.shields.io/badge/H2-335C94?style=flat-square)

**A/S 접수 관리**  
![Python](https://img.shields.io/badge/Python-306998?style=flat-square&logo=python&logoColor=white)
![Django](https://img.shields.io/badge/Django-185540?style=flat-square&logo=django&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-266481?style=flat-square&logo=mysql&logoColor=white)

**별도로 배운 기술**  
![React](https://img.shields.io/badge/React-B5E9F8?style=flat-square&logo=react&logoColor=184358)
