# 조민우

Java와 Spring으로 서버를 만드는 주니어 개발자입니다.
게시판을 만들며 SQL과 요청 처리 흐름을 익혔고, 이후에는 직접 만든 API를 모바일 앱에 연결했습니다.

## 프로젝트

### RunToDo · 러닝 기록과 코칭

달리다가 연결이 끊겨도 기록을 남길 수 있도록 iPhone에 먼저 저장하고, 서버 전송에 실패하면 다시 시도하도록 구현했습니다.

- GPS 기록을 지도에서 다시 볼 때 멈춰 있던 시간은 그대로 두고, 신호가 오래 끊긴 구간은 직선으로 잇지 않았습니다.
- Spring Boot와 Kafka로 개인 기록 동기화와 주변 러너에게 위치를 공유하는 기능을 분리했습니다.
- 러닝 자료를 검색해 답변하는 AI 코치를 만들고, 사용자가 본인 대화를 다시 열거나 삭제할 수 있게 했습니다.

[앱 시연과 시스템 구성 보기](https://jjominu.github.io/capstone-presentations/runtodo/)

### 묘식단 · 반려묘 식단과 건강 기록

두 명이 함께 만든 앱입니다. 저는 건강검진 결과를 확인하고, 기록의 변화를 살펴보는 기능을 맡았습니다.

- 검사표에서 OCR로 읽은 수치를 원본 이미지와 비교하고 수정한 뒤 저장하는 화면을 구현했습니다.
- 날짜별 체중과 혈액검사 수치의 변화를 그래프로 표시했습니다.

[앱 시연 보기](https://jjominu.github.io/capstone-presentations/myosicdan/) · [팀 소개](https://github.com/MyoSicdan)

## 팀 프로젝트에서 작성한 코드

| 프로젝트 | 직접 구현한 기능 |
| --- | --- |
| CodingAutoTest | [내 구독 정보 조회](https://github.com/CodingAutoTest/coding-backend-spring/commit/ce123647873d56d962d1066cca162235a9673d26) · [결제 정보 처리](https://github.com/CodingAutoTest/coding-backend-spring/commit/3955dbbd4bf80b304773702e4f9261e646c4cfc3) |
| LivingLab | [영업 중인 푸드트럭 찾기](https://github.com/wolyoung0/LivingLab_CSE_Back/commit/6c071342c1ef097304504d6a12dc79aec3b555a2) · [푸드트럭 구독](https://github.com/wolyoung0/LivingLab_CSE_Back/commit/df6ab9c7aaa7fb653a5b82eeebfbbbf63e086a52) |

## 사용해 본 기술

- **백엔드**　Java, Spring Framework, eGovFrame, Spring Boot, MyBatis
- **모바일**　React Native, TypeScript, Swift
- **데이터**　PostgreSQL, MySQL, Firebase
