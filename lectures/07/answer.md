# 第7回 解答

## 演習

<!-- アカウント ID・メールアドレス・トークン・パスワード・画面の URL は書かないでください。`aws sts get-caller-identity` の `Arn` にはメールアドレスが含まれるので貼りません。plan は、problem.md の STEP 3 の手順 5 のコマンド（`terraform show -no-color day7.tfplan | sed ...`）の結果から貼ります。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 3 の plan の最後の行：`Plan: 36 to add, 0 to change, 0 to destroy.`
- STEP 3 の plan のうち、`aws_lambda_function.chat` のブロック（`# aws_lambda_function.chat will be created` の行から、対応する `}` まで）：

```text
  # aws_lambda_function.chat will be created
  + resource "aws_lambda_function" "chat" {
      + architectures                  = (known after apply)
      + arn                            = (known after apply)
      + code_sha256                    = (known after apply)
      + filename                       = "./.build/chat_lambda.zip"
      + function_name                  = "simplechat-chat"
      + handler                        = "index.lambda_handler"
      + id                             = (known after apply)
      + invoke_arn                     = (known after apply)
      + last_modified                  = (known after apply)
      + memory_size                    = 128
      + package_type                   = "Zip"
      + publish                        = false
      + qualified_arn                  = (known after apply)
      + qualified_invoke_arn           = (known after apply)
      + region                         = "us-east-1"
      + reserved_concurrent_executions = -1
      + response_streaming_invoke_arn  = (known after apply)
      + role                           = (known after apply)
      + runtime                        = "python3.14"
      + signing_job_arn                = (known after apply)
      + signing_profile_version_arn    = (known after apply)
      + skip_destroy                   = false
      + source_code_hash               = "wLaoooYIl62rRhr3LpcUN2ME5TSAPDCbkJJ6kz9TmP8="
      + source_code_size               = (known after apply)
      + tags_all                       = {
          + "Environment" = "Dev"
          + "ManagedBy"   = "Terraform"
          + "Project"     = "simplechat"
        }
      + timeout                        = 30
      + version                        = (known after apply)

      + environment {
          + variables = {
              + "MODEL_ID"                = "us.amazon.nova-lite-v1:0"
              + "SHARED_BEDROCK_ROLE_ARN" = "arn:aws:iam::<ACCOUNT_ID>:role/simplechat-shared-bedrock"
            }
        }

      + ephemeral_storage (known after apply)

      + logging_config (known after apply)

      + tracing_config (known after apply)
    }
```

- STEP 4 の apply の最後の行：`Apply complete! Resources: 36 added, 0 changed, 0 destroyed.`
- STEP 4 の `cloudfront_distribution_id`：`E2RLVHCE1374BF`
- STEP 5 のログイン前の API の結果（`curl` の 1 行目）：`HTTP/1.1 401 Unauthorized`
- STEP 5 の Lambda のログ（STEP 5 の手順 7 のコマンドで表示された行）：

```text
2026-12-06T14:43:04.530000+00:00 2026/12/06/[$LATEST]ad7ea18e13f9460e8fc741726ca1d1e7 Using model: us.amazon.nova-lite-v1:0
2026-12-06T14:43:07.269000+00:00 2026/12/06/[$LATEST]ad7ea18e13f9460e8fc741726ca1d1e7 Bedrock response: {"output": {"message": {"content": [{"text": "LORA（LoRa, Long Range）は、低消費電力で長距離通信を実現するためのワイヤレス通信技術です。主に遠隔地でのデータ送信やIoT（モノのインターネット）アプリケーションに使用されます。\n\n主な特徴は以下の通りです：\n\n1. **長距離通信**：LoRaは、他のワイヤレス技術と比較して、長距離通信が可能です。数キロメートルの範囲で信号を送受信できる場合もあります。\n\n2. **低消費電力**：LoRaは、デバイスのバッテリー寿命を延ばすために設計されています。長期間稼働するIoTデバイスに適しています。\n\n3. **広域ネットワーク**：LoRa Allianceという組織がLoRa技術の標準化と普及を推進しており、世界中でLoRaWAN（LoRa Wide Area Network）というLoRa技術に基づいた広域ネットワークが構築されています。\n\n4. **低データレート**：データ転送速度は比較的低速ですが、必要なデータ量が少ないIoTデバイスに適しています。\n\nLoRaは、スマートシティ、農業、環境モニタリング、資産追跡など、さまざまな分野で利用されています。例えば、都市の電力メーターのデータ送信や農業における土壌湿度のモニタリングなどに使用されています。\n\n主な用途例：\n- スマートシティ：インフラ監視、交通管理、公共安全\n- 農業：土壌湿度、気象データの収集\n- 資産追跡：物流、倉庫管理\n- 環境モニタリング：空気質、水質のモニタリング\n\nLoRaは、IoTデバイスの普及に伴ってますます重要な役割を果たす技術の一つとして注目されています。"}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 3, "outputTokens": 394, "totalTokens": 397, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-12-06T14:43:07.291000+00:00 2026/12/06/[$LATEST]ad7ea18e13f9460e8fc741726ca1d1e7 REPORT RequestId: 4fe373a4-42c2-40ba-a998-084c5340e389	Duration: 4570.13 ms	Billed Duration: 4897 ms	Memory Size: 128 MB	Max Memory Used: 90 MB	Init Duration: 326.61 ms
```

- 気づき・疑問：applyの前に実行先のアカウント、作成だけなどを確かめられたので安全にデプロイできるようになっていると感じた

## 宿題

<!-- 基礎・実装・発展1・発展2の順に進め、できたところまで書いて提出します。 -->

- どこまで進んだか：基礎
- やったこと：STEP 1〜5 を行い、基礎の 4 項目を記録した
- 基礎の記録（動作・公開範囲・構成・月額試算。実装・発展1・発展2 は下の欄に書きます）：
  - 動作：`us.amazon.nova-lite-v1:0`、入力 3・出力 394 トークン、4570 ms
  - 公開範囲：画面は URL を知る人なら誰でも開けるが使えるのは登録した自分のメールアドレスだけ
  - 構成：CloudFront、S3、Cognito、API Gateway、Lambda、Bedrock、CloudWatch Logs
  - 月額試算：月 20,000 回（100 人 × 10 回 × 20 日）、1 回あたり入力 3・出力 394 トークン、Nova Lite の単価は入力 $0.00006・出力 $0.00024 / 1K トークン → 推論は約 $1.89 / 月。
- AI ツールを使った箇所と、自分で確かめた範囲：記録は AIツールに任せ、実装と画面での確認は自分で行った
- 気づき・疑問：今回は1ターンだけだったが、会話を続けるとトークン量は単に比例倍以上に増えるので推論の費用は大幅に増えてしまうと思った

### 実装 の記録

<!-- 実装まで進んだら書きます。 -->

- 変更したところと理由：
- plan の差分（最後の行と、変わるリソース）：
- 変更の前後の結果（同じ質問での違い）：
- 戻し方と、戻した結果：

### 発展1 の記録

<!-- 発展1 まで進んだら書きます。API キーは書きません。 -->

- 接続先と、使ったモデル：
- API の仕様（認証・リクエストとレスポンスの形）：
- API キーの渡し方：
- 観測した失敗と、その原因・修正の根拠：
- 動作の結果（Lambda のログなど）：
- 元に戻した結果（発展2 に進む場合。plan の最後の行と、ログの `Using model:`）：

### 発展2 の記録

<!-- 発展2 まで進んだら書きます。plan やログは、必要な部分を貼り付けてかまいません（アカウント ID・メールアドレスは伏せます。plan は STEP 3 の手順 5 のコマンドの結果から貼ります）。 -->

- 2-1 判断の基準（Green を出す前に決めたもの）：
- 2-1 Green の変更：
- 2-1 各段階の plan の最後の行（エイリアス化・カナリア・切り替え・切り戻し）：
- 2-1 カナリアの結果（バージョンごとの回数、ログで見た違い）：
- 2-1 切り替えたか、切り戻したか、その理由：
- 2-1 切り戻しにかかった時間：
- 2-1 Terraform を通さずに切り戻したときの plan と、どちらにそろえたか：
- 2-2 使った AI と、指示（貼り付け）：
- 2-2 ① デプロイの報告と、自分の判断：
- 2-2 ② カナリアの状況の報告と、自分の判断：
- 2-2 ③ 切り替えの報告と、自分の判断：
- 2-2 AI の誤り・ルールに反した動き、自分で行った 2-1 との違い：

## 片付け

<!-- 宿題まで書き終え、もう AWS を使わないと決めたときに片付けて、この欄を書いて push します。
     期限を過ぎても発展を続ける場合は「後で行う」を選んで予定の時期を書き、片付けたらこの欄を書き直して push します。 -->

- 片付けの状況：済
- `terraform destroy` の最後の行：`Destroy complete! Resources: 36 destroyed.`
- state 用のバケットの削除（`delete-state-bucket.sh` の最後の行。バケット名に含まれるアカウント ID は伏せます）：`バケット simplechat-tfstate-<ACCOUNT_ID>-us-east-1 を削除しました。`
