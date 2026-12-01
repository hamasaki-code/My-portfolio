# My Portfolio

Taishi Hamasaki のポートフォリオサイトです。Web・モバイルアプリ開発の経歴、スキル、制作実績をまとめています。

[公開サイトを見る](https://taishi-hamasaki-portfolio.vercel.app/)

![ポートフォリオのトップページ](public/portfolio.png)

## 主な機能

- トップページでは、自己紹介、制作実績、スキル、経歴、問い合わせ先を一覧できます。
- 制作実績の詳細ページでは、タスク・習慣管理アプリ「RITSU」、技術ブログ「Hamayan.dev」、卒業研究などの目的や実装内容を紹介しています。
- スキルはカテゴリで絞り込めます。ライト・ダークモードは端末の設定に連動し、手動で切り替えた設定も保存します。

## 実装

- **画面** — Next.js の App Router と React、TypeScript で構成し、Tailwind CSS でレスポンシブ表示、Framer Motion でアニメーションを実装しています。
- **制作実績** — 一覧と詳細で同じ [プロジェクトデータ](app/data/projects.js) を参照し、`generateStaticParams` で各詳細ページをビルド時に生成します。
- **SEO** — 詳細ページごとにタイトル、説明文、OGP 画像、JSON-LD を出力します。サイトマップと `robots.txt` はビルド後に生成します。
- **問い合わせ** — `/api/sendmail` で入力検証、送信回数の制限、reCAPTCHA の検証を行い、Nodemailer でメールを送信します。
- **公開・計測** — Vercel で公開し、Web Analytics と Speed Insights でアクセス状況と表示パフォーマンスを計測します。

## テスト

Vitest で問い合わせ API、reCAPTCHA 設定 API、プロジェクト詳細ページとメタデータを検証しています。

## ライセンス

本リポジトリのライセンスは未定です。利用・再配布の際はリポジトリ所有者にご確認ください。
