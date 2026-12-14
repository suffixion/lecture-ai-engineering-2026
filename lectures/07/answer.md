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

- 気づき・疑問：state 保存用の S3 バケットを設定した直後、作業用の Python スクリプトが IndexError で止まった。コマンドの終了を判定する際に、エラー文の組み立てで存在しない第2引数を参照したのが原因だった。修正後は、AWS のアカウントとバケットの所有者が一致することを確認し、作成済みのバケットを使って再開した。

## 宿題

- どこまで進んだか：基礎
- やったこと：Terraform でチャットアプリをデプロイし、認証の有無で利用できる範囲を比較した。CloudWatch Logs で実際のトークン数を調べ、1か月分の推論料金を試算した。
- AI ツールを使った箇所と、自分で確かめた範囲：ChatGPT（Codex）を、作業用スクリプトの作成と修正、Terraform の設定とログの読み取り、料金計算、解答の整理に使った。AWS の本人認証とアプリへの初回ログインを自分で行い、質問を送って画面で応答を確認した。
- 気づき・疑問：出力は入力の半分以下の5トークンだったが、出力単価が入力の4倍なので、今回の応答では出力の方が高くついた。回答を短く指定することにも費用面で意味がある。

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

- 片付けの状況：後で行う（予定の時期：第7回の PR 作成後、AWS の利用終了を確認次第）
- `terraform destroy` の最後の行：
- state 用のバケットの削除（`delete-state-bucket.sh` の最後の行。バケット名に含まれるアカウント ID は伏せます）：
