# 第7回 解答

# 第7回 解答

## 演習

- STEP 3 の plan の最後の行：`Plan: 36 to add, 0 to change, 0 to destroy.`
- STEP 3 の plan のうち、`aws_lambda_function.chat` のブロック（`# aws_lambda_function.chat will be created` の行から、対応する `}` まで）：

```text
【記入】STEP 3 の手順 5 の sed を通した出力から、次のコマンドの結果を貼る
awk '/# aws_lambda_function.chat will be created/{f=1} f{print} f&&/^    }$/{exit}' /tmp/plan_masked.txt
（<ACCOUNT_ID> と <EMAIL> に置き換わっていることを確認してから貼る）
```

- STEP 4 の apply の最後の行：`Apply complete! Resources: 36 added, 0 changed, 0 destroyed.`
- STEP 4 の `cloudfront_distribution_id`：`E1GMKEU5TOHA1J`
- STEP 5 のログイン前の API の結果（`curl` の 1 行目）：`HTTP/2 401`
- STEP 5 の Lambda のログ（回答の本文は `…` で省略した）：

```text
2026-12-07T06:33:34 Using model: us.amazon.nova-lite-v1:0
2026-12-07T06:33:35 Bedrock response: {"output": {"message": {"content": [{"text": "こんにちは！…"}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 2, "outputTokens": 28, "totalTokens": 30, ...}}
2026-12-07T06:33:35 REPORT Duration: 2681.41 ms  Billed Duration: 3014 ms  Memory Size: 128 MB  Max Memory Used: 90 MB  Init Duration: 331.98 ms

2026-12-07T06:40:56 Using model: us.amazon.nova-lite-v1:0
2026-12-07T06:40:58 Bedrock response: {"output": {"message": {"content": [{"text": "もちろんです。…"}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 48, "outputTokens": 271, "totalTokens": 319, ...}}
2026-12-07T06:40:58 REPORT Duration: 4188.14 ms  Billed Duration: 4460 ms  Memory Size: 128 MB  Max Memory Used: 90 MB  Init Duration: 271.51 ms

2026-12-07T06:41:33 Using model: us.amazon.nova-lite-v1:0
2026-12-07T06:41:36 Bedrock response: {"output": {"message": {"content": [{"text": "スマートフォンの調子が悪いとき、…"}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 338, "outputTokens": 290, "totalTokens": 628, ...}}
2026-12-07T06:41:36 REPORT Duration: 2251.32 ms  Billed Duration: 2252 ms  Memory Size: 128 MB  Max Memory Used: 90 MB

2026-12-07T06:42:07 Using model: us.amazon.nova-lite-v1:0
2026-12-07T06:42:09 Bedrock response: {"output": {"message": {"content": [{"text": "CPU（Central Processing Unit）の構造は、…"}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 640, "outputTokens": 383, "totalTokens": 1023, ...}}
2026-12-07T06:42:09 REPORT Duration: 2472.87 ms  Billed Duration: 2473 ms  Memory Size: 128 MB  Max Memory Used: 90 MB
```

- 気づき・疑問：
  - 【記入】自分の言葉で 1〜2 行（例：plan で作成だけが出ることを apply の前に確かめる流れが、変更の安全につながると感じた）
  - ログイン前の API が 401 になるのは、API Gateway が Cognito のトークンを確かめているため。Lambda は呼ばれないので、ログにも出ない。

## 宿題

- どこまで進んだか：基礎
- やったこと：初回デプロイ（plan を読んで apply）を行い、公開 URL でログインして質問し、ログインしない API が 401 になることと、Lambda のログを確かめた。そのログから 1 回あたりのトークン数を取り、推論の月額を試算した。実装・発展1・発展2 は行っていない。
- 基礎の記録（動作・公開範囲・構成・月額試算。実装・発展1・発展2 は下の欄に書きます）：

**動作**
画面からログインして質問し、回答が返ることを確認した。Lambda のログで、使ったモデルは `us.amazon.nova-lite-v1:0` だった。`Switching to the shared Bedrock role` の行は出ず、自分のアカウントの Bedrock で動いた。4 回の質問での usage は、入力 2〜640 トークン、出力 28〜383 トークン。会話を続けると、前の会話が入力に加わるため、入力が増えた（例：3 回目の入力 338 ≒ 2 回目の入力 48 ＋ 出力 271 ＋ 新しい質問）。実行時間は約 2.3〜4.2 秒で、メモリは 128MB 中 90MB を使った。最初の呼び出しだけ Init Duration（約 0.3 秒）が付いた（コールドスタート）。

**公開範囲**
- 画面（CloudFront）：URL を知っていれば誰でも開ける。
- API（POST /chat）：ログインなしで呼ぶと、API Gateway が 401（UnauthorizedException）を返した（curl で確認）。Lambda までは届かない。
- ログインできるのは、`allowed_emails` に書いたアドレスだけ。サインアップができないことは、教材の説明による（自分では試していない）。
- S3 バケットには public access block があり、直接は公開せず、CloudFront 経由で配信する構成になっている。
- OPTIONS メソッド（CORS 用）の認証の有無は、確認していない。

**構成**（`terraform state list` の結果。管理対象は 36 個で、plan の件数と一致）

| 役割 | リソース |
|---|---|
| 画面の配信（CDN） | `aws_cloudfront_distribution.website`、`aws_cloudfront_origin_access_control.website` |
| 画面ファイルの保存 | `aws_s3_bucket.website`、`aws_s3_object.frontend[...]`、`index_html`、`config_js` |
| 利用者の認証 | `aws_cognito_user_pool.chatbot`、`aws_cognito_user_pool_client.chatbot`、`aws_cognito_user.allowed[0]` |
| API の入口 | `aws_api_gateway_rest_api.chatbot`、`aws_api_gateway_stage.prod`、`aws_api_gateway_authorizer.cognito`、`aws_api_gateway_method.chat_post` |
| アプリの処理 | `aws_lambda_function.chat`、`aws_lambda_permission.api_gateway`、`aws_iam_role.chat_lambda` |
| 回答の生成 | 専用のリソースはない。呼び出す権限 `aws_iam_role_policy.chat_lambda_bedrock` と、Lambda の環境変数 `MODEL_ID` で Bedrock を呼ぶ |
| ログ | `aws_cloudwatch_log_group.chat_lambda` |

**月額試算（推論）**
- 前提：質問数 N = 100 人 × 1 日 10 回 × 20 日 = 20,000 回／月。
- 1 回あたりのトークン数は、挨拶の 1 回を除く 3 回の平均。入力 (48+338+640)/3 = 342、出力 (271+290+383)/3 ≒ 315。
- 単価（Amazon Nova Lite、標準）：入力 0.06 ドル／100 万トークン、出力 0.24 ドル／100 万トークン。料金ページの表から取った。リージョンの区分（in-region か Geo か）は、確認できていない。
- 計算：1 回 ＝ 342×0.06/10^6 ＋ 315×0.24/10^6 ≒ 0.000096 ドル。月額 ＝ 20,000 × 0.000096 ≒ **1.92 ドル**。
- 会話が長い場合（入力 640、出力 383）は約 2.61 ドル。標本が 3 回のため、幅がある。
- Lambda・API Gateway・CloudFront・S3・CloudWatch Logs の料金と、無料利用枠は、含めていない。

- AI ツールを使った箇所と、自分で確かめた範囲：
  - AI（Claude）を使った箇所：手順の案内、エラーの切り分け、月額試算の計算。
  - 自分で行い、確かめた範囲：AWS へのログイン、各コマンドの実行（terraform の init・plan・apply、ログの取得）、plan の内容の確認、画面でのログインと質問、curl での 401 の確認、料金ページでの単価の確認。
- 気づき・疑問：
  - Bedrock の権限が `Resource = "*"` で、全モデルが対象になっている。使うモデルの ARN に絞る余地がある。
  - Bedrock には専用の Terraform リソースがなく、権限と `MODEL_ID` で呼んでいる。
  - 【記入】自分の言葉で 1 行（例：月額が、質問数と会話の長さで大きく動くことが分かった）

## 片付け

- 片付けの状況：済
- `terraform destroy` の最後の行：Destroy complete! Resources: 36 destroyed.
- state 用のバケットの削除：バケット simplechat-tfstate-<ACCOUNT_ID>-us-east-1 を削除しました。（Versions: 8 件、DeleteMarkers: 4 件を削除）
