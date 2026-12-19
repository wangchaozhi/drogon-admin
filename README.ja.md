<div align="center">

<img src="front/public/favicon.svg" width="96" height="96" alt="drogon-admin Logo" />

# drogon-admin

**Drogon（C++20 コルーチン）と React 19 + Ant Design 6 で構築された管理基盤。RBAC・監査ログ・Argon2id 認証を標準搭載。**

[![Release](https://img.shields.io/github/v/release/wangchaozhi/drogon-admin?color=007aff&label=Release)](https://github.com/wangchaozhi/drogon-admin/releases)
[![Stars](https://img.shields.io/github/stars/wangchaozhi/drogon-admin?style=flat&color=f59e0b)](https://github.com/wangchaozhi/drogon-admin/stargazers)
[![backend](https://github.com/wangchaozhi/drogon-admin/actions/workflows/backend.yml/badge.svg)](https://github.com/wangchaozhi/drogon-admin/actions/workflows/backend.yml)
[![frontend](https://github.com/wangchaozhi/drogon-admin/actions/workflows/frontend.yml/badge.svg)](https://github.com/wangchaozhi/drogon-admin/actions/workflows/frontend.yml)

[English](README.md) | [简体中文](README.zh-CN.md) | **日本語**

[最新版をダウンロード](https://github.com/wangchaozhi/drogon-admin/releases/latest)

</div>

---

**Drogon** ベースのモジュラー C++ Web サービス骨格と **React 19 + Ant Design 6** フロントエンドで構成された管理システムです。全レイヤーに **C++20 コルーチン**（`drogon::Task` / `AsyncTask` / `co_await execSqlCoro`）を採用しており、同期 SQL によるイベントループのブロッキングを完全に排除しています。

## スクリーンショット

[Zhihu のプロジェクト紹介記事](https://zhuanlan.zhihu.com/p/2096936958840804441)より引用。

**システムダッシュボード**

![システムダッシュボード](docs/images/zhihu/2096936958840804441-01.jpg)

**ユーザー管理**

![ユーザー管理](docs/images/zhihu/2096936958840804441-02.jpg)

**監査ログ**

![監査ログ](docs/images/zhihu/2096936958840804441-03.jpg)

## ディレクトリ構成

```text
drogon-admin/
├── src/                        # C++ バックエンドソース
│   ├── main.cc                 # エントリポイント
│   ├── core/                   # フレームワーク層：Bootstrap / Result / Logger
│   ├── common/                 # 共通ユーティリティ：TimeUtil / CryptoUtil / JwtUtil
│   ├── filters/                # 横断フィルタ：AuthFilter / CorsFilter / PermissionFilter / PermissionRegistry
│   ├── plugins/                # グローバルシングルトン：ConfigPlugin
│   └── modules/                # 自律型ビジネスモジュール
│       ├── user/
│       │   ├── UserController  # HTTP ルート（AsyncTask コルーチン）
│       │   ├── UserService     # ビジネス制御（drogon::Task）
│       │   ├── UserRepository  # データアクセス（co_await execSqlCoro）
│       │   └── dto/            # リクエスト / レスポンス DTO
│       ├── rbac/
│       │   ├── RoleController      # ロール管理（AsyncTask）
│       │   ├── MenuController      # メニュー管理（AsyncTask）
│       │   ├── PermissionController# 権限一覧（AsyncTask）
│       │   ├── RbacService         # RBAC ロジック + キャッシュ（コルーチン）
│       │   ├── RbacRepository      # RBAC データアクセス（コルーチン）
│       │   └── dto/                # RBAC DTO
│       ├── audit/              # 監査ログ Controller / Repository / DTO
│       └── dashboard/          # 管理者システム概要統計
├── front/                      # フロントエンド（React 19 + Vite + Ant Design 6 + React Router）
│   └── src/
│       ├── pages/              # login / dashboard / profile / admin (users/roles/menus/audit) / error
│       ├── layouts/            # AdminLayout（サイドバー + ヘッダー）
│       ├── routes/             # 権限対応ネストルート（ProtectedRoute）
│       ├── components/         # AppHeader / DynamicMenu / HasPerm
│       ├── api/                # モジュール別 API ラッパー
│       ├── context/            # AuthContext
│       ├── hooks/              # useAuth / useDevice（レスポンシブ対応）
│       ├── theme/              # Ant Design テーマ設定
│       └── utils/              # remember 等のユーティリティ
├── config/config.json          # Drogon 実行設定（DB・環境・登録ポリシー）
├── docker/Dockerfile.musl      # 静的 musl ビルド + 非 root 実行イメージ
├── compose.yml                 # 永続化・セキュリティ強化済みローカルデプロイ
├── sql/
│   ├── schema.sql              # 現行ベースライン（新規構築用）
│   └── migrations/             # ファイル名順のバージョン付き増分マイグレーション
├── data/                       # SQLite DB ディレクトリ（起動時に自動作成）
├── build.bat / build_vs.bat    # Windows ビルドスクリプト
├── CMakeLists.txt
└── vcpkg.json
```

## 前提条件

### バックエンド
1. Visual Studio 2022（C++20 コルーチン対応の C++ デスクトップ開発ワークロード）
2. CMake 3.20+
3. [vcpkg](https://github.com/microsoft/vcpkg) および環境変数 `VCPKG_ROOT`
4. `sqlite3` 機能有効の Drogon（`drogon[sqlite3]` / `argon2` / `jsoncpp` / `openssl` / `zlib` / `sqlite3` は `vcpkg.json` に定義済み、初回ビルドで自動取得）
5. Python 3.10+（クロスプラットフォーム API 統合テスト用。ビルドのみの場合は `-DBUILD_TESTING=OFF`）

### フロントエンド
1. Node.js 26+
2. npm 10+

## バックエンドのビルドと実行

**x64 Native Tools Command Prompt for VS 2022** で実行します：

```bat
REM 方法 A：直接実行（デフォルト VCPKG_ROOT = E:\dev\vcpkg）
build.bat

REM 方法 B：別の vcpkg パスを指定
set VCPKG_ROOT=C:\path\to\vcpkg
build.bat

REM 方法 C：Visual Studio ジェネレータを使用
build_vs.bat
```

成果物は `build\Release\drogon-admin.exe` に出力され、`config\` も自動コピーされます。

> Windows では `x64-windows-static-md` トリプレットを採用し、vcpkg 依存ライブラリ（Drogon / OpenSSL / jsoncpp / zlib / sqlite3 等）を `drogon-admin.exe` に静的リンクします（CRT は動的 `/MD`）。VC++ Runtime 導入済みの Windows 10/11 なら多数の DLL を同梱せずに単体実行できます。

起動：

```bat
cd build\Release
drogon-admin.exe
```

開発環境で JWT シークレット未指定の場合は一時的なランダム鍵が生成されます（再起動で既存トークンは無効化）。本番環境では 32 文字以上のシークレットを明示しないと起動を拒否します：

```bat
set DROGON_ENV=production
set DROGON_JWT_SECRET=<32文字以上のランダム鍵>
drogon-admin.exe
```

本番環境ではシークレットを別ファイルへ保存し、ファイルパスのみを指定することを推奨します（コンテナ設定や環境変数への露出を防止）：

```bash
export DROGON_ENV=production
export DROGON_JWT_SECRET_FILE=/run/secrets/drogon_jwt_secret
./drogon-admin
```

`DROGON_JWT_SECRET` と `DROGON_JWT_SECRET_FILE` は排他指定です。シークレットファイルは 4096 バイト以内の単一行ファイルである必要があり（末尾改行は安全に除去）、ログにはパスや中身を出力しません。

`DROGON_REGISTRATION_MODE` は `first-user`（デフォルト：初回登録者のみ管理者）、`open`（公開登録：2 人目以降は一般ユーザー）、`disabled`（公開登録無効）をサポートします。パスワードはランダムソルト付き Argon2id でハッシュ化され、旧 SHA-256 ハッシュはログイン成功時に自動アップグレードされます。

連続 5 回のログイン失敗で 15 分間アカウントをロックします（`DROGON_LOGIN_MAX_FAILURES` 3–20、`DROGON_LOGIN_LOCK_SECONDS` 30–86400 で調整可能）。存在しないメールアドレスでも同コストのダミー Argon2id 検証を実行して同じ応答を返し、タイミングによるアカウント列挙を軽減します。また、パスワード検証前にプロセス単位のレート制限（デフォルト：60 秒あたり全体 120 回・正規化メール単位 10 回、超過時は HTTP 429・エラーコード `4292`・`Retry-After`）を適用します。識別子は SHA-256 フィンガープリントのみを有界メモリ表に保持し、`DROGON_LOGIN_RATE_LIMIT_GLOBAL` / `DROGON_LOGIN_RATE_LIMIT_PER_IDENTIFIER` / `DROGON_LOGIN_RATE_LIMIT_WINDOW_SECONDS` で調整可能です。

パスワード変更・メール変更・状態変更・ロール変更・ログアウト・「強制ログアウト」操作は即座にセッションバージョンを更新して既存 JWT を失効させます。最後の有効な管理者はトランザクションで保護され、削除・無効化・管理者ロール剥奪を禁止しています。組み込みロールは削除不可で、管理者権限マッピングの手動改変も禁止されています。

ユーザー／ロール／メニューの重要更新および自己パスワード変更は、主体削除後も保持される監査ログに記録されます（best-effort 書き込み、パスワードやトークンは記録対象外）。

### CORS と本番セキュリティ境界

デフォルトではクロスオリジンを禁止しています（開発時は Vite proxy 経由で `/api` に接続）。別オリジンでデプロイする場合はカンマ区切りの**完全一致オリジン**ホワイトリストを指定してください：

```bash
DROGON_CORS_ALLOWED_ORIGINS=https://admin.example.com,https://ops.example.com
DROGON_CORS_ALLOW_CREDENTIALS=false
DROGON_CORS_MAX_AGE_SECONDS=600
```

本番環境では `*` を禁止し、すべての API 応答に CORS・CSP・Permissions Policy および `Cache-Control: no-store` を付与します。TLS 終端は Nginx / Caddy / クラウド LB で行い、全公開トラフィックが HTTPS であることを確認してから `DROGON_ENABLE_HSTS=true` を有効にしてください。

## コンテナデプロイ

本番イメージは Alpine マルチステージビルドで静的 musl バイナリを生成し、UID 10001・読み取り専用ルート FS・Linux capabilities なしで動作します：

```bash
cp .env.example .env
mkdir -p secrets
openssl rand -hex 32 > secrets/jwt_secret
docker compose up -d --build
docker compose ps
curl http://127.0.0.1:8080/api/ready
```

Compose は `./secrets/jwt_secret` を `/run/secrets/drogon_jwt_secret` へ読み取り専用マウントし、環境変数には秘密鍵を注入しません。デフォルトでは `127.0.0.1` のみバインドします。ヘルスチェックには `/api/ready`、プロセス生存確認には `/api/health` を使用します。

### グレースフルシャットダウンとドレイン

`SIGTERM` / `SIGINT` 受信時に即座に `draining` 状態へ移行し、`/api/ready` および通常 API は 503（`Retry-After` 付き）を返しつつ `/api/health` と `/api/metrics` は診断用に継続応答します。処理中リクエストの完了を最大 10 秒（`DROGON_SHUTDOWN_GRACE_SECONDS` 1–300）待機してから終了します。`compose.yml` では `stop_grace_period: 15s` を確保しています。Kubernetes では `/api/ready` を `readinessProbe`、`/api/health` を `livenessProbe` に設定してください。

### SQLite オンラインバックアップとリストア訓練

稼働中の `drogon-admin.db` を直接コピーせず、同梱の SQLite Online Backup API ツールを使用してください。公開前に `integrity_check` と `foreign_key_check` を実行します：

```bash
# コンテナ運用（直近 14 世代を ./backups に保持）
docker compose --profile ops run --rm backup

# 非コンテナ運用
python scripts/sqlite_backup.py backup \
  --source data/drogon-admin.db --output-dir backups --retain 14

# リストア前の検証（サイズ・SHA-256・整合性・外部キー）
python scripts/sqlite_backup.py verify \
  --database backups/drogon-admin-<UTC時刻>.db
```

各 `.db` には `.manifest.json` が付属します。リストア時は必ず `verify` を実行し、バックエンド停止後に旧 `-wal`/`-shm` を削除して検証済みスナップショットを同一ディレクトリ内の一時ファイルから原子的に `drogon-admin.db` へリネーム（コンテナ運用では `10001:10001` 所有権を維持）してください。

## フロントエンド開発・ビルド

```bat
cd front
npm install          REM 初回セットアップ
npm run dev          REM ローカル開発（デフォルト http://localhost:5173）
npm test             REM Vitest コンポーネント・認証テスト
npm run build        REM 本番ビルド（出力先：front/dist）
npm run preview      REM 本番ビルドのプレビュー
```

フロントエンドは `src/api/` 経由で `http://127.0.0.1:8080/api/*` を呼び出し、`AuthContext` と `ProtectedRoute` で認証・権限を制御します（権限不足時は `/403` へ遷移）。全ルートを遅延ロードし、ルート Error Boundary で未処理例外を捕捉します。

## デフォルト API エンドポイント

| Method | Path                               | 認証 | 必要権限        | 説明                       |
|--------|------------------------------------|------|-----------------|----------------------------|
| GET    | /api/health                        | 不要 | —               | 生存確認                   |
| GET    | /api/ready                         | 不要 | —               | DB・マイグレーション準備確認 |
| GET    | /api/metrics                       | 不要 | —               | Prometheus メトリクス      |
| GET    | /api/dashboard/stats               | 必要 | dashboard:stats | 管理者システム統計         |
| POST   | /api/auth/register                 | 不要 | —               | ポリシーに従いアカウント登録 |
| POST   | /api/auth/login                    | 不要 | —               | ログイン（JWT 発行）       |
| POST   | /api/auth/logout                   | 必要 | —               | ログアウト・トークン失効   |
| GET    | /api/users/me                      | 必要 | —               | 現在のユーザー取得         |
| PUT    | /api/users/me/password             | 必要 | —               | 自身のパスワード変更       |
| GET    | /api/users/{id}                    | 必要 | —               | ID でユーザー照会          |
| POST   | /api/users                         | 必要 | user:create     | 管理者によるユーザー作成   |
| POST   | /api/users/{id}/revoke-sessions    | 必要 | user:update     | 対象ユーザーを強制ログアウト |
| POST   | /api/users/{id}/unlock             | 必要 | user:update     | ログインロック解除         |
| GET    | /api/roles                         | 必要 | role:view       | ロール一覧                 |
| POST   | /api/roles                         | 必要 | role:create     | ロール作成                 |
| PUT    | /api/roles/{id}                    | 必要 | role:update     | ロール更新                 |
| DELETE | /api/roles/{id}                    | 必要 | role:delete     | ロール削除                 |
| GET    | /api/roles/{id}/permissions        | 必要 | role:assign     | ロール権限取得             |
| PUT    | /api/roles/{id}/permissions        | 必要 | role:assign     | ロール権限設定             |
| GET    | /api/menus                         | 必要 | menu:view       | メニュー一覧               |
| GET    | /api/menus/tree                    | 必要 | menu:view       | メニューツリー             |
| POST   | /api/menus                         | 必要 | menu:create     | メニュー作成               |
| PUT    | /api/menus/{id}                    | 必要 | menu:update     | メニュー更新               |
| DELETE | /api/menus/{id}                    | 必要 | menu:delete     | メニュー削除               |
| GET    | /api/permissions                   | 必要 | —               | 権限一覧                   |
| GET    | /api/audit-logs                    | 必要 | audit:view      | 監査ログ検索（ページング対応） |

統合テストの実行：

```bash
ctest --test-dir build -C Release --output-on-failure
```

手動呼び出し例：

```bash
curl http://127.0.0.1:8080/api/health

curl -X POST http://127.0.0.1:8080/api/auth/register \
     -H "Content-Type: application/json" \
     -d '{"name":"Tom","password":"Correct-Horse-2026!","email":"tom@example.com"}'

curl -X POST http://127.0.0.1:8080/api/auth/login \
     -H "Content-Type: application/json" \
     -d '{"email":"tom@example.com","password":"Correct-Horse-2026!"}'

curl http://127.0.0.1:8080/api/users/me \
     -H "Authorization: Bearer <JWT>"
```

## 新規ビジネスモジュールの拡張

1. `src/modules/` 配下にディレクトリを作成（例：`order/`）
2. `Controller / Service / Repository / dto` の 4 層を実装
3. **CMake や `main.cc` の変更は不要**：`file(GLOB_RECURSE …)` により自動検出され、Drogon がルートを自動登録します

## 認証 / CORS フィルタの有効化

Controller ルートにフィルタを追加するか、`config.json` でグローバルフィルタを設定します：

```cpp
ADD_METHOD_TO(UserController::create, "/api/users",
              drogon::Post, "filters::AuthFilter");
```

## 全レイヤー・コルーチンアーキテクチャ

- **C++ 標準**：`CMAKE_CXX_STANDARD = 20` で Drogon コルーチンを有効化。
- **Repository**：全メソッドが `drogon::Task<T>` を返し、`co_await db->execSqlCoro(...)` で SQLite ワーカースレッド上で非同期実行。
- **Service**：`UserService` / `RbacService` は `drogon::Task<T>` を返却。`RbacService` は二重チェック＋短時間ロックのキャッシュパターンを採用し、`co_await` 中は絶対にロックを保持しません。
- **Controller**：`drogon::AsyncTask` シグネチャを採用し、フレーム寿命を Drogon に委譲。
- **Filter**：`HttpFilter::doFilter` からフリー関数コルーチン `loadAndContinue(...)` を起動し、RBAC ビュー読込後に `fccb()` を呼び出します。
- **禁止事項**：`execSqlAsync` コールバック内で `execSqlSync` を呼ぶと SQLite 単一ワーカーがデッドロックするため厳禁です。

## ログと可観測性

- `trantor::AsyncFileLogger`（`logs/drogon-admin.log`）とバックグラウンドスレッドの `AsyncConsoleSink` による二重出力。
- 全リクエストに `X-Request-ID`（8–128 文字）を付与し、レスポンスヘッダー・エラーログ・監査ログを横断紐付け。
- アクセスログは単一行 JSON 形式でルートテンプレートのみを記録し、生 URL・クエリ・Authorization・Cookie・ボディは出力しません。
- `schema_migrations` には正規化改行後の SHA-256 チェックサムを保存し、過去マイグレーションの改変や欠落を起動時に検知します。
- `/api/metrics` はユーザーやパスラベルを含まない Prometheus 形式の運用メトリクスを公開します。

## 初回登録ユーザーの管理者昇格

- デフォルトの `registration_mode=first-user` では最初の登録者のみ `admin` ロールを付与し、以降の新規公開登録を閉じます。判定と作成は単一の SQLite `IMMEDIATE` トランザクション内で実行されます。

## RBAC 権限設計

- **ユーザー – ロール – 権限**モデル：`users` ↔ `user_roles` ↔ `roles` ↔ `role_permissions` ↔ `permissions`
- **メニュー＝権限**：各メニューに `menu`（画面閲覧）と `button`（操作）権限を紐付け、親子整合性と循環参照を検証します。
- **フロントエンド制御**：`DynamicMenu`、`HasPerm`、`ProtectedRoute` の 3 層で表示とアクセスを制御します。

## データベース（SQLite）

- デフォルトは `data/drogon-admin.db`（初回起動時に自動作成）。WAL・`synchronous=NORMAL`・5 秒 busy timeout・外部キー制約を強制有効化し、`/api/ready` で検証します。
- 閲覧ツール：**DB Browser for SQLite**（https://sqlitebrowser.org/）または `sqlite3 data/drogon-admin.db "SELECT * FROM users;"`。

## CI とリリース

- **手動ビルド**：`main` プッシュでは自動ビルドせず、Actions から `backend` / `frontend` / `musl-release` を手動実行できます（PR では自動検証）。
- **バージョン管理**：ルートの `VERSION` を唯一のバージョン定義とし、CMake・vcpkg・フロントエンドと一致させます（`python scripts/verify_release_version.py --tag v0.1.1` で事前検証可能）。
- **リリース公開**：Actions の `release` ワークフローを手動実行するか、`v*` タグをプッシュすると全プラットフォーム成果物（Windows x64 / Ubuntu 22.04 x64 / macOS arm64 / Linux musl x64 & arm64 / Frontend dist）と `.sha256` チェックサムが GitHub Release に公開されます：

```bash
python scripts/verify_release_version.py --tag v0.1.1
git tag v0.1.1
git push origin v0.1.1
```
