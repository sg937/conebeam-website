# CONE BEAM ウェブサイト デプロイガイド

## ✅ 完了した作業

- ローカルGitリポジトリ初期化
- 最初のコミット作成（38ファイル）
- README、.gitignore作成

## 📋 次のステップ

### 1. GitHubリポジトリを作成

1. **GitHubにログイン**
   - https://github.com にアクセス
   - アカウントにログイン

2. **新しいリポジトリを作成**
   - 右上の「+」→「New repository」をクリック
   - **Repository name**: `conebeam-website`（または任意の名前）
   - **Description**: `CONE BEAM official website`
   - **Public** を選択（または Private）
   - ❌ **「Initialize this repository with」のチェックは全て外す**
   - 「Create repository」をクリック

3. **リポジトリURLをコピー**
   - 作成後の画面に表示される `https://github.com/ユーザー名/リポジトリ名.git` をコピー

### 2. GitHubにプッシュ

PowerShellまたはコマンドプロンプトで以下を実行：

```bash
cd C:\Users\shime\conebeam_website
git remote add origin https://github.com/YOUR_USERNAME/conebeam-website.git
git branch -M main
git push -u origin main
```

**注意**: `YOUR_USERNAME`は自分のGitHubユーザー名に置き換えてください。

### 3. Netlifyにデプロイ

1. **Netlifyアカウント作成**
   - https://app.netlify.com/signup にアクセス
   - GitHubアカウントで登録

2. **サイトをインポート**
   - 「Add new site」→「Import an existing project」をクリック
   - 「Deploy with GitHub」を選択
   - GitHubとの連携を承認
   - `conebeam-website`リポジトリを選択

3. **デプロイ設定**
   - **Branch to deploy**: `main`
   - **Build command**: 空欄のまま
   - **Publish directory**: 空欄のまま（または `.`）
   - 「Deploy site」をクリック

4. **デプロイ完了を待つ**
   - 数分でデプロイ完了
   - `https://ランダム文字列.netlify.app` のURLが発行されます

### 4. Netlify Identity（CMS用）を設定

1. **Identityを有効化**
   - Netlifyダッシュボード → 「Identity」タブ
   - 「Enable Identity」をクリック

2. **Registration設定**
   - 「Settings and usage」→「Registration」
   - 「Invite only」を選択（推奨）

3. **Git Gatewayを有効化**
   - 「Settings and usage」→「Services」
   - 「Git Gateway」の「Enable Git Gateway」をクリック

4. **管理者ユーザーを招待**
   - 「Identity」タブ → 「Invite users」
   - 自分のメールアドレスを入力
   - 送られてくるメールから登録を完了

### 5. CMS管理画面にアクセス

1. **管理画面URL**
   - `https://your-site.netlify.app/admin`

2. **ログイン**
   - 招待メールから設定したパスワードでログイン

3. **ニュースを追加・編集**
   - 「News」から記事を追加・編集
   - 保存すると自動的にGitHubにコミット
   - 数十秒後にサイトが自動再デプロイ

### 6. カスタムドメイン設定（オプション）

1. **ドメインを取得**（例: conebeam.com）

2. **Netlifyで設定**
   - 「Domain settings」→「Add custom domain」
   - ドメインを入力

3. **DNS設定**
   - ドメインレジストラでNetlifyのネームサーバーを設定
   - または、AレコードでNetlifyのIPを指定

## 🔧 トラブルシューティング

### GitHubプッシュ時に認証エラー

- **Personal Access Token（PAT）を作成**
  - GitHub → Settings → Developer settings → Personal access tokens
  - 「Generate new token (classic)」
  - `repo`にチェックを入れて生成
  - パスワードの代わりにこのトークンを使用

### Netlifyで画像が表示されない

- 画像パスが正しいか確認
- 相対パスを使用しているか確認（`/images/`ではなく`images/`）

### CMS管理画面でログインできない

- Netlify Identityが有効化されているか確認
- Git Gatewayが有効化されているか確認
- 招待メールからユーザー登録を完了したか確認

## 📞 サポート

問題が発生した場合は、以下を確認してください：

- GitHubリポジトリが正しく作成されているか
- Netlifyデプロイログにエラーが出ていないか
- ブラウザのコンソールにエラーが出ていないか

---

**完了したらこのファイルは削除してOKです。**
