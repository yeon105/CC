# Campus Concert (CC)

> 대학로 연극 예매 플랫폼

Campus Concert는 사용자가 대학로 연극 정보를 검색하고 예매할 수 있으며,
연극팀(팀 계정)은 공연 정보를 등록해 관객과 소통할 수 있는 서비스입니다.
관리자는 별도의 관리자 페이지에서 공연·회원·예매 정보를 효율적으로 운영합니다.

---

## 기술 스택

- **Frontend:** JavaScript (React)
- **Frontend Admin:** JavaScript (React)
- **Backend:** Java(Spring Boot), QueryDSL
- **Database:** MySQL
- **Storage:** AWS S3
- **Authentication:** Firebase Authentication

---

## 주요 기능

### 사용자 서비스 (User)

- 공연 목록 조회, 상세 조회
- 공연 검색(공연명, 등장인물, 장소)
- 공연 예매 / 예매 취소
- 회원가입 / 로그인(Firebase)
- 마이페이지(내 예매 내역 관리)

### 팀 서비스 (Team)

- 공연 등록 / 수정 / 삭제

### 관리자(Admin)

- 공연 / 배우 / 공통코드 / 사용자 / 예매 정보 관리

---

## 레포 링크

- [Frontend Repo](https://github.com/yeon105/CC_FE)
- [Backend Repo](https://github.com/yeon105/CC_BE)
- [Frontend Admin Repo](https://github.com/yeon105/CC_FE-Admin)
