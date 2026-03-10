
# 抗がん剤マスター（GitHub Pages 用）

このリポジトリは、HTML/CSS/JavaScriptだけで動作する**単一ファイルの学習アプリ**です。ブラウザの`localStorage`に苦手リストを保存します。

## 使い方（ローカル）
- `index.html` をブラウザで開くと動作します。

## 公開手順（GitHub Pages）
1. 本リポジトリをGitHubに作成し、`index.html`を配置します。
2. リポジトリの **Settings → Pages** を開きます。
3. **Build and deployment** セクションで、`Source: Deploy from a branch` を選択します。
4. `Branch: main / root` を選び、**Save** します。
5. 数十秒後、`https://<ユーザー名>.github.io/<リポジトリ名>/` で公開されます。

## 注意事項
- `localStorage`は**端末／ブラウザごとに独立**しています（他端末にデータは同期されません）。
- 企業内ポリシーでローカルHTMLの実行が制限されている場合は、GitHub PagesやAzure Static Web Apps等のホスティングを利用してください。

## ライセンス
- コンテンツの取り扱い（薬剤名リスト等）は、組織の取り扱い方針に従ってください。
