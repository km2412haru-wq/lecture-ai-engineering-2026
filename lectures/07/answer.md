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
- STEP 4 の `cloudfront_distribution_id`：`E6ZRBALDVL34W`
- STEP 5 のログイン前の API の結果（`curl` の 1 行目）：`HTTP/2 401`
- STEP 5 の Lambda のログ（STEP 5 の手順 7 のコマンドで表示された行）：

```text
2026-12-05T05:55:28.376000+00:00 Using model: us.amazon.nova-lite-v1:0
2026-12-05T05:55:30.432000+00:00 This account cannot use Bedrock yet: ThrottlingException
2026-12-05T05:55:30.432000+00:00 Switching to the shared Bedrock role (temporary, for lecture 7): arn:aws:iam::<ACCOUNT_ID>:role/simplechat-shared-bedrock
2026-12-05T05:55:31.618000+00:00 Bedrock response: {"output": {"message": {"content": [{"text": "こんにちは！今日はどんなことをお手伝いできるでしょうか？質問があれば、遠慮なく聞いてくださいね。"}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 2, "outputTokens": 26, "totalTokens": 28, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-12-05T05:55:31.635000+00:00 REPORT RequestId: 3a4a48fd-ad7a-4f3f-af7b-1cba46e44f1d Duration: 4951.01 ms Billed Duration: 5265 ms Memory Size: 128 MB Max Memory Used: 92 MB Init Duration: 313.84 ms
```

- 気づき・疑問：
・招待メールが届かなかったため、AWS CLI で仮パスワードを設定してログインした。
・`.terraform.lock.hcl` に不要な文字が入ってエラーになったため、`git restore` で戻した。

## 宿題

<!-- 基礎・実装・発展1・発展2の順に進め、できたところまで書いて提出します。 -->

- どこまで進んだか：基礎 / 実装 / 発展1 / 発展2
- やったこと：動作確認・公開情報・構成・月額資産の4つを確認した。
- 基礎の記録（動作・公開範囲・構成・月額試算。実装・発展1・発展2 は下の欄に書きます）：
・動作（2026-12-05 14:55 JST のログ）
- モデル：us.amazon.nova-lite-v1:0（共有の Bedrock ロール経由）
- トークン数：入力 2、出力 26、合計 28
- 実行時間：4951.01 ms（初期化 313.84 ms）

・公開範囲
- 画面の URL：URL を知っていれば誰でもログイン画面を開ける。チャットを使えるのはログインした利用者だけ。
- API：Cognito でログインした利用者だけが使える。ログインなしの呼び出しは 401。
- サインアップ：利用者は自分で登録できない（AllowAdminCreateUserOnly = true）。

・構成
- 画面の配信：aws_cloudfront_distribution.website
- 画面ファイルの保存：aws_s3_bucket.website、aws_s3_object.*
- 利用者の認証：aws_cognito_user_pool.chatbot、aws_cognito_user_pool_client.chatbot
- API の入口：aws_api_gateway_rest_api.chatbot、aws_api_gateway_authorizer.cognito
- アプリの処理：aws_lambda_function.chat
- 回答の生成：Amazon Bedrock（権限は aws_iam_role_policy.chat_lambda_bedrock、モデルは Lambda の MODEL_ID）
- ログ：aws_cloudwatch_log_group.chat_lambda

・月額試算
1. 1か月の質問数：100人 × 1日10回 × 20日 = 20,000回
2. 1回あたりのトークン数（STEP 5 の usage）：入力 2、出力 26。会話が続く場合の仮定：入力 500、出力 300
3. モデルと単価：us.amazon.nova-lite-v1:0。1トークンあたり入力 $0.00000006、出力 $0.00000024（100万トークンあたり $0.06 と $0.24。料金計算サイトの値）
4. 推論の月額 = 質問数 ×（入力トークン数 × 入力単価 ＋ 出力トークン数 × 出力単価）
   - 実測：20,000 ×（2 × 0.00000006 + 26 × 0.00000024）= 約 $0.13
   - 仮定：20,000 ×（500 × 0.00000006 + 300 × 0.00000024）= 約 $2.04

- AI ツールを使った箇所と、自分で確かめた範囲：
AI にコマンドの説明、記録の下書き、試算の計算を手伝ってもらった。コマンドの実行と出力の確認は自分で行った。

- 気づき・疑問：
- 気づき・疑問：普段 AWS コンソールを使っている立場では、画面で確認しながら操作できるコンソールは分かりやすいと感じた。一方、コマンドにあまり抵抗がなく、操作に慣れた人にとっては、構成をコードで管理する IaC のほうが再現性を担保しやすいと感じた。

### 実装 の記録

<!-- 実装まで進んだら書きます。 -->

- 変更したところと理由：
terraform.tfvars の model_id を nova-lite から nova-micro に変更した。変更した理由は、個人的にliteからmicroのような下位モデルに変更すると、回答の質やトークン数がどのように変化するかが気になったため。
- plan の差分（最後の行と、変わるリソース）：
aws_lambda_function.chat の MODEL_ID が "us.amazon.nova-lite-v1:0" -> "us.amazon.nova-micro-v1:0"。Plan: 0 to add, 1 to change, 0 to destroy.
- 変更の前後の結果（同じ質問での違い）：
質問「やさしさの定義について教えてほしい」。liteは5つの要素に分けて、それぞれ複数の例に付随して説明していたのに対して、microは7つの要素に分けて端的に説明していた。
Lite は入力 12、出力 393、7868.31 ms。Micro は入力 12、出力 419、6949.97 ms。どちらも end_turn。回答は Lite が5項目の箇条書き、Micro が7項目の短い説明。推論料金は Micro が約38%安い計算（各1回の比較）
- 戻し方と、戻した結果：
terraform.tfvars の model_id を nova-lite に書き戻し、plan を確認して apply した。質問に回答が返り、ログの Using model: が us.amazon.nova-lite-v1:0 であることを確認した。

- 実際の回答
・Nova Lite（変更前）の回答
「やさしさ」という言葉は、日本語でよく使われる感情や行動を表す言葉の一つです。その定義は多面的で、様々な状況や文脈に応じて解釈が変わることがあります。以下にいくつかの一般的な定義や解釈を挙げます。

1. **優しさと温かさ**:
   - 他者に対して思いやりや配慮を示すこと。
   - 相手を思い、その人のためになるような行動をとること。
   - 心に温かさを与え、相手を安心させるような態度や言葉。

2. **忍耐強さと寛容さ**:
   - 相手の欠点や間違いを責めず、理解しようとすること。
   - 自分の感情や欲求を抑え、他者の立場に立って考えること。

3. **愛情と献身**:
   - 家族や友人、恋人、ペットなど、大切な人への愛情表現。
   - 相手のために時間を使い、労力を惜しまないこと。

4. **思いやりと配慮**:
   - 他者の気持ちや立場を慮り、その人のために行動すること。
   - 相手が困っているとき、助けを提供すること。

5. **心の柔らかさ**:
   - 厳しい判断や態度をせず、相手の立場に立って柔軟に対応すること。
   - 攻撃的ではなく、むしろ受容的な姿勢を持つこと。

「やさしさ」は単に優しい言葉をかけたり、親切な行動を取ったりするだけでなく、相手のことを思う気持ちや心の状態を反映する言葉です。また、文化や個人によっても解釈が異なる場合があり、幅広い意味を持っています。

・Nova Micro（変更後）の回答
「やさしさ」は、多岐にわたる感情や行動を含む概念で、その定義は文化、個人の経験、状況によって変わってきます。しかし、一般的な特徴をいくつか挙げると、以下のようなものがあります。

1. **思いやり**: 他者の感情や状況を理解し、共感すること。他者の苦しみを気遣い、助けを求めたり、サポートしたりする姿勢。

2. **優しさ**: 言葉や行動が柔らかく、相手を傷つけたり不快にさせないこと。例えば、優しい声で話したり、丁寧な言葉遣いをしたりすること。

3. **配慮**: 他者のニーズや感情を尊重し、気遣うこと。例えば、相手のプライバシーを守ったり、思い出させたりしないといった配慮。

4. **寛容さ**: 他者の欠点や間違いを容認し、厳しくせず、理解を示すこと。過度の批判をせず、寛大な態度で接すること。

5. **支援**: 他者が困難に直面した時に、積極的に助けを提供すること。それが物理的な支援であれ、精神的な支えであれ。

6. **敬意**: 他者の価値を認め、尊重すること。他者の意見や文化を尊重し、差別や偏見のない態度を示すこと。

7. **親しみやすさ**: 自然な、アプローチしやすい態度を示すこと。他者との間に壁をなくし、親密な関係を築くことができるような雰囲気を作り出す。

これらの要素は、やさしさという概念をより具体的に、そしてより深く理解するための指標となります。やさしさは、人間関係をより良くし、社会全体の和を育む重要な要素です。

### 発展1 の記録

<!-- 発展1 まで進んだら書きます。API キーは書きません。 -->

- 接続先と、使ったモデル：Google の Gemini API、gemini-3.5-flash-lite
- API の仕様（認証・リクエストとレスポンスの形）：認証は `x-goog-api-key` ヘッダーに API キーを入れる。`https://generativelanguage.googleapis.com/v1beta/models/{モデル名}:generateContent` に POST する。リクエストは会話を `contents`（role は user / model、本文は parts の text）、生成の設定を `generationConfig`（maxOutputTokens、temperature、topP）で渡す。レスポンスは本文が `candidates` の content の parts の text、終了理由が `finishReason`、トークン数が `usageMetadata`。
- API キーの渡し方：Secrets Manager の `simplechat/gemini-api-key` に保存し、Lambda には ARN だけを環境変数 `GEMINI_SECRET_ARN` で渡した。Lambda の実行ロールには、このシークレットの `secretsmanager:GetSecretValue` だけを許可した。コードと Git にキーは書いていない。
- 観測した失敗と、その原因・修正の根拠：maxOutputTokens が 512 のとき、回答が途中で切れた（finishReason = MAX_TOKENS、出力 508 トークン）。出力が上限に達したことが原因と判断し、1024 に変更した。
- 動作の結果（Lambda のログなど）：`finishReason = STOP`、入力 16・出力 909・合計 925 トークン、Duration 4357.04 ms（2026-12-06 10:54 JST）。出力が元の上限 512 を超えても最後まで生成できた。変更後の最初の試行は出力 491 トークンで 512 未満だったため、効果の確認には使わなかった。
- 元に戻した結果（発展2 に進む場合。plan の最後の行と、ログの `Using model:`）：`Plan: 0 to add, 1 to change, 1 to destroy.`（削除は追加した gemini-secret-read の権限）を確認して apply した。ログは `Using model: us.amazon.nova-lite-v1:0`。

### 発展2 の記録

<!-- 発展2 まで進んだら書きます。plan やログは、必要な部分を貼り付けてかまいません（アカウント ID・メールアドレスは伏せます。plan は STEP 3 の手順 5 のコマンドの結果から貼ります）。 -->

- 2-1 判断の基準（Green を出す前に決めたもの）：
Green でエラーが 0 件。応答時間（コールドスタートを除く Duration の平均）が Blue の 2 倍を超えない。ログの stopReason が end_turn で、回答が質問に沿っている。Green の呼び出しが 3 件未満なら、追加で 30 回呼んでから判断する。すべて満たせば切り替え、1 つでも満たさなければ切り戻す。

- 2-1 Green の変更：terraform.tfvars の model_id を us.amazon.nova-lite-v1:0 から us.amazon.nova-micro-v1:0 に変えた（stable_version = "1"、canary_weight = 0.1）。

- 2-1 各段階の plan の最後の行（エイリアス化・カナリア・切り替え・切り戻し）：エイリアス化 `Plan: 3 to add, 3 to change, 2 to destroy.`／カナリア `Plan: 0 to add, 2 to change, 0 to destroy.`／切り替え `Plan: 0 to add, 1 to change, 0 to destroy.`／切り戻し（このあと記入）

- 2-1 カナリアの結果（バージョンごとの回数、ログで見た違い）：1回目の30回の呼び出しは版1が28回、版2が2回で、版2が3件未満のため追加で呼んだ。ログの集計（11:40 JST 以降）は版1が52回、版2が7回。エラーはどちらも0件、stopReason はすべて end_turn。コールドスタートを除く平均 Duration は版1が618 ms、版2が453 ms。ログのモデル名は版1が nova-lite、版2が nova-micro。

- 2-1 切り替えたか、切り戻したか、その理由：版2はエラー0件、応答時間が版1の2倍以内、全件 end_turn で、回答も質問に沿っていたため、版2に切り替えることにした。ただし質問は Hello の1種類で、版2は7件と少ない。

- 2-1 切り戻しにかかった時間：plan 18.5秒、apply 13.8秒で、コマンドの実行時間は合計約32秒（plan の内容を読む時間は含まない）。plan は `Plan: 0 to add, 1 to change, 0 to destroy.`（function_version "2" -> "1"）。切り戻し後に5回呼び、すべて版1が答えた。

- 2-1 Terraform を通さずに切り戻したときの plan と、どちらにそろえたか：`aws lambda update-alias` で版2に向けると、約1.6秒で変わった。その後の plan は function_version "2" -> "1"、`Plan: 0 to add, 1 to change, 0 to destroy.` で、実物とコードのずれが出た。手作業の変更は練習のための一時的なものなので、apply して実物をコード（版1）にそろえ、No changes を確認した。緊急時は CLI が速いが、その変更を残すなら、すぐにコードも直さないと次の apply で元に戻ってしまうと考えた。

- 2-2 使った AI と、指示（貼り付け）：GitHub Copilot のエージェントモード（Codespaces、モデルは Copilot Fusion）。実行のたびに確認が出る設定で、自動承認と「すべて許可」は使わなかった。指示は problem.md の例をもとに、Green の変更を「index.py の maxTokens を 16 にする」、判断の基準を「エラー 0 件、応答時間が Blue の 2 倍以内、回答が途中で切れない（stopReason が max_tokens でない）」にして、承認の3か所とルール（apply は承認した plan のみ、-auto-approve・destroy・state・force-unlock は禁止、変更してよいのは tfvars と必要なファイルだけ、アカウント ID などを書かない、分からなければ止まる）をそのまま入れた。

- 2-2 ① デプロイの報告と、自分の判断：AI は、実行先アカウントが想定どおりであること、alias live が版1・最新が版3であること、Green の変更は maxTokens 512 → 16 とカナリア 10% だけであること、plan は 0 to add, 2 to change, 0 to destroy（Lambda 本体と alias live）で削除・置換がないことを報告した。自分でも git diff で index.py の差分が 1 行だけであること、git status に余計な変更がないこと、plan の対象と件数を確かめてから「承認」と書いた。

- 2-2 ② カナリアの状況の報告と、自分の判断：AI は、alias live を呼んだ結果を、版ごとの回数・エラー・応答時間・stopReason の表にして報告し、切り戻しを提案した。Lambda のログでは、Green（版4）が動いたのは5回で、5回すべて stopReason が max_tokens だった（maxTokens = 16 のため、回答が途中で切れた）。基準の「回答が途中で切れない」を満たさないので、切り戻しは妥当と判断して「承認」と書いた。エラーや応答時間だけを見て「切り替え」と提案する誤りはなかった。（チャットの履歴は、ブラウザのタブの更新で消えたため、報告の全文は残っていない。数字は Lambda のログで確かめた）

- 2-2 ③ 切り替えの報告と、自分の判断：AI は、alias live を版1に戻す plan（0 to add, 1 to change, 0 to destroy）を報告した。内容を確かめて「承認」と書いた。適用後、5回の呼び出しがすべて版1で、terraform plan は No changes だった。自分でも terraform output（最新は版4）、tfvars（stable_version = "1"、canary_weight = 0）、plan を確かめた。

- 2-2 AI の誤り・ルールに反した動き、自分で行った 2-1 との違い：ルール違反は見つからなかった。AI は認証情報がなくて止まったとき、推測で進まず質問した。3か所のゲートでも、止まって報告し、承認を待った。2-1 との違い：2-1 は自分でコマンドを打ち、ログを自分で読んだ。2-2 は AI が実行し、自分は報告と plan の実物を見て承認した。ただし、AI の報告が正確かは、自分で git diff、plan、output、ログを確かめて判断した。AI が承認の前に stopReason まで確かめて、Green の問題を見つけたことで、回数やエラーだけを数える見落としは起きなかった。

## 片付け

<!-- 宿題まで書き終え、もう AWS を使わないと決めたときに片付けて、この欄を書いて push します。
     期限を過ぎても発展を続ける場合は「後で行う」を選んで予定の時期を書き、片付けたらこの欄を書き直して push します。 -->

- 片付けの状況：済
- `terraform destroy` の最後の行：Destroy complete! Resources: 37 destroyed.
- state 用のバケットの削除（`delete-state-bucket.sh` の最後の行。バケット名に含まれるアカウント ID は伏せます）：バケット simplechat-tfstate-(自分のアカウントID)-us-east-1 を削除しました。
