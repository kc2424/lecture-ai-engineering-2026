# 第6回 解答

## 演習

<!-- [tool call] の行は、表示された行をそのまま貼り付けてください。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 1 のツールの名前：`glossary_search_glossary`
- STEP 2 の [tool call]：

  ```text
  [tool call]   glossary_search_glossary({'query': '3レベル'})
  ```

- STEP 3 の [tool call]：

  ```text
  [tool call]   fetch_fetch({'url': 'https://modelcontextprotocol.io/'})
  ```

- STEP 4 の [tool call]：

  ```text
  [tool call]   aws_aws___search_documentation({'topics': ['general'], 'search_phrase': 'Amazon S3 バージョニング 概要'})
  [tool call]   aws_aws___search_documentation({'search_phrase': '"Versioning" "Amazon S3" what is versioning', 'topics': ['general']})
  ```

- 気づき・疑問：
設定ファイルにURLを1行追加するだけで、AWS側のサーバーが提供するドキュメント検索を使えたことに驚いた。外部の機能をMCP経由でエージェントから使える便利さを実感した。

## 宿題

<!-- 基礎・実装・発展のどれか1つに取り組めば完了です。 -->

- 取り組んだレベル：基礎
- やったこと：`app/mcp_server.py`に`server.tool()(tools.get_lecture_summary)`を1行追加し、各回の要点を返すツールをMCPで公開した。
- 結果：モデルに見えるツール数が7個から8個に増え、`glossary_get_lecture_summary`が一覧に表示された。「第2回では何を学びますか？」と質問すると、`glossary_get_lecture_summary({'lecture': 2})`が呼ばれ、第2回の要点が返された。`uv run python -m pytest -q`を実行し、`22 passed in 1.05s`となった。
- 気づき・疑問：サーバー側で公開するツールを追加すると、エージェント側のコードや設定を変更せずに、新しいツールを利用できることが分かった。
