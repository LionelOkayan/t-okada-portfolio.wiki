<html><head></head><body><h1>Overview</h1>
<h2>このサイトについて</h2>
<p>T.OKADAのポートフォリオサイトです。ITエンジニアとしての<strong>プロフィール・スキルセット・制作実績</strong>をまとめています。</p>
<p>フロントエンドからインフラ・認証まで含めたフルスタックの技術力を、実際に稼働しているこのサイト自体でもアピールしています。</p>
<blockquote>
<p>🔗 <strong>Demo URL:</strong> https://t-okada-portfolio.vercel.app</p>
</blockquote>
&lt;!-- スクリーンショットをここに追加してください --&gt;
&lt;!-- 例: ![トップページ](images/screenshot-top.png) --&gt;
<hr>
<h2>掲載内容</h2>

ページ | 内容
-- | --
トップ | サイト概要・導線
プロフィール | 経歴・スキルセット・使用技術
制作実績 | 開発・制作したプロダクト一覧
実績詳細 | 各プロダクトの技術詳細・担当範囲

</body></html># Overview

## このサイトについて

T.OKADAのポートフォリオサイトです。ITエンジニアとしての**プロフィール・スキルセット・制作実績**をまとめています。

フロントエンドからインフラ・認証まで含めたフルスタックの技術力を、実際に稼働しているこのサイト自体でもアピールしています。

> 🔗 **Demo URL:** https://t-okada-portfolio.vercel.app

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

認証の実装詳細は [[Technical Challenges](https://claude.ai/chat/Technical-Challenges)](Technical-Challenges) を参照してください。

---

## Wiki 目次

| ページ | 内容 |
|--------|------|
| [[Overview](https://claude.ai/chat/Overview)](Overview) | このページ・サイト概要 |
| [[Architecture](https://claude.ai/chat/Architecture)](Architecture) | 技術構成・選定理由 |
| [[Features](https://claude.ai/chat/Features)](Features) | 機能一覧 |
| [[Technical Challenges](https://claude.ai/chat/Technical-Challenges)](Technical-Challenges) | 技術的な挑戦・解決した問題 |
| [[Directory Structure](https://claude.ai/chat/Directory-Structure)](Directory-Structure) | ディレクトリ構成 |
| [[Getting Started](https://claude.ai/chat/Getting-Started)](Getting-Started) | ローカル起動手順 |