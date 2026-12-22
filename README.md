# 조민우 · 백엔드 개발자

Java와 Spring으로 서버를 만들고, 그 기능을 쓰는 앱까지 직접 구현합니다. 통신이 끊기거나 같은 요청이 두 번 들어와도 데이터가 어긋나지 않는 서버를 만드는 데 관심이 있습니다.

[포트폴리오](https://jjominu.github.io/capstone-presentations/portfolio/) · [이메일](mailto:whdkfma1456@naver.com)

## 대표 프로젝트

### [RunToDo](https://jjominu.github.io/capstone-presentations/runtodo/) · 러닝 기록과 AI 코칭 앱

2026년 하반기 캡스톤 디자인 · 개인 프로젝트

- 기록을 iPhone에 먼저 저장하고 연결이 돌아오면 다시 전송합니다. 같은 기록이 여러 번 도착해도 서버에는 한 번만 저장됩니다.
- 개인 기록 저장과 위치 공유를 분리했습니다. 공유를 켠 동안의 위치만 Kafka와 Redis를 거쳐 주변 러너에게 전달합니다.
- 러닝 자료를 pgvector에서 검색해 답하는 AI 코치를 Spring AI로 구현했습니다.

`Java 21` `Spring Boot` `Kafka` `Redis` `PostgreSQL` `React Native` `Swift`

### [LivingLab](https://github.com/jjominu/LivingLab) · 푸드트럭 지도 앱 ‘길맛’

2025년 7~8월 · 3인 팀 · **2025 RISE X UIC 경진대회 최우수상**

- PostGIS 공간 쿼리로 지도에 보이는 범위 안에서 영업 중인 트럭을 찾습니다.
- 영업을 시작하고 종료할 때 트럭의 위치와 상태를 함께 갱신합니다.
- 관심 있는 트럭을 구독하고 해지하는 기능을 앱과 서버에 연결했습니다.

`Java 17` `Spring Boot` `PostGIS` `React Native`

### [묘식단](https://jjominu.github.io/capstone-presentations/myosicdan/) · 반려묘 건강 관리 앱

2026년 상반기 캡스톤 디자인 · 2인 팀([팀 소개](https://github.com/MyoSicdan)) · **캡스톤 디자인 경진대회 우수상**

- 검사표에서 OCR로 읽은 수치를 원본과 비교하고 고칠 수 있는 화면을 만들었습니다.
- 체중과 혈액검사 수치의 변화를 그래프로 보여 줍니다.

`React Native` `TypeScript` `Swift` `Firebase`

### [CodingAutoTest](https://github.com/CodingAutoTest/coding-backend-spring) · 코딩 테스트 플랫폼

2025년 3~6월 · 교내 창업동아리 팀 프로젝트

- [구독 정보 조회](https://github.com/CodingAutoTest/coding-backend-spring/commit/ce123647873d56d962d1066cca162235a9673d26)와 [결제 정보 처리](https://github.com/CodingAutoTest/coding-backend-spring/commit/3955dbbd4bf80b304773702e4f9261e646c4cfc3) API, 랭킹 조회를 구현했습니다.

`Java` `Spring Boot`

## 경험

| 기간 | 내용 |
| --- | --- |
| 2025.09 ~ 2025.12 | **올포랜드** 해양SI 부서 SW개발 인턴 |
| 2026.03 ~ 2026.08 | **따손방문요양센터** 홈페이지 외주 제작. 현재 [ddason.co.kr](https://ddason.co.kr)에서 운영 중 |

## 수상과 자격

- 2025 RISE X UIC 경진대회 최우수상, 부산창조경제혁신센터 대표이사상 (길맛, 2025.08)
- 2026학년도 1학기 캡스톤 디자인 경진대회 우수상 (묘식단, 2026.06)
- 정보처리기사 (2026.09), SQL 개발자 SQLD (2025.04)

## 기술

- **백엔드**: Java, Spring Boot, Spring MVC, 전자정부프레임워크, Spring Data JPA, MyBatis
- **데이터**: PostgreSQL, PostGIS, Redis, Kafka
- **앱**: React Native, TypeScript, Swift
