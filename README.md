# 조민우 · 백엔드 개발자

궁금한 것은 직접 만들어 보며 배우고, 막히면 원인을 찾을 때까지 파고드는 백엔드 개발자입니다. 주로 Java와 Spring을 쓰고, 필요한 기술은 새로 익혀 앱까지 만들어 왔습니다.

[포트폴리오](https://jjominu.github.io/capstone-presentations/portfolio/) · [이메일](mailto:whdkfma1456@naver.com)

## 기술

**백엔드**<br><img src="assets/badges/java.svg" height="26" alt="Java"> <img src="assets/badges/spring-boot.svg" height="26" alt="Spring Boot"> <img src="assets/badges/spring-mvc.svg" height="26" alt="Spring MVC"> <img src="assets/badges/jpa.svg" height="26" alt="Spring Data JPA"> <img src="assets/badges/mybatis.svg" height="26" alt="MyBatis"> <img src="assets/badges/egovframe.svg" height="26" alt="전자정부프레임워크">

**데이터**<br><img src="assets/badges/postgresql.svg" height="26" alt="PostgreSQL"> <img src="assets/badges/postgis.svg" height="26" alt="PostGIS"> <img src="assets/badges/redis.svg" height="26" alt="Redis"> <img src="assets/badges/kafka.svg" height="26" alt="Kafka">

**앱**<br><img src="assets/badges/react-native.svg" height="26" alt="React Native"> <img src="assets/badges/typescript.svg" height="26" alt="TypeScript"> <img src="assets/badges/swift.svg" height="26" alt="Swift"> <img src="assets/badges/firebase.svg" height="26" alt="Firebase">

## 대표 프로젝트

<p align="center">
  <a href="https://jjominu.github.io/capstone-presentations/runtodo/"><img src="assets/screens/runtodo.jpg" width="31%" alt="RunToDo에서 달린 경로를 지도에 재생하는 화면"></a>
  <a href="https://jjominu.github.io/capstone-presentations/myosicdan/"><img src="assets/screens/myosicdan.jpg" width="31%" alt="묘식단의 반려묘 건강평가 화면"></a>
  <a href="https://github.com/jjominu/LivingLab"><img src="assets/screens/livinglab.jpg" width="31%" alt="LivingLab에서 주변 푸드트럭을 지도로 찾는 화면"></a>
</p>
<p align="center"><sub>왼쪽부터 RunToDo, 묘식단, LivingLab</sub></p>

### [RunToDo](https://jjominu.github.io/capstone-presentations/runtodo/) · 러닝 기록과 AI 코칭 앱

2026년 하반기 캡스톤 디자인 · 개인 프로젝트

- 기록을 iPhone에 먼저 저장하고 연결이 돌아오면 다시 전송합니다. 같은 기록이 여러 번 도착해도 서버에는 한 번만 저장됩니다.
- 개인 기록 저장과 위치 공유를 분리했습니다. 공유를 켠 동안의 위치만 Kafka와 Redis를 거쳐 주변 러너에게 전달합니다.
- 러닝 자료를 pgvector에서 검색해 답하는 AI 코치를 Spring AI로 구현했습니다.

`Java 21` `Spring Boot` `Kafka` `Redis` `PostgreSQL` `React Native` `Swift`

### [묘식단](https://jjominu.github.io/capstone-presentations/myosicdan/) · 반려묘 건강 관리 앱

2026년 상반기 캡스톤 디자인 · 2인 팀 · [코드](https://github.com/MyoSicdan/Myosicdan) · [팀 소개](https://github.com/MyoSicdan) · 🏆 **캡스톤 디자인 경진대회 우수상**

- 검사표에서 OCR로 읽은 수치를 원본과 비교하고 고칠 수 있는 화면을 만들었습니다.
- 체중과 혈액검사 수치의 변화를 그래프로 보여 줍니다.

`React Native` `TypeScript` `Swift` `Firebase`

### [LivingLab](https://github.com/jjominu/LivingLab) · 푸드트럭 지도 앱 ‘길맛’

2025년 7~8월 · 3인 팀 · 🏆 **2025 RISE X UIC 경진대회 최우수상**

- PostGIS 공간 쿼리로 지도에 보이는 범위 안에서 영업 중인 트럭을 찾습니다.
- 영업을 시작하고 종료할 때 트럭의 위치와 상태를 함께 갱신합니다.
- 관심 있는 트럭을 구독하고 해지하는 기능을 앱과 서버에 연결했습니다.

`Java 17` `Spring Boot` `PostGIS` `React Native`

### [CodingAutoTest](https://github.com/CodingAutoTest/coding-backend-spring) · 코딩 테스트 플랫폼

2025년 3~6월 · 교내 창업동아리 팀 프로젝트

- [구독 정보 조회](https://github.com/CodingAutoTest/coding-backend-spring/commit/ce123647873d56d962d1066cca162235a9673d26)와 [결제 정보 처리](https://github.com/CodingAutoTest/coding-backend-spring/commit/3955dbbd4bf80b304773702e4f9261e646c4cfc3) API, 랭킹 조회를 구현했습니다.

`Java` `Spring Boot`

## 경험

| 기간 | 내용 |
| --- | --- |
| 2026.03 ~ 2026.08 | **따손방문요양센터** 홈페이지 외주 제작. 현재 [ddason.co.kr](https://ddason.co.kr)에서 운영 중 |
| 2025.09 ~ 2025.12 | **올포랜드** 해양SI 부서 SW개발 인턴 |

## 수상과 자격

- 2026학년도 1학기 캡스톤 디자인 경진대회 우수상 (묘식단, 2026.06)
- 2025 RISE X UIC 경진대회 최우수상, 부산창조경제혁신센터 대표이사상 (길맛, 2025.08)
- 정보처리기사 (2026.09), SQL 개발자 SQLD (2025.04)
