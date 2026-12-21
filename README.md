# 문승현 · Moon Seunghyeon

안녕하세요. **컴퓨터공학을 전공하고 Java와 Spring Boot를 중심으로 웹 개발을 해온 문승현입니다.**  
팀 프로젝트에서는 역할을 나눠 하나의 서비스를 만들었고, 개인 프로젝트에서는 필요한 기능을 직접 정하고 구현했습니다. 이곳에는 그 과정에서 제가 맡은 일과 구현하면서 내린 결정을 코드와 함께 정리했습니다.

![Java](https://img.shields.io/badge/Java-B74629?style=flat-square)
![Spring Boot](https://img.shields.io/badge/Spring_Boot-386C24?style=flat-square&logo=springboot&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=28231A)
![React](https://img.shields.io/badge/React-B5E9F8?style=flat-square&logo=react&logoColor=184358)
![Python](https://img.shields.io/badge/Python-306998?style=flat-square&logo=python&logoColor=white)

[🏕️ 팀 프로젝트](#팀-프로젝트) · [🧰 개인 프로젝트](#개인-프로젝트) · [🛠️ 기술 스택](#기술-스택)

---

## 팀 프로젝트

### 🏕️ 동네 빌림

> 한두 번 쓸 텐트나 공구를 새로 사지 않고, 이웃에게 빌릴 수 있는 웹 서비스입니다.

**4인 팀 개발** · Java / Spring Boot / Spring Data JPA / Thymeleaf / JavaScript · H2(개발·테스트)

[**팀 저장소**](https://github.com/CBY000724/share-platform) · [**내 구현 상세 README**](https://github.com/CBY000724/share-platform/blob/feature/review-new/README.md)

#### 내가 구현한 기능

| 기능 | 구현한 부분 | 코드 |
| :--- | :--- | :--- |
| ⭐ 기간별 후기·평점 | 후기 작성일 대신 실제 반납일로 기간을 나누고, 전체·최근 30일·최근 6개월의 평균 별점과 후기 수를 함께 표시 | [PR #144](https://github.com/CBY000724/share-platform/pull/144) |
| 💳 결제 연동 | 서버에 저장된 주문번호·금액을 확인한 뒤 토스페이먼츠 승인 API에 요청. 테스트 환경에서 연동했으며 실제 청구는 하지 않음 | [결제 커밋](https://github.com/CBY000724/share-platform/commit/2cedd10691e97a613911fcdbfed301684208cb06) |
| 💙 찜 목록 | 내가 찜한 물품만 조회하고 카테고리로 필터링. 본인이 올린 물품은 찜하지 못하도록 처리 | [PR #130](https://github.com/CBY000724/share-platform/pull/130) |

#### 구현하면서 챙긴 두 가지 상황

**01 · ‘최근 6개월’을 골랐는데 ‘최근 30일’ 평점이 뒤늦게 오는 경우**  
두 버튼을 연달아 누르면 요청을 보낸 순서와 결과가 도착하는 순서가 다를 수 있습니다. 요청에 번호를 붙이고, **마지막으로 보낸 요청의 결과만** 화면에 반영했습니다. 덕분에 30일 결과가 늦게 와도 선택된 6개월의 별점과 후기 수가 그대로 표시됩니다.

**02 · 한 탭에서 결제를 끝냈는데 다른 탭에는 결제 버튼이 남아 있는 경우**  
다른 탭에 버튼이 남아 있어도 서버에서 **저장된 주문 상태**를 다시 확인해 새 결제를 막습니다. 같은 승인 요청이 다시 들어오면 결제사에 또 보내는 대신, 처음 저장한 완료 결과를 반환합니다.

---

## 개인 프로젝트

### 🧰 A/S 접수 관리

A/S 접수 내용을 등록하고 사진과 처리 상태를 한 화면에서 관리하는 웹 앱입니다. **Python · Django · MySQL**을 사용했습니다.

1. **등록:** A/S 내용을 입력하고 필요한 경우 사진을 첨부합니다.
2. **확인:** 저장한 접수 내용과 첨부 사진을 다시 볼 수 있습니다.
3. **수정:** 처리 상태가 바뀌면 상태만 수정할 수 있습니다.

**신경 쓴 부분:** 진행 상태를 바꿀 때마다 사진을 다시 올릴 필요는 없습니다. 새 사진을 선택하지 않았다면 기존 첨부를 그대로 유지하도록 처리했습니다.

---

## 기술 스택

**언어 · 웹**  
![Java](https://img.shields.io/badge/Java-B74629?style=flat-square&logo=openjdk&logoColor=white) ![Python](https://img.shields.io/badge/Python-306998?style=flat-square&logo=python&logoColor=white) ![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=28231A) ![HTML5](https://img.shields.io/badge/HTML5-BA411B?style=flat-square&logo=html5&logoColor=white) ![CSS3](https://img.shields.io/badge/CSS3-2858AD?style=flat-square&logo=css&logoColor=white)

**프레임워크 · 화면 템플릿**  
![Spring Boot](https://img.shields.io/badge/Spring_Boot-386C24?style=flat-square&logo=springboot&logoColor=white) ![Spring Data JPA](https://img.shields.io/badge/Spring_Data_JPA-256A4B?style=flat-square&logo=spring&logoColor=white) ![Thymeleaf](https://img.shields.io/badge/Thymeleaf-175E4B?style=flat-square&logo=thymeleaf&logoColor=white) ![Django](https://img.shields.io/badge/Django-185540?style=flat-square&logo=django&logoColor=white)

**데이터베이스**  
![H2](https://img.shields.io/badge/H2-335C94?style=flat-square) ![MySQL](https://img.shields.io/badge/MySQL-266481?style=flat-square&logo=mysql&logoColor=white)

**버전 관리 · 협업**  
![Git](https://img.shields.io/badge/Git-B63D22?style=flat-square&logo=git&logoColor=white) ![GitHub](https://img.shields.io/badge/GitHub-354052?style=flat-square&logo=github&logoColor=white)

> H2는 팀 프로젝트의 개발·테스트 환경에서, MySQL은 개인 A/S 프로젝트에서 사용했습니다.

**교육 과정에서 다룬 기술**  
![Oracle](https://img.shields.io/badge/Oracle-AB302D?style=flat-square) ![React](https://img.shields.io/badge/React-B5E9F8?style=flat-square&logo=react&logoColor=28231A) ![Node.js](https://img.shields.io/badge/Node.js-397A3E?style=flat-square&logo=nodedotjs&logoColor=white) ![Linux](https://img.shields.io/badge/Linux-F6C653?style=flat-square&logo=linux&logoColor=28231A) ![AWS](https://img.shields.io/badge/AWS-C77816?style=flat-square) ![Flutter](https://img.shields.io/badge/Flutter-166E9C?style=flat-square&logo=flutter&logoColor=white)

[↑ Overview 상단](https://github.com/kbh31506-cmd)
