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
      + source_code_hash               = "brxEawySDbKyPxuBaYHMWxOTTst568fAsfmeVyulcu0="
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
- STEP 4 の `cloudfront_distribution_id`：`E19H76QK8DPKP2`
- STEP 5 のログイン前の API の結果（`curl` の 1 行目）：`HTTP/2 401`
- STEP 5 の Lambda のログ（STEP 5 の手順 7 のコマンドで表示された行）：

```text
2026-11-30T12:37:31.702000+00:00 2026/11/30/[$LATEST]99fa76eb4f0040cf86f4f822d4e2942b Using model: us.amazon.nova-lite-v1:0
2026-11-30T12:37:32.462000+00:00 2026/11/30/[$LATEST]99fa76eb4f0040cf86f4f822d4e2942b Bedrock response: {"output": {"message": {"content": [{"text": "こんにちは！今日はどのようなお手伝いが必要ですか？何か質問があれば、遠慮なく聞いてくださいね。"}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 2, "outputTokens": 28, "totalTokens": 30, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-11-30T12:37:32.484000+00:00 2026/11/30/[$LATEST]99fa76eb4f0040cf86f4f822d4e2942b REPORT RequestId: 14ccbdcd-8190-4742-a956-2f05152525b3   Duration: 2538.84 ms     Billed Duration: 2830 ms        Memory Size: 128 MB     Max Memory Used: 90 MB  Init Duration: 291.13 ms
```

- 気づき・疑問：信頼性の高いAWSのサービスを、個人でも手軽に利用できることに驚いた。特に、Terraformを使うことで、36個ものリソースを一括で構築し、実際にWebアプリを公開できることが印象に残った。

## 宿題

<!-- 基礎・実装・発展1・発展2の順に進め、できたところまで書いて提出します。 -->

- どこまで進んだか：基礎（月額試算まで）
- やったこと：TerraformでチャットアプリをAWSにデプロイし、ログイン後にチャットが使えることと、ログイン前のAPIへのアクセスが拒否されることを確認した。
- 基礎の記録（動作・公開範囲・構成・月額試算。実装・発展1・発展2 は下の欄に書きます）：
  - 動作：ブラウザでログインしてメッセージを送信すると、AIから回答が返ってきた。2026年11月30日21時37分（日本時間）のログでは、使用モデルはAmazon Nova Lite、入力は2トークン、出力は28トークン、Lambdaの実行時間は約2.54秒だった。
  - 公開範囲：URLを知っていれば誰でもログイン画面を開ける。利用者自身での新規登録はできず、事前に登録された利用者だけがログインしてチャットを使える。ログインせずにチャットAPIを呼び出すと、`HTTP/2 401` が返った。
  - 構成：
    - S3（`aws_s3_bucket.website`）に画面のファイルを保存し、CloudFront（`aws_cloudfront_distribution.website`）で配信する。
    - Cognito（`aws_cognito_user_pool.chatbot`）が利用者を認証する。API Gateway（`aws_api_gateway_method.chat_post`）は質問を受け付け、`aws_api_gateway_authorizer.cognito` で認証トークンを確認する。
    - Lambda（`aws_lambda_function.chat`）がBedrockのAmazon Nova Lite（`us.amazon.nova-lite-v1:0`）に質問を送り、生成された回答を利用者に返す。
    - CloudWatch Logs（`aws_cloudwatch_log_group.chat_lambda`）にLambdaの実行ログを保存する。
  - 月額試算：
    - 利用者100人が1日10回、月20日間質問すると仮定した。月間の質問数は100 × 10 × 20 ＝ 20,000回となる。
    - 12月14日に同じチャットで4回質問した際のLambdaログを使った。入力は順に9、528、1,047、1,570トークンで、出力は毎回512トークンだった。月間の平均もこの4回と同じと仮定し、1回あたり入力788.5トークン、出力512トークンで計算した。
    - [AWSの料金比較表](https://aws.amazon.com/blogs/machine-learning/prompting-for-the-best-price-performance/)を参考に、Amazon Nova Liteの単価を100万トークンあたり入力0.06米ドル、出力0.24米ドルとした。
    - 入力料金は20,000 × 788.5 × 0.06 ÷ 1,000,000 ＝ 0.9462米ドル、出力料金は20,000 × 512 × 0.24 ÷ 1,000,000 ＝ 2.4576米ドルとなる。
    - Amazon Bedrockの推論料金は月額0.9462 ＋ 2.4576 ＝ 3.4038米ドル（1米ドル150円換算で約511円）となった。無料利用枠の適用前の試算で、Lambdaなどの利用料金は含めていない。
- AI ツールを使った箇所と、自分で確かめた範囲：AIツールを用いてAWSの構成や実行ログの確認、月額料金の試算を行った。デプロイやチャットの動作確認は自分で行った。
- 気づき・疑問：会話を続けることで、入力トークン数が9から1,570まで増加したことに驚いた。過去の会話履歴も毎回送信されるため、質問の回数だけでなく、会話の長さも利用料金に大きく影響することが分かった。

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

- 片付けの状況：済 / 後で行う（予定の時期：　　）
- `terraform destroy` の最後の行：
- state 用のバケットの削除（`delete-state-bucket.sh` の最後の行。バケット名に含まれるアカウント ID は伏せます）：
