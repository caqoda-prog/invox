# GitHubリポジトリ設定手順

## 1. Gitユーザー設定

まず、Gitのユーザー情報を設定してください：

```bash
git config user.email "your-email@example.com"
git config user.name "Your Name"
```

または、スクリプトを実行：
```bash
bash setup_git.sh
```

## 2. 変更をコミット

```bash
git add .
git commit -m "Initial commit: Add Laravel Sail configuration"
```

## 3. GitHubでリポジトリを作成

1. GitHubにログイン: https://github.com
2. 右上の「+」ボタンをクリック → 「New repository」を選択
3. リポジトリ名を入力（例: `invox`）
4. 説明を追加（オプション）
5. **Public** または **Private** を選択
6. **「Initialize this repository with a README」はチェックしない**（既にREADME.mdがあります）
7. 「Create repository」をクリック

## 4. リモートリポジトリを設定

GitHubでリポジトリを作成した後、表示されるURLを使用して：

```bash
# 既存のリモートを削除
git remote remove origin

# 新しいリモートを追加（HTTPSの場合）
git remote add origin https://github.com/YOUR_USERNAME/invox.git

# またはSSHの場合
git remote add origin git@github.com:YOUR_USERNAME/invox.git
```

## 5. コードをプッシュ

```bash
git push -u origin main
```

## 注意事項

- `.env`ファイルは自動的に`.gitignore`に含まれているため、コミットされません
- Docker関連のスクリプト（`install_docker.sh`など）は、チームで共有する場合はコミットに含めてください
- 個人用の設定ファイルはコミットしないでください

