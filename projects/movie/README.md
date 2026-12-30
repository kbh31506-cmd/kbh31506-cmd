# 영화 목록 웹 | 4stepProject

**웹 개발 실습 · Spring Boot / MyBatis / H2**

영화 정보와 포스터를 등록하고 목록, 상세 화면에서 확인하는 MVC 웹 실습입니다. SQL 페이징 및 GitHub Actions의 테스트·JAR 빌드 과정을 연결했습니다.

[원본 저장소](https://github.com/kbh31506-cmd/4stepProject) · [실행 안내](https://github.com/kbh31506-cmd/4stepProject/blob/main/README.md) · [기능별 실행 자료](docs/demo/README.md)

## 영화 등록과 상세 조회

사용자가 제목, 감독, 장르와 포스터를 등록하면 목록 및 상세 화면에 저장한 정보가 표시됩니다.

![영화 등록 및 상세 조회 실제 시연](docs/demo/runtime-20261230/01-register.gif)

[MP4 영상](docs/demo/runtime-20261230/01-register.mp4) · 테스트 데이터 사용

## 영화 정보 수정과 목록 페이징

영화 정보를 수정하고 기존 포스터를 유지한 채 저장할 수 있습니다. 목록에서는 MyBatis Mapper의 LIMIT·OFFSET으로 페이지당 5개를 조회합니다.

![영화 수정 및 페이지 이동 실제 시연](docs/demo/runtime-20261230/02-update-pagination.gif)

[MP4 영상](docs/demo/runtime-20261230/02-update-pagination.mp4) · 테스트 데이터 사용

## 실제 코드 근거

- [MovieController](https://github.com/kbh31506-cmd/4stepProject/blob/9cb62208e3887d6fa84f0b01c6f2b086bbf6b47b/src/main/java/com/icia/movieinfo/controller/MovieController.java): MVC 요청과 이동 경로
- [MovieService](https://github.com/kbh31506-cmd/4stepProject/blob/9cb62208e3887d6fa84f0b01c6f2b086bbf6b47b/src/main/java/com/icia/movieinfo/service/MovieService.java#L27-L68): 페이지 번호에 따른 조회 위치 계산
- [MovieDao.xml](https://github.com/kbh31506-cmd/4stepProject/blob/9cb62208e3887d6fa84f0b01c6f2b086bbf6b47b/src/main/resources/mappers/MovieDao.xml): SQL 목록·등록·수정 매핑
- [GitHub Actions](https://github.com/kbh31506-cmd/4stepProject/actions/runs/50747376605): CI 테스트 및 JAR 빌드 이력

## 2026.12.30 실행 검증

원본 코드를 가져와 격리된 JDK 25·Gradle 9.8.2 환경에서 test bootJar 빌드와 원본 JUnit 2개 통과를 확인했습니다. 기존 저장소의 Gradle Wrapper는 변경하지 않았습니다.

테스트용 H2 DB에서 실제 등록·조회·수정·삭제, 포스터 업로드, 목록 6건이 페이지당 5건과 1건으로 조회되는 것을 확인했습니다. 외부 jQuery 로딩이 실패하여 원래 소스가 지정한 파일의 무결성 해시와 일치하는 공식 스크립트를 테스트 브라우저에만 제공했습니다.

## 확인한 개선점

새 세션에서 포스터 URL에 세션 문자열이 붙어 깨지는 경우, 미첨부 포스터를 수정하면 기본 이미지 대신 빈 경로가 저장되는 경우를 발견했습니다. 포스터 교체 후 이전 파일 URL은 500을 반환했습니다. 이 문제들은 이번 작업에서 수정하지 않았습니다. 삭제 요청과 파일 검증, 권한 처리 개선도 남아 있습니다. 실제 운영 배포를 확인한 것은 아닙니다.

## 구현 구조와 데이터 흐름

![원본 MVC 흐름](docs/visuals/mvc-flow.png)

Controller가 `GET /?pageNum=2`를 받고 Service에 위임합니다. Service는 페이지 번호가 없으면 1로 설정하고 `(pageNum - 1) * listCnt`로 OFFSET을 계산합니다. MyBatis Mapper는 `m_code DESC` 순으로 LIMIT/OFFSET 조회하며 목록과 PagingUtil 결과를 모델로 전달합니다. 세션에는 사용자 페이지 번호가 기록됩니다. 이 구조는 데이터베이스가 필요한 범위만 반환하도록 해 전체 레코드를 브라우저에 보내는 방식과 구분됩니다.

![6건 SQL 페이징 검증 조건](docs/visuals/pagination.png)

실제 6개 테스트 영화의 목록을 페이지당 5건씩 조회하고 2페이지에 1건이 나타나는 것을 확인했습니다. 기능 시연은 [실제 목록 및 페이징](docs/demo/README.md)에서 확인할 수 있습니다.

## 요청과 데이터 처리

| 역할 | 요청/처리 | 구현 근거 |
|---|---|---|
| 목록 | GET /, pageNum | MovieService#getMovieList, MovieDao.xml#getMovieList |
| 신규 등록 | GET writeFrm, POST writeProc | 파일 원본명 검사, 시스템명 저장 후 INSERT |
| 상세 | GET detail, m_code | MovieService#getMovie |
| 수정 | GET updateFrm, POST updateProc | 신규 파일이 있는 경우만 fileUpload, UPDATE 이후 기존 파일 삭제 |
| 삭제 | GET delete, m_code | MovieService#movieDelete (GET 삭제 개선 필요) |

등록 폼에서 DTO와 MultipartFile 목록을 전달합니다. 파일은 서블릿 실제 경로의 upload 디렉터리에 저장되며 원본명과 현재 시각 기반 시스템명을 구분합니다. SQL 저장 대상은 시스템명입니다. 수정 시 신규 파일이 없으면 파일 업로드와 기존 파일 삭제를 수행하지 않습니다. 기존 포스터가 정상 유지되는 사례를 검증했지만 미첨부 상태에서의 빈 경로 문제는 남았습니다.

[개발 노트](NOTES.md) · [개별 PDF](docs/portfolio/portfolio.pdf) · [최신 CI 검증](https://github.com/kbh31506-cmd/4stepProject/actions/runs/52720336590)
