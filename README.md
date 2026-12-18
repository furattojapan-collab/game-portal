# FLAT JAPAN GAMES（仮称）

GitHub Pages向けの静的ゲームポータル。Wix・itch.io・有料プラン・外部ライブラリ不要。

## 公開
1. 既存の非公開開発リポジトリとは別に、`game-portal` という Public リポジトリを作成する。
2. このフォルダの中身をリポジトリのルートに置く（index.html、.nojekyll、README.md、games/）。
3. Settings → Pages → Build and deployment → Source: Deploy from a branch → main / (root) → Save。
4. Pages画面に表示された公開URLで確認する。

## 最初のゲームを配置
既存のGodot 4.6.3プロジェクトのWebプリセット（スレッド無効）を使い、正式なWebエクスポートを別の一時フォルダに `index.html` として行う。GodotのWebエクスポートテンプレートが必要。`--export-pack` だけではHTMLやWASMなど一式は生成されない。

出力された全配信用ファイルを `games/pick-dungeon/` に配置。HTML、JS、WASM、PCKなどの相対パスを保つ。公開前に機密情報や秘密鍵・開発用ファイルが含まれないことを確認。ブラウザで配信されるゲームのファイル・素材等は閲覧や取得が可能なため、公開許可のある内容だけを含める。GitHubの単一ファイル上限100MiB、ブラウザアップロード上限25MiB、Pagesの公開サイト上限1GBを確認する。必要ならCodexからGitを使ってアップロードする。上限超過時には分割・容量削減や配信方式の再検討を行う。

サイトは index.html / index.js / index.wasm / index.pck の存在をHTTP HEADで確認し、揃ったらプレイボタンを有効化する。存在確認は動作保証ではない。実際に公開URLで起動、ログイン、セーブ、対戦、音声、モバイル表示を検証する。バックエンドのCORS、認証の許可オリジン、既存の保存データの引き継ぎを確認する。秘密情報を公開しない。既存の開発リポジトリの公開設定やitch.io設定を変更する必要はない。

## ローカル確認
`python -m http.server 8000` をこのディレクトリで起動し、http://localhost:8000/ を開く。

## 作品の追加
index.html の games 配列にゲーム名、ジャンル、説明、配信パス、必要ファイル名を追加する。配信パスに実行ファイル一式を置く。
