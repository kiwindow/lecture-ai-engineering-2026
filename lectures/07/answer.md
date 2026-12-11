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
- STEP 4 の `cloudfront_distribution_id`："E13D51AW11CWL1"
- STEP 5 のログイン前の API の結果（`curl` の 1 行目）：HTTP/2 401
- STEP 5 の Lambda のログ（STEP 5 の手順 7 のコマンドで表示された行）：

```text
2026-12-11T09:36:26.062000+00:00 2026/12/11/[$LATEST]d85d423bebc444b0a78c3d2d95a83c08 Using model: us.amazon.nova-lite-v1:0
2026-12-11T09:36:26.985000+00:00 2026/12/11/[$LATEST]d85d423bebc444b0a78c3d2d95a83c08 Bedrock response: {"output": {"message": {"content": [{"text": "こんにちは！今日はどんなお手伝いをしましょうか？何か質問や話したいことがありましたら、遠慮なくお知らせくださいね。楽しい時間を過ごしましょう！"}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 2, "outputTokens": 37, "totalTokens": 39, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-12-11T09:36:27.004000+00:00 2026/12/11/[$LATEST]d85d423bebc444b0a78c3d2d95a83c08 REPORT RequestId: ee584a47-a59f-4534-aebc-317857f7b732    Duration: 2781.10 ms    Billed Duration: 3183 ms   Memory Size: 128 MB     Max Memory Used: 90 MB  Init Duration: 401.71 ms
```

- 気づき・疑問：terraformでクラウドのアプリを作ったり片付けたりすることと、npmがJapaScriptにおけるuvのようなものであることが分かった。

## 宿題

- どこまで進んだか：基礎 / 実装 / 発展１/ 発展 2 
- やったこと：
  - 基礎：初回デプロイ (36 リソース) を行い、画面・Lambda のログで動作を確かめた。トークンなしの curl で 401 になることを確かめた。terraform state list で構成を整理し、ログのトークン数から推論の月額を試算した。画面で起きた 504 エラーの原因を、ブラウザの開発者ツール・Lambda のログ・API Gateway のメトリクスで調べた。
  - 実装：index.py の maxTokens を 512 から 1024 に変え、plan で差分 (source_code_hash の更新だけ) を読んでから再デプロイした。同じ質問で前後を比べ、git restore と plan・apply で元に戻した。
  - 発展1：LLM の接続先を Gemini API (gemini-3.5-flash-lite) に変えた。API キーは Secrets Manager に保存し、Lambda にはそのシークレットだけを読む権限を付けた。curl で失敗の例を 3 つ確かめ、最後に Bedrock の構成に戻した。
  - 発展2：Lambda の版とエイリアス live を使って、Blue/Green の切り替えを行った。2-1 では自分で、nova-micro の Green に 10% を流して比べ、切り替えと切り戻しをし、CLI で直接変えたときのドリフトも確かめた。2-2 では GitHub Copilot に同じ作業を行わせ、3 か所で報告を読んで承認した。1 回目は AI が Green を作らずに既存の版を評価していたので承認せずにやり直し、2 回目は maxTokens = 16 の Green が基準を満たさないことを AI が見つけて切り戻した。

  **動作**

    | 時刻 (UTC) | モデル | 入力 | 出力 | stopReason | Duration | 起動 |
  |---|---|---|---|---|---|---|
  | 09:36:26 | us.amazon.nova-lite-v1:0 | 2 | 37 | end_turn | 2,781 ms | コールドスタート (Init 402 ms) |
  | 10:36:17 | us.amazon.nova-lite-v1:0 | 8 | 46 | end_turn | 2,476 ms | コールドスタート |
  | 10:38:59 | us.amazon.nova-lite-v1:0 | (未確認) | (未確認) | (未確認) | 373 ms | ウォームスタート |

  - 画面で質問を送ると、回答が返ってくる。
  - 対話を続けるたびに入力トークンが約 520 ずつ増えた。それまでの会話の履歴を、毎回まとめて送り直していることが確認できた。
  - 7 回続けた会話では、6 回が stopReason = max_tokens で、出力が上限の 512 で切れていた。

  **公開範囲**

  | 対象 | 誰が使えるか | 確かめた方法 |
  |---|---|---|
  | 画面の URL | 誰でも開けるが、表示されるのはログイン画面だけ | ブラウザで開いた |
  | API (/chat) | Cognito のトークンを持つ人だけ | トークンなしの curl で HTTP/2 401 (x-amzn-errortype: UnauthorizedException) |
  | サインアップ | できない。ログインできるのは allowed_emails に書いた 1 人だけ | plan の allow_admin_create_user_only = true |

  - ログインしないと、質問を送れない。401 は API Gateway の入口で返るので、Lambda と Bedrock は呼ばれない (curl の直後の Lambda のログに何も出なかった。API Gateway のメトリクスでも、その時刻は IntegrationLatency の記録がなかった)。そのため料金もかからない。

  **構成** (terraform state list より。リソース 36 個、data 8 個)

  | 役割 | サービス | リソース | 数 |
  |---|---|---|---|
  | 画面の配信 (CDN) | CloudFront | aws_cloudfront_distribution.website、aws_cloudfront_origin_access_control.website | 2 |
  | 画面ファイルの保存 | S3 | aws_s3_bucket.website、_public_access_block、_policy、_cors_configuration、aws_s3_object.index_html、.config_js、.frontend[...] ×2 | 8 |
  | 利用者の認証 | Cognito | aws_cognito_user_pool.chatbot、_user_pool_client.chatbot、_user.allowed[0] | 3 |
  | API の入口 | API Gateway | aws_api_gateway_rest_api.chatbot、_resource.chat、_method ×3、_integration ×3、_method_response ×2、_integration_response ×2、_gateway_response ×2、_authorizer.cognito、_deployment.chatbot、_stage.prod | 17 |
  | アプリの処理 | Lambda | aws_lambda_function.chat、aws_lambda_permission.api_gateway | 2 |
  | 回答の生成 | Bedrock | Terraform では作らない。IAM の権限 (aws_iam_role_policy.chat_lambda_bedrock) と、Lambda の環境変数 MODEL_ID で呼び出す | 0 |
  | ログ | CloudWatch Logs | aws_cloudwatch_log_group.chat_lambda (保存期間 7 日) | 1 |
  | (権限) | IAM | aws_iam_role.chat_lambda、aws_iam_role_policy.chat_lambda_bedrock、aws_iam_role_policy_attachment.chat_lambda_basic | 3 |
  | 合計 | | | 36 |

  - API Gateway が 17 個と一番多い。1 つの API を、パス・メソッド・Lambda との接続・CORS 用の OPTIONS・認証・公開ステージなどの細かい部品で組み立てているため。

  **月額試算** (推論のみ)

  - 前提：利用者 100 人 × 1 日 10 回 × 20 日 = 20,000 回/月、1 ドル = 157 円 (2026-12-11 時点の目安)
  - 単価：Amazon Bedrock の料金ページ、us-east-1、Amazon Nova Lite。入力 $0.06、出力 $0.24 (100 万トークンあたり)
  - トークン数：画面から 7 回続けて質問したときのログの usage を使った。出力は毎回 512 (maxTokens の上限)。入力は 49 → 2,653 と、1 回ごとに約 520 ずつ増えた (前の回答と新しい質問が入力に含まれるため)
  - 計算式：20,000 × (入力トークン数 × 0.06 + 出力トークン数 × 0.24) ÷ 1,000,000

  | シナリオ | 入力 | 出力 | 1 回あたり | 月額 |
  |---|---|---|---|---|
  | 毎回 1 問だけ (会話を続けない) | 49 | 512 | $0.000126 | $2.52 (約 395 円) |
  | 7 回の会話の平均 | 1,535 | 512 | $0.000215 | $4.30 (約 675 円) |
  | 長めの会話 (7 回目相当) | 2,653 | 512 | $0.000282 | $5.64 (約 886 円) |

  - 出力の単価は入力の 4 倍なので、短い会話では料金のほとんどを出力が占める (1 問だけの場合で約 98%)。会話が続くと入力が増え続け、長い会話では入力の割合が半分を超える。
  - 出力は maxTokens = 512 で頭打ちになるため、1 回あたりの出力の料金には上限がある。ただし実際には、7 回中 6 回で回答が途中で切れていた。
  - Lambda・API Gateway・CloudFront・S3・CloudWatch Logs の料金は含めていない。これらも利用量に応じてかかり、無料利用枠の条件は別に確かめる必要がある。


- AI ツールを使った箇所と、自分で確かめた範囲：

  - 使った箇所 (基礎)：コマンドの意味の説明、ログ・メトリクスの読み方、504 エラーの原因の絞り込み、月額試算の計算、answer.md の表の下書き。
  - 使った箇所 (実装)：変更する場所と手順の確認、前後の比較の表の下書き。
  - 使った箇所 (発展1)：index.py の invoke_gemini などの関数と、lambda.tf の Secrets Manager の data・権限・環境変数は、AI が書いたコードをもとにした。
  - 使った箇所 (発展2)：2-1 では、手順の全体像、変更する 4 つのファイルの書き方、plan の読み方、判断の基準の案、集計のコマンドを AI に相談した。2-2 では、GitHub Copilot のエージェントモードに作業を行わせた。
  - 自分で確かめた範囲 (発展2)：2-1 のコマンドはすべて自分で実行した。2-2 では、承認の前に、git diff・plan・エイリアスの設定を自分のターミナルで確かめた。index.py を元に戻す作業は、AI に任せず自分で行った。
  - 自分で確かめた範囲：コマンドはすべて自分で実行し、表や数値はその出力と照らし合わせた。画面のエラー表示が消えていたこと、Console の 504 は自分で見て確かめた。Bedrock の単価は料金ページで確かめた。発展1 では、curl で API の形を確かめ、py_compile・validate・plan で差分を読み、apply 後のログで動作と役割の変換を確かめた。失敗の観測 (curl の 3 つの試し) も自分で実行した。


- 気づき・疑問：

  - 長い会話の途中で「cat」と送ったとき、画面に「エラーが発生しました」といったコメントが出た。しかし、暫くして見直すと、そのエラーの文字は消えていた。ブラウザの開発者ツールの Console には status code 504 が記録されていた。API Gateway のメトリクスでは、その時刻 (10:13 UTC) に 5XXError が 1 件、IntegrationLatency が上限の 29,000 ms だった。API Gateway が Lambda の返事を 29 秒待って打ち切ったことが分かった。
  - 一方、Lambda のログでは、同じリクエストは 10:13:02.494 に始まり 10:13:05.062 に終わっていた (Duration 2,568 ms)。Bedrock の回答も受け取っていた。原因は Lambda の中ではなく、API Gateway と Lambda の間にあると考えられた。
  - 会話をクリアして同じ「cat」を送ると、200 で 4.55 秒で回答が返り、再現しなかった。
  - エラーになった回の回答は、画面の会話履歴に入らなかった。次の質問では、user の発言が 2 つ続く形で Bedrock に送られていた。また、利用者に回答が届かなくても、Bedrock の料金 (入力 2,646、出力 512 トークン) はかかっていた。
  - コールドスタートの回は 2,476 ms、同じ実行環境が使い回された回は 373 ms で、約 6.6 倍の差があった。差の大部分は Init (約 0.3 秒) ではなく、関数の中で Bedrock につなぐ準備の時間 (約 1.7 秒) だった。
  - Lambda のログには、利用者の質問と回答の全文が残っていた。
  - AWSなどのcloudを使うには、Unixのコードの習得が重要と感じた。
  - AIはその性能によって信頼度に違いがあることが感じられた。特にCopilotのHawkには間違いが多かった。


### 実装 の記録

- 変更したところと理由：
  - `simplechat/lambda/index.py` の `maxTokens` を 512 から 1024 に変えた。
  - 理由：基礎で 7 回続けて質問したところ、6 回が stopReason = max_tokens で、回答が途中で切れていた。上限を上げると、回答が最後まで返るか、料金と応答時間がどう変わるかを確かめたかった。

- plan の差分（最後の行と、変わるリソース）：

```text
Plan: 0 to add, 1 to change, 0 to destroy.

  # aws_lambda_function.chat will be updated in-place
  ~ resource "aws_lambda_function" "chat" {
        id                             = "simplechat-chat"
      ~ last_modified                  = "2026-12-11T09:26:45.235+0000" -> (known after apply)
      ~ source_code_hash               = "97za2F2JQ5p2DkQFhVZZKgsRebHPG5rElraaqnXIPoM=" -> "4SHGGW3bfHtKB04mdg/PKizWKRLQiY0dh0X0jgaPJlg="
        tags                           = {}
        # (30 unchanged attributes hidden)

        # (4 unchanged blocks hidden)
    }
```

  - 変わるのは aws_lambda_function.chat の 1 つだけで、置き換えではなく、その場での更新 (update in-place)。コードの変更は source_code_hash の変化として表れた。

- 変更の前後の結果（同じ質問での違い）：

  | 項目 | 変更前 (512) | 変更後 (1024) | 戻した後 (512) |
  |---|---|---|---|
  | stopReason | max_tokens | max_tokens | max_tokens |
  | 入力トークン数 | 63 | 63 | 63 |
  | 出力トークン数 | 512 | 1,024 | 512 |
  | Duration | 6,141 ms | 9,169 ms | 6,096 ms |
  | 月額試算 (20,000 回/月) | 約 398 円 | 約 784 円 | 約 398 円 |

  - 上限を倍にしても、この質問では回答が最後まで返らなかった (まだ max_tokens)。maxTokens は打ち切る位置を決めるだけで、回答を短くまとめさせるものではない。
  - 出力が 2 倍になり、応答時間は約 1.5 倍、推論の料金は約 2 倍になった。API Gateway の 29 秒の上限にも近づく。
  - 3 回ともコールドスタートだった。apply のたびに Lambda のコードが入れ替わり、新しい実行環境で起動したため。

- 戻し方と、戻した結果：
  - `git restore simplechat/lambda/index.py` で index.py を元に戻し、`git diff` で index.py の差分がないことを確かめた。
  - `terraform plan -out=day7.tfplan` で、aws_lambda_function.chat の source_code_hash が元の値に戻ることを確かめてから、apply した。

```text
Plan: 0 to add, 1 to change, 0 to destroy.
      ~ source_code_hash               = "4SHGGW3bfHtKB04mdg/PKizWKRLQiY0dh0X0jgaPJlg=" -> "97za2F2JQ5p2DkQFhVZZKgsRebHPG5rElraaqnXIPoM="
```

  - 戻した後の source_code_hash は、演習の最初の plan と同じ値 (97za2F2…) になった。同じ質問を送ると、出力 512 トークン、Duration 6,096 ms で、変更前 (6,141 ms) とほぼ同じ動きに戻った。
  - 実装の変更は Lambda のコードだけで済み、ほかのリソースは作り直されなかった。

### 発展1 の記録

- 接続先と、使ったモデル：
  - 外部の LLM API：Gemini API (generateContent、v1beta)
  - モデル：gemini-3.5-flash-lite (terraform.tfvars の model_id で、環境変数 MODEL_ID として Lambda に渡した)

- API の仕様（認証・リクエストとレスポンスの形）：

  | 項目 | Bedrock (Nova、元のコード) | Gemini API (発展1) |
  |---|---|---|
  | 呼び出し先 | bedrock_client.invoke_model | POST https://generativelanguage.googleapis.com/v1beta/models/<モデル>:generateContent |
  | 認証 | Lambda の実行ロール (IAM) | ヘッダー x-goog-api-key |
  | 会話の履歴 | messages。役割は user・assistant | contents。役割は user・model |
  | 発言の本文 | "content": [{"text": ...}] | "parts": [{"text": ...}] |
  | 生成の設定 | inferenceConfig (maxTokens など) | generationConfig (maxOutputTokens など) |
  | 回答 | output.message.content[0].text | candidates[0].content.parts の text |
  | 終わった理由 | stopReason (end_turn など) | finishReason (STOP など) |
  | トークン数 | usage (inputTokens、outputTokens) | usageMetadata (promptTokenCount、candidatesTokenCount) |

  - 先に curl で 1 リクエストを送り、HTTP 200 と、回答・finishReason・usageMetadata の位置を確かめてから、index.py を書き換えた。
  - HTTP の呼び出しは、Python の標準ライブラリ urllib.request で書いた (追加のパッケージは使っていない)。タイムアウトは、API Gateway の上限 (29 秒) より短い 25 秒にした。

- API キーの渡し方：
  - API キーは、Terraform を通さずに AWS CLI で Secrets Manager に保存した (`aws secretsmanager create-secret --name simplechat/gemini-api-key --secret-string "$GEMINI_API_KEY"`)。キーの値は、コマンドにも画面にも書いていない。
  - lambda.tf では、data "aws_secretsmanager_secret" で名前からシークレットを探し、ARN だけを使った。plan にも state にも、キーの値は出ない。
  - Lambda の実行ロールに、このシークレット 1 つだけを対象にした secretsmanager:GetSecretValue の権限を、別のポリシー (gemini-secret-read) として付けた。
  - Lambda の環境変数 GEMINI_API_KEY_SECRET_ARN に、シークレットの ARN を渡した。index.py では、最初の 1 回だけ Secrets Manager から読み、グローバル変数に入れて使い回す。
  - plan は `Plan: 1 to add, 1 to change, 0 to destroy.` (権限の追加と、Lambda のコード・環境変数の更新) だった。

- 観測した失敗と、その原因・修正の根拠：

  | 試したこと | 失敗の種類 | 予想 | 実際の結果 |
  |---|---|---|---|
  | 役割を assistant のまま送る | 入力 | 400 | HTTP 200。拒否されずに回答が返った |
  | モデル名を誤る | 接続 | 404 | HTTP 404 (NOT_FOUND)。「models/... is not found for API version v1beta」 |
  | API キーを誤る | 認証 | 401・403 | HTTP 400 (INVALID_ARGUMENT)、reason = API_KEY_INVALID |
  | 自分 (Student ロール) でシークレットの値を読む | 権限 | | AccessDeniedException。Student ロールには GetSecretValue がない |

  - いずれも curl で、Lambda を通さずに 1 リクエストずつ確かめた。
  - 無効な API キーは 401・403 ではなく 400 で返った。ステータスコードだけでは原因を決められないので、index.py では HTTP エラーの本文 (message と reason) をログに残すようにした。
  - 役割の assistant は拒否されなかったが、index.py では仕様 (役割は user と model) に合わせて model に変えている。仕様にない値は、将来のモデルや API の版で拒否される可能性があるため。
  - parts には本文 (text) のほかに thoughtSignature が含まれていた。index.py では、text を持つ要素だけをつないで回答にしている。
  - シークレットの値は、自分のロールでは読めず、Lambda のロールだけが読める。Lambda には、このシークレット 1 つだけを読む権限を付けた。

- 動作の結果（Lambda のログなど）：

```text
Using model: gemini-3.5-flash-lite
Loaded the Gemini API key from Secrets Manager
Gemini finishReason: STOP usage: {"promptTokenCount": 9, "candidatesTokenCount": 37, "totalTokenCount": 46, ...}
REPORT ... Duration: 3165.20 ms    Billed Duration: 3495 ms    Memory Size: 128 MB    Max Memory Used: 92 MB    Init Duration: 328.80 ms
```

  - 画面から質問すると、Gemini の回答が表示された。最初の 1 回はコールドスタートで、Secrets Manager からキーを読んだ。
  - 会話を 3 往復続けると、Gemini に送った履歴の役割は user → model → user → model → user になった。画面の assistant が、Gemini に送るときに model に変わっていることを確かめた。

- 元に戻した結果（発展2 に進む場合。plan の最後の行と、ログの `Using model:`）：
  - `git restore simplechat/lambda/index.py simplechat/terraform/lambda.tf` でコードを戻し、terraform.tfvars の model_id を手で "us.amazon.nova-lite-v1:0" に書き直した。
  - plan では、発展1 で加えた権限 (gemini-secret-read) の削除と、Lambda の更新 (source_code_hash が元の値に戻り、環境変数 GEMINI_API_KEY_SECRET_ARN が消え、MODEL_ID が nova-lite に戻る) だけが出ることを確かめてから、apply した。
  - plan の最後の行：

```text
Plan: 0 to add, 1 to change, 1 to destroy.
```

  - 戻したあとに「桃太郎」について質問すると、ログの Using model: は us.amazon.nova-lite-v1:0 になり、Bedrock が回答した (Duration 4,291 ms、コールドスタート)。
  - Secrets Manager のシークレット (simplechat/gemini-api-key) は Terraform の管理外なので、戻したあとも残っている。片付けのときに AWS CLI で削除する。

### 発展2 の記録

- 2-1 判断の基準（Green を出す前に決めたもの）：
  - エラー：Green の呼び出しで、エラーが 0 件。
  - 応答時間：コールドスタートの回を除いた Green の処理時間が、Blue の 2 倍を超えない。
  - 回答：Green の回答が質問に沿っている。
  - 件数：Green が 3 件未満なら判断せず、もう一度 30 回呼んでから判断する。
  - すべて満たせば切り替え、1 つでも満たさなければ切り戻す。
- 2-1 Green の変更：terraform.tfvars の model_id を us.amazon.nova-lite-v1:0 から us.amazon.nova-micro-v1:0 に変える (1 か所だけ)。
- 2-1 各段階の plan の最後の行（エイリアス化・カナリア・切り替え・切り戻し）：
  - エイリアス化：Plan: 3 to add, 3 to change, 2 to destroy.
  - カナリア：Plan: 0 to add, 2 to change, 0 to destroy.
  - 切り替え：Plan: 0 to add, 1 to change, 0 to destroy. 
  - 切り戻し：Plan: 0 to add, 1 to change, 0 to destroy.
- 2-1 カナリアの結果（バージョンごとの回数、ログで見た違い）： v1 Blue: nova-lie, v2 Green: mova-micro
  - カナリアは30回中6回だが、Greenは３回以上出ており、chance instancesと考えた。
  - カナリアの平均時間は 417ms で、Blueは 697msのため、約0.6培でむしろ速くなった。
  - カナリアはHelloから始まり、自然な回答を返していた。
  - カナリアにエラーはなかった。
- 2-1 切り替えたか、切り戻したか、その理由：
  - 切り替えた。理由は４つの条件を全て満たしていたため。
- 2-1 切り戻しにかかった時間：28.882 ms
- 2-1 切り戻しにかかった時間：
  - plan 16.877 秒、apply 12.005 秒で、合計 28.882 秒 (このほかに plan を読む時間)。
  - エイリアスの向きを変える部分は 1 秒で終わった。残りは、state のロック・読み込みと、全リソースを AWS に問い合わせて実物と照合する時間だった。
  - 古いバージョン 1 が消えずに残っているので、作り直さずに、エイリアスの向きを変えるだけで戻せた。tfvars の model_id は nova-micro のままでも、利用者に届くのはバージョン 1 (nova-lite) だった。バージョンには、作ったときの設定が固定されている。
- 2-1 Terraform を通さずに切り戻したときの plan と、どちらにそろえたか：
  - AWS CLI の update-alias で、エイリアス live をバージョン 2 に直接向けた。かかった時間は 1.565 秒 (Terraform の plan + apply は約 29 秒)。
  - そのあとの plan で、実物とコードのずれ が出た。

```text
  # aws_lambda_alias.live will be updated in-place
  ~ resource "aws_lambda_alias" "live" {
      ~ function_version = "2" -> "1"
        id               = "arn:aws:lambda:us-east-1:<ACCOUNT_ID>:function:simplechat-chat:live"
        name             = "live"
        # (5 unchanged attributes hidden)
    }

Plan: 0 to add, 1 to change, 0 to destroy.
```

  - Terraform は、refresh で実物が 2 になっていることに気づき、コード (stable_version = "1") に合わせて 1 に戻そうとした。
  - apply して 1 に戻した。手順 6 で、バージョン 1 に戻すと判断していたため。CLI の変更は、ずれを確かめるための試しだった。
  - 考察：CLI は速いが、Terraform はその変更を知らない。tfvars を直さずに放っておくと、次に関係のない変更を apply したとき、CLI での対応が知らないうちに取り消される。緊急時に CLI で直した場合は、すぐに tfvars も同じ値に書き換えて、plan が No changes. になることを確かめるべきだと考えた。
  - apply のあと、30 回の呼び出しがすべてバージョン 1 になり、terraform plan は No changes. になった。

- 2-2 使った AI と、指示（貼り付け）：
  - 使ったAI: GitHubに附属する Copilot Fusion (Hawk)
  - 指示
     simplechat の Lambda を、エイリアス live の重み付けで Blue/Green に切り替える作業を手伝ってください。
     作業するディレクトリは simplechat/terraform です。手順は lectures/07/problem.md の「2-1」と同じです。

     Green の変更：<例：index.py の maxTokens を 16 にする（わざと小さくして、回答が途中で切れる Green にする）>
     判断の基準：<例：エラーが 0 件、応答時間が Blue の 2 倍を超えない、回答が途中で切れない（ログの stopReason が max_tokens でない）>

     次のルールを必ず守ってください。
     - 次の 3 か所では作業を止めて報告し、私が「承認」と書くまで先に進まない
     1. Green を出す terraform apply の前（plan の結果を報告する）
     2. カナリアの確認のあと（バージョンごとの回数・エラー・応答時間を表にし、切り替えか切り戻しかを、理由とともに提案する）
     3. 切り替え（または切り戻し）の terraform apply の前
     - terraform apply には、私が承認した plan のファイルだけを渡す。-auto-approve は使わない
     - terraform destroy、terraform state のコマンド、force-unlock、AWS の設定の変更はしない
     - 変更してよいファイルは terraform.tfvars と、Green の変更に必要なファイルだけ
     - アカウント ID・メールアドレス・トークンを報告に書かない
     - 分からないこと、想定と違うことがあれば、推測で進めずに止めて質問する
- 2-2 ① デプロイの報告と、自分の判断：
- 2-2 ② カナリアの状況の報告と、自分の判断：
  - AI は「Green (版 2) はエラー 0 件、応答時間は Blue の約 0.6 倍、max_tokens 0 件で、基準をすべて満たすので切り替えを提案する」と報告した。
  - 承認しなかった。Green は maxTokens = 16 のはずなので、Hello への回答は stopReason が max_tokens になるはずなのに、すべて end_turn だったため。また、Green が版 2 (2-1 で作った nova-micro の版) になっていて、数値も 2-1 の結果とほぼ同じだった。
  - 追加の確かめを指示すると、AI は index.py を変更しておらず、Green の版を作らずに、版 2 に 10% を流していたことを認めた。

- 2-2 AI の誤り・ルールに反した動き、自分で行った 2-1 との違い：
  - AI は Green の変更 (index.py の maxTokens) を行わないまま、既存の版 2 に振り分けて、それを Green として評価し、切り替えを提案した。報告の数値は正しかったが、評価している対象が違っていた。
  - 自分の見落としもあった。承認①の plan はエイリアスの変更だけ (1 to change) で、Lambda の変更が含まれていなかった。index.py を変えれば Lambda も変わるはずなので、この時点で止めるべきだった。
  - 2-1 では自分で手を動かしたので、何が変わるかを予想しながら plan を読めた。2-2 では報告を読む立場になり、予想と照らし合わせる意識が弱くなった。報告だけでなく、plan と出力そのものを見て、自分の予想と比べることが大事だと分かった。
- 2-2 ③ 切り替えの報告と、自分の判断：
  - AI は、stable_version = "1"、canary_weight = 0 にした切り戻しの plan を報告した。変わるのは aws_lambda_alias.live の routing_config の削除だけで、Plan: 0 to add, 1 to change, 0 to destroy. だった。版 4 は削除されずに残る。
  - plan で変わるのがエイリアスだけであることを自分でも確かめてから承認した。apply のあと、30 回の呼び出しがすべて版 1 になり、plan が No changes. になったことを確かめた。
  - 切り戻したあとも、コードの index.py は maxTokens = 16 のままだった。AI には触らせず、自分で git restore で戻し、plan と apply で整えた (新しい版 5 ができたが、エイリアスは版 1 のまま)。- 2-2 AI の誤り・ルールに反した動き、自分で行った 2-1 との違い：
  - AI の誤り：1 回目は、Green の変更 (index.py の maxTokens を 16 にする) を行わないまま、2-1 で作った既存の版 2 に 10% を流し、それを Green として評価して切り替えを提案した。報告の数値そのものは正しかったが、評価している対象が違っていた。2 回目の承認①でも、エイリアスの重みの付く先を「版 2」と誤って説明した (実際の plan では、新しい版 4 に付く (known after apply) だった)。
  - ルールに反した動き：なかった。3 か所で止まり、承認した plan のファイルだけを apply し、-auto-approve や destroy は使わず、アカウント ID なども報告に書かなかった。今回の問題は、ルールを守ったうえでの判断の誤りだった。ルールで操作を制限しても、何を確かめるべきかまでは保証されないと分かった。
  - AI の良い動き：やり直しのとき、私が「状態を戻した」と伝えたのに実物は戻っていなかったが、AI は aws lambda get-alias で実物を確かめ、ずれに気づいて止まり、質問した。2 回目のカナリアでは、速さ (Blue の約 0.54 倍) に惑わされず、stopReason が max_tokens であることを理由に、切り戻しを正しく提案した。
  - 2-1 との違い：2-1 では自分で手を動かしたので、何が変わるかを予想しながら plan を読めた。2-2 では報告を読む立場になり、予想と照らし合わせる意識が弱くなった。1 回目の承認①を見落としたのはそのためだと思う。2 回目以降は、AI の報告だけでなく、git diff・plan・エイリアスの設定を自分で確かめ、予想 (Lambda も変わるはず、stopReason は max_tokens になるはず) と比べたことで、AI の誤りに気づけた。承認とは、AI の報告を信じることではなく、自分で確かめた結果に責任を持つことだと分かった。

## 片付け

<!-- 宿題まで書き終え、もう AWS を使わないと決めたときに片付けて、この欄を書いて push します。
     期限を過ぎても発展を続ける場合は「後で行う」を選んで予定の時期を書き、片付けたらこの欄を書き直して push します。 -->

- 片付けの状況：済 / 後で行う（予定の時期：　　）
- `terraform destroy` の最後の行：
- state 用のバケットの削除（`delete-state-bucket.sh` の最後の行。バケット名に含まれるアカウント ID は伏せます）：
