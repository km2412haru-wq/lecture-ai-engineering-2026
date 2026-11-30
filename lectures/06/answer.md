# 第6回 解答

## 演習

<!-- [tool call] の行は、表示された行をそのまま貼り付けてください。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 1 のツールの名前： glossary_search_glossary
- STEP 2 の [tool call] ：glossary_search_glossary({'query': '3レベル'})
- STEP 3 の [tool call] ：fetch_fetch({'url': 'https://modelcontextprotocol.io/'})
- STEP 4 の [tool call] ：aws_aws___search_documentation({'topics': ['general'], 'search_phrase': 'Amazon S3 バージョニング 概要'})
- 気づき・疑問：
○気づき
・簡単な設定だけでツールが1個から2個、7個へと増えた。
・ツールが増えると使うトークンも増えた。
○疑問
・AWSを介して機密情報を送受信するときに、どのような設定で安全性を担保するのか。

## 宿題

<!-- 基礎・実装・発展のどれか1つに取り組めば完了です。 -->

- 取り組んだレベル：発展
- やったこと：演習とClaude Code の MCP サーバーの設定方法の違いについて、公式ドキュメントを通じて確認した。

調べた日：2026-11-30
公式ドキュメント：
・https://code.claude.com/docs/en/mcp-quickstart
・https://code.claude.com/docs/en/mcp-configuration

- 結果：
○設定を書く場所
- `claude mcp add` コマンドで追加する
- 手で書くなら、プロジェクト直下の `.mcp.json` か `~/.claude.json`

○コマンドで起動する書き方
- JSON：`"command": "npx", "args": [...]`（`type` は省略可）
- CLI：`claude mcp add 名前 -- npx -y パッケージ`

○URLで接続する書き方
- JSON：`"type": "http", "url": "https://…"`
- CLI：`claude mcp add --transport http 名前 URL`

○有効になる範囲
- local（既定）：自分だけ、このプロジェクトだけ
- project：`.mcp.json`。プロジェクトの全員
- user：自分だけ、すべてのプロジェクト

- 気づき・疑問：
○気づき
・演習コードはurlだけで接続できたが、Claude Codeは "type": "http" も書かないとエラーになる。
○疑問
・Claude Codeはコーディング用のツールで、複数人の開発を前提にしているため、設定が細かいのではないか。


## 個人的にしたこと
○背景
- STEP 4 でエージェントに聞いた「S3バージョニングとは」の答えを、AWSコンソールで実際に試して確かめた。違いを認識した。

○やったこと
- AWSのコンソールを開いて、S3 のバケットを作成した（東京リージョン、パブリックアクセスはすべてブロック、暗号化は SSE-S3、バージョニングは有効）。
- 同じ名前 `a.txt` を、中身を変えながら3回アップロードした。
-「バージョンの表示」をオフにして、通常の削除を実行した。

○結果
- 同じ名前でもバージョンIDが別になり、上書きされず3つ残った。
- 通常の削除では、削除マーカーが付くだけで、過去のバージョンは残った。
- バージョンIDを指定して削除すると、完全削除になる（元に戻せない）。
- エージェントの回答（複数の世代を保持し、誤削除から復旧できる）は、実際の動きと一致した。削除マーカーや、バージョンID指定での完全削除といった細かい動きは、回答には出ておらず、実験で初めて分かった。