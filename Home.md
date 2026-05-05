# Overview
 
## このサイトについて
 
T.OKADAのポートフォリオサイトです。ITエンジニアとしての**プロフィール・スキルセット・制作実績**をまとめています。
 
フロントエンドからインフラ・認証まで含めたフルスタックの技術力を、実際に稼働しているこのサイト自体でもアピールしています。
 
> 🔗 **Demo URL:** https://t-okada-portfolio.vercel.app

※アクセスにはMagic Link認証によるログインが必要です。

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

# Technical Challenges
 
Supabase Magic Link認証の実装において直面した技術的な問題と、その調査・解決のプロセスをまとめています。
 
---
 
## 1. @supabase/auth-helpers-nextjs が本番環境で動作しない
 
### 問題
 
Vercelにデプロイ後、以下のエラーが発生しサイトが全く表示されなくなった。
 
```
500: INTERNAL_SERVER_ERROR
Code: MIDDLEWARE_INVOCATION_FAILED
```
 
ローカル環境では正常に動作していたため、原因の特定に時間がかかった。
 
### 原因
 
当初使用していた `@supabase/auth-helpers-nextjs` が非推奨となっており、VercelのEdge Runtime（middleware.tsの実行環境）で動作しなくなっていた。
 
```
// ❌ 非推奨・Edge Runtimeで動作しない
import { createMiddlewareClient } from '@supabase/auth-helpers-nextjs'
```
 
### 解決策
 
現在の推奨パッケージである `@supabase/ssr` に移行した。
 
```typescript
// ✅ 現在の推奨パッケージ
import { createServerClient } from '@supabase/ssr'
```
 
合わせて以下のクライアント生成関数も全て移行した。
 
| 移行前 | 移行後 | 使用箇所 |
|--------|--------|---------|
| `createMiddlewareClient` | `createServerClient` | middleware.ts |
| `createClientComponentClient` | `createBrowserClient` | login/page.tsx・LogoutButton.tsx |
| `createRouteHandlerClient` | `createServerClient` | auth/callback/route.ts |
 
### 教訓
 
パッケージのdeprecation警告はビルドログに出ていたが、ローカルで動いていたため見落としていた。**ビルドログの警告は動作していても必ず確認する。**
 
---
 
## 2. Next.js 15での cookies() の非同期対応
 
### 問題
 
`app/auth/callback/route.ts` でセッションの確立に失敗し、Magic Linkをクリックしてもログインが完了しなかった。
 
### 原因
 
Next.js 15から `cookies()` が非同期関数に変更された。`await` をつけずに呼び出していたため、Cookieの読み書きが正常に動作せずセッションが確立されなかった。
 
```typescript
// ❌ Next.js 15では動作しない
const cookieStore = cookies()
 
// ✅ awaitが必須
const cookieStore = await cookies()
```
 
### 解決策
 
`cookies()` に `await` を追加した。
 
### 教訓
 
Next.jsのメジャーバージョンアップで破壊的変更が入ることがある。**公式のマイグレーションガイドを確認する習慣をつける。**
 
---
 
## 3. middleware.ts のmatcherから /auth/callback が除外されずログインループが発生
 
### 問題
 
Magic Linkをクリックしてコールバック処理が実行されるはずが、ログインページに戻るループが発生し続けた。Vercelのログを確認すると `/auth/callback` が常に `307` リダイレクトになっていた。
 
```
GET /auth/callback → 307
GET /             → 307
GET /login        → 200  ← ループ
```
 
### 原因
 
`middleware.ts` のmatcherパターンで `/auth/callback` を除外する記述に、先頭のスラッシュが抜けていた。
 
```typescript
// ❌ auth/callback（スラッシュなし）では除外されない
matcher: ["/((?!_next/static|_next/image|favicon.ico|auth/callback).*)"]
 
// ✅ /auth/callback（スラッシュあり）が正しい
matcher: ["/((?!_next/static|_next/image|favicon.ico|/auth/callback).*)"]
```
 
### 解決策
 
matcherのパターンに先頭スラッシュを追加した。
 
### 教訓
 
matcherの正規表現は細かい記述ミスが大きな影響を与える。**Vercelのログでmiddlewareのステータスコードを確認することで、問題の切り分けができる。**
 
---
 
## 4. public/ 以下の画像がmiddlewareにブロックされて表示されない
 
### 問題
 
ログインページのロゴ画像（`/logo.png`）が表示されなかった。Vercelのログを確認すると `/logo.png` が `307` リダイレクトになっていた。
 
```
GET /logo.png → 307（/loginにリダイレクト）
```
 
### 原因
 
`public/` 以下の画像ファイルもmiddlewareの対象になっており、未認証状態では `/login` にリダイレクトされていた。
 
### 解決策
 
matcherに画像ファイルの拡張子を除外するパターンを追加した。
 
```typescript
matcher: [
  "/((?!_next/static|_next/image|favicon.ico|_next/|/auth/callback|\\.png$|\\.jpg$|\\.svg$|\\.ico$|\\.webp$).*)"
]
```
 
### 教訓
 
middlewareのmatcherは静的ファイルだけでなく、**`public/` 以下の画像ファイルも明示的に除外する必要がある。**
 
---
 
## 5. Supabase Redirect URLsの設定ミスによるログインループ
 
### 問題
 
Magic Linkをクリックすると正しいドメインではなく、Vercelのプレビュードメインにリダイレクトされ続けた。
 
```
本来: https://本番ドメイン.vercel.app/auth/callback
実際: https://プレビュードメイン.vercel.app/login
```
 
### 原因
 
トラブル対応中にデバッグ目的でSupabaseの `Redirect URLs` に複数のURLを追加していたため、意図しないドメインへのリダイレクトが発生していた。
 
```
❌ 問題のある状態（不要なURLが混在）
https://本番ドメイン.vercel.app/auth/callback
https://プレビュードメイン.vercel.app/
https://プレビュードメイン.vercel.app/**
https://t-*-プロジェクト名.vercel.app
https://*-プロジェクト名.vercel.app/auth/callback
```
 
### 解決策
 
Redirect URLsを必要最小限の2つだけに整理した。
 
```
✅ 正しい設定
http://localhost:3000/auth/callback
https://本番ドメイン.vercel.app/auth/callback
```
 
### 教訓
 
Redirect URLsはホワイトリスト形式なので、**デバッグ中に追加したURLは解決後に必ず整理する。** 不要なURLが残っていると予期しないリダイレクトの原因になる。
 
---
 
## 6. ローカル環境でMagic Linkが本番URLになる
 
### 問題
 
ローカル環境（localhost）でMagic Linkを送信したのに、届いたメールのリンクが本番URLになっていた。
 
### 原因
 
SupabaseのRedirect URLsにローカル用のURLが登録されていなかった。
 
### 解決策
 
以下をRedirect URLsに追加した。
 
```
http://localhost:3000/auth/callback
```
 
### 教訓
 
**ローカル用と本番用のURLを両方登録しておく。** Site URLは本番URLに設定し、Redirect URLsでローカルを追加するのが正しい運用。
 
---
 
## まとめ：調査・デバッグの進め方
 
今回の実装を通じて、本番環境特有の問題を調査する際の有効な手順を習得した。
 
```
① Vercel Logs → Functionsフィルターで詳細ログを確認
        ↓
② Middlewareのステータスコードを確認（200なら正常通過）
        ↓
③ FunctionのステータスコードでRoute Handlerの動作を確認
        ↓
④ Supabase Authentication → Logsで認証イベントを確認
        ↓
⑤ Magic Linkのメール内URLを直接確認してリダイレクト先を特定
```
 
**ローカルで動いて本番のみ失敗する場合は、環境変数・Edge Runtime対応・デプロイ後の再読み込みを最初に疑う。**
 