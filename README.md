# 문승현 · Moon Seunghyeon

안녕하세요. **Java와 Spring Boot를 중심으로 웹 개발을 공부하고 있는 문승현입니다.**  
예상과 다르게 동작하는 기능을 만나면, 어떤 상황에서 문제가 생기는지부터 다시 확인하는 편입니다.

![Java](https://img.shields.io/badge/Java-B74629?style=flat-square)
![Spring Boot](https://img.shields.io/badge/Spring_Boot-386C24?style=flat-square&logo=springboot&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=28231A)
![Python](https://img.shields.io/badge/Python-306998?style=flat-square&logo=python&logoColor=white)

[🏕️ 팀 프로젝트](#팀-프로젝트) · [🧩 개인 프로젝트](#개인-프로젝트) · [🛠️ 사용 기술](#사용-기술)

---

## 팀 프로젝트

### 🏕️ 동네 빌림

캠핑용품이나 공구처럼 가끔 필요한 물건을 이웃에게 빌리는 4인 팀 프로젝트입니다.

**🔗 프로젝트 링크**
- [팀 저장소](https://github.com/CBY000724/share-platform): 프로젝트 전체 코드
- [내 구현 상세 README](https://github.com/CBY000724/share-platform/blob/feature/review-new/README.md): 담당 기능과 구현 흐름

**🧭 팀이 만든 서비스 흐름**
- 물품 등록·검색 → 대여 신청·승인 → 결제 → 반납 → 후기 작성

**👤 담당 역할**
- **기간별 후기·평점 조회:** 후기 작성일이 아닌 실제 반납일을 기준으로 전체·최근 30일·최근 6개월의 평균 별점과 후기 수를 조회합니다. [후기·평점 PR #144](https://github.com/CBY000724/share-platform/pull/144)
- **토스페이먼츠 테스트 결제 연동:** 결제사에 승인을 요청하기 전에 서버에서 주문번호와 금액을 확인합니다. 테스트 환경에서 연동했으며 실제 카드 청구는 하지 않았습니다. [결제 연동 커밋](https://github.com/CBY000724/share-platform/commit/2cedd10691e97a613911fcdbfed301684208cb06)
- **회원별 찜 목록:** 찜한 물건을 카테고리별로 조회할 수 있고, 본인이 등록한 물건은 찜할 수 없도록 처리했습니다. [찜 화면 PR #130](https://github.com/CBY000724/share-platform/pull/130)

**🔎 트러블슈팅**

1. **버튼은 ‘최근 6개월’인데 평점은 ‘최근 30일’로 보이는 경우**
   - **원인:** 이용자가 두 기간 버튼을 빠르게 누르면 먼저 보낸 30일 요청의 결과가 나중에 도착할 수 있습니다.
   - **해결:** 요청마다 번호를 붙이고, 마지막 요청의 결과만 화면에 반영했습니다. 먼저 보낸 결과가 늦게 와도 마지막으로 고른 기간의 별점과 후기 수가 유지됩니다.
2. **다른 탭에 결제가 끝난 주문의 버튼이 남는 경우**
   - **원인:** 한 탭에서 결제를 마쳐도 이전에 열어둔 탭에는 ‘결제’ 버튼이 남아 있을 수 있습니다.
   - **해결:** 서버에서 최신 주문 상태를 확인해 완료된 주문의 새 결제를 막았습니다. 동일한 승인 요청이 다시 들어오면 결제사에 다시 요청하지 않고 저장된 완료 결과를 반환합니다.

---

## 개인 프로젝트

### 🧰 A/S 접수 관리

- **기능:** A/S 접수 등록, 첨부 사진 관리, 처리 상태 변경.
- **구현 포인트:** 상태만 수정할 때 새 사진을 올리지 않아도 기존 첨부 사진이 유지되도록 처리했습니다.
- **사용 기술:** Python · Django · MySQL

### 🐶 DogTest

- **기능:** HTML·CSS·JavaScript로 만든 반려견 디지털 카드. 모바일 화면과 운영체제의 동작 줄이기 설정을 고려했습니다.
- [소스 코드 보기](https://github.com/kbh31506-cmd/DogTest)

---

## 사용 기술

- **동네 빌림:** Java · Spring Boot · Spring Data JPA · Thymeleaf · JavaScript · H2(개발·테스트)
- **A/S 접수 관리:** Python · Django · MySQL
- **협업:** Git · GitHub
