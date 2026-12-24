LIFE QUEST PWA版

このフォルダの中身をHTTPSの静的Webホスティングに配置してください。
index.html を直接開くだけではPWAのオフライン機能は有効になりません。

GitHub Pagesでの公開例（無料枠・公開リポジトリの場合）
1. GitHubで新しい公開リポジトリを作成。
2. Add file > Upload files で、このフォルダの中身（index.html、sw.js、manifest.webmanifest、PNG2枚）をルートにアップロードしコミット。
3. Settings > Pages > Build and deployment > Deploy from a branch を選択。main / (root) を選んで Save。
4. 表示される https://...github.io/.../ をiPhoneのSafariで開く。
5. 共有ボタン > ホーム画面に追加。
6. 初回オンラインで開き、少し待ってから再度開いてオフライン動作を確認。

コードは公開されます。生活記録はサーバーに送信せず、各ブラウザのlocalStorageに保存します。端末間の自動同期はありません。Mac側で設定からバックアップを書き出し、iPhone側で復元してください。保存場所はブラウザ・URL・端末で異なります。Safariのデータ削除等で消えることがあるため定期的にバックアップしてください。
