<img width="1269" height="178" alt="image" src="https://github.com/user-attachments/assets/3bec9356-c6d1-4c9a-8276-a2d5322090c3" />

## SYS Academy는 어떤 서비스를 제공하나요?

* 학원 내부 이용자들에게 학원 관리 서비스를 제공하는 프로그램입니다.
* 학원 관리자는 매니저(직원)과 반 관리
* 매니저는 강사와 학생의 출결 및 강좌 관리
* 강사는 강좌와 학생 수업 관리
* 학생은 출결 관리와 강좌 신청 및 조회 관리

## 세부 작업 내용 
#### :calendar:  **작업 기간** : 2025년 3월 26일 → 2025년 4월 20일
* 1주차 : 데이터 수집 및 DB스키마 설계
* 2주차 : 명령도표 작성 및 와이어프레임 구성
* 3~4주차 : 기능 개발 작업
* 4주차 : 오류 검사 및 기능 검토

#### :file_folder: **폴더 및 파일 구조** <br>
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
