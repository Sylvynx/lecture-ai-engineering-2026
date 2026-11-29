# 第6回 解答

## 演習

<!-- [tool call] の行は、表示された行をそのまま貼り付けてください。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 1 のツールの名前：glossary_search_glossary
- STEP 2 の [tool call]：glossary_search_glossary({'query': '3レベル'})
- STEP 3 の [tool call]：fetch_fetch({'url': 'https://modelcontextprotocol.io/'})
- STEP 4 の [tool call]：aws_aws___search_documentation({'search_phrase': 'Amazon S3 versioning overview', 'topics': ['general']})
- 気づき・疑問：
    MCPサーバーを利用することで、エージェント側のコードを変更せずに、設定ファイルから利用可能なツールを追加できることが分かった。外部のツールを簡単に追加できる一方で、提供元の信頼性や送信する情報に注意する必要があると感じた。

## 宿題

<!-- 基礎・実装・発展のどれか1つに取り組めば完了です。 -->

- 取り組んだレベル：実装

- やったこと：
    第3回で作成した `make_quiz` を `app/mcp_server.py` に登録し、MCPサーバー経由で利用できるようにした。また、`app/tools.py` を変更し、指定した講義回の用語が見つからない場合に、用語集に登録されている講義回を案内する処理を追加した。利用可能な回は固定せず、用語集から自動的に取得するように工夫した。

- 結果：
    `--list-tools` で `glossary_make_quiz` が追加され、ツール数が7個から8個に増えたことを確認した。「第99回のクイズを作って」と質問すると、`glossary_make_quiz({'lecture': 99})` が呼び出され、用語が存在しないことと、登録済みの第1・2・3・4・6回が返された。モデルの最終回答にも利用可能な講義回が反映された。また、`pytest` は21件すべて成功した。

- 気づき・疑問：
    MCPサーバー側にツールを登録するだけで、エージェント本体を変更せずに新しい機能を利用できることが分かった。また、ツールの戻り値を改善すると、モデルの最終回答にもその情報が反映されることを確認できた。