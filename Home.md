<img width="756" height="170" alt="image" src="https://github.com/user-attachments/assets/7ed903c2-73fc-49e0-9484-0d68447d42e3" />

## 🏫 SYS Academy 기획 의도 

* 학원 내부 이용자들에게 학원 관리 서비스를 제공하는 프로그램입니다.
* 학원 관리자는 매니저(직원)과 반 관리
* 매니저는 강사와 학생의 출결 및 강좌 관리
* 강사는 강좌와 학생 수업 관리
* 학생은 출결 관리와 강좌 신청 및 조회 관리
<br>

## 주요 진행 과정
- 4주의 작업 기간동안 진행해야 될 사항들을 체크리스트 기반의 일정관리로 팀원들과 작업 상황을 공유하며 진행하였습니다.
- 각 자 맡은 역할의 기능들을 나열하면서 팀원들과 연관되어 있는 기능 순서대로 우선순위를 정해 기능 구현을 할 수 있도록 하였습니다.
- 기능 구현 전 유스케이스, 플로우차트, 와이어프레임, 메소드별 IN/OUT을 설정하고 팀원들과 검토 후에 개발을 진행할 수 있도록 하였습니다.
<br>

## 세부 작업 내용 
📆 **작업 기간** : 2025년 3월 26일 → 2025년 4월 20일
* 1주차 : 데이터 수집 및 DB스키마 설계
* 2주차 : 명령도표 작성 및 와이어프레임 구성
* 3~4주차 : 기능 개발 작업
* 4주차 : 오류 검사 및 기능 검토

:file_folder: **폴더 및 파일 구조** <br>
```
semi2_AcademicManage/
├── src/
│   ├── main/
│   │   ├── java/
│   │   │   └── com/semi2/
│   │   │       ├── board/
│   │   │       │   ├── ABoardDAO.java
│   │   │       │   ├── BoardDTO.java
│   │   │       │   ├── MBoardDAO.java
│   │   │       │   └── TBoardDAO.java
│   │   │       ├── db/
│   │   │       ├── group/
│   │   │       ├── lecture/
│   │   │       ├── member/
│   │   │       ├── record/
│   │   │       └── test/
│   │   └── webapp/
│   │       ├── css/
│   │       ├── fonts/
│   │       ├── header/
│   │       ├── img/
│   │       ├── manager/
│   │       ├── META-INF/
│   │       ├── recordingm/
│   │       ├── server/
│   │       ├── sql/
│   │       ├── student/
│   │       ├── teacher/
│   │       ├── WEB-INF/
│   │       └── mainFrame.jsp
├── build/
├── Web App Libraries/
├── JRE System Library [JavaSE-11]
└── Server Runtime [Apache Tomcat v9.0]

```
- com.semi2.: DAO 및 DTO를 기능 관련 패키지별로 분리
- webapp/student, teacher, manager: 사용자 권한별 JSP 분리
- mainFrame.jsp: 프로젝트의 메인 프레임으로, 각 기능 JSP를 포함하는 틀 역할
- Tomcat v9.0 기반으로 로컬 서버 환경 구성
- JavaSE-11을 기반으로 개발
