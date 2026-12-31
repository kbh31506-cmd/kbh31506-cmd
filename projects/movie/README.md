# 영화 목록 웹 | 4stepProject

**웹 개발 실습 · Spring Boot / MyBatis / H2**

Spring MVC로 영화 정보와 포스터의 등록·조회·수정·삭제 기능을 구현한 웹 실습입니다. MyBatis로 목록의 SQL 페이징을 처리하고 GitHub Actions에 테스트와 실행용 JAR 빌드 과정을 구성했습니다.

[원본 저장소](https://github.com/kbh31506-cmd/4stepProject) · [실행 안내](https://github.com/kbh31506-cmd/4stepProject/blob/main/README.md) · [기능별 실행 자료](docs/demo/README.md)

## 영화 등록과 상세 조회

제목, 감독, 장르와 포스터를 입력해 등록하면 목록과 상세 화면에서 저장한 정보를 확인할 수 있습니다.

![영화 등록 및 상세 조회 실제 시연](docs/demo/runtime-20261230/01-register.gif)

[MP4 영상](docs/demo/runtime-20261230/01-register.mp4) · 테스트 데이터 사용

## 영화 정보 수정과 목록 페이징

새 포스터를 선택하지 않고 영화 정보만 수정할 수 있도록 처리했습니다. 목록은 MyBatis Mapper의 LIMIT과 OFFSET으로 페이지당 5건을 조회합니다.

![영화 수정 및 페이지 이동 실제 시연](docs/demo/runtime-20261230/02-update-pagination.gif)

[MP4 영상](docs/demo/runtime-20261230/02-update-pagination.mp4) · 테스트 데이터 사용

## 실제 코드 근거

- [MovieController](https://github.com/kbh31506-cmd/4stepProject/blob/9cb62208e3887d6fa84f0b01c6f2b086bbf6b47b/src/main/java/com/icia/movieinfo/controller/MovieController.java): MVC 요청과 이동 경로
- [MovieService](https://github.com/kbh31506-cmd/4stepProject/blob/9cb62208e3887d6fa84f0b01c6f2b086bbf6b47b/src/main/java/com/icia/movieinfo/service/MovieService.java#L27-L68): 페이지 번호에 따른 조회 위치 계산
- [MovieDao.xml](https://github.com/kbh31506-cmd/4stepProject/blob/9cb62208e3887d6fa84f0b01c6f2b086bbf6b47b/src/main/resources/mappers/MovieDao.xml): SQL 목록·등록·수정 매핑
- [GitHub Actions](https://github.com/kbh31506-cmd/4stepProject/actions/runs/50747376605): CI 테스트 및 JAR 빌드 이력

## 2026.12.30 실행 검증

격리된 JDK 25·Gradle 9.8.2 환경에서 원본 코드의 test와 bootJar를 실행했습니다. JUnit 테스트 2개가 모두 통과했고 실행용 JAR가 생성됐습니다. 저장소의 Gradle Wrapper는 변경하지 않았습니다.

테스트용 H2 DB에서 등록·조회·수정·삭제와 포스터 업로드를 실행했습니다. 영화 6건을 등록한 뒤 첫 페이지에 5건, 다음 페이지에 1건이 표시되는 것도 확인했습니다. 외부 jQuery를 불러오지 못해 원본 HTML의 무결성 해시와 일치하는 공식 스크립트를 테스트 브라우저에만 제공했습니다.

## 확인한 개선점

새 세션에서 포스터 URL에 세션 문자열이 붙어 이미지가 깨지는 경우와 포스터가 없는 영화의 수정 시 기본 이미지 대신 빈 경로가 저장되는 경우를 확인했습니다. 포스터 교체 후 이전 파일 URL로 접근하면 HTTP 500 응답이 발생했습니다. 이번 검증에서는 해당 문제를 수정하지 않았으며 삭제 요청, 파일 유효성 검사, 권한 처리도 개선이 필요합니다. 실제 운영 배포는 검증하지 않았습니다.

## 구현 구조와 데이터 흐름

![원본 MVC 흐름](docs/visuals/mvc-flow.png)

Controller는 `GET /?pageNum=2` 요청을 Service로 전달합니다. Service는 페이지 번호가 없으면 1로 설정하고 `(pageNum - 1) * listCnt`로 OFFSET을 계산합니다. MyBatis Mapper는 `m_code DESC` 순으로 LIMIT/OFFSET 조회를 수행하고, Service는 목록과 PagingUtil의 결과를 모델에 담습니다. 현재 페이지 번호는 세션에 기록합니다. 전체 목록을 브라우저로 보내는 대신 DB에서 필요한 범위만 조회하는 구조입니다.

![6건 SQL 페이징 검증 조건](docs/visuals/pagination.png)

영화 6건을 등록한 테스트 환경에서 페이지당 5건을 조회했고, 2페이지에는 나머지 1건이 표시됐습니다. 기능 시연은 [실제 목록 및 페이징](docs/demo/README.md)에서 확인할 수 있습니다.

## 요청과 데이터 처리

| 역할 | 요청/처리 | 구현 근거 |
|---|---|---|
| 목록 | GET /, pageNum | MovieService#getMovieList, MovieDao.xml#getMovieList |
| 신규 등록 | GET writeFrm, POST writeProc | 파일 원본명 검사, 시스템명 저장 후 INSERT |
| 상세 | GET detail, m_code | MovieService#getMovie |
| 수정 | GET updateFrm, POST updateProc | 신규 파일이 있는 경우만 fileUpload, UPDATE 이후 기존 파일 삭제 |
| 삭제 | GET delete, m_code | MovieService#movieDelete (GET 삭제 개선 필요) |

등록 폼에서 DTO와 MultipartFile 목록을 전달받습니다. 첨부 파일은 서블릿의 실제 경로에 있는 upload 디렉터리에 저장하고 원본 파일명과 현재 시각을 기반으로 생성한 시스템명을 구분합니다. DB에는 시스템명을 저장합니다. 수정할 때 새 파일이 없으면 업로드와 기존 파일 삭제를 건너뜁니다. 포스터가 있는 영화의 정상 수정에서는 이미지가 유지됐으나 포스터가 없는 영화의 수정 시 빈 경로가 저장되는 문제는 남아 있습니다.

[개발 노트](NOTES.md) · [개별 PDF](docs/portfolio/portfolio.pdf) · [CI 실행 기록](https://github.com/kbh31506-cmd/4stepProject/actions/runs/52720336590)
