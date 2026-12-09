# laravel-basic-kadai

Laravel の基本機能を学ぶための学習用プロジェクトです。

## 必要環境

- PHP 8.1以上
- Composer
- Node.js / npm
- SQLite またはその他のLaravelで利用可能なデータベース

## セットアップ

```powershell
composer install
Copy-Item .env.example .env
php artisan key:generate
npm install
npm run build
```

SQLite を使用する場合は、初期データベースファイルを作成します。

```powershell
New-Item database\database.sqlite -ItemType File
```

次に、`.env` のデータベース設定を確認し、マイグレーションを実行します。

```dotenv
DB_CONNECTION=sqlite
```

```powershell
php artisan migrate
```

## 開発サーバーの起動

```powershell
php artisan serve
```

ブラウザで `http://127.0.0.1:8000` を開いてください。

## テスト

```powershell
php artisan test
```

## ライセンス

このリポジトリのソースコードは [MIT License](https://opensource.org/licenses/MIT) のもとで公開されています。
