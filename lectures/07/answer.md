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
- STEP 4 の `cloudfront_distribution_id`："ECPF7B9ERIK0J"
- STEP 5 のログイン前の API の結果（`curl` の 1 行目）：`HTTP/2 401`
- STEP 5 の Lambda のログ（STEP 5 の手順 7 のコマンドで表示された行）：

```text
2026-12-14T04:11:20.054000+00:00 2026/12/14/[$LATEST]fd4923727f76423e827ee081eb4e7f04 Using model: us.amazon.nova-lite-v1:0
2026-12-14T04:11:21.053000+00:00 2026/12/14/[$LATEST]fd4923727f76423e827ee081eb4e7f04 Bedrock response: {"output": {"message": {"content": [{"text": "Terraformは、インフラストラクチャをコードとして管理するためのオープンソースツールです。設定ファイルを記述することで、自動的にクラウドサービスやネットワーク機器のインフラをプロビジョニングし、変更を適用することができます。初心者でもステップバイステップのガイドに従って、簡単にインフラの自動化を始められます。"}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 17, "outputTokens": 76, "totalTokens": 93, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-12-14T04:11:21.056000+00:00 2026/12/14/[$LATEST]fd4923727f76423e827ee081eb4e7f04 REPORT RequestId: cb08fd5c-f16b-43aa-8958-fcb20577d3b3     Duration: 2742.59 ms    Billed Duration: 3093 ms Memory Size: 128 MB     Max Memory Used: 90 MB  Init Duration: 350.10 ms

```

- 気づき・疑問：
     Terraformを用いることで、認証やAPI、LLMの呼び出しなど、複数のAWSサービスから構成されるシステムを一括して構築できることが分かった。また、planによって適用前にリソースの変更内容やアクセス権限を確認できる点は、安全性の確保において重要だと感じた。未認証のアクセスが拒否されることや、ログからトークン数、実行時間、メモリ使用量などを確認できることも実際に確かめられた。


## 宿題

<!-- 基礎・実装・発展1・発展2の順に進め、できたところまで書いて提出します。 -->

- どこまで進んだか：発展1
- やったこと：
      - 基礎：AWS上にデプロイしたチャットアプリの動作確認、リソース構成の把握、月額推論費用の試算を行った。
      - 実装：maxTokensを512から64に変更し、出力トークン数、処理時間、回答内容、推論費用への影響を比較した。その後、元の設定に切り戻した。
      - 発展1：LLMの接続先をBedrockからGemini APIに変更した。Secrets ManagerによるAPIキーの管理、IAM権限の設定、APIの入出力形式の変換を実装し、正常に動作することを確認した。その後、元のBedrock構成に切り戻した。
      - 発展2：未実施。

- 基礎の記録（動作・公開範囲・構成・月額試算。実装・発展1・発展2 は下の欄に書きます）：
     （1）動作
          チャットアプリから質問を送信し、正常に回答が生成されることを確認した。CloudWatch Logsから、以下の実行結果が得られた。

          使用モデル：us.amazon.nova-lite-v1:0
          入力トークン数：17
          出力トークン数：76
          合計トークン数：93
          Lambda実行時間：2742.59 ms
          Lambda課金対象時間：3093 ms
          最大メモリ使用量：90 MB（割当128 MB）
          初期化時間：350.10 ms

     （2）公開範囲
          画面は、URLを知っていればアクセス可能。一方、チャット機能を利用するにはCognitoによる認証が必要である。認証トークンを付与せずにAPIを呼び出したところ、HTTP 401が返され、未認証の利用者によるチャットAPIの利用が拒否されることを確認した。

     （3）構成
          terraform state list を実行し、36件のリソースと8件のデータソースを確認した。

| 役割 | AWSサービス | 主なTerraformリソース |
|---|---|---|
| 画面配信 | CloudFront | `aws_cloudfront_distribution.website` |
| 画面ファイルの保存 | S3 | `aws_s3_bucket.website` |
| 利用者の認証 | Cognito | `aws_cognito_user_pool.chatbot` |
| APIの入口 | API Gateway | `aws_api_gateway_rest_api.chatbot` |
| アプリケーション処理 | Lambda | `aws_lambda_function.chat` |
| 回答生成 | Bedrock | LambdaからAPIを呼び出す |
| ログ保存 | CloudWatch Logs | `aws_cloudwatch_log_group.chat_lambda` |
| 権限管理 | IAM | `aws_iam_role.chat_lambda` |

     （4）月額試算
          利用者100人が1日10回、月20日間利用すると仮定する。
          月間質問数 = 100 × 10 × 20 = 20,000回
          Amazon Nova Liteのオンデマンド推論単価について、AWS公式技術ブログに掲載された以下の値を参考にした。
          入力：0.00006 USD / 1,000トークン
          出力：0.00024 USD / 1,000トークン
          今回の実測値を使用すると、月額推論費用は以下のようになる。
          入力費用：20,000 × (17 / 1,000) × 0.00006 = 0.0204 USD
          出力費用：20,000 × (76 / 1,000) × 0.00024 = 0.3648 USD
          合計：0.3852 USD / 月

          今回の利用条件におけるBedrockの月額推論費用は約0.39 USDと試算される。ただし、単発の短い質問の実測値を用いているため、会話履歴の蓄積や回答の長文化によって実際の費用は増加する可能性がある。また、Lambda、API Gateway、S3などの利用料金は含めていない。


- AI ツールを使った箇所と、自分で確かめた範囲：
     ChatGPTを補助的に用いながら、作業手順の整理、Terraformの設定やログの解説、費用の試算、Gemini APIに接続するためのPythonコード・Terraformコードの作成、実験結果の整理、解答文の要素確認を行った。
     Codespaces上でのコードの変更、PythonとTerraformの構文チェック、planの差分確認、applyによるデプロイ、ブラウザ上での動作確認、CloudWatch Logsの取得、変更前後の実測値の確認、元の構成への切り戻しを自分で行った。

- 気づき・疑問：
     クラウドサービスを組み合わせることで、認証機能を備えたLLMアプリケーションを比較的少ない作業で構築できることが分かった。また、LLMの推論費用は質問回数だけでなく、入出力のトークン数にも大きく依存することを知った。
     Terraformを使用することで、インフラの構築だけでなく、変更内容の事前確認や元の構成への切り戻しも比較的容易に行えることが分かった。


### 実装 の記録

<!-- 実装まで進んだら書きます。 -->

- 変更したところと理由：
     `simplechat/lambda/index.py` の生成設定である `maxTokens` を512から64に変更した。最大出力トークン数を制限することで、回答内容、処理時間、推論費用にどのような影響が生じるかを確認することを目的とした。使用モデルやtemperatureなど、その他の設定は変更していない。

- plan の差分（最後の行と、変わるリソース）：
     `Plan: 0 to add, 1 to change, 0 to destroy.`

       `aws_lambda_function.chat` のインプレース更新のみが計画された。ソースコードの変更に伴い、`source_code_hash` が更新されることを確認した。
       リソースの新規作成、削除、置き換えはなく、既存の認証基盤やAPI、画面配信の構成を維持したまま再デプロイできた。

- 変更の前後の結果（同じ質問での違い）：

     以下の質問を用いて比較を行った。

       「Terraformの概要、主な特徴、メリット、デメリット、具体的な活用事例について、初心者向けにそれぞれ詳しく説明してください。」

       当初の測定では、会話履歴の影響と考えられる入力トークン数の差が生じたため、会話履歴をリセットして再測定した。通常時の結果には、設定を512に切り戻した後の測定値を使用した。

  | 比較項目 | 通常時（切り戻し後） | 出力制限時 |
  |---|---:|---:|
  | maxTokens | 512 | 64 |
  | temperature | 0.7 | 0.7 |
  | 入力トークン数 | 32 | 32 |
  | 出力トークン数 | 512 | 64 |
  | 合計トークン数 | 544 | 96 |
  | Lambda実行時間 | 4941.64 ms | 658.31 ms |
  | Lambda課金対象時間 | 5293 ms | 659 ms |
  | 最大メモリ使用量 | 90 MB | 90 MB |
  | stopReason | max_tokens | max_tokens |

       出力トークン数は87.5%減少し、Lambdaの実行時間も実測値では約86.7%短縮された。ただし、Lambdaの初期化状態が異なることや、LLMの生成にはランダム性があることから、実行時間の差のすべてがmaxTokensの変更によるものとは断定できない。

       また、通常時にはTerraformの概要や特徴、メリットなどについて説明が得られたが、出力制限時には概要の説明途中で回答が終了した。両方の測定でstopReasonがmax_tokensとなっており、最大出力トークン数に達したことで生成が終了したと分かる。

     - 推論費用への影響：
          基礎課題と同様に月間20,000回の質問を想定し、今回の実測値と同じ参考単価を用いて試算した。

  | 項目 | 通常時 | 出力制限時 |
  |---|---:|---:|
  | 月間入力トークン数 | 640,000 | 640,000 |
  | 月間出力トークン数 | 10,240,000 | 1,280,000 |
  | 月間入力費用 | 0.0384 USD | 0.0384 USD |
  | 月間出力費用 | 2.4576 USD | 0.3072 USD |
  | 月額推論費用 | 2.4960 USD | 0.3456 USD |

            今回の条件では、出力トークン数の制限によって月額推論費用を約86.2%削減できると試算された。


- 戻し方と、戻した結果：
     `git restore ../lambda/index.py` を実行し、maxTokensを512に戻した。その後、再度terraform planを実行し、Lambdaのみが更新対象であることを確認した。

       切り戻し時のplan：
     `Plan: 0 to add, 1 to change, 0 to destroy.`

       切り戻し時のapply：
     `Apply complete! Resources: 0 added, 1 changed, 0 destroyed.`

       source_code_hashが初回デプロイ時の値と一致することを確認した。また、切り戻し後に同じ質問を送信し、512トークンの回答が生成されたことから、設定が元に戻っていることを確認した。


### 発展1 の記録

<!-- 発展1 まで進んだら書きます。API キーは書きません。 -->

- 接続先と、使ったモデル：
     GoogleのGemini APIを接続先とし、`gemini-3.5-flash-lite` を使用した。Codespacesに設定済みのGEMINI_API_KEYを利用した。

- API の仕様（認証・リクエストとレスポンスの形）：
     Amazon BedrockとGemini APIでは、以下のような仕様の違いがあった。

  | 項目 | Bedrock（Nova Lite） | Gemini API |
  |---|---|---|
  | 呼び出し方法 | boto3のinvoke_model | HTTPSによるPOST |
  | 認証 | AWS IAM | x-goog-api-keyヘッダー |
  | 会話履歴 | messages | contents |
  | ユーザーの役割 | user | user |
  | AIの役割 | assistant | model |
  | メッセージ本文 | content | parts |
  | 生成設定 | inferenceConfig | generationConfig |
  | 最大出力トークン数 | maxTokens | maxOutputTokens |
  | 回答本文 | output.message.content[0].text | candidates[0].content.parts[0].text |
  | トークン使用量 | usage | usageMetadata |
  | 生成終了理由 | stopReason | finishReason |

     Pythonの標準ライブラリであるurllib.requestを使用してHTTPリクエストを送信するように変更した。

  フロントエンドとの通信仕様は維持し、Gemini APIへ送信する際にのみassistantをmodelに変換した。これにより、画面やAPI Gateway、Cognitoの構成を変更することなく、LLMの接続先を変更できた。

  生成設定については、実装課題の切り戻し後と同様に、最大出力トークン数512、temperature 0.7、topP 0.9とした。また、LambdaとAPI Gatewayの時間制限を考慮し、HTTP通信のタイムアウトを20秒に設定した。


- API キーの渡し方：
     Codespacesの環境変数に設定されているGEMINI_API_KEYを、AWS CLIを使用してAWS Secrets Managerに登録した。

     シークレット名：`simplechat/gemini-api-key`

     Terraformではdata "aws_secretsmanager_secret"を使用してシークレットを参照し、そのARNのみをLambdaの環境変数GEMINI_SECRET_ARNとして渡した。

     Lambdaの実行ロールには、対象のシークレット1件に限定したsecretsmanager:GetSecretValueの権限を追加した。

     Pythonコードでは、boto3を使用してSecrets ManagerからAPIキーを取得し、グローバル変数にキャッシュすることで、同一のLambda実行環境では繰り返し取得する必要がないようにした。

     APIキーをソースコードやTerraformの変数、Git、ログなどに直接記録しない構成とした。

- 観測した失敗と、その原因・修正の根拠：
     今回のGemini APIへの接続変更では、API認証エラー、接続エラー、レート制限、レスポンスの解析エラーなどは観測されなかった。
     実装前にcurlを使用してGemini APIへ直接リクエストを送信し、認証方法や入出力のJSON形式を確認した。そのうえでPythonコードを書き換えたことが、API仕様の不一致によるエラーを回避するうえで有効だったと考える。
     また、HTTPエラーや接続エラー、タイムアウト、回答本文が存在しない場合を想定した例外処理を実装した。

- 動作の結果（Lambda のログなど）：
     まず、Codespacesからcurlを使用してGemini APIの単体動作を確認した。

     質問：「桃太郎の話を3行で教えて」

  | 項目 | 結果 |
  |---|---|
  | 使用モデル | gemini-3.5-flash-lite |
  | 入力トークン数 | 9 |
  | 出力トークン数 | 37 |
  | 合計トークン数 | 46 |
  | finishReason | STOP |

  続いて、PythonコードとTerraform設定を変更し、構文チェックを行った後、再デプロイした。

  planの結果：`Plan: 1 to add, 1 to change, 0 to destroy.`

  追加・変更されたリソースは以下のとおりである。
  - aws_iam_role_policy.chat_lambda_gemini：追加
  - aws_lambda_function.chat：インプレース更新

  applyの結果：  `Apply complete! Resources: 1 added, 1 changed, 0 destroyed.`

  デプロイ後、チャット画面から以下の2つの質問を送信した。
  1. Terraformとは何ですか？初心者向けに3文程度で説明してください。
  2. 先ほど説明したツールの具体的な活用事例を1つ教えてください。
  CloudWatch Logsから取得した結果は以下のとおりである。

  | 項目 | 1回目 | 2回目 |
  |---|---:|---:|
  | 入力トークン数 | 17 | 134 |
  | 出力トークン数 | 100 | 122 |
  | 合計トークン数 | 117 | 256 |
  | Lambda実行時間 | 3241.11 ms | 877.08 ms |
  | Lambda課金対象時間 | 3515 ms | 878 ms |
  | 最大メモリ使用量 | 91 MB | 91 MB |
  | 初期化時間 | 273.53 ms | 記録なし |
  | finishReason | STOP | STOP |

  両方のリクエストで正常に回答が生成された。
  1回目のリクエストでは、以下のログが記録された。
  - Using model: gemini-3.5-flash-lite
  - Gemini API key loaded from Secrets Manager
  2回目ではAPIキーの取得を示すログが出力されなかったことから、同じLambda実行環境内でキャッシュされたAPIキーが再利用されたと考えられる。
  また、2回目の入力トークン数が増加していることから、会話履歴を含めたリクエストが送信されていると考えられる。
  LLMの接続先を変更する際には、単にモデル名を変更するだけではなく、認証方法や入出力の形式、エラー処理、APIキーの管理方法なども変更する必要があることが分かった。一方、これらの違いをLambda側で吸収することで、既存のフロントエンドや認証基盤を維持したまま、異なるLLMサービスを利用できることを確認した。

- 元に戻した結果（発展2 に進む場合。plan の最後の行と、ログの `Using model:`）：

     git restoreを使用してindex.pyとlambda.tfを復元し、terraform.tfvarsのmodel_idをus.amazon.nova-lite-v1:0に戻した。

  切り戻し時のplan：`Plan: 0 to add, 1 to change, 1 to destroy.`
  切り戻し時のapply：  `Apply complete! Resources: 0 added, 1 changed, 1 destroyed.`
  CloudWatch Logs：  `Using model: us.amazon.nova-lite-v1:0`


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
- `terraform destroy` の最後の行：`Apply complete! Resources: 0 added, 0 changed, 36 destroyed.`
- state 用のバケットの削除（`delete-state-bucket.sh` の最後の行。バケット名に含まれるアカウント ID は伏せます）：`バケット simplechat-tfstate-<ACCOUNT_ID>-us-east-1 を削除しました。`
