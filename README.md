# 🔗 마이링크 (MyLink)

> **"흩어져 있던 나의 모든 세상, 단 하나의 링크로 모아보세요."**  
> **MyLink**는 크리에이터, 프리랜서, 개발자, 1인 비즈니스를 위한 감각적인 올인원 프로필 링크(Bio Link) 서비스입니다.

[![Next.js](https://img.shields.io/badge/Next.js-16.3-black?logo=next.js)](https://nextjs.org/)
[![React](https://img.shields.io/badge/React-19.2-blue?logo=react)](https://react.dev/)
[![TypeScript](https://img.shields.io/badge/TypeScript-5.0-blue?logo=typescript)](https://www.typescriptlang.org/)
[![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-v4-38bdf8?logo=tailwindcss)](https://tailwindcss.com/)
[![Firebase](https://img.shields.io/badge/Firebase-v13-orange?logo=firebase)](https://firebase.google.com/)
[![TanStack Query](https://img.shields.io/badge/TanStack_Query-v5-ff4154?logo=reactquery)](https://tanstack.com/query)

---

## 📖 목차
1. [프로젝트 소개](#-프로젝트-소개)
2. [주요 기능](#-주요-기능)
3. [기술 스택](#-기술-스택)
4. [프로젝트 아키텍처 및 디렉토리 구조](#-프로젝트-아키텍처-및-디렉토리-구조)
5. [시작하기 (Getting Started)](#-시작하기-getting-started)
6. [환경 변수 설정](#-환경-변수-설정)
7. [주요 화면 및 유즈케이스](#-주요-화면-및-유즈케이스)

---

## 🌟 프로젝트 소개

인스타그램, 유튜브, 블로그, 깃허브, 포트폴리오 등 분산되어 있는 나의 링크들을 하나의 페이지로 깔끔하게 정리할 수 있습니다.  
**MyLink**는 직관적인 대시보드와 스마트폰 실시간 시뮬레이터를 통해 누구나 단 1분 만에 감성적인 프로필 페이지를 만들고 공유할 수 있도록 지원합니다.

* **감성적인 디자인**: Bento Grid 레이아웃과 모바일 최적화 반응형 뷰
* **실시간 상호작용**: TanStack Query의 낙관적 업데이트(Optimistic Update)로 딜레이 없는 링크 관리
* **확장 가능한 인프라**: Firebase Authentication 및 Cloud Firestore 기반의 안정적인 실시간 동기화

---

## ✨ 주요 기능

### 1. 🔗 나만의 고유 프로필 링크 (`/[displayName]`)
* 원하는 닉네임으로 고유한 URL 생성 (예: `mylink.io/@myname`)
* 닉네임 실시간 중복 검사 및 즉각적인 프로필 정보(사진, 소개글, 배지) 반영
* 오픈그래프(OG) 이미지 동적 생성으로 SNS 공유 시 깔끔한 미리보기 제공

### 2. ⚡ 직관적인 링크 관리 (CRUD)
* 클릭 한 번으로 새 링크 추가 및 수정/삭제
* 링크별 맞춤형 배지(Badge), 이모지, 설명 문구 설정
* 드래그 및 순서 정렬 지원

### 3. 📱 실시간 폰 목업 & 인터랙티브 시뮬레이터
* 관리 중인 링크 목록과 프로필이 실제 모바일 기기에서 어떻게 보일지 실시간 동기화
* 모던, 다크, 네온 등 다양한 테마 프리셋을 즉시 적용해 볼 수 있는 체험존 제공

### 4. 📊 링크 클릭 & 방문자 분석 통계 (`/stats`)
* Recharts 기반의 직관적인 데이터 시각화 차트
* 링크별 누적 클릭 수, 인기 링크 분석, 기간별 유입 통계 제공

### 5. 🔒 안전한 소셜 인증 & 데이터 동기화
* Google 소셜 로그인(Firebase Auth)을 통한 간편 가입 및 보안성 확보
* Cloud Firestore 실시간 연동 및 TanStack Query 기반 캐싱/낙관적 업데이트

---

## 🛠 기술 스택

### Frontend
* **Core Framework**: [Next.js 16](https://nextjs.org/) (App Router), [React 19](https://react.dev/)
* **Language**: [TypeScript 5](https://www.typescriptlang.org/)
* **Styling**: [Tailwind CSS v4](https://tailwindcss.com/), [shadcn/ui](https://ui.shadcn.com/)
* **Icons & Animation**: [Lucide React](https://lucide.dev/), `tw-animate-css`
* **Toast & Notification**: [Sonner](https://sonner.emilkowal.ski/)
* **Charts**: [Recharts](https://recharts.org/)

### State Management & Data Fetching
* **Server State**: [TanStack Query v5](https://tanstack.com/query) (React Query)
* **Form & Validation**: [React Hook Form](https://react-hook-form.com/), [Zod](https://zod.dev/)

### Backend & Database
* **Authentication**: [Firebase Authentication](https://firebase.google.com/docs/auth) (Google Login)
* **Database**: [Cloud Firestore](https://firebase.google.com/docs/firestore)

### Testing & Code Quality
* **E2E Testing**: [Playwright](https://playwright.dev/)
* **Linter**: ESLint

---

## 📂 프로젝트 아키텍처 및 디렉토리 구조

```text
mylink/
├── src/
│   ├── app/                      # Next.js App Router 페이지 및 API 라우트
│   │   ├── [displayName]/        # 사용자 공개 프로필 링크 페이지 및 동적 OG 이미지
│   │   ├── api/links/            # 링크 관련 API 엔드포인트
│   │   ├── links/                # 링크 관리 대시보드
│   │   ├── p/[slug]/             # 커스텀 슬러그 리디렉션/뷰
│   │   ├── stats/                # 링크 통계 및 분석 대시보드
│   │   ├── layout.tsx            # 루트 레이아웃 (Provider, Toaster 등)
│   │   └── page.tsx              # 메인 랜딩 페이지 및 대시보드 메인
│   ├── components/
│   │   ├── landing/              # 랜딩 페이지 컴포넌트 (히어로, Bento Grid, 시뮬레이터, FAQ 등)
│   │   ├── layout/               # 공통 레이아웃 (헤더, 네비게이션)
│   │   ├── links/                # 링크 카드, 링크 추가/삭제 모달, 폼 스키마
│   │   └── ui/                   # shadcn/ui 기반 공통 UI 컴포넌트 (Button, Card, Dialog 등)
│   ├── context/                  # React Context (AuthContext 등)
│   ├── hooks/                    # 커스텀 훅 (useLinks, useUserProfile 등 TanStack Query 연동)
│   ├── lib/                      # Firebase 초기화, 유틸리티, 쿼리 클라이언트 설정
│   └── types/                    # TypeScript 타입 정의 (Link, User 등)
├── public/                       # 정적 에셋 (이미지, 아이콘 등)
├── .env.example                  # 환경 변수 템플릿 파일
└── package.json                  # 프로젝트 의존성 및 스크립트 정의
```

---

## 🚀 시작하기 (Getting Started)

### 요구 사양
* **Node.js**: `v18.18.0` 이상 (v20 권장)
* **패키지 매니저**: `npm`, `yarn`, `pnpm` 중 선택

### 1. 레포지토리 클론 및 의존성 설치

```bash
# 레포지토리 클론
git clone https://github.com/your-username/mylink.git
cd mylink

# 의존성 패키지 설치
npm install
```

### 2. 환경 변수 설정

루트 디렉토리에 `.env.local` 파일을 생성하고 Firebase 프로젝트 설정을 입력합니다.

```bash
cp .env.example .env.local
```

### 3. 개발 서버 실행

```bash
npm run dev
```

브라우저에서 [http://localhost:3000](http://localhost:3000)으로 접속하면 로컬 개발 환경에서 마이링크를 확인할 수 있습니다.

### 4. 프로덕션 빌드 및 실행

```bash
# 프로덕션 빌드
npm run build

# 프로덕션 서버 실행
npm run start
```

---

## 🔑 환경 변수 설정

`.env.local` 파일에 아래 Firebase 설정 키를 입력해야 정상적으로 인증 및 데이터 저장이 작동합니다.

```env
# Firebase Configuration
NEXT_PUBLIC_FIREBASE_API_KEY=your_api_key_here
NEXT_PUBLIC_FIREBASE_AUTH_DOMAIN=your_project_id.firebaseapp.com
NEXT_PUBLIC_FIREBASE_PROJECT_ID=your_project_id
NEXT_PUBLIC_FIREBASE_STORAGE_BUCKET=your_project_id.appspot.com
NEXT_PUBLIC_FIREBASE_MESSAGING_SENDER_ID=your_messaging_sender_id
NEXT_PUBLIC_FIREBASE_APP_ID=your_app_id
NEXT_PUBLIC_FIREBASE_MEASUREMENT_ID=your_measurement_id
```

---

## 💡 주요 유즈케이스

* **인플루언서 & 크리에이터**: 인스타그램 바이오 링크 하나로 유튜브 최신 영상, 블로그, 협찬 문의 링크를 한곳에서 노출
* **개발자 & 디자이너**: 깃허브, 비핸스, 포트폴리오 웹사이트, 이력서 다운로드 링크를 모던한 인터페이스로 소개
* **소상공인 & 1인 기업**: 스마트스토어, 예약 페이지, 카카오톡 채널 상담 링크를 모아 고객 전환율 극대화

---

## 📄 라이선스

이 프로젝트는 개인 및 비상업적 용도로 자유롭게 활용할 수 있습니다.
