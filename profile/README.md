<img width="100%" alt="미리보기" src="https://github.com/user-attachments/assets/0b13d646-9bb7-404a-b0ce-4f2e9f958b54" />

<br/>

# 1. Project Overview (프로젝트 개요)
- 프로젝트 이름: Chain on
- 프로젝트 설명: 자영업 가맹점 납품 및 관리 플랫폼

<br/>
<br/>

# 2. Team Members (팀원 소개)
<table>
  <tr>
    <td align="center"><img src="https://github.com/seoyunch.png" width="200" height="200"></td>
  </tr>
  <tr>
    <td align="center"><a href="https://github.com/seoyunch">최서윤</a></td>
  </tr>
  <tr>
    <td align="center">Solo Project</td>
  </tr>
</table>
<br/>
<br/>

# 3. Key Features (주요 기능)
## 3.1 공통 기능

- **로그인**:
  - 사용자 인증 정보를 통해 로그인합니다.
  - HQ_ADMIN, FRANCHISE_USER로 나뉘어 반환되는 페이지가 분리됩니다.
  


## 3.2 HQ_ADMIN 기능

- **본사 계정 회원가입**:
  - 회원가입 시 DB에 HQ_ADMIN 역할 유저정보가 등록됩니다.

- **가맹점 계정 등록**:
  - FRANCHISE_USER 계정을 등록합니다.
  - 삭제 및 수정이 가능합니다.

- **품목 등록**:
  - 가맹점에 납품할 품목명과 가격 정보를 등록합니다.
  - 삭제 및 수정이 가능합니다.

- **공지 등록**:
  - 가맹점에게 알릴 공지사항을 등록합니다.
  - 긴급 공지 여부를 구분할 수 있습니다.
  - 삭제가 가능합니다.

- **주문 관리**:
  - 가맹점의 주문을 수동으로 등록합니다.
  - 가맹점 주문을 승인하고 배송처리 합니다.
  - 가맹점 주문을 수정하거나 삭제합니다.

- **대시보드 통계**:
  - 최근 주문, 처리중인 주문 등을 조회하여 수치화 합니다.
  - 일, 주, 월, 년간 총 수입을 통계합니다.
  - 일, 주, 월, 년간 가맹점 수입 순위를 통계합니다.

## 3.3 FRANCHISE_USER 기능
- **주문 등록**:
  - 발주 넣을 주문을 등록합니다.

- **공지사항 조회**:
  - 본사 계정에서 내려온 공지사항 목록을 확인합니다.

- **주문 조회**:
  - 해당 가맹점 주문을 기간별, 상태별로 조회합니다.


<br/>
<br/>

# 4. UI
<table align="center" style="border-collapse: collapse; width: 100%; max-width: 1200px; margin: 20px auto; table-layout: fixed;">
  <tr>
    <td align="center" style="width: 50%; padding: 10px;">
      <img src="https://github.com/user-attachments/assets/fc7e97d5-af37-4216-aa04-b6a0d7ba176d" 
        alt="로그인" style="width: 560px; max-width: 100%; height: auto;">
      <p><strong>로그인</strong></p>
    </td>
    <td align="center" style="width: 50%; padding: 10px;">
      <img src="https://github.com/user-attachments/assets/6220a004-f750-4881-876d-177e4efd7630" 
        alt="회원가입" style="width: 560px; max-width: 100%; height: auto;"/>
      <p><strong>HQ_ADMIN 회원가입</strong></p>
    </td>
  </tr>
  <tr>
    <td align="center" style="width: 50%; padding: 10px;">
      <img src="https://github.com/user-attachments/assets/996f1a5e-d370-428c-927d-13238f1eda46"
        alt="대시보드" style="width: 560px; max-width: 100%; height: auto;">
      <p><strong>대시보드</strong></p>
    </td>
    <td align="center" style="width: 50%; padding: 10px;">
      <img src="https://github.com/user-attachments/assets/d2f185a9-9518-4038-bd9e-30fb177fa8dc"
        alt="품목관리" style="width: 560px; max-width: 100%; height: auto;"/>
      <p><strong>품목관리</strong></p>
    </td>
  </tr>
  <tr>
    <td align="center" style="width: 50%; padding: 10px;">
      <img src="https://github.com/user-attachments/assets/91877cb6-e573-4ca5-a843-dacf7c2bd746"
        alt="공지등록" style="width: 560px; max-width: 100%; height: auto;"/>
      <p><strong>공지관리</strong></p>
    </td>
    <td align="center" style="width: 50%; padding: 10px;">
      <img src="https://github.com/user-attachments/assets/964356d6-8e37-4266-a330-e1cca6662001"
        alt="가맹점관리" style="width: 560px; max-width: 100%; height: auto;"/>
      <p><strong>가맹점관리</strong></p>
    </td>
  </tr>
  <tr>
    <td align="center" style="width: 50%; padding: 10px;">
      <img src="https://github.com/user-attachments/assets/69b02f9a-c87d-43ad-9c5a-08384e616903"
        alt="발주하기" style="width: 560px; max-width: 100%; height: auto;"/>
      <p><strong>발주하기</strong></p>
    </td>
    <td align="center" style="width: 50%; padding: 10px;">
      <img src="https://github.com/user-attachments/assets/b46d9865-e107-4ff5-8597-b32d7c606498"
        alt="주문내역조회" style="width: 560px; max-width: 100%; height: auto;"/>
      <p><strong>주문내역조회</strong></p>
    </td>
  </tr>
</table>



# 5. Technology Stack (기술 스택)

### Frontend
![TS](https://shields.io/badge/TypeScript-3178C6?logo=TypeScript&logoColor=FFF&style=flat-square)
![React](https://img.shields.io/badge/React-61DAFB?style=flat&logo=react&logoColor=black)
![Vite](https://img.shields.io/badge/Vite-646CFF?style=flat&logo=vite&logoColor=white)
![TailwindCSS](https://img.shields.io/badge/Tailwind_CSS-grey?&logo=tailwind-css&logoColor=38B2AC)
![Vercel](https://img.shields.io/badge/Vercel-000000?&logo=vercel&logoColor=white)

### Backend
![Java](https://img.shields.io/badge/Java-007396?style=flat&logo=java&logoColor=white)
![Spring Boot](https://img.shields.io/badge/Spring%20Boot-6DB33F?style=flat&logo=springboot&logoColor=white)
![JPA](https://img.shields.io/badge/JPA-000000?style=flat&logo=hibernate&logoColor=white)
![Spring Security](https://img.shields.io/badge/Spring%20Security-6DB33F?style=flat&logo=springsecurity&logoColor=white)

### AI Integration
![Google Gemini](https://img.shields.io/badge/Google%20Gemini-886FBF?logo=googlegemini&logoColor=fff)

### Infra
![Docker](https://img.shields.io/badge/Docker-326CE5?style=flat&logo=docker&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub%20Actions-2088FF?style=flat&logo=githubactions&logoColor=white)
![Docker Hub](https://img.shields.io/badge/Docker%20Hub-2496ED?style=flat&logo=docker&logoColor=white)
![AWS](https://custom-icon-badges.demolab.com/badge/AWS-%23FF9900.svg?logo=aws&logoColor=white)

### DB
![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=flat&logo=mysql&logoColor=white)
![Redis](https://img.shields.io/badge/Redis-DC382D?style=flat&logo=redis&logoColor=white)
<br/>
<br/>

