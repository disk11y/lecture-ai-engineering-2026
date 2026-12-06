# 第7回 解答

## 演習

<!-- アカウント ID・メールアドレス・トークン・パスワード・画面の URL は書かないでください。`aws sts get-caller-identity` の `Arn` にはメールアドレスが含まれるので貼りません。plan は、problem.md の STEP 3 の手順 5 のコマンド（`terraform show -no-color day7.tfplan | sed ...`）の結果から貼ります。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 3 の plan の最後の行：Releasing state lock. This may take a few moments...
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
      + source_code_hash               = "97za2F2JQ5p2DkQFhVZZKgsRebHPG5rElraaqnXIPoM="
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
              + "SHARED_BEDROCK_ROLE_ARN" = "arn:aws:iam::801829805030:role/simplechat-shared-bedrock"
            }
        }

      + ephemeral_storage (known after apply)

      + logging_config (known after apply)

      + tracing_config (known after apply)
    }
```

- STEP 4 の apply の最後の行：website_bucket_name = "simplechat-web-c766eec6eff2d553e309eb966e"
- STEP 4 の `cloudfront_distribution_id`：E2R406E6LM2ZHZ
- STEP 5 のログイン前の API の結果（`curl` の 1 行目）：HTTP/2 401
- STEP 5 の Lambda のログ（STEP 5 の手順 7 のコマンドで表示された行）：

```text
2026-12-04T07:56:53.126000+00:00 2026/12/04/[$LATEST]8b47062ef580494f8eef58774025f494 Using model: us.amazon.nova-lite-v1:0
2026-12-04T07:56:55.863000+00:00 2026/12/04/[$LATEST]8b47062ef580494f8eef58774025f494 Bedrock response: {"output": {"message": {"content": [{"text": "「hogehoge」とは、日本語で「そのようなもの」や「そのくらいのもの」を意味する擬似的な言葉です。これは、具体的な単語やフレーズを思いつかなかったり、例として使用する際によく使われます。\n\n例えば、\n- 「この問題はhogehogeの難易度だ」\n- 「その商品はhogehogeの価格帯だ」\n\nのように使います。\n\n他に何か質問や話題があれば、教えてくださいね！"}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 207, "outputTokens": 111, "totalTokens": 318, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-12-04T07:56:55.868000+00:00 2026/12/04/[$LATEST]8b47062ef580494f8eef58774025f494 REPORT RequestId: 9b1a20c6-d525-406d-b57b-e30de1e9ca86    Duration: 4538.54 ms    Billed Duration: 4916 ms        Memory Size: 128 MB    Max Memory Used: 92 MB   Init Duration: 377.37 ms
2026-12-04T07:57:05.294000+00:00 2026/12/04/[$LATEST]8b47062ef580494f8eef58774025f494 Using model: us.amazon.nova-lite-v1:0
2026-12-04T07:57:06.370000+00:00 2026/12/04/[$LATEST]8b47062ef580494f8eef58774025f494 Bedrock response: {"output": {"message": {"content": [{"text": "「hugahuga」という言葉は、日本語には存在しない造語で、特に意味はありません。しかし、この言葉は「フガフガ」という擬態語に似ているため、何かを急いで喘いでいる様子や、息切れしている様子を表現する時に使われることがあります。\n\n例えば、\n- 「走りすぎてhugahugaしている」\n- 「階段を上りすぎてhugahugaしている」\n\nのように使われることがあります。\n\nもし他に質問や話題があれば、どうぞお知らせください！"}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 325, "outputTokens": 123, "totalTokens": 448, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-12-04T07:57:06.387000+00:00 2026/12/04/[$LATEST]8b47062ef580494f8eef58774025f494 REPORT RequestId: 26c26238-1a56-462c-8fd5-e384167d118b    Duration: 1093.09 ms    Billed Duration: 1094 ms        Memory Size: 128 MB    Max Memory Used: 92 MB
2026-12-04T07:57:34.973000+00:00 2026/12/04/[$LATEST]8b47062ef580494f8eef58774025f494 Using model: us.amazon.nova-lite-v1:0
2026-12-04T07:57:36.614000+00:00 2026/12/04/[$LATEST]8b47062ef580494f8eef58774025f494 Bedrock response: {"output": {"message": {"content": [{"text": "「hogehoge」を英語で表現する場合、その文脈に応じて適切な言葉を選ぶ必要があります。一般的に、擬似的な言葉としては以下のような表現が使われることがあります：\n\n1. **Such and such** - 「そのようなもの」や「そのくらいのもの」を表す。\n   - 「It's such and such.」\n\n2. **Something like that** - 「それくらいのもの」や「そのようなもの」。\n   - 「It's something like that.」\n\n3. **You know** - 説明する際によく使われる。\n   - 「It's you know, something like that.」\n\n文脈によっては、他にもさまざまな表現が適切になる場合があります。例えば：\n\n- 「この問題はhogehogeの難易度だ」\n  - 「This problem is such and such level of difficulty.」\n  - 「This problem is something like that level of difficulty.」\n\nもし具体的な文脈やフレーズがある場合は、それも教えていただければ、より適切な翻訳をお手伝いできますよ！"}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 459, "outputTokens": 239, "totalTokens": 698, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-12-04T07:57:36.616000+00:00 2026/12/04/[$LATEST]8b47062ef580494f8eef58774025f494 REPORT RequestId: c656eb6c-7700-465f-9f6c-b7008e352e03    Duration: 1643.18 ms    Billed Duration: 1644 ms        Memory Size: 128 MB    Max Memory Used: 92 MB
```

- 気づき・疑問：想定より簡単な手順でAIサービスを公開することが可能であることを理解した

## 宿題

<!-- 基礎・実装・発展1・発展2の順に進め、できたところまで書いて提出します。 -->

- どこまで進んだか：基礎
- やったこと：別ブラウザでログイン、質問と回答の確認、ログの確認
- 基礎の記録（動作・公開範囲・構成・月額試算。実装・発展1・発展2 は下の欄に書きます）：演習内容および別端末、別回線からアクセスできることの確認、CloudWatchのログ確認など
- AI ツールを使った箇所と、自分で確かめた範囲：確認作業はすべて自分で実施
- 気づき・疑問：クラウドサービスとモデルの組み合わせで簡単にAIチャットボットのようなサービスが作成可能であることを確認した。ただし、構成やセキュリティ設定が適切かどうかは意識せず作成できてしまうため、確認が必要であり、その部分にAIツールの活用が見込まれると感じた。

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
- `terraform destroy` の最後の行：Destroy complete! Resources: 36 destroyed.
- state 用のバケットの削除（`delete-state-bucket.sh` の最後の行。バケット名に含まれるアカウント ID は伏せます）：バケット simplechat-tfstate-643853579786-us-east-1 を削除しました。
