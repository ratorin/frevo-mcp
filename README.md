# F-revo CRM MCP サーバー

[![License: VPL 1.2](https://img.shields.io/badge/License-Vtiger%20Public%20License%201.2-blue.svg)](LICENSE.txt)
![PHP](https://img.shields.io/badge/PHP-8.x-777bb4.svg)
![MCP](https://img.shields.io/badge/MCP-2025--06--18-111111.svg)

F-revoCRM（vtiger 7 ベース）を **Model Context Protocol (MCP)** 経由で AIアシスタント（Claude など）から操作するためのオープンソースモジュールです。
Claude から自然言語で「顧客を検索」「商談を登録」といった操作ができ、**認証ユーザーの権限（role / profile / sharing）の範囲内**で安全に動作します。

> 例:「サンプル商事の最近の商談を一覧して」「○○様に電話メモを追加して」── を Claude が CRM 操作に変換して実行します。

## 機能

- **MCPツール 8種**: `crm_list_modules` / `crm_describe` / `crm_search` / `crm_get` / `crm_create` / `crm_update` / `crm_delete`（ゴミ箱）/ `crm_list_users`
- **認証 2方式（併用可）**
  - **Bearer 固定トークン** … Claude Code / Claude Desktop 向け
  - **OAuth 2.1 + PKCE（DCR対応）** … claude.ai（Web版）向け
- 操作は **認証ユーザーの権限（role / profile / sharing）の範囲**で実行
- 変更履歴（modtracker）に自動記録。削除は **ゴミ箱（論理削除）**
- **管理画面**（設定 > MCPトークン管理）でトークンの発行 / 一覧 / 無効化
- `initialize` の `instructions` で、関連付け方法などの使い方を Claude に自動提示

## 必要環境

- F-revoCRM / vtiger 7.x
- PHP 8.x（mysqli / PDO）
- HTTPS（OAuth に必須）

## ディレクトリ構成（F-revo ルートに同じ相対パスで配置）

```
include/Mcp/                 … MCP / OAuth コアクラス
public/mcp.php               … MCP エンドポイント（JSON-RPC 2.0）
public/mcp-oauth/            … OAuth 2.1 エンドポイント群（authorize/token/register/well-known*）
modules/Settings/MCPTokens/  … トークン管理画面（Settings 拡張）
layouts/v7/modules/Settings/MCPTokens/ListViewContents.tpl        … 一覧テンプレート（Smarty・サーバ側で読む）
public/layouts/v7/modules/Settings/MCPTokens/resources/List.js    … 画面JS（ブラウザ配信＝public 配下が必須）
languages/{ja_jp,en_us}/Settings/MCPTokens.php
```

> ⚠️ **`public/` が docroot の環境（vtiger 7 標準）では、JS/CSS などブラウザ配信される資産は `public/layouts/...` に置く必要があります**（`.tpl` はサーバ側Smartyが読むのでルートの `layouts/...`）。
> ルートの `layouts/.../resources/` にしか置かないと、ブラウザからは `https://<host>/layouts/.../List.js` が **404** になり、管理画面のボタンが無反応になります。本モジュールは正規の `public/layouts/...` に同梱済みです。

## ダウンロード

- **リリース版（推奨）**: [Releases](../../releases) から `frevo-mcp-<version>.zip` をダウンロード。
- **最新版**: 本リポジトリを `git clone`、または「Code > Download ZIP」。

zip を展開し、下記の手順で F-revo のルートに配置します。

## インストール

1. 上記ファイルを F-revo のルートに配置（同じ相対パス）。
2. **設定ファイル作成**: `include/Mcp/mcp_oauth_config.sample.php` を同ディレクトリに `mcp_oauth_config.php` としてコピーし、`issuer` を設定（標準環境は空でOK。詳細は下記「.well-known の配信」）。
3. **テーブル作成**:
   - `php public/mcp-oauth/install.php` … OAuth 用 3テーブル
   - `php modules/Settings/MCPTokens/install.php` … トークン表 + 設定メニュー登録
4. **.htaccess（docroot = public/ の場合）**:
   - Authorization ヘッダを PHP に渡す（共有ホスティング対策）。`public/.htaccess` に追記:
     ```apache
     SetEnvIf Authorization "(.*)" HTTP_AUTHORIZATION=$1
     ```
   - OAuth 用 CSP（claude.ai へのフォーム送信リダイレクト許可）は `public/mcp-oauth/.htaccess` に同梱済み。
5. **.well-known の配信**:
   - **標準環境**（docroot の `/.well-known/` が使える）: issuer は空（自ドメイン）。docroot の `.htaccess` で
     `/.well-known/oauth-authorization-server` → `mcp-oauth/well-known-server.php`、
     `/.well-known/oauth-protected-resource` → `mcp-oauth/well-known-resource.php` にルーティング。
     > ⚠️ **デプロイ前に必ず疎通確認**: `curl https://{自ドメイン}/.well-known/oauth-authorization-server` が
     > **200 で JSON を返す**ことを確認してください。403/404 になる環境（次項の共有ホスティング等）で issuer を空のまま運用すると、
     > クライアントが認可サーバーを発見できず OAuth 接続が開始できません。その場合は下記の別ドメイン方式に切り替えます。
   - **`/.well-known/` が使えない環境**（例: 一部の共有ホスティングのサブドメインはサーバー設定で 403）:
     `.well-known` が使える**別ドメイン**を `issuer` に設定し、そのドメインの
     `/.well-known/oauth-authorization-server` に metadata を配置（`well-known-server.php` の出力 JSON を静的ファイルで置く）。
     認可エンドポイント（authorize/token/register）は本MCPのドメインのままで構いません。
6. **トークン発行**: 管理画面「設定 > MCPトークン管理」から発行（または CLI で `Mcp_TokenAuth::generateToken($userid, $label)`）。発行時のみ平文が表示されます。

## クライアント接続

- **Claude Code**:
  ```bash
  claude mcp add --transport http frevo-crm https://<MCP>/mcp.php --header "Authorization: Bearer <token>"
  ```
- **Claude Desktop**: `claude_desktop_config.json` に `mcp-remote` で同上（Authorization ヘッダ）。
- **claude.ai（Web）**: カスタムコネクタに `https://<MCP>/mcp.php` を追加 → F-revo ログインで認可（OAuth）。

## スクリーンショット

> 画像は撮影後に `docs/images/` へ配置し、下のコメントを外すと表示されます（撮影ガイド: [docs/images/README.md](docs/images/README.md)）。

<!-- ![MCPトークン管理画面](docs/images/01-token-management.png) -->
<!-- ![OAuth 認可画面](docs/images/02-oauth-consent.png) -->
<!-- ![Claude のコネクタ設定](docs/images/03-claude-connector.png) -->
<!-- ![Claude からの CRM 操作デモ](docs/images/04-demo-conversation.png) -->

## セキュリティ

- トークンは DB に **SHA-256 ハッシュ保存**、平文は発行時のみ表示。
- OAuth: **PKCE(S256) 必須**、アクセストークン短命 + refresh、redirect_uri 厳格検証。
- 認証前レート制限・監査ログ（`logs/mcp_audit.log`）。
- `mcp_oauth_config.php`・トークン・ログは **Git 管理外**（`.gitignore` 済み）。
- **本番は HTTPS 必須。** テスト用コード（`mcp_test*.php` 等）は配布に含めません。

## 備考（実装メモ）

- vtiger の PearDatabase は読み出し時に値を HTML エンコードするため、JSON カラム（redirect_uris 等）は `html_entity_decode` してからパースしています。
- F-revo ブートで warning が出力されると `header()` が効かなくなるため、OAuth エンドポイントは出力バッファリング（`ob_start`）でリダイレクトを保護しています。

## 更新履歴

- **v1.0.1（2026-10-10・セキュリティ修正）** — 導入済みの方は更新してください。
  - `crm_search` で ID・参照・担当者項目の検索値が SQL に直接入る問題を修正（値を ID 形式に限定）。
  - OAuth 認可画面のログインが、多要素認証・アカウントロック・ログイン履歴を通っていなかった問題を修正。多要素認証を登録したユーザーは OAuth では接続できず、固定トークンを使います。
  - 差し替え対象は `include/Mcp/CrmTools.php` と `public/mcp-oauth/authorize.php` の2ファイルのみ（DB 変更なし）。
- **v1.0.0（2026-06-16）** — 初版。

## ライセンス

本モジュールは **Vtiger Public License 1.2**（Mozilla Public License 1.1 ベース）で配布します（[LICENSE.txt](LICENSE.txt)）。
F-revoCRM / vtiger 本体と同一ライセンスに準拠しています。再配布・改変する際は VPL 1.2 の条項（Exhibit A のソース表記等）に従ってください。

> 本モジュールのコードは独自実装ですが、F-revoCRM/vtiger の API（`vtws_*`・PearDatabase 等）を利用する拡張のため、本体と同一ライセンスを採用しています。
