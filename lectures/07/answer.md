# 第7回 解答

## 演習

<!-- アカウント ID・メールアドレス・トークン・パスワード・画面の URL は書かないでください。`aws sts get-caller-identity` の `Arn` にはメールアドレスが含まれるので貼りません。plan は、problem.md の STEP 3 の手順 5 のコマンド（`terraform show -no-color day7.tfplan | sed ...`）の結果から貼ります。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 3 の plan の最後の行：
Changes to Outputs:
api_gateway_url = "https://3unk9n4szj.execute-api.us-east-1.amazonaws.com/prod/"
aws_account_id = "091981186867"
aws_region = "us-east-1"
chat_api_endpoint = "https://3unk9n4szj.execute-api.us-east-1.amazonaws.com/prod/chat"
chat_lambda_function_name = "simplechat-chat"
cloudfront_distribution_id = "E3OGR9ENWA22Z0"
cloudfront_url = "https://d386rnzb6r938w.cloudfront.net"
model_id = "us.amazon.nova-lite-v1:0"
user_pool_client_id = "77hjn22j74acjoijc4ambins3s"
user_pool_id = "us-east-1_RxjT0Vy1A"
website_bucket_name = "simplechat-web-ad15ef0211be46a1fa359af512"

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

- STEP 4 の apply の最後の行：Apply complete! Resources: 0 added, 0 changed, 0 destroyed.
　何度もやり直したため、0 addedとなりました。
- STEP 4 の `cloudfront_distribution_id`：E3OGR9ENWA22Z0
- STEP 5 のログイン前の API の結果（`curl` の 1 行目）：HTTP/2 401 
- STEP 5 の Lambda のログ（STEP 5 の手順 7 のコマンドで表示された行）：

```text
2026-12-05T12:26:16.387000+00:00 2026/12/05/[$LATEST]f4021ff0e8004f3a8acd18abf4aac900 Using model: us.amazon.nova-lite-v1:0
2026-12-05T12:26:19.816000+00:00 2026/12/05/[$LATEST]f4021ff0e8004f3a8acd18abf4aac900 Bedrock response: {"output": {"message": {"content": [{"text": "こんにちは！いかがお過ごしですか？今日は何かお手伝いできることがありますか？質問があれば、遠慮なく尋ねてくださいね！"}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 3, "outputTokens": 35, "totalTokens": 38, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-12-05T12:26:19.827000+00:00 2026/12/05/[$LATEST]f4021ff0e8004f3a8acd18abf4aac900 REPORT RequestId: e87ddb85-0869-4a0a-a041-41b7e1452155Duration: 5221.84 ms    Billed Duration: 5568 ms        Memory Size: 128 MB     Max Memory Used: 92 MB  Init Duration: 345.62 ms
2026-12-05T12:27:38.212000+00:00 2026/12/05/[$LATEST]f4021ff0e8004f3a8acd18abf4aac900 Using model: us.amazon.nova-lite-v1:0
2026-12-05T12:27:38.951000+00:00 2026/12/05/[$LATEST]f4021ff0e8004f3a8acd18abf4aac900 Bedrock response: {"output": {"message": {"content": [{"text": "明日の予定について何かお手伝いできることはありますか？具体的な質問があれば、ぜひ教えていただければ喜んでお手伝いします。例えば、天気予報、イベント情報、スケジュールの提案など、どのような情報をお探しですか？"}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 45, "outputTokens": 64, "totalTokens": 109, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-12-05T12:27:38.968000+00:00 2026/12/05/[$LATEST]f4021ff0e8004f3a8acd18abf4aac900 REPORT RequestId: b216d581-a158-4a90-9471-a019f6923becDuration: 757.02 ms     Billed Duration: 758 ms Memory Size: 128 MB     Max Memory Used: 92 MB
2026-12-05T12:27:44.460000+00:00 2026/12/05/[$LATEST]f4021ff0e8004f3a8acd18abf4aac900 Using model: us.amazon.nova-lite-v1:0
2026-12-05T12:27:45.405000+00:00 2026/12/05/[$LATEST]f4021ff0e8004f3a8acd18abf4aac900 Bedrock response: {"output": {"message": {"content": [{"text": "もし明日の天気予報やイベント情報、スケジュールの提案など具体的な情報が必要な場合は、その地域や内容を教えていただければ、より詳細な情報を提供できます。例えば：\n\n- 天気予報：明日の東京の天気はどうですか？\n- イベント情報：明日開催されるイベントはありますか？\n- スケジュールの提案：明日の予定を立てる際に役立つ情報をください。\n\n具体的な質問があればお知らせください！"}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 116, "outputTokens": 108, "totalTokens": 224, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-12-05T12:27:45.407000+00:00 2026/12/05/[$LATEST]f4021ff0e8004f3a8acd18abf4aac900 REPORT RequestId: 5c8958d5-db42-43b2-8edf-21d422eca2d1Duration: 946.79 ms     Billed Duration: 947 ms Memory Size: 128 MB     Max Memory Used: 92 MB
2026-12-05T12:27:55.314000+00:00 2026/12/05/[$LATEST]f4021ff0e8004f3a8acd18abf4aac900 Using model: us.amazon.nova-lite-v1:0
2026-12-05T12:27:56.328000+00:00 2026/12/05/[$LATEST]f4021ff0e8004f3a8acd18abf4aac900 Bedrock response: {"output": {"message": {"content": [{"text": "明日の東京都の天気予報をお知らせします。\n\n東京都の明日の天気予報は、以下の通りです（地域によって多少異なる場合があります）：\n\n- 午前中：曇り\n- 午後：晴れ\n- 最高気温：22°C\n- 最低気温：15°C\n- 風：弱い北風\n\n天気予報は常に変化する可能性があるため、当日の朝に最新の情報を確認することをお勧めします。また、東京都にはさまざまな地域があり、気象条件も異なる場合があります。具体的な地域での天気予報が必要な場合は、その地域名を教えていただければ、より詳細な情報を提供できます。"}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 232, "outputTokens": 159, "totalTokens": 391, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-12-05T12:27:56.348000+00:00 2026/12/05/[$LATEST]f4021ff0e8004f3a8acd18abf4aac900 REPORT RequestId: f820eb4f-9fcf-4a03-878b-0c11575a1f49Duration: 1034.02 ms    Billed Duration: 1035 ms        Memory Size: 128 MB     Max Memory Used: 92 MB
2026-12-05T12:28:20.107000+00:00 2026/12/05/[$LATEST]f4021ff0e8004f3a8acd18abf4aac900 Using model: us.amazon.nova-lite-v1:0
2026-12-05T12:28:21.161000+00:00 2026/12/05/[$LATEST]f4021ff0e8004f3a8acd18abf4aac900 Bedrock response: {"output": {"message": {"content": [{"text": "明日の東京都の気温は、以下の通りです：\n\n- 最高気温：22°C\n- 最低気温：15°C\n\n東京都は気候が穏やかで、この時期であれば比較的過ごしやすい気温となっています。ただし、気象条件は常に変化する可能性があるため、当日の朝に最新の情報を確認することをお勧めします。\n\nもし特定の地域や具体的な気温情報が必要な場合は、その地域名を教えていただければ、より詳細な情報を提供できます。"}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 399, "outputTokens": 120, "totalTokens": 519, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-12-05T12:28:21.163000+00:00 2026/12/05/[$LATEST]f4021ff0e8004f3a8acd18abf4aac900 REPORT RequestId: 334adfef-1b18-4321-86dc-37bd26c466b7Duration: 1086.21 ms    Billed Duration: 1087 ms        Memory Size: 128 MB     Max Memory Used: 92 MB
2026-12-05T12:28:38.823000+00:00 2026/12/05/[$LATEST]f4021ff0e8004f3a8acd18abf4aac900 Using model: us.amazon.nova-lite-v1:0
2026-12-05T12:28:40.659000+00:00 2026/12/05/[$LATEST]f4021ff0e8004f3a8acd18abf4aac900 Bedrock response: {"output": {"message": {"content": [{"text": "明日の東京都での最高気温が22°C、最低気温が15°Cの場合、以下のような服装が適しているでしょう：\n\n### 午前中（気温15°C前後）\n- 薄手の長袖シャツやブラウス\n- 軽いジャケットやカーディガン\n- 薄手のパンツやスカート\n\n### 午後（気温22°C前後）\n- 半袖シャツやTシャツ\n- 薄手のジャケットやカーディガン（必要な場合）\n- ジーンズやデニムパンツ、スカート\n\n### 全体的なアドバイス\n- **レイヤリング**: 朝晩は気温が低いため、レイヤリング（重ね着）が便利です。薄手のカーディガンやジャケットを持っておくと良いでしょう。\n- **サングラスと帽子**: 晴れた午後には、サングラスと帽子が日差しから目と頭を守るのに役立ちます。\n- **靴**: 快適な靴を選んでください。カジュアルな靴やスニーカーが適しています。\n\n気温は地域によっても多少異なる場合があります。また、個人の体感や好みもあるので、自分が快適に過ごせる服装を選ぶことが大切です。"}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 527, "outputTokens": 294, "totalTokens": 821, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-12-05T12:28:40.661000+00:00 2026/12/05/[$LATEST]f4021ff0e8004f3a8acd18abf4aac900 REPORT RequestId: 4c8b4a67-a03e-4262-8a75-eca97317bf2dDuration: 1838.38 ms    Billed Duration: 1839 ms        Memory Size: 128 MB     Max Memory Used: 92 MB
2026-12-05T12:29:09.470000+00:00 2026/12/05/[$LATEST]f4021ff0e8004f3a8acd18abf4aac900 Using model: us.amazon.nova-lite-v1:0
2026-12-05T12:29:10.759000+00:00 2026/12/05/[$LATEST]f4021ff0e8004f3a8acd18abf4aac900 Bedrock response: {"output": {"message": {"content": [{"text": "そうですね、12月とは思えないような気温ですね。この時期は通常、寒さが本格的になってくることが多いですが、地域によっては暖かい日もあります。東京の場合、特に都市部では気温が高めになることがあります。\n\n暖かい冬を体験できるのは、気候の温暖化の影響かもしれません。しかし、油断せず、寒暖差による体調管理には十分注意してくださいね。暖かい日でも、朝晩の寒さには十分気をつけましょう。"}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 833, "outputTokens": 110, "totalTokens": 943, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-12-05T12:29:10.768000+00:00 2026/12/05/[$LATEST]f4021ff0e8004f3a8acd18abf4aac900 REPORT RequestId: df3b55c7-63f6-4fb1-b7f2-956571c88b2aDuration: 1298.58 ms    Billed Duration: 1299 ms        Memory Size: 128 MB     Max Memory Used: 92 MB
2026-12-05T12:29:56.947000+00:00 2026/12/05/[$LATEST]f4021ff0e8004f3a8acd18abf4aac900 Using model: us.amazon.nova-lite-v1:0
2026-12-05T12:29:57.929000+00:00 2026/12/05/[$LATEST]f4021ff0e8004f3a8acd18abf4aac900 Bedrock response: {"output": {"message": {"content": [{"text": "明日の京都の天気予報は、以下の通りです（地域によって多少異なる場合があります）：\n\n- 午前中：曇り\n- 午後：晴れ\n- 最高気温：18°C\n- 最低気温：10°C\n- 風：弱い北風\n\n京都の気候は、穏やかで比較的過ごしやすいことが多いです。ただし、気象条件は常に変化する可能性があるため、当日の朝に最新の情報を確認することをお勧めします。\n\nもし京都での具体的な気温情報や服装のアドバイスが必要な場合は、お伝えいただければ、より詳細な情報を提供できます。"}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 955, "outputTokens": 154, "totalTokens": 1109, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-12-05T12:29:57.931000+00:00 2026/12/05/[$LATEST]f4021ff0e8004f3a8acd18abf4aac900 REPORT RequestId: 903484c5-d8d6-4497-8d04-32271044d0dfDuration: 1022.32 ms    Billed Duration: 1023 ms        Memory Size: 128 MB     Max Memory Used: 92 MB
2026-12-05T12:31:14.365000+00:00 2026/12/05/[$LATEST]f4021ff0e8004f3a8acd18abf4aac900 Using model: us.amazon.nova-lite-v1:0
2026-12-05T12:31:16.676000+00:00 2026/12/05/[$LATEST]f4021ff0e8004f3a8acd18abf4aac900 Bedrock response: {"output": {"message": {"content": [{"text": "寒くても、紫外線は強いことがあります。寒い日でも、特に日中の気温が上がる時間帯には、紫外線が強くなることがあります。冬の日差しは、太陽が低い位置にあるため、紫外線が皮膚に直接あたりやすくなります。また、雪や氷の反射も紫外線を増やす要因となります。\n\n寒い日でも、以下の対策を講じることをお勧めします：\n\n1. **サングラス**：UVカットのサングラスを着用し、目を守ります。\n2. **日焼け止め**：SPFの高い日焼け止めを塗り、肌を保護します。特に顔や首、手の露出する部分には塗りましょう。\n3. **帽子と服**：帽子や長袖のシャツ、長ズボンを着用して、皮膚を覆います。\n4. **リップクリーム**：唇にも日焼け止め入りのリップクリームを塗っておきましょう。\n\n寒い日でも、日焼け対策は十分に行うことが重要です。また、寒さ対策と日焼け対策を両立させるために、レイヤリングなど工夫してみてください。"}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 1123, "outputTokens": 274, "totalTokens": 1397, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-12-05T12:31:16.689000+00:00 2026/12/05/[$LATEST]f4021ff0e8004f3a8acd18abf4aac900 REPORT RequestId: 336df4cd-6fa1-4b35-9e60-153d556bb775Duration: 2323.53 ms    Billed Duration: 2324 ms        Memory Size: 128 MB     Max Memory Used: 92 MB
2026-12-05T12:32:21.088000+00:00 2026/12/05/[$LATEST]f4021ff0e8004f3a8acd18abf4aac900 Using model: us.amazon.nova-lite-v1:0
2026-12-05T12:32:23.902000+00:00 2026/12/05/[$LATEST]f4021ff0e8004f3a8acd18abf4aac900 Bedrock response: {"output": {"message": {"content": [{"text": "日焼け止めクリーム、UV帽子、マスクを使うことで、紫外線対策はかなり強化されますが、完全に万全とは言えません。それぞれのアイテムの役割を理解し、適切に使用することが大切です。\n\n### 日焼け止めクリーム\n- **SPFの高い日焼け止め**：日焼け止めはSPF（Sun Protection Factor）の数値が高いものが効果的です。SPF30以上、PA++++の製品を選ぶと良いでしょう。\n- **塗り直し**：汗をかいたときや水に濡れたときは、日焼け止めを塗り直しましょう。\n\n### UV帽子\n- **つばのある帽子**：つばが広い帽子は顔や首を日光から守るのに効果的です。\n- **耳のカバー**：耳が日光に当たると日焼けしやすいので、耳の部分もカバーできる帽子が理想的です。\n\n### マスク\n- **UVカット機能付きマスク**：UVカット機能付きのマスクの使用も効果的です。ただし、マスクは主に顔をカバーするためのもので、他の部分の紫外線対策には適していません。\n\n### その他の対策\n- **サングラス**：UVカットのサングラスを着用し、目を守ります。\n- **長袖のシャツと長ズボン**：皮膚を覆う長袖のシャツと長ズボンを着用します。\n- **リップクリーム**：唇にも日焼け止め入りのリップクリームを塗っておきましょう。\n\nこれらのアイテムを組み合わせることで、紫外線対策は強化されますが、完全に万全ではありません。日焼け止めを塗り直し、日陰に入るなど、その他の対策も合わせて行うことが重要です。"}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 1423, "outputTokens": 419, "totalTokens": 1842, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-12-05T12:32:23.909000+00:00 2026/12/05/[$LATEST]f4021ff0e8004f3a8acd18abf4aac900 REPORT RequestId: 15bc681a-b279-4b35-a162-24a87d77c30cDuration: 2828.43 ms    Billed Duration: 2829 ms        Memory Size: 128 MB     Max Memory Used: 92 MB
```

- 気づき・疑問：
手続きに従ってコードを実行することで、短時間で簡単な質問にスピーディーに答えてくれるLLMチャットを実装・確認できた。少ないメモリで回答速度も早かった。チャットの入力方法がエンタで送信されてしまうため、漢字変換の後エンターを押してしまうと、質問作成途中で送信されてしまうため、UIの使い勝手の課題があった。

## 宿題

<!-- 基礎・実装・発展1・発展2の順に進め、できたところまで書いて提出します。 -->

- どこまで進んだか：基礎
- やったこと：初回デプロイを完了し、動作を確かめた。
- 基礎の記録（動作・公開範囲・構成・月額試算。実装・発展1・発展2 は下の欄に書きます）：

  - 動作：Lambda のログ を確認した
    - 時刻：質問を送信した直後のLambda実行時刻
      2026-12-05T12:26:16.387000+00:00 2026/12/05/[$LATEST]
      2026-12-05T12:26:19.827000+00:00 2026/12/05/[$LATEST]
      2026-12-05T12:27:38.212000+00:00 2026/12/05/[$LATEST]
      2026-12-05T12:27:38.951000+00:00 2026/12/05/[$LATEST]
      2026-12-05T12:27:38.968000+00:00 2026/12/05/[$LATEST]
      2026-12-05T12:27:44.460000+00:00 2026/12/05/[$LATEST]
      2026-12-05T12:27:45.405000+00:00 2026/12/05/[$LATEST]
      2026-12-05T12:27:45.407000+00:00 2026/12/05/[$LATEST]
      2026-12-05T12:27:55.314000+00:00 2026/12/05/[$LATEST]
      2026-12-05T12:27:56.328000+00:00 2026/12/05/[$LATEST]
      2026-12-05T12:27:56.348000+00:00 2026/12/05/[$LATEST]
      2026-12-05T12:28:20.107000+00:00 2026/12/05/[$LATEST]
      2026-12-05T12:28:21.161000+00:00 2026/12/05/[$LATEST]
      2026-12-05T12:28:21.163000+00:00 2026/12/05/[$LATEST]
      2026-12-05T12:28:38.823000+00:00 2026/12/05/[$LATEST]
      2026-12-05T12:28:40.659000+00:00 2026/12/05/[$LATEST]
      2026-12-05T12:28:40.661000+00:00 2026/12/05/[$LATEST]
      2026-12-05T12:29:09.470000+00:00 2026/12/05/[$LATEST]
      2026-12-05T12:29:10.768000+00:00 2026/12/05/[$LATEST]
      2026-12-05T12:29:56.947000+00:00 2026/12/05/[$LATEST]
      2026-12-05T12:29:57.929000+00:00 2026/12/05/[$LATEST]
      2026-12-05T12:29:57.931000+00:00 2026/12/05/[$LATEST]
      2026-12-05T12:31:14.365000+00:00 2026/12/05/[$LATEST]
      2026-12-05T12:31:16.676000+00:00 2026/12/05/[$LATEST]
      2026-12-05T12:31:16.689000+00:00 2026/12/05/[$LATEST]
      2026-12-05T12:32:21.088000+00:00 2026/12/05/[$LATEST]
      2026-12-05T12:32:23.902000+00:00 2026/12/05/[$LATEST]
      2026-12-05T12:32:23.909000+00:00 2026/12/05/[$LATEST]

    - モデル：Amazon Nova Lite（us.amazon.nova-lite-v1:0）
    - トークン数：ログに表示された入力・出力トークン数
      "usage": {"inputTokens": 3, "outputTokens": 35, "totalTokens": 38
      "usage": {"inputTokens": 45, "outputTokens": 64, "totalTokens": 109,
      "usage": {"inputTokens": 116, "outputTokens": 108, "totalTokens": 224,
      "usage": {"inputTokens": 232, "outputTokens": 159, "totalTokens": 391,
      "usage": {"inputTokens": 399, "outputTokens": 120, "totalTokens": 519,
      "usage": {"inputTokens": 527, "outputTokens": 294, "totalTokens": 821,
      "usage": {"inputTokens": 833, "outputTokens": 110, "totalTokens": 943,
      "usage": {"inputTokens": 955, "outputTokens": 154, "totalTokens": 1109,
      "usage": {"inputTokens": 1123, "outputTokens": 274, "totalTokens": 1397,
      "usage": {"inputTokens": 1423, "outputTokens": 419, "totalTokens": 1842,
    - 実行時間：Lambda の実行時間
      Duration: 5221.84 ms    Billed Duration: 5568 ms　Init Duration: 345.62 ms
      Duration: 757.02 ms     Billed Duration: 758 ms
      Duration: 946.79 ms     Billed Duration: 947 ms
      Duration: 1034.02 ms    Billed Duration: 1035 ms
      Duration: 1086.21 ms    Billed Duration: 1087 ms
      Duration: 1838.38 ms    Billed Duration: 1839 ms
      Duration: 1298.58 ms    Billed Duration: 1299 ms
      Duration: 1022.32 ms    Billed Duration: 1023 ms
      Duration: 2323.53 ms    Billed Duration: 2324 ms
      Duration: 2828.43 ms    Billed Duration: 2829 ms
    - メモリサイズ：Lambda のメモリの使用量
      Memory Size: 128 MB     Max Memory Used: 92 MB
      Memory Size: 128 MB     Max Memory Used: 92 MB
      Memory Size: 128 MB     Max Memory Used: 92 MB
      Memory Size: 128 MB     Max Memory Used: 92 MB
      Memory Size: 128 MB     Max Memory Used: 92 MB
      Memory Size: 128 MB     Max Memory Used: 92 MB
      Memory Size: 128 MB     Max Memory Used: 92 MB
      Memory Size: 128 MB     Max Memory Used: 92 MB
      Memory Size: 128 MB     Max Memory Used: 92 MB
      Memory Size: 128 MB     Max Memory Used: 92 MB
         
  - 公開範囲
    - 画面URL: CloudFrontのURLはブラウザからアクセスでき、ログイン画面までは表示される。ただし、ログインせずにチャットを利用したり、回答を取得したりすることはできない。
    - サインアップ・ログイン: Terraformの `allowed_emails` に指定したメールアドレスの利用者をCognitoに登録・管理する。登録したメールアドレスのユーザのみ、サインアップ、ログインできる。
    - API: チャットAPIはAPI Gatewayの `/chat` エンドポイントで提供。認証トークンを付けずにリクエストできない（HTTP 401のエラー）。チャット機能とAPI利用はCognitoに登録されたユーザのみログイン・利用可能
  - 構成:「演習で作るアプリ」の表の役割が、どのリソースにあたるか（`terraform state list` で確認）
    | 役割 | AWS のサービス | terraform state |
    |---|---|---|
    | 画面の配信（CDN） | Amazon CloudFront | `aws_cloudfront_distribution.website` |
    | 画面ファイルの保存 | Amazon S3 | `aws_s3_bucket.website`|
    | 利用者の認証 | Amazon Cognito | `aws_cognito_user_pool.chatbot` |
    | API の入口 | Amazon API Gateway | `aws_api_gateway_rest_api.chatbot` |
    | アプリの処理 | AWS Lambda（Python） | `aws_lambda_function.chat` |
    | 回答の生成 | Amazon Bedrock（Amazon Nova Lite） | LambdaからAmazon BedrockのNova Liteを呼び出す |
    | ログ | Amazon CloudWatch Logs | `aws_cloudwatch_log_group.chat_lambda` |
  - 月額試算: 下の手順で計算した、推論の月額と、その前提
    1. 1 か月の質問数を仮定：利用者 30 人 × 1 日 10 回 × 20 日 = 6,000 回
    2. 1 回あたりの入力・出力のトークン数：ログより10回の入力トークン、出力トークンの平均を計算。
    入力トークン平均：565.6/回
    出力トークン平均：173.7/回
    3. 使ったモデル（us.amazon.nova-lite-v1:0）の入力・出力の単価
    参考URL：https://aws.amazon.com/bedrock/pricing/
    Standard TierのAmazon Nova Liteの入出力単価参考


    | Amazon Nova models | Price per 1M input tokens | Price per 1M output tokens |
    |---|---|---|
    |Amazon Nova Lite	| $0.072 | $0.288 |

    4. 推論の月額 = 質問数 ×（入力トークン数 × 入力単価 ＋ 出力トークン数 × 出力単価）で計算
     = #1: 1 か月の質問数 * ((#2: 入力トークン平均 * #3入力単価) + (#2: 出力トークン平均 * #3: 出力単価 ))
     = 6,000*(( 565.6 * 0.072 ) + ( 173.7 * 0.288 ))
     = 544492.8
     ∴ 推論の月額 = $ 544492.8

- AI ツールを使った箇所と、自分で確かめた範囲：
  - AI ツールを使った箇所:
    - メールに仮パスワード・再発行が届かなかったため、コードで仮パスワードで実行・パスワード登録する方法を相談しながら演習を行なった。
    - terraform state listの出力と見方
  - 自分で確かめた範囲：上記以外
- 気づき・疑問：推論の月額を試算して数値化したことで、月額が高コストとなることを理解した。同時に、利用コストを考慮した設計が重要だと実感した。


## 片付け

<!-- 宿題まで書き終え、もう AWS を使わないと決めたときに片付けて、この欄を書いて push します。
     期限を過ぎても発展を続ける場合は「後で行う」を選んで予定の時期を書き、片付けたらこの欄を書き直して push します。 -->

- 片付けの状況：済
- `terraform destroy` の最後の行：Destroy complete! Resources: 36 destroyed.
- state 用のバケットの削除（`delete-state-bucket.sh` の最後の行。バケット名に含まれるアカウント ID は伏せます）：バケット simplechat-tfstate-XXX-us-east-1 を削除しました。
