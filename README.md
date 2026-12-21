# 문승현 · Moon Seunghyeon

안녕하세요. **컴퓨터공학을 전공하고 Java와 Spring Boot를 중심으로 웹 개발을 해온 문승현입니다.**  
팀 프로젝트에서는 역할을 나눠 하나의 서비스를 만들었고, 개인 프로젝트에서는 필요한 기능을 직접 정하고 구현했습니다. 이곳에는 그 과정에서 제가 맡은 일과 구현하면서 내린 결정을 코드와 함께 정리했습니다.

![Java](https://img.shields.io/badge/Java-B74629?style=flat-square)
![Spring Boot](https://img.shields.io/badge/Spring_Boot-386C24?style=flat-square&logo=springboot&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=28231A)
![React](https://img.shields.io/badge/React-B5E9F8?style=flat-square&logo=react&logoColor=184358)
![Python](https://img.shields.io/badge/Python-306998?style=flat-square&logo=python&logoColor=white)

[📌 프로젝트 요약](#프로젝트-한눈에) · [🏕️ 팀 프로젝트](#팀-프로젝트) · [🧩 개인 프로젝트](#개인-프로젝트) · [🛠️ 기술 스택](#기술-스택)

## 프로젝트 한눈에

| 프로젝트 | 내가 맡은 일 | 바로 보기 |
| :--- | :--- | :--- |
| 🏕️ **동네 빌림** · 팀 | 기간별 후기·평점, 찜 목록, 토스페이먼츠 테스트 결제 | [팀 저장소](https://github.com/CBY000724/share-platform) · [내 구현](https://github.com/CBY000724/share-platform/blob/feature/review-new/README.md) |
| 🧰 **A/S 접수 관리** · 개인 | 접수 등록, 첨부 사진, 처리 상태 관리 | [프로젝트 설명](#개인-프로젝트) |

---

## 팀 프로젝트

### 🏕️ 동네 빌림

| 구분 | 내용 |
| :--- | :--- |
| **프로젝트** | 캠핑용품·공구처럼 가끔 필요한 물건을 이웃에게 빌리는 4인 팀 웹 서비스 |
| **이용 흐름** | 물품 검색 → 대여 신청·승인 → 결제 → 반납 → 후기 작성 |
| **서버·데이터** | Java · Spring Boot · Spring Data JPA · H2(개발·테스트) |
| **화면·외부 연동** | Thymeleaf · JavaScript · 토스페이먼츠 테스트 API |
| **바로 보기** | [팀 전체 코드](https://github.com/CBY000724/share-platform) · [내 구현 상세 README](https://github.com/CBY000724/share-platform/blob/feature/review-new/README.md) |

**👤 내가 맡은 기능**

| 기능 | 구현 내용 | 코드 |
| :--- | :--- | :--- |
| **기간별 후기·평점** | 실제 반납일 기준으로 전체·최근 30일·최근 6개월의 평균 별점과 후기 수를 조회 | [PR #144](https://github.com/CBY000724/share-platform/pull/144) |
| **테스트 결제 연동** | 서버에서 주문번호와 금액을 확인한 뒤 토스페이먼츠 승인 API 호출 | [결제 커밋](https://github.com/CBY000724/share-platform/commit/2cedd10691e97a613911fcdbfed301684208cb06) |
| **찜 목록** | 회원별 목록에 카테고리 필터 적용, 본인 물품은 찜하지 못하도록 처리 | [PR #130](https://github.com/CBY000724/share-platform/pull/130) |

> 결제는 테스트 환경에서 연동했으며 실제 카드 청구는 하지 않았습니다.

#### 🔎 트러블슈팅

- **🟦 기간 버튼과 평점이 어긋나는 문제:** ‘최근 30일’ 응답이 뒤늦게 와도 ‘최근 6개월’ 평점을 덮어쓰지 않도록, 마지막 요청의 결과만 화면에 반영했습니다.
- **🟩 완료된 결제를 다시 요청하는 문제:** 다른 탭에 결제 버튼이 남아 있어도 서버에서 최신 주문 상태를 확인합니다. 같은 승인 요청이 다시 들어오면 결제사에 재요청하지 않고 저장된 결과를 반환합니다.

[↑ Overview 상단](https://github.com/kbh31506-cmd) · [📌 프로젝트 요약](#프로젝트-한눈에)

---

## 개인 프로젝트

### 🧰 A/S 접수 관리

- **기능:** A/S 접수 등록, 첨부 사진 관리, 처리 상태 변경.
- **구현 포인트:** 상태만 수정할 때 새 사진을 올리지 않아도 기존 첨부 사진이 유지되도록 처리했습니다.
- **사용 기술:** Python · Django · MySQL


---

## 기술 스택

### 프로젝트에서 사용

| 분야 | 기술 |
| :--- | :--- |
| **언어 · 웹** | ![Java](https://img.shields.io/badge/Java-B74629?style=flat-square&logo=openjdk&logoColor=white) ![Python](https://img.shields.io/badge/Python-306998?style=flat-square&logo=python&logoColor=white) ![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=28231A) ![HTML5](https://img.shields.io/badge/HTML5-BA411B?style=flat-square&logo=html5&logoColor=white) ![CSS3](https://img.shields.io/badge/CSS3-2858AD?style=flat-square&logo=css&logoColor=white) |
| **프레임워크 · 화면 템플릿** | ![Spring Boot](https://img.shields.io/badge/Spring_Boot-386C24?style=flat-square&logo=springboot&logoColor=white) ![Spring Data JPA](https://img.shields.io/badge/Spring_Data_JPA-256A4B?style=flat-square&logo=spring&logoColor=white) ![Thymeleaf](https://img.shields.io/badge/Thymeleaf-175E4B?style=flat-square&logo=thymeleaf&logoColor=white) ![Django](https://img.shields.io/badge/Django-185540?style=flat-square&logo=django&logoColor=white) |
| **데이터베이스** | ![H2](https://img.shields.io/badge/H2-335C94?style=flat-square) ![MySQL](https://img.shields.io/badge/MySQL-266481?style=flat-square&logo=mysql&logoColor=white) |
| **버전 관리 · 협업** | ![Git](https://img.shields.io/badge/Git-B63D22?style=flat-square&logo=git&logoColor=white) ![GitHub](https://img.shields.io/badge/GitHub-354052?style=flat-square&logo=github&logoColor=white) |

H2는 ‘동네 빌림’의 개발·테스트 환경에서, MySQL은 개인 A/S 프로젝트에서 사용했습니다.

### 교육 과정에서 실습

![Oracle](https://img.shields.io/badge/Oracle-AB302D?style=flat-square) ![React](https://img.shields.io/badge/React-B5E9F8?style=flat-square&logo=react&logoColor=28231A) ![Node.js](https://img.shields.io/badge/Node.js-397A3E?style=flat-square&logo=nodedotjs&logoColor=white) ![Linux](https://img.shields.io/badge/Linux-F6C653?style=flat-square&logo=linux&logoColor=28231A) ![AWS](https://img.shields.io/badge/AWS-C77816?style=flat-square) ![Flutter](https://img.shields.io/badge/Flutter-166E9C?style=flat-square&logo=flutter&logoColor=white)

[↑ Overview 상단](https://github.com/kbh31506-cmd) · [📌 프로젝트 요약](#프로젝트-한눈에)
