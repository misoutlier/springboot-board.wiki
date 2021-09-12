2021-09-12
- 진행 사항
	- 화면 설계 내용 공유
- 이후 일정
	- ~09-19: 전체 글 목록 조회 기능 구현 (DB 연동)
	- Reference: https://congsong.tistory.com/12?category=749196


2021-09-05
- Subject: 게시판 만들기
- Reference: https://kyuhyuk.kr/article/spring-boot/2020/07/19/Spring-Boot-JPA-MySQL-Board-Write-Post
- Functional Requirement
	- 전체 글 목록 조회
	- 신규 글 작성
	- 기존 글 삭제
	- 기존 글 수정
	- 글 상세화면 확인
- Optional
	- 상세화면 별 댓글 달기
	- 신규 글 작성 시 비밀번호 등록 후 삭제/수정 요청 시 비밀번호 확인
	- 글에 변경사항 발생 시 Noti 메일 발송 (삭제/수정/댓글)
	- 로그인 기능 (관리자/사용자)
- Schedule
	- ~09-12: FR에 따른 화면 설계, 환경 Setup
- Stance
	- FR은 협의하여 공유하고 화면 설계 및 세부 기능 구현은 자유롭게
	- 서로 다르게 설계 및 구현한 부분은 공유/코드 리뷰 및 회고
	- DB 종류, DB Connector 종류 등은 가장 간단한 것부터 시작해 다양하게 경험