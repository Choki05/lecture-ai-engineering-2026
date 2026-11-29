# 第6回 解答

## 演習

<!-- [tool call] の行は、表示された行をそのまま貼り付けてください。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 1 のツールの名前：glossary_search_glossary
- STEP 2 の [tool call]：glossary_search_glossary({'query': '3レベル'})
- STEP 3 の [tool call]：fetch_fetch({'url': 'https://modelcontextprotocol.io/'})
- STEP 4 の [tool call]：aws_aws___search_documentation({'search_phrase': 'Amazon S3 バージョニング'})
  aws_aws___search_documentation({'search_phrase': 'Using versioning in S3 buckets'})
- 気づき・疑問：step4で日本語の検索で失敗したあとモデルが自分で英語で検索し直した。日頃agentを使っていても突然返答が英語になることがあるのでやはり英語に引っ張られやすいのかなと思った。

## 宿題

<!-- 基礎・実装・発展のどれか1つに取り組めば完了です。 -->

- 取り組んだレベル：基礎
- やったこと：mcp_server.pyにserver.tool()(tools.get_lecture_summary)の一行を足してMCPのツールとして作成。
- 結果：list-toolsにglossary_get_lecture_summaryが増えた
- 気づき・疑問：サーバー側を一行変えるだけでエージェントに関するコードを変えずにツールを入れることができるのを実感できた。ツールが増えた時にコンテクストを食ってしまうので、名前をわかりやすくしてそこから説明文を読むかの取捨選択ができればいいのではないかと思ったが調べてみたい。
