# Overview
 
## このサイトについて
 
T.OKADAのポートフォリオサイトです。ITエンジニアとしての**プロフィール・スキルセット・制作実績**をまとめています。
 
フロントエンドからインフラ・認証まで含めたフルスタックの技術力を、実際に稼働しているこのサイト自体でもアピールしています。
 
> 🔗 **Demo URL:** https://t-okada-portfolio.vercel.app

※アクセスにはログインが必要です。

<!-- スクリーンショットをここに追加してください -->
<!-- 例: ![トップページ](images/screenshot-top.png) -->
 
---
 
## 掲載内容
 
| ページ | 内容 |
|--------|------|
| トップ | サイト概要・導線 |
| プロフィール | 経歴・スキルセット・使用技術 |
| 制作実績 | 開発・制作したプロダクト一覧 |
| 実績詳細 | 各プロダクトの技術詳細・担当範囲 |
 
---
 
## 技術スタック
 
### フロントエンド
| 技術 | 用途 |
|------|------|
| Next.js (App Router) | フレームワーク |
| TypeScript | 型安全な開発 |
| Sass | コンポーネントスタイリング |
| Tailwind CSS | 共通スタイル |
 
### バックエンド・インフラ
| 技術 | 用途 |
|------|------|
| Supabase Auth | Magic Link認証 |
| MicroCMS | コンテンツ管理（ヘッドレスCMS） |
| Vercel | ホスティング・自動デプロイ |
 
---
 
## 認証について
 
本サイトは**Magic Link認証（Supabase Auth）**により、招待制のプライベートサイトとして運用しています。パスワード不要でメールアドレスのみでログインできるセキュアな構成です。
 
```
未認証アクセス → /login にリダイレクト
        ↓
メールアドレス入力 → Magic Link 送信
        ↓
メール内リンクをクリック → 認証完了 → サイト閲覧
```
 
認証の実装詳細は Technical Challenges を参照してください。
 
---
 
## Wiki 目次
 
| ページ | 内容 |
|--------|------|
| Overview | このページ・サイト概要 |
| Architecture | 技術構成・選定理由 |
| Features | 機能一覧 |
| Technical Challenges | 技術的な挑戦・解決した問題 |
| Directory Structure | ディレクトリ構成 |

# Architecture
 
## 構成図
 
```
ブラウザ
  ↓
Vercel（ホスティング・自動デプロイ）
  ↓
middleware.ts（全ページ認証ガード）
  ↓
Next.js App Router
  ├─ フロントエンド（Sass / Tailwind CSS）
  ├─ Supabase Auth（Magic Link認証・セッション管理）
  └─ MicroCMS（コンテンツ取得）
```
 
---
 
## ディレクトリ構成
 
```
t-okada-portfolio/
├── app/                          # Next.js App Router ルートディレクトリ
│   ├── _components/              # 全ページ共通コンポーネント群
│   │   ├── AuthHeader/           # 認証ページ専用ヘッダー
│   │   ├── ConditionalHeader/    # 認証状態に応じてヘッダーを出し分け
│   │   ├── Header/               # サイト共通ヘッダー
│   │   ├── Footer/               # サイト共通フッター
│   │   ├── Hero/                 # トップページヒーローセクション
│   │   ├── PortfolioList/        # 制作実績一覧
│   │   ├── BlogList/             # ブログ記事一覧
│   │   ├── Article/              # 記事本文
│   │   ├── ArticleBlog/          # ブログ記事カード
│   │   ├── Breadcrumbs/          # パンくずナビゲーション
│   │   ├── Category/             # カテゴリーラベル
│   │   ├── Date/                 # 日付フォーマット
│   │   ├── Pagination/           # ページネーション
│   │   └── LogoutButton.tsx      # ログアウトボタン
│   ├── _constants/               # サイト全体の定数定義
│   ├── _libs/
│   │   ├── microcms.ts           # MicroCMS APIクライアント
│   │   └── utils.ts              # 汎用ユーティリティ関数
│   ├── auth/callback/
│   │   └── route.ts              # Magic Linkコールバック処理
│   ├── login/
│   │   └── page.tsx              # ログインページ
│   ├── portfolio/                # 制作実績ページ群
│   │   ├── [slug]/               # 実績詳細（動的ルート）
│   │   └── p/[current]/          # ページネーション
│   ├── blog/                     # ブログページ群
│   │   └── [slug]/               # 記事詳細（動的ルート）
│   ├── profile/                  # プロフィールページ
│   ├── layout.tsx                # ルートレイアウト
│   ├── page.tsx                  # トップページ
│   ├── template.tsx              # ページ遷移テンプレート
│   ├── robots.txt                # クローラー制御（App Router版）
│   └── sitemap.ts                # サイトマップ自動生成
├── public/                       # 静的ファイル（画像・SVGなど）
├── middleware.ts                 # 認証チェックミドルウェア
├── next.config.mjs               # Next.js設定
├── tailwind.config.js            # Tailwind CSS設定
├── tsconfig.json                 # TypeScript設定
└── .env.local                    # 環境変数（Git管理外）
```
 
---
 
## 技術スタック
 
### フロントエンド
| 技術 | バージョン | 選定理由 |
|------|-----------|---------|
| Next.js (App Router) | 15.x | App RouterによるServer / Client Componentsの分離を実務レベルで習得するために採用。SSR・SSGの使い分けも経験できる構成にした |
| TypeScript | 5.x | 型安全な開発経験の習得と、コンポーネントのprops管理・APIレスポンスの型定義など保守性向上のために採用 |
| Sass | - | コンポーネント単位のスタイリングに採用。CSS Modulesと組み合わせてスコープを管理している |
| Tailwind CSS | 3.x | 共通レイアウト・ユーティリティクラスに採用。SassとTailwindの使い分けを設計する経験を積むために併用している |
 
### バックエンド・インフラ
| 技術 | 選定理由 |
|------|---------|
| Supabase Auth | パスワードレス認証（Magic Link OTP）の実装経験を積むために採用。middlewareによるサーバーサイドでのセッション管理まで含めて実装した |
| MicroCMS | 日本製ヘッドレスCMSの実務経験を積むために採用。コンテンツをAPIで取得する構成にすることで、CMSとフロントエンドを疎結合に保っている |
| Vercel | Next.jsとの親和性が高く、GitHubへのプッシュで自動デプロイが完結するCI/CDパイプラインを経験するために採用 |
 
---
 
## 技術選定の全体方針
 
本サイトは**モダンなフロントエンド技術の習得と本番環境での運用経験を積むこと**を主目的として技術スタックを選定しています。
 
単にサイトを公開するだけでなく、以下の経験を得ることを意識しました。
 
- **認証・インフラまで自分で構築する**フルスタックの経験
- **本番環境特有の問題**（Edge Runtime・デプロイ・環境変数管理）への対応経験
- **モダンなツールチェーン**（App Router・TypeScript・Supabase）の実践的な習得
認証フローの詳細は Technical Challenges を参照してください。

# Features
 
## 機能一覧
 
| 機能 | 説明 | 使用技術 |
|------|------|---------|
| Magic Link認証 | パスワード不要のメール認証。全ページに認証ガードを適用 | Supabase Auth / middleware.ts |
| 制作実績一覧 | ポートフォリオ一覧表示・ページネーション対応 | MicroCMS / Next.js動的ルート |
| 制作実績詳細 | 各実績の技術詳細・担当範囲を表示 | MicroCMS / Next.js動的ルート |
| ブログ一覧 | ブログ記事の一覧表示 | MicroCMS |
| ブログ詳細 | 記事本文・カテゴリー・パンくずナビ表示 | MicroCMS |
| プロフィール | 経歴・スキルセット・使用技術を表示 | Next.js |
| サイトマップ自動生成 | 全ページのサイトマップを自動生成 | Next.js (sitemap.ts) |
| クローラーブロック | 検索エンジンへの非公開設定 | robots.txt |
 
---
 
## 各機能の詳細
 
### 🔐 Magic Link認証
 
メールアドレスを入力するだけでログインできるパスワードレス認証。
 
```
メールアドレス入力
        ↓
Magic Link メール送信（Supabase Auth）
        ↓
メール内リンクをクリック
        ↓
/auth/callback でセッション確立
        ↓
トップページへ遷移
```
 
- 未認証状態では全ページへのアクセスを `/login` にリダイレクト
- ホワイトリストによる招待制アクセス制御
- `middleware.ts` によるサーバーサイドでのセッション検証
---
 
### 📂 制作実績
 
MicroCMSで管理したコンテンツをAPIで取得して表示。
 
- 一覧ページにページネーション機能を実装
- 動的ルート（`/portfolio/[slug]`）で詳細ページを生成
- 画像・カテゴリー・担当範囲などの情報を表示
---
 
### 📝 ブログ
 
MicroCMSで管理したブログ記事を一覧・詳細で表示。
 
- カテゴリーラベル・投稿日・パンくずナビゲーションを表示
- 動的ルート（`/blog/[slug]`）で記事詳細ページを生成
---
 
### 👤 プロフィール
 
経歴・スキルセット・使用技術をまとめたページ。
 
---
 
### 🗺️ サイトマップ・クローラー制御
 
- `sitemap.ts` により全ページのサイトマップを自動生成
- `robots.txt` で検索エンジンのクローリングをブロック（プライベートサイトのため）
 