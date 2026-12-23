<div align="center">

# 🐾 어디가개

**오늘 강아지랑 어디 가개?**

반려견과 함께 갈 수 있는 장소를 찾고, 나들이 코스를 짜고, 견주끼리 정보를 나누는 서비스

**[서비스 바로가기 → wheredog.kro.kr](https://wheredog.kro.kr/)**

<img src="images/home.png" alt="어디가개 홈 화면" width="760">

</div>

## 목차

1. [프로젝트 소개](#1-프로젝트-소개)
2. [주요 기능](#2-주요-기능)
3. [기술 스택](#3-기술-스택)
4. [시스템 구조](#4-시스템-구조)
5. [기술적으로 신경 쓴 점](#5-기술적으로-신경-쓴-점)
6. [DB 설계](#6-db-설계)
7. [사용 데이터](#7-사용-데이터)
8. [팀원](#8-팀원)
9. [레포지토리](#9-레포지토리)

## 1. 프로젝트 소개

반려견과 외출하려면 갈 수 있는 곳인지, 우리 강아지 체급도 되는지, 목줄이나 이동장이 필요한지, 오늘 날씨는 괜찮은지를 여러 곳에서 따로 확인해야 합니다.

어디가개는 공공데이터 장소 **3,228곳**과 견주들의 제보를 한곳에 모아, 장소 찾기부터 코스 짜기까지 한 번에 할 수 있게 합니다.

| 항목 | 내용 |
| --- | --- |
| 기간 | 2026.12.10 ~ 2026.12.24 |
| 인원 | 2명 |
| 구분 | SSAFY 16기 1학기 관통 프로젝트 |

## 2. 주요 기능

### 🗺️ 멍플레이스 지도

지역, 분류, **반려견 체급**으로 갈 수 있는 장소를 찾습니다. 장소를 누르면 동반 조건과 제한사항을 원문 그대로 보여 주고, 마음에 드는 곳은 찜할 수 있습니다. 지도에는 기온, 미세먼지, 추정 지면온도를 반영한 산책 날씨도 함께 표시합니다.

<img src="images/map.png" alt="멍플레이스 지도 화면" width="760">

### 🤖 AI 멍플래너

지역, 반려견, 이동수단, 나들이 유형을 고르면 AI가 코스를 추천합니다. 조건에 맞는 장소를 DB에서 먼저 고른 뒤 그 안에서만 추천하며, 추천받은 코스는 편집기로 가져와 고칠 수 있습니다.

| 조건 입력 | 추천 결과 |
| :---: | :---: |
| <img src="images/ai-input.png" alt="AI 멍플래너 조건 입력 화면" width="380"> | <img src="images/ai-result.png" alt="AI 멍플래너 추천 결과 화면" width="380"> |

### 🧭 나들이 코스

공공데이터 장소와 견주 제보를 함께 검색해 경유지로 담습니다. 순서, 방문 시간, 메모를 정하면 지도에서 동선과 직선거리를 바로 확인할 수 있습니다.

<img src="images/course.png" alt="나들이 코스 편집 화면" width="760">

### 📸 멍멍 제보

직접 다녀온 장소를 위치, 동반 조건, 사진, 후기와 함께 공유합니다. 이번 주 제보 중 좋아요가 많은 3곳은 '견주 Pick'으로 보여 줍니다.

<img src="images/report.png" alt="멍멍 제보 화면" width="760">

### 💬 커뮤니티 · 펫 뉴스

수다방에서 산책메이트를 구하거나 꿀팁을 나누고, 견주 Q&A에서 묻고 답합니다. 펫 뉴스는 매일 오전 7시에 자동으로 모으며, 기사 앞부분과 출처, 원문 링크만 제공합니다.

| 수다방 | 견주 Q&A |
| :---: | :---: |
| <img src="images/board.png" alt="수다방 화면" width="380"> | <img src="images/qna.png" alt="견주 Q&A 화면" width="380"> |

<img src="images/news.png" alt="펫 뉴스 화면" width="760">

### 🐶 마이멍

반려견을 여러 마리 등록하고 대표견을 정할 수 있습니다. 저장한 코스, 찜한 장소, 내가 쓴 제보와 글도 한 화면에서 봅니다.

<img src="images/mypage.png" alt="마이멍 화면" width="760">

> 화면 속 회원, 제보, 게시글은 시연용 예시 데이터입니다.

## 3. 기술 스택

| 영역 | 기술 |
| --- | --- |
| Frontend | Vue 3 · Vite 8 · Vue Router 5 · Pinia 4 · Axios · Kakao Maps SDK |
| Backend | Java 21 · Spring Boot 4.1 · Spring Security · JWT · MyBatis · Maven |
| AI | Spring AI 2.0 · GPT-4.1 mini (SSAFY GMS) |
| Database | MySQL 8 · Redis 7 |
| Infra | AWS EC2 · S3 · CloudFront · Docker Compose · Nginx |
| CI/CD | GitHub Actions · Docker Hub · AWS Systems Manager |
| 협업 | GitHub · Notion |

## 4. 시스템 구조

### 서비스 요청 흐름

```mermaid
flowchart LR
    U["사용자"] -->|HTTPS| CF["CloudFront"]
    U --> KM["Kakao Maps"]
    CF -->|화면| WEB["S3<br/>Vue 빌드 파일"]
    CF -->|"/api/*"| NG

    subgraph EC2["EC2 · Docker Compose"]
        NG["Nginx"] --> APP["Spring Boot"]
        APP --> DB[("MySQL")]
        APP --> RD[("Redis")]
    end

    APP --> UP["S3<br/>업로드 사진"]
    APP --> EXT["외부 서비스<br/>GMS · Open-Meteo<br/>뉴스 RSS · Gmail"]
```

- 화면과 API를 같은 주소로 제공합니다. CloudFront가 `/api/*` 요청만 EC2로 보냅니다.
- Redis에는 Refresh Token과 AI 호출 횟수를 저장합니다.

### 배포 흐름

```mermaid
flowchart LR
    PR["develop → main 머지"] --> GA["GitHub Actions"]
    GA -->|"frontend 빌드"| S3["S3 업로드"] --> INV["CloudFront 캐시 비우기"]
    GA -->|"backend 이미지"| DH["Docker Hub"]
    GA -->|"배포 명령"| SSM["Systems Manager"] --> EC2["EC2"]
    DH -->|"이미지 pull"| EC2
```

- 개발은 `develop`, 배포는 `main` 브랜치에서 합니다. `main`에 머지하면 자동으로 배포됩니다.

## 5. 기술적으로 신경 쓴 점

<!-- TODO: 내용 채우기 (문제 → 해결 → 결과) -->

_작성 예정_

## 6. DB 설계

테이블 15개로 구성했습니다.

```mermaid
erDiagram
    members ||--o{ pets : "보호자"
    members ||--o{ courses : "만듦"
    members ||--o{ place_wishes : "찜"
    members |o--o{ spot_reports : "제보"
    members ||--o{ report_likes : "좋아요"
    members |o--o{ posts : "작성"
    members |o--o{ post_comments : "작성"
    members |o--o{ qna_questions : "질문"
    members |o--o{ qna_answers : "답변"
    sidos ||--o{ guguns : "포함"
    guguns |o--o{ pet_places : "지역"
    guguns |o--o{ spot_reports : "지역"
    pet_places ||--o{ place_wishes : "찜 받음"
    spot_reports ||--o{ report_likes : "좋아요 받음"
    courses ||--|{ course_stops : "경유지"
    pet_places |o--o{ course_stops : "장소"
    spot_reports |o--o{ course_stops : "제보"
    posts ||--o{ post_comments : "댓글"
    qna_questions ||--o{ qna_answers : "답변"
    pet_news {
        bigint news_id PK
        varchar original_url UK
    }
```

- **공공데이터와 제보를 분리했습니다.** 출처와 관리 방식이 달라 `pet_places`와 `spot_reports`를 따로 둡니다.
- **코스 경유지는 스냅샷입니다.** 원본 장소가 지워져도 코스가 깨지지 않도록 이름, 주소, 좌표를 복사해 둡니다.
- **탈퇴해도 커뮤니티 글은 남습니다.** 작성자만 비우고 "탈퇴한 회원"으로 표시합니다.

## 7. 사용 데이터

| 데이터 | 출처 | 사용처 |
| --- | --- | --- |
| 반려동물 동반 가능 문화시설 | 한국문화정보원 | 장소 2,301곳 |
| 반려동물 동반여행 정보 | 한국관광공사 | 장소 927곳 |
| 지도, 장소 검색 | Kakao Maps | 지도 표시, 제보 위치 선택 |
| 날씨, 대기질 | Open-Meteo (CAMS) | 산책 날씨 |
| 반려동물 뉴스 | 한국반려동물신문, 뉴스펫 RSS | 펫 뉴스 |

장소 수는 2026.12.17 적재 기준입니다. 실제 동반 조건은 바뀔 수 있으니 방문 전에 확인해 주세요.

## 8. 팀원

| 이름 | 역할 | 담당 |
| --- | --- | --- |
| **서현승** | 팀장 | 회원 · 로그인 · 반려견, 멍멍 제보, 커뮤니티, 펫 뉴스, 마이멍, 개발 환경 · 배포 |
| **권규빈** | 팀원 | 공공데이터 수집 · 적재, 멍플레이스 지도 · 찜, 나들이 코스, 산책 날씨, AI 멍플래너 |

기획, DB 설계, API 설계는 함께 했습니다.

## 9. 레포지토리

| 레포 | 내용 |
| --- | --- |
| [backend](https://github.com/wheredog/backend) | Spring Boot API 서버, 공공데이터 수집 스크립트, 서버 배포 설정 |
| [frontend](https://github.com/wheredog/frontend) | Vue 웹 화면 |

두 레포는 비공개이며 팀원만 볼 수 있습니다.
