# 第7回 解答

## 演習

<!-- アカウント ID・メールアドレス・トークン・パスワード・画面の URL は書かないでください。`aws sts get-caller-identity` の `Arn` にはメールアドレスが含まれるので貼りません。plan は、problem.md の STEP 3 の手順 5 のコマンド（`terraform show -no-color day7.tfplan | sed ...`）の結果から貼ります。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 3 の plan の最後の行：Plan: 36 to add, 0 to change, 0 to destroy.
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
              + "SHARED_BEDROCK_ROLE_ARN" = "arn:aws:iam::<ACCOUNT_ID>:role/simplechat-shared-bedrock"
            }
        }

      + ephemeral_storage (known after apply)

      + logging_config (known after apply)

      + tracing_config (known after apply)
    }
```

- STEP 4 の apply の最後の行：Apply complete! Resources: 36 added, 0 changed, 0 destroyed.
- STEP 4 の `cloudfront_distribution_id`：E1BA01VIO5TYW3
- STEP 5 のログイン前の API の結果（`curl` の 1 行目）：HTTP/2 401
- STEP 5 の Lambda のログ（STEP 5 の手順 7 のコマンドで表示された行）：

```text
2026-12-07T03:08:06.842000+00:00 2026/12/07/[$LATEST]d1c6bf3d439e4a239233a92fe2780359 Using model: us.amazon.nova-lite-v1:0
2026-12-07T03:08:11.199000+00:00 2026/12/07/[$LATEST]d1c6bf3d439e4a239233a92fe2780359 Bedrock response: {"output": {"message": {"content": [{"text": "こんにちは！いかがされましたか？今日はどんなことをお手伝いできますか？質問や話したいことがあれば、遠慮なく教えて下さいね！"}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 3, "outputTokens": 34, "totalTokens": 37, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-12-07T03:08:11.202000+00:00 2026/12/07/[$LATEST]d1c6bf3d439e4a239233a92fe2780359 REPORT RequestId: 9c8e72db-1b62-49bd-99c5-61925b89ff11   Duration: 6315.30 ms    Billed Duration: 6652 ms        Memory Size: 128 MB     Max Memory Used: 92 MB  Init Duration: 336.61 ms
```

- 気づき・疑問：構成を理解していないと運用は難しいと感じました。

## 宿題

<!-- 基礎・実装・発展1・発展2の順に進め、できたところまで書いて提出します。 -->

- どこまで進んだか：基礎
- やったこと：初期デプロイと動作確認を行い、構成の確認や月額試算を行った。
- 基礎の記録（動作・公開範囲・構成・月額試算。実装・発展1・発展2 は下の欄に書きます）：
  * 動作
    * 時刻: ログの日時はUTCで記録される。
    * 使ったモデル: us.amazon.nova-lite-v1:0
    * トークン数: inputTokens: 3, outputTokens: 34
    * 実行時間: Duration: 6315.30 ms, Billed Duration: 6652 ms, Init Duration: 336.61 ms
  * 公開範囲: `terraform.tfvars`の`allowed_emails`に書いたメールアドレスのみがログインして利用できる。画面のURLとChat APIのエンドポイントは誰でもアクセスできるが、Chat APIの実行にはAmazon Cognitoによる認証が必要である。
  * 構成: 以下の表のとおり。

| 役割 | AWS のサービス | Terraformリソース |
|---|---|---|
| 画面の配信（CDN） | Amazon CloudFront | aws_cloudfront_distribution.website |
| 画面ファイルの保存 | Amazon S3 | aws_s3_bucket.website |
| 利用者の認証 | Amazon Cognito | aws_cognito_user_pool.chatbot |
| API の入口 | Amazon API Gateway | aws_api_gateway_rest_api.chatbot |
| アプリの処理 | AWS Lambda（Python） | aws_lambda_function.chat |
| 回答の生成 | Amazon Bedrock（Amazon Nova Lite） | aws_iam_role_policy.chat_lambda_bedrock |
| ログ | Amazon CloudWatch Logs | aws_cloudwatch_log_group.chat_lambda |

  * 月額試算
    1. 1 か月の質問数（仮定）: 利用者 100 人 × 1 日 10 回 × 20 日 = 20,000 回
    2. 1 回あたりの入力・出力のトークン数: inputTokens: 3, outputTokens: 34
    3. 使ったモデル（`terraform output model_id`）の入力・出力の単価(1Mトークン当たり): input tokens: $0.06, output tokens: $0.24
    4. 推論の月額 = 質問数 ×（入力トークン数 × 入力単価 ＋ 出力トークン数 × 出力単価）: $0.1668

- AI ツールを使った箇所と、自分で確かめた範囲：使用したモデルの単価の調査でAIに対応する料金表を見つけてもらい、自分で確認した。
- 気づき・疑問：公開範囲によっては１か月の質問数の推定が難しいと感じました。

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
- state 用のバケットの削除（`delete-state-bucket.sh` の最後の行。バケット名に含まれるアカウント ID は伏せます）：バケット simplechat-tfstate-***-us-east-1 を削除しました。
