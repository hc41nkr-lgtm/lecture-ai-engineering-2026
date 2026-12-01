# 第7回 解答

## 演習

<!-- アカウント ID・メールアドレス・トークン・パスワード・画面の URL は書かないでください。`aws sts get-caller-identity` の `Arn` にはメールアドレスが含まれるので貼りません。plan は、problem.md の STEP 3 の手順 5 のコマンド（`terraform show -no-color day7.tfplan | sed ...`）の結果から貼ります。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 3 の plan の最後の行：　Plan: 36 to add, 0 to change, 0 to destroy.
- STEP 3 の plan のうち、`aws_lambda_function.chat` のブロック（`# aws_lambda_function.chat will be created` の行から、対応する `}` まで）： 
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

```text

```

- STEP 4 の apply の最後の行：Apply complete! Resources: 36 added, 0 changed, 0 destroyed.
- STEP 4 の `cloudfront_distribution_id`："E2LACKO5UQF6KF"
- STEP 5 のログイン前の API の結果（`curl` の 1 行目）： HTTP/2 401 
- STEP 5 の Lambda のログ（STEP 5 の手順 7 のコマンドで表示された行）：2026-11-30T15:00:10.412000+00:00 2026/11/30/[$LATEST]a894dad8b57d4f7c8d5c7e8541c4205c Using model: us.amazon.nova-lite-v1:0
2026-11-30T15:00:12.844000+00:00 2026/11/30/[$LATEST]a894dad8b57d4f7c8d5c7e8541c4205c Bedrock response: {"output": {"message": {"content": [{"text": "大阪の気候は、温暖湿潤気候に分類されます。以下は大阪の気候の特徴です：\n\n1. **四季の特徴**\n   - **春**: 桜の開花時期で、平均気温は10℃から20℃程度。暖かくなり始める時期です。\n   - **夏**: 梅雨（6月中旬から7月中旬）と、その後の暑い時期があります。平均気温は25℃から30℃程度。特に7月と8月は非常に暑く、湿度も高くなります。\n   - **秋**: 台風の時期と重なり、9月は比較的涼しく、平均気温は20℃前後です。10月以降は過ごしやすい気候になります。\n   - **冬**: 寒さは厳しくはありませんが、1月は平均気温が5℃から10℃程度。雪は年に数回程度降る程度で、積雪は少ないです。\n\n2. **年間降水量**: 大阪は年間を通して降水量が多く、特に梅雨と台風の時期に集中します。年間降水量は約1,400mmです。\n\n3. **気候の変動**: 大阪は都市部のため、ヒートアイランド現象の影響を受けることがあり、特に夏場は気温がさらに高くなることがあります。\n\n大阪の気候は比較的穏やかで過ごしやすいですが、季節ごとの天候の変化に注意が必要です。"}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 6, "outputTokens": 344, "totalTokens": 350, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-11-30T15:00:12.854000+00:00 2026/11/30/[$LATEST]a894dad8b57d4f7c8d5c7e8541c4205c REPORT RequestId: 32d67c44-87c9-4d37-b8fb-833967639fe2       Duration: 4242.22 ms    Billed Duration: 4548 ms  Memory Size: 128 MB      Max Memory Used: 90 MB  Init Duration: 305.22 ms

```text

```

- 気づき・疑問：URLがインターネット上に公開されても認証でAPIの利用を制限できることがわかったが、認証以外でできるセキュリティ対策は何があるかと思った。

## 宿題

<!-- 基礎・実装・発展1・発展2の順に進め、できたところまで書いて提出します。 -->

- どこまで進んだか：基礎
- やったこと：Terraformによる初回デプロイ、チャットボットの動作確認、公開範囲とAWSリソースの構成の確認、推論の月額料金の試算を行った。
- 基礎の記録（動作・公開範囲・構成・月額試算。実装・発展1・発展2 は下の欄に書きます）： 
　- 動作：2026年12月1日0時00分12秒（日本時間）に回答を確認した。使用モデルはus.amazon.nova-lite-v1:0、入力6トークン、出力344トークン、合計350トークンであった。Lambdaの実行時間は4242.22 msであった。
  - 公開範囲：画面のURLは誰でもアクセスできるが、APIの利用には認証が必要である。自由なサインアップはできず、事前に登録された利用者のみログインできる。未認証でAPIにアクセスするとHTTP/2 401が返り、回答生成はできない。
  - 構成：
    - CloudFront（aws_cloudfront_distribution.website）：画面の公開・配信
    - S3（aws_s3_bucket.website）：画面ファイルの保存
    - Cognito（aws_cognito_user_pool.chatbot）：利用者の認証
    - API Gateway（aws_api_gateway_rest_api.chatbot）：APIの受付
    - Lambda（aws_lambda_function.chat）：質問の処理とBedrockの呼び出し
    - Bedrock（us.amazon.nova-lite-v1:0）：回答の生成
    - IAM（aws_iam_role.chat_lambda）：Lambdaの実行権限
    - CloudWatch Logs（aws_cloudwatch_log_group.chat_lambda）：ログの記録
  - 月額試算：利用者100人が1日10回、月20日利用すると仮定し、月間質問数を20,000回とした。
    - 使用モデル：us.amazon.nova-lite-v1:0
    - 1回あたり入力6トークン、出力344トークン
    - 100万トークンあたりの単価：入力0.06ドル、出力0.24ドル
    - 20,000 × (6 × 0.06 + 344 × 0.24) ÷ 1,000,000 = 1.6584ドル/月
    - 1ドル160円と仮定すると約265円/月
- AI ツールを使った箇所と、自分で確かめた範囲：ChatGPTを用いて、AWSリソースの役割の整理、月額料金の試算を行った。自分でコマンドを実行し、チャットボットの動作、認証の有無によるAPIの利用制限、ログ、リソース一覧、使用モデル、料金単価を確認した。
- 気づき・疑問：AIの利用料金は質問回数だけでなく、入力・出力のトークン数によっても変わることがわかった。会話を長く続けた場合、どの程度料金が増加するのか疑問に思った。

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
- state 用のバケットの削除（`delete-state-bucket.sh` の最後の行。バケット名に含まれるアカウント ID は伏せます）：バケット simplechat-tfstate-<ACCOUNT_ID>-us-east-1 を削除しました。