# 📚 Study Log - 학습 기록 및 일정 관리 서비스

## 📖 프로젝트 소개

Study Log는 학습 시간과 일정을 체계적으로 관리할 수 있는 개인 학습 관리 웹 서비스입니다.

공부 시간을 기록하고, 캘린더를 통해 학습 일정과 마감일을 관리하며, 학습 자료의 진도까지 한곳에서 확인할 수 있도록 개발했습니다.

👤 **개발 형태:** 개인 프로젝트

🌐 **서비스 URL:** [https://studylog-rose.vercel.app]

## 🚀 개발 목적

- 학습 시간과 공부 기록을 체계적으로 관리
- 캘린더를 활용한 학습 일정 및 마감일 관리
- 학습 자료별 진도 확인을 통한 학습 현황 관리
- Spring Boot와 PostgreSQL을 활용한 풀스택 웹 서비스 구현

## ⚙️ 기술 스택

| 영역 | 기술 |
|---|---|
| Language | Java 21, JavaScript |
| Frontend | HTML5, CSS3, JavaScript |
| Backend | Spring Boot 4.0.9 |
| Database | PostgreSQL 18.6 |
| Security | Spring Security, BCrypt |
| Data Access | Spring JDBC |
| Build | Gradle 9.8.2 |
| Deployment | Vercel, Neon |

## 💻 주요 기능

### 1. 회원가입 및 로그인
- 회원가입 및 로그인 기능
- Spring Security 기반 인증 처리
- BCrypt를 활용한 비밀번호 암호화
- 사용자별 데이터 관리

### 2. 학습 시간 기록
- 스톱워치를 활용한 학습 시간 측정
- 카운트다운 타이머를 통한 집중 학습
- 학습 시간 입력 및 기록
- 일일 학습 목표 시간 설정 및 달성 현황 확인

### 3. 학습 캘린더
- 날짜별 학습 기록 및 일정 확인
- 공부, 강의, 과제·마감, 시험, 일반 일정 구분
- 날짜별 일정 등록 및 관리

### 4. 학습 자료 관리
- 학습 자료 등록 및 관리
- 전체 진도와 현재 진도 확인
- 자료별 학습 진행 상황 관리

### 5. 사용자별 데이터 관리
- 로그인한 사용자별 학습 기록 저장
- 사용자별 일정 및 학습 자료 관리

## 🖥️ 화면 구성

- 로그인 및 회원가입
 <img width="1914" height="915" alt="image" src="https://github.com/user-attachments/assets/ec6868ca-931c-44fd-92d4-e917aab61a98" />
 
- 메인 대시보드
 <img width="1906" height="911" alt="image" src="https://github.com/user-attachments/assets/4c498127-ee39-4e13-ad44-9c81b6e6b188" />
 
- 학습 타이머
  <img width="1177" height="550" alt="image" src="https://github.com/user-attachments/assets/8c66bbd8-87d4-407d-8396-2094e7720492" />
  
- 학습 캘린더
  <img width="1220" height="615" alt="image" src="https://github.com/user-attachments/assets/af0d9a38-99a6-4b56-a4d4-3f385bc5417a" />
  
- 학습 자료 관리
  <img width="1217" height="510" alt="image" src="https://github.com/user-attachments/assets/f9a17512-c38d-4737-aedd-3b8b40da28ab" />

## 🛠️ 담당 역할

- 프로젝트 기획 및 전체 화면 디자인
- HTML, CSS, JavaScript를 활용한 프론트엔드 개발
- Spring Boot 기반 백엔드 및 API 개발
- Spring Security와 BCrypt를 활용한 로그인 및 회원가입 구현
- PostgreSQL 데이터베이스 설계 및 연동
- 학습 시간 기록, 일정 및 학습 자료 관리 기능 구현
- Vercel과 Neon을 활용한 서비스 배포

## 🗂️ 데이터베이스 설계

PostgreSQL을 사용하여 사용자별 데이터를 관리합니다.

주요 테이블

- `users`: 사용자 정보
- `study_records`: 학습 시간 기록
- `schedules`: 학습 일정
- `learning_materials`: 학습 자료 및 진도 정보
