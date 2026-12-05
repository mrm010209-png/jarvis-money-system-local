# JARVIS MONEY SYSTEM — Windowsローカル版

Ollama（ローカルAI）とSQLiteで動く、Windows向けの個人用アプリです。有料AI APIや有料ホスティングは使いません。

## 最新版

[GitHub Releases](https://github.com/mrm010209-png/jarvis-money-system-local/releases/latest) から `jarvis-update.zip` を取得できます。

## 自己改善と更新

- 画面で明示的に保存した仕事上の希望を、次回以降のOllama回答に反映します。会話全文やモデル重みは保存・変更しません。
- 公開GitHubの安定版を定期確認し、許可ファイル・SHA-256・Python構文を確認して更新を取得します。
- 更新は「JARVISを起動.bat」の次回実行時に反映します。
- `jarvis.db`、認証トークン、売上データ、生成商品、バックアップは更新ZIPに含めません。

## プライバシー

このリポジトリは公開です。ソースコードは誰でも閲覧できます。個人データや認証情報を公開リポジトリへ追加しないでください。`.gitignore` はデータベースやトークン、バックアップ、生成商品を除外します。

売上や収益は保証しません。
