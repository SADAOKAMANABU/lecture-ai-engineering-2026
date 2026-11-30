# 第6回 解答

## 演習

- STEP 1のツールの名前は、通常のエージェントでは `search_materials`、MCP版では `glossary_search_glossary` だった。どちらの一覧にもツールの説明と `query` の型が表示された。MCP版では、設定にある `glossary` がツール名の先頭に付いた。
- STEP 2のトレース

  ```text
  [tool call]   glossary_search_glossary({'query': '3レベル'})
  ```

  用語集から「宿題の3レベル」の定義が返り、回答では「基礎・実装・発展のどれか1つで完了」と説明された。モデル応答は2回だった。
- STEP 3のトレース

  ```text
  [tool call]   fetch_fetch({'url': 'https://modelcontextprotocol.io/'})
  ```

  `uvx` でfetchサーバーが起動し、MCP公式サイトのリダイレクト先から本文を取得できた。取得先はHTTP 200を返し、エージェントは日本語で3行に要約した。
- STEP 4のトレース

  ```text
  [tool call]   aws_aws___search_documentation({'search_phrase': 'Amazon S3 バージョニング 概要'})
  [tool call]   aws_aws___search_documentation({'search_phrase': 'What is S3 Versioning'})
  ```

  AWS Knowledge MCPにはURLで接続した。1回目の検索結果の先頭はS3のメタデータを扱うスキルで、2回目は「Amazon S3 FAQs」だった。回答では、過去のバージョンの保持や復元について説明された。モデル応答は3回だった。
- 設定の `command` はCodespaces内でサーバーを起動し、`url` は稼働中の外部サーバーを接続先に指定する。どちらもツール名と引数を同じトレース形式で追えた。AWSの実行では、モデルが検索語を変えて再検索したことも確認できた。

## 宿題

- 取り組んだレベルは基礎。
- 演習で追加した接続設定を先にコミットし、宿題では `app/mcp_server.py` に `server.tool()(tools.get_lecture_summary)` の1行を加えた。`git status --short` ではサーバーファイルの変更1件を確認した。
- ツール一覧に `glossary_get_lecture_summary` が増え、引数 `lecture` の型は整数として表示された。「第2回では何を学びますか？」で、次の呼び出しを確認した。

  ```text
  [tool call]   glossary_get_lecture_summary({'lecture': 2})
  ```

  ツールは「第2回 ファインチューニングとLoRA」の要点を返した。回答はLoRAの仕組みやColabでの演習に触れており、モデル応答は2回だった。`uv run pytest -q` は21件すべて通過した（3.84秒）。
- エージェントを起動するとMCPサーバーから公開ツールの一覧を取得するため、サーバー側の登録だけで既存の関数を使えるようになった。一覧で公開を確認し、トレースで実際に使われたことまで確かめられた。

