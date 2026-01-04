# Invox

Laravel Sailを使用したプロジェクトです。

## 必要な環境

- Docker
- Docker Compose

## セットアップ

1. リポジトリをクローン
```bash
git clone <repository-url>
cd invox
```

2. 環境変数を設定
```bash
cp .env.example .env
php artisan key:generate
```

3. Dockerコンテナを起動
```bash
./vendor/bin/sail up -d
```

4. データベースマイグレーション
```bash
./vendor/bin/sail artisan migrate
```

## 使用方法

### コンテナの起動
```bash
./vendor/bin/sail up
```

### コンテナの停止
```bash
./vendor/bin/sail down
```

### Artisanコマンドの実行
```bash
./vendor/bin/sail artisan <command>
```

### Composerコマンドの実行
```bash
./vendor/bin/sail composer <command>
```

### NPMコマンドの実行
```bash
./vendor/bin/sail npm <command>
```

## アクセス

- アプリケーション: http://localhost
- Vite開発サーバー: http://localhost:5173
