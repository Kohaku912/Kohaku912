<div align="center">

# Kohaku912

**Backend / Systems / Hardware**

サーバーサイド、低レイヤ、ハードウェア制御。設計・実装・テストを自分で書きます。
Python / Rust / Kotlin / TypeScript / C++ を中心に、gRPC の分散構成から LiDAR のロボットアームまで。

[![Portfolio](https://img.shields.io/badge/Portfolio-kohaku912.github.io-2563eb?style=for-the-badge&logo=googlechrome&logoColor=white)](https://kohaku912.github.io/portfolio/)
[![AtCoder](https://img.shields.io/badge/AtCoder-Cyan%201249-1f8ac0?style=for-the-badge&logo=atcoder&logoColor=white)](https://atcoder.jp/users/tatuki912)
[![Zenn](https://img.shields.io/badge/Zenn-kohaku912-3ea8ff?style=for-the-badge&logo=zenn&logoColor=white)](https://zenn.dev/kohaku912)
[![Side-Effect Budget](https://img.shields.io/badge/Side--Effect%20Budget-open-b9f24a?style=for-the-badge&logo=opensourceinitiative&logoColor=black)](https://kohaku912.github.io/portfolio/tools/side-effect-budget/)

</div>

---

## できること

| 領域 | 内容 |
|---|---|
| **バックエンド** | REST API の設計・実装（FastAPI / SQLAlchemy）、JWT 認証、DB 設計、ページネーション・検索・ソート |
| **テスト・品質** | pytest による自動テスト、カバレッジ計測、Ruff による lint / format |
| **インフラ・運用** | Docker（multi-stage・非 root）、GitHub Actions による CI |
| **アプリ開発** | Android（Kotlin / Java）、デスクトップ、Web フロントエンド（React / Vue / Three.js） |
| **ハードウェア** | LiDAR を用いたロボットアームの制御（Python） |

## 技術スタック

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white)
![SQLAlchemy](https://img.shields.io/badge/SQLAlchemy-D71F00?style=flat-square&logo=sqlalchemy&logoColor=white)
![Java](https://img.shields.io/badge/Java-ED8B00?style=flat-square&logo=openjdk&logoColor=white)
![Kotlin](https://img.shields.io/badge/Kotlin-7F52FF?style=flat-square&logo=kotlin&logoColor=white)
![C++](https://img.shields.io/badge/C%2B%2B-00599C?style=flat-square&logo=cplusplus&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![React](https://img.shields.io/badge/React-61DAFB?style=flat-square&logo=react&logoColor=black)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-FCC624?style=flat-square&logo=linux&logoColor=black)
![SQLite](https://img.shields.io/badge/SQLite-003B57?style=flat-square&logo=sqlite&logoColor=white)

## 主なプロジェクト

### 🛡️ [AEGIS](https://github.com/Kohaku912/AEGIS) — 6プロセスの自律型アシスタント
LLM に依存しない決定論的ポリシーエンジンで副作用を統制する、6サーバー構成の自律アシスタント。
Python / Rust / Kotlin / TypeScript を gRPC で接続し、Docker で運用。`gRPC` `Python` `Rust` `Kotlin` `TypeScript`

### 🚀 [TaskFlow API](https://github.com/Kohaku912/taskflow-api) — タスク管理 REST API
サーバーサイドの実装力を示すために、設計から CI まで一通り自作した API。

- JWT 認証（bcrypt によるパスワードハッシュ）、検索・フィルタ・ソート、ページネーション
- **他人のリソースは 404 を返して存在を秘匿**（IDOR 対策）
- Docker（非 root）＋ GitHub Actions CI
- 技術：`Python` `FastAPI` `SQLAlchemy 2.0` `Pydantic v2` `pytest` `Docker`

### 🤖 [JARVIS（仮）](https://github.com/Kohaku912/JARVIS) — 音声 AI アシスタント
ウェイクワード検出と生成 AI を組み合わせた、音声で操作できるアシスタント。`Kotlin` `Gemini API` `Porcupine`

### 📚 [まなとも](https://ai-friend-theta.vercel.app/) — 学習支援アプリ
各教科の AI が会話の中で問題を出題するアプリ。**第6回 学力向上アプリコンテスト 優秀賞**。`React` `Gemini API`

### 🦾 [robotarm](https://github.com/Kohaku912/robotarm) — LiDAR ロボットアーム
部屋の中の物を把持・運搬するロボットアームの制御。`Python` `LiDAR`

### ✂️ [RealNote](https://github.com/Kohaku912/RealNote) — ちぎれるメモ帳
**ZEN Study 動くWebページコンテスト 2025 夏 優秀賞／角川ドワンゴ学園部門**。`HTML` `CSS` `JavaScript`

### 🏛️ [MyMuseum](https://github.com/Kohaku912/MyMuseum) — 3D ミュージアム
WebGL で作った自分だけの 3D ミュージアム。`HTML` `JavaScript` `WebGL`

## 記事・ツール

- 📝 [AIに「消していい？」と聞かれたら — 副作用を予算化する6プロセス設計](https://zenn.dev/kohaku912/articles/e64aafabbd01cc)（Zenn）
- 🧮 [副作用予算チェックリスト](https://kohaku912.github.io/portfolio/tools/side-effect-budget/) — AIエージェントに許す能力から、被害上限を概算する

## 実務経験

業務委託（約1か月）で求人サイトの改修を **PHP / Laravel** でフルスタックに担当し、インターン（約2週間）で **Unity** による 3D 見学アプリの開発と機能実装・バグ修正を担当しました。担当工程・使用技術・成果の詳細は、必要に応じて個別に開示します。

## 資格・受賞

- 🏅 **基本情報技術者試験** 合格（2025年9月）
- 📈 **AtCoder 水色**（Rating 1249 / 4級）
- 🥈 第6回 学力向上アプリコンテスト **優秀賞**（2025年10月）
- 🥈 ZEN Study 動くWebページコンテスト 2025 夏 **優秀賞**／角川ドワンゴ学園部門（2025年10月）
- 🏅 ZEN Study 動くWebアプリコンテスト 2024 冬 **ラムダ技術部特別賞**（「SpeedyFingers」・2025年3月）

## いま取り組んでいること

- サーバーサイドの設計力強化（DB 設計・マイグレーション・パフォーマンス）
- クラウド（AWS / GCP）とコンテナオーケストレーションの学習
- AtCoder への継続参加

---

<div align="center">

**お仕事のご相談・ご連絡は [ポートフォリオ](https://kohaku912.github.io/portfolio/) からお願いします。**

</div>
