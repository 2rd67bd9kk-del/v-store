V store by M-project — GitHub Pages スマホ公開版

【スマホだけで公開する手順】
1. GitHubをSafariで開いてログイン
2. New repository で新しいリポジトリを作成（例: v-store）
3. リポジトリの Add file → Upload files を選択
4. このフォルダ内の index.html をアップロードして Commit changes
5. Settings → Pages を開く
6. Build and deployment の Source を Deploy from a branch にする
7. Branch を main、フォルダを /(root) にして Save
8. 数分後に表示される GitHub Pages URL を開く

注意:
- ZIPファイル自体をリポジトリに置くだけでは公開されません。必ず解凍した index.html をアップロードしてください。
- この版はビルド不要の単一HTMLです。
- 株価・指数・為替・企業情報・チャートはサンプルデータです。実際の市場データではありません。
- 仮想売買データはブラウザの localStorage に保存されます。端末変更・ブラウザデータ削除に備えて設定からバックアップしてください。
- 外部API、オンラインランキング、サーバー保存は未接続です。
