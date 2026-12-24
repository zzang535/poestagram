<div align="center">

# Poestagram

**Path of Exile プレイヤーのためのメディア中心コミュニティ**<br>
A media-first community for Path of Exile players<br>
Path of Exile 플레이어를 위한 미디어 중심 커뮤니티

![Next.js](https://img.shields.io/badge/Next.js_16-000000?logo=nextdotjs&logoColor=white)
![React](https://img.shields.io/badge/React_19-61DAFB?logo=react&logoColor=black)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?logo=typescript&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS_4-06B6D4?logo=tailwindcss&logoColor=white)
![FastAPI](https://img.shields.io/badge/API-FastAPI-009688?logo=fastapi&logoColor=white)

[日本語](#日本語) · [English](#english) · [한국어](#한국어)

</div>

<!-- screenshot: docs/screenshot-feed.png (desktop + mobile) -->

---

## 日本語

### 概要

Poestagram は、アクションRPG **Path of Exile** のプレイヤー向けコミュニティサービスです。このゲームではキャラクタービルドやドロップアイテムを共有する文化が根付いていますが、一般的なSNSは画像が圧縮されゲーム動画向けではなく、ゲーム掲示板はテキスト中心です。Poestagram は画像と短い動画を中心に据えました。

- **期間**: 2025年3月 ～ 2025年12月
- **担当**: 個人開発。企画・UIデザイン・フロントエンド・バックエンド・インフラ
- **リポジトリ**: フロントエンド(本リポジトリ)・バックエンド [poestagram-api](https://github.com/zzang535/poestagram-api)

### 主な機能

| 機能 | 内容 |
|---|---|
| メディアフィード | 画像と動画を一つのフィードに表示、いいね数・コメントのプレビュー |
| 動画の自動再生 | 画面に完全に表示されている間だけ再生し、スクロールで外れると停止 |
| 投稿 | 複数ファイルのアップロード、サーバー側でサムネイル生成・向きの補正 |
| アカウント | メール認証コードによる会員登録、ログイン、パスワード再設定、プロフィール編集 |
| 多言語対応 | 韓国語・英語のUI |
| 運用 | メンテナンスモード、カスタマーセンター |

### 技術的なポイント

**1. 表示領域に応じた動画再生**<br>
独自の `useIntersectionObserver` フック(threshold 1.0)で各投稿を制御し、ユーザーが実際に見ている動画だけを再生します。長いフィードでもCPU・バッテリー・通信量を抑えます。

**2. クライアントとサーバーで分担するメディア処理**<br>
クライアントはファイルを一度アップロードするだけです。APIが画像・動画のサイズを読み取り、動画の回転情報を補正し、サムネイルを抽出してS3に保存し、CloudFrontで配信します。ファイルの読み込み前に正しい縦横比でレイアウトできます。

**3. ユーザー投稿コンテンツのSEO**<br>
全ユーザーと全投稿を返す軽量なAPIから `sitemap.ts` でサイトマップを生成し、`robots.ts` でクロールを制御します。プロフィールと投稿が検索エンジンから見つかります。

**4. メンテナンスモードによる安全なデプロイ**<br>
環境変数 `MAINTENANCE_MODE` 一つでルートレイアウトから全ページをメンテナンス画面に切り替え、DBマイグレーション中にユーザーが不整合なデータに触れないようにしました。

### 技術スタック

| 領域 | スタック |
|---|---|
| フロントエンド | Next.js 16(App Router)・React 19・TypeScript・Tailwind CSS 4 |
| 状態管理・多言語・アニメーション | Zustand・next-intl・GSAP |
| バックエンド | FastAPI・SQLAlchemy 2・Alembic・MySQL・JWT |
| メディア・インフラ | AWS S3・CloudFront・Docker・Vercel |

### アーキテクチャ

```mermaid
flowchart LR
  U[Browser] --> F[Next.js<br>Vercel]
  F -->|REST + JWT| A[FastAPI<br>Docker]
  A --> D[(MySQL)]
  A -->|upload, thumbnail| S[(AWS S3)]
  S --> C[CloudFront]
  C -->|images, videos| U
```

### ローカル実行

```bash
npm install
echo "NEXT_PUBLIC_API_URL=http://localhost:8000" > .env.local
npm run dev
```

---

## English

### Overview

Poestagram is a community service for players of **Path of Exile**, an action RPG where sharing character builds and loot is a big part of the culture. General social apps compress images and are not built around game clips, and game forums are text-first. Poestagram puts images and short videos at the center.

- **Period**: March 2025 – December 2025
- **Role**: Personal project. Planning, UI design, frontend, backend and infrastructure
- **Repositories**: Frontend (this repo) · Backend [poestagram-api](https://github.com/zzang535/poestagram-api)

### Key Features

| Feature | Description |
|---|---|
| Media feed | Image and video posts in a single feed, with like counts and comment previews |
| Auto-play video | A clip plays only while it is fully visible on screen and pauses when you scroll away |
| Posting | Multi-file upload, server-side thumbnail and orientation handling |
| Accounts | Sign-up with email verification code, login, password reset, profile editing |
| Internationalization | Korean and English UI |
| Operations | Maintenance mode switch, customer center page |

### Technical Highlights

**1. Video playback that respects the viewport**<br>
A custom `useIntersectionObserver` hook (threshold 1.0) controls each feed item, so only the clip the user is actually looking at plays. This keeps CPU, battery and data usage low on long feeds.

**2. Media pipeline split between client and server**<br>
The client uploads files once. The API reads image and video dimensions, fixes video rotation metadata, extracts a thumbnail frame, stores everything on S3 and serves it through CloudFront. The feed can lay out media with correct aspect ratios before the files load.

**3. SEO for user-generated content**<br>
`sitemap.ts` builds the sitemap from lightweight API endpoints that list every user profile and post, and `robots.ts` controls crawling. Profiles and posts are discoverable from search engines.

**4. Safe deployments with a maintenance mode**<br>
A single environment variable (`MAINTENANCE_MODE`) switches every page to a maintenance screen at the root layout, so database migrations can run without users hitting half-migrated data.

### Tech Stack

| Area | Stack |
|---|---|
| Frontend | Next.js 16 (App Router) · React 19 · TypeScript · Tailwind CSS 4 |
| State · i18n · Motion | Zustand · next-intl · GSAP |
| Backend | FastAPI · SQLAlchemy 2 · Alembic · MySQL · JWT |
| Media · Infra | AWS S3 · CloudFront · Docker · Vercel |

### Architecture

```mermaid
flowchart LR
  U[Browser] --> F[Next.js<br>Vercel]
  F -->|REST + JWT| A[FastAPI<br>Docker]
  A --> D[(MySQL)]
  A -->|upload, thumbnail| S[(AWS S3)]
  S --> C[CloudFront]
  C -->|images, videos| U
```

### Getting Started

```bash
npm install
echo "NEXT_PUBLIC_API_URL=http://localhost:8000" > .env.local
npm run dev
```

---

## 한국어

### 개요

Poestagram은 액션 RPG **Path of Exile** 플레이어를 위한 커뮤니티 서비스입니다. 이 게임은 캐릭터 빌드와 획득 아이템을 공유하는 문화가 강하지만, 일반 SNS는 이미지가 압축되고 게임 영상에 맞춰져 있지 않으며, 게임 게시판은 글 중심입니다. Poestagram은 이미지와 짧은 영상을 중심에 두었습니다.

- **기간**: 2025년 3월 ~ 2025년 12월
- **역할**: 개인 프로젝트. 기획 · UI 디자인 · 프런트엔드 · 백엔드 · 인프라
- **저장소**: 프런트엔드(이 저장소) · 백엔드 [poestagram-api](https://github.com/zzang535/poestagram-api)

### 주요 기능

| 기능 | 내용 |
|---|---|
| 미디어 피드 | 이미지와 영상을 한 피드에 표시, 좋아요 수 · 댓글 미리보기 |
| 영상 자동 재생 | 화면에 완전히 보이는 동안만 재생하고, 스크롤로 벗어나면 정지 |
| 게시 | 여러 파일 업로드, 서버에서 썸네일 생성 · 방향 보정 |
| 계정 | 이메일 인증 코드 가입, 로그인, 비밀번호 재설정, 프로필 수정 |
| 다국어 | 한국어 · 영어 UI |
| 운영 | 점검 모드, 고객센터 |

### 기술 포인트

**1. 화면 노출에 맞춘 영상 재생**<br>
직접 만든 `useIntersectionObserver` 훅(threshold 1.0)으로 게시물마다 재생을 제어해, 사용자가 실제로 보고 있는 영상만 재생합니다. 긴 피드에서도 CPU · 배터리 · 데이터 사용을 줄입니다.

**2. 클라이언트와 서버가 나눠 맡는 미디어 처리**<br>
클라이언트는 파일을 한 번 올리기만 합니다. API가 이미지 · 영상 크기를 읽고, 영상 회전 정보를 바로잡고, 썸네일을 뽑아 S3에 저장한 뒤 CloudFront로 내보냅니다. 파일을 불러오기 전에도 올바른 비율로 화면을 배치할 수 있습니다.

**3. 사용자 게시물의 검색 노출 (SEO)**<br>
전체 사용자와 게시물을 돌려주는 가벼운 API로 `sitemap.ts`가 사이트맵을 만들고, `robots.ts`로 수집 범위를 정합니다. 프로필과 게시물이 검색엔진에서 찾아집니다.

**4. 점검 모드로 안전한 배포**<br>
환경 변수 `MAINTENANCE_MODE` 하나로 루트 레이아웃에서 모든 화면을 점검 화면으로 바꿔, DB 마이그레이션 중에 사용자가 반쯤 바뀐 데이터를 만나지 않게 했습니다.

### 기술 스택

| 영역 | 스택 |
|---|---|
| 프런트엔드 | Next.js 16 (App Router) · React 19 · TypeScript · Tailwind CSS 4 |
| 상태 관리 · 다국어 · 애니메이션 | Zustand · next-intl · GSAP |
| 백엔드 | FastAPI · SQLAlchemy 2 · Alembic · MySQL · JWT |
| 미디어 · 인프라 | AWS S3 · CloudFront · Docker · Vercel |

### 구성도

```mermaid
flowchart LR
  U[Browser] --> F[Next.js<br>Vercel]
  F -->|REST + JWT| A[FastAPI<br>Docker]
  A --> D[(MySQL)]
  A -->|upload, thumbnail| S[(AWS S3)]
  S --> C[CloudFront]
  C -->|images, videos| U
```

### 로컬 실행

```bash
npm install
echo "NEXT_PUBLIC_API_URL=http://localhost:8000" > .env.local
npm run dev
```
