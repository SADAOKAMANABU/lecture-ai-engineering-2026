# 第7回 解答

## 演習

- STEP 3のplanの最後の行

  `Plan: 36 to add, 0 to change, 0 to destroy.`

- STEP 3のLambdaの計画（アカウントIDは伏せ字）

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

- STEP 4のapplyの最後の行

  `Apply complete! Resources: 36 added, 0 changed, 0 destroyed.`

- STEP 4のCloudFront配信IDは `E23T00MX4NLSPL`。
- STEP 5の未認証API呼び出しは `HTTP 401`。これはcurlで表示したHTTPステータス。
- STEP 5のLambdaログ（該当する項目の抜粋）

  ```text
  Bedrock response: stopReason=end_turn, usage={inputTokens: 8, outputTokens: 66, totalTokens: 74}
  REPORT Duration: 2645.94 ms  Billed Duration: 2981 ms  Memory Size: 128 MB  Max Memory Used: 90 MB  Init Duration: 334.80 ms
  ```

- 適用前に、作成件数とLambdaの設定を確認した。Bedrock呼び出しの2操作は教材のポリシーでリソースが `*`、共有Bedrockに切り替えるための `sts:AssumeRole` は指定されたロールに限定されていた。

## 宿題

- 取り組んだ範囲は基礎。
- AWS SSOで講座用アカウントのStudentロールを確認し、Bedrockの応答を確かめた。state用S3バケットの準備と画面のビルドを行い、Terraformで初回デプロイした。
- 動作。ログイン後にLoRAについての質問を送り、回答が表示された。モデルは計画に記録された Amazon Nova Lite（`us.amazon.nova-lite-v1:0`）。CloudWatchでは入力8、出力66トークンと、Lambdaの処理時間2,645.94 msを確認した。貼り付けたログの抜粋には時刻が含まれていなかった。
- 公開範囲。CloudFrontからログイン画面が配信される。教材の設定ではCognitoに登録したメールアドレスの利用者がサインインでき、画面からの自己登録は無効になっている。認証情報を付けないAPI呼び出しは、HTTP 401で拒否された。
- 構成。CloudFrontがS3の画面ファイルを配信し、Cognitoが利用者を認証する。API Gatewayが認証を確認してLambdaを呼び、LambdaがBedrockで回答を生成する。実行ログはCloudWatch Logsで確認した。Terraformのstateは別の非公開S3バケットに保存した。
- 月額試算。100人が1日10回、月20日使うと仮定し、月20,000回とした。短い質問1回の実測である入力8、出力66トークンを使い、[AWSによるNova Liteの単価例](https://aws.amazon.com/blogs/migration-and-modernization/migrate-your-ai-workloads-to-amazon-bedrock-with-aws-transform/)（100万入力トークンあたり0.06 USD、100万出力トークンあたり0.24 USD）から、`20000 × (8 × 0.06 + 66 × 0.24) ÷ 1000000 = 0.3264 USD/月` と見積もった。無料枠を引く前の推論のみの試算で、他サービス分は含まない。
- AIの利用と自分で確かめた範囲。AIに実行手順の整理、設定ファイルの作成コマンド、ログの読み方、試算と提出文の整理を補助してもらった。AWSへのログイン、計画の確認と適用、画面での質問、未認証時の401、Lambdaのログは自分で実行して確かめた。
- 気づき。画面を開けることと、認証を通ってAPIを使えることを分けて確認できた。費用は短い質問1回の実測に基づく仮定で、入力に会話履歴が入る用途では今回より多くのトークンを使うと考えた。

## 片付け

- 片付けの状況は済。
- `terraform plan -destroy -out=day7-destroy.tfplan` で36件の削除対象を確認し、保存した削除計画を適用した。最後の表示は `Apply complete! Resources: 0 added, 0 changed, 36 destroyed.`。
- `delete-state-bucket.sh` でTerraformのstate用S3バケットを削除した（バケット名は省略）。
