# 第7回 解答

## 演習

- STEP 3 の plan：`Plan: 36 to add, 0 to change, 0 to destroy.`
- `aws_lambda_function.chat` の作成計画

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

- STEP 4 の apply の最後の行：`Apply complete! Resources: 36 added, 0 changed, 0 destroyed.`
- STEP 4 の `cloudfront_distribution_id`：`E1F9CGAKT39R77`
- STEP 5 のログイン前の API の結果（`curl` の 1 行目）：`HTTP/2 401`
- STEP 5 の Lambda のログ（STEP 5 の手順 7 のコマンドで表示された行）：

```text
2026-12-14T15:26:57.468000+00:00 2026/12/14/[$LATEST]0354840d730945ad9f30e4c6ef93f718 Using model: us.amazon.nova-lite-v1:0
2026-12-14T15:26:58.202000+00:00 2026/12/14/[$LATEST]0354840d730945ad9f30e4c6ef93f718 Bedrock response: {"output": {"message": {"content": [{"text": "東京です。"}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 14, "outputTokens": 5, "totalTokens": 19, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-12-14T15:26:58.208000+00:00 2026/12/14/[$LATEST]0354840d730945ad9f30e4c6ef93f718 REPORT RequestId: 714d1372-91f4-447c-9a53-08bd52e88591	Duration: 2482.46 ms	Billed Duration: 2830 ms	Memory Size: 128 MB	Max Memory Used: 90 MB	Init Duration: 346.84 ms
```

- 気づき：ログイン画面は誰でも開けるが、認証なしでチャットの API を直接呼ぶと 401 が返った。画面の配信と API の利用で、アクセスできる範囲が異なることを確認できた。

## 宿題

- どこまで進んだか：基礎
- やったこと：チャットアプリをデプロイし、認証の有無による動作の違いを確認した。実測したトークン数から推論料金を試算した。
- AI ツールの使用範囲：作業用スクリプトの作成・修正、設定とログの確認、料金計算、解答の整理に使用した。AWS の本人認証とチャットへの初回ログイン、質問の送信、画面での回答確認は自分で行った。
- 気づき：出力は5トークンで入力の14トークンより少なかったが、単価が4倍のため、出力の料金が入力を上回った。

### 基礎の記録

#### 動作

招待メールの仮パスワードでサインインし、初回のパスワード変更後に「日本の首都はどこですか。一言で答えてください。」と送ると、「東京です。」と返った。

2026年12月15日 00:26:57～58（日本時間）のログでは、モデルは `us.amazon.nova-lite-v1:0`、入力14・出力5の計19トークンだった。Lambda の実行時間は 2,482.46 ms、課金対象時間は 2,830 ms、最大メモリ使用量は割当 128 MB のうち 90 MB だった。

#### 公開範囲

CloudFront の URL を知っていればログイン画面までは開ける。S3 は公開せず、CloudFront からの読み出しを OAC で許可している。Cognito では自己登録を無効にし、管理者が招待したユーザーだけがログインできる。

チャットの送信時には、API Gateway が Authorization ヘッダーの Cognito ID トークンを検証する。トークンを付けずに `POST /chat` を送ったところ、HTTP 401 が返った。画面を開ける人全員が Lambda 経由で Bedrock を呼び出せるわけではない。

#### 構成

| 処理 | AWS サービスと Terraform 上の対応 |
| --- | --- |
| 画面の配信 | CloudFront（`aws_cloudfront_distribution.website`）が S3（`aws_s3_bucket.website`）から HTML・JavaScript などを取得してブラウザに返す。 |
| ユーザー認証 | Cognito（`aws_cognito_user_pool.chatbot`、`aws_cognito_user.allowed[0]`）が招待ユーザーを認証し、トークンを発行する。 |
| API の受付 | API Gateway（`aws_api_gateway_rest_api.chatbot`、`aws_api_gateway_authorizer.cognito`）がトークンを検証し、認証に成功したリクエストを Lambda に渡す。 |
| 推論と応答 | Lambda（`aws_lambda_function.chat`）が IAM ポリシー（`aws_iam_role_policy.chat_lambda_bedrock`）で許可された範囲で Amazon Bedrock の Nova Lite を呼び出し、API Gateway 経由で回答を返す。 |
| 実行記録 | CloudWatch Logs（`aws_cloudwatch_log_group.chat_lambda`）にモデル名、応答、使用トークン数、実行時間などが残る。 |
| 構成の管理 | Terraform の state は画面配信用とは別の S3 バケットに保存する。このバケットは Terraform の初期化に先立って `setup-state-bucket.sh` で用意した。 |

#### 月額試算

1人が1日10回、30日間、今回と同じ長さの独立した質問と回答を繰り返すと仮定した。月間の推論回数は 1 × 10 × 30 = 300 回となる。

| 区分 | 月間トークン数 | 100万トークン当たりの単価 | 月額 |
| --- | ---: | ---: | ---: |
| 入力 | 14 × 300 = 4,200 | 0.06 米ドル | 0.000252 米ドル |
| 出力 | 5 × 300 = 1,500 | 0.24 米ドル | 0.000360 米ドル |
| 合計 | 5,700 | — | **0.000612 米ドル** |

第7回講義資料 p.95 と [AWS の料金計算例](https://aws.amazon.com/blogs/machine-learning/effective-cost-optimization-strategies-for-amazon-bedrock/) を参考に、[Amazon Bedrock](https://aws.amazon.com/bedrock/pricing/) の Nova Lite の推論料金のみを計算した。無料枠や割引、Lambda、API Gateway、ログ保存などの費用は含めていない。会話履歴を毎回送る場合は入力が増え、長い回答を求める場合は出力が増えるため、いずれもこの試算を上回り得る。

## 片付け

- 片付けの状況：済
- `terraform destroy`：`Destroy complete! Resources: 36 destroyed.`
- `delete-state-bucket.sh`：`バケット simplechat-tfstate-<ACCOUNT_ID>-us-east-1 を削除しました。`
