# Housing AI

AI로 공공임대주택 모집공고를 분석해 청년·사회초년생에게 맞는 공고를 추천하는 서비스입니다.

## 기술 스택

| 구분 | 기술 |
|---|---|
| Backend | Java 17, Spring Boot 3.5, Spring Security, JWT, MyBatis, Spring Batch, PDFBox, Spring AI |
| Frontend | Vue 3, Vite, Vue Router, Pinia, Axios |
| DB | MySQL |

## 폴더 구조

```
housing-ai
├── backend    # Spring Boot
│   └── src/main/java/com/housingai
│       ├── domain
│       │   ├── member     # 회원 (A)
│       │   ├── auth       # 로그인, JWT (A)
│       │   ├── notice     # 공고 조회, 검색, 필터링 (A)
│       │   ├── collect    # 공공데이터 수집, PDF 다운로드, Batch (A)
│       │   ├── analysis   # PDF 처리, Spring AI 공고문 분석 (B)
│       │   ├── profile    # 사용자 주거 조건 프로필 (B)
│       │   ├── recommend  # 신청 자격 비교, 맞춤 추천 (B)
│       │   └── favorite   # 관심 공고 (B)
│       └── global         # 공통 응답, 예외 처리, 보안 설정
└── frontend   # Vue 3
```

MyBatis Mapper XML은 `backend/src/main/resources/mapper/{도메인}/`에 둡니다.

## 로컬 실행

### 사전 준비

- JDK 17 이상
- Node.js 22.18 이상
- MySQL 8

### Backend

1. MySQL에 데이터베이스를 만듭니다.
   ```sql
   CREATE DATABASE housing_ai DEFAULT CHARACTER SET utf8mb4;
   ```
2. `backend/src/main/resources/application-local.example.yml`을 같은 폴더에 `application-local.yml`로 복사하고 값을 채웁니다. 이 파일은 커밋되지 않습니다.
3. 서버를 실행합니다.
   ```bash
   cd backend
   ./gradlew bootRun
   ```
4. `http://localhost:8080/api/health`에서 `OK`가 나오면 정상입니다.

### Frontend

```bash
cd frontend
npm install
npm run dev
```

`http://localhost:5173`에 접속합니다. `/api` 요청은 Vite 프록시를 통해 `localhost:8080`으로 전달됩니다.
