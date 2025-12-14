# CONE BEAM CMS セットアップガイド

## 現在の状態

Decap CMS（旧Netlify CMS）の基本設定が完了しました。

### 作成されたファイル

- `admin/config.yml` - CMS設定ファイル
- `admin/index.html` - CMS管理画面
- `news.json` - ニュースデータ（現在はこれを使用）
- `news/` - Markdown形式のニュースファイル（CMSで使用予定）

## 現在のニュース更新方法

**方法1: news.jsonを直接編集（簡単）**

`news.json`ファイルを編集してニュースを更新できます：

```json
[
  {
    "title": "新しいニュース",
    "date": "2025.01.20",
    "body": "ニュースの本文がここに入ります。"
  }
]
```

- 配列の最初の要素が一番上に表示されます
- 日付フォーマット: `YYYY.MM.DD`

## Decap CMSを完全に有効化する方法

管理画面（`/admin`）からニュースを編集するには、以下の手順が必要です：

### 必要な作業

1. **GitHubリポジトリを作成**
   - このサイトをGitHubにプッシュ

2. **Netlifyにデプロイ**
   - Netlifyアカウントを作成
   - GitHubリポジトリと連携
   - デプロイ設定

3. **Netlify Identityを有効化**
   - Netlify管理画面で Identity を有効化
   - 管理者ユーザーを招待

4. **Git Gatewayを有効化**
   - Netlify Identity設定で Git Gateway を有効化

### デプロイ後の管理画面アクセス

`https://your-site.netlify.app/admin` にアクセスして、Netlify Identityでログイン後、ニュースを管理画面から編集できます。

## 次のステップ

1. サイトの動作確認（`index.html`をブラウザで開く）
2. `news.json`を編集してニュースが更新されるか確認
3. GitHubリポジトリ作成 + Netlifyデプロイ（準備ができたら）

## 注意事項

- ローカルで`/admin`にアクセスしても、認証機能がないため管理画面は使えません
- Netlifyにデプロイすることで、完全なCMS機能が利用可能になります
