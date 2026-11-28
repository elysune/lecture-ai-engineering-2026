# 第6回 解答

## 演習

<!-- [tool call] の行は、表示された行をそのまま貼り付けてください。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 1 のツールの名前：glossary_search_glossary
- STEP 2 の [tool call]：glossary_search_glossary({'query': '3レベル'})
- STEP 3 の [tool call]：fetch_fetch({'url': 'https://modelcontextprotocol.io/'})
- STEP 4 の [tool call]：
  1. aws_aws___search_documentation({'search_phrase': 'Amazon S3 バージョニング 概要'})
  2. aws_aws___search_documentation({'search_phrase': 'What is S3 Versioning'})
- 気づき・疑問：外部のMCPサーバの利用は、サービス終了のリスクがあると感じました。

## 宿題

<!-- 基礎・実装・発展のどれか1つに取り組めば完了です。 -->

- 取り組んだレベル：基礎
- やったこと：`app/mcp_server.py`に`get_lecture_summary`を公開するためのコードを追加した。
- 結果：ツール`glossary_get_lecture_summary`が増えて、tool callで呼び出されるようになった。
  * `[tool call]   glossary_get_lecture_summary({'lecture': 2})`
- 気づき・疑問：重い処理のツールは別マシンでMCPサーバを動かすと良いと感じました。応答時間待ちが長い場合には、非同期や並行呼び出しのようなものが必要だと感じました。
