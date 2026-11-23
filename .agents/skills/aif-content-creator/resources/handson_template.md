# ハンズオン: [対象サービス・機能・実践テーマ]

## 1. 目的と達成目標

- **目的**: [このハンズオンで何を検証・習得するか（例: Amazon Bedrock Playgroundでのプロンプト検証とパラメータ調整）]
- **習得スキル**:
  - [例: TemperatureとTop-Pの違いを視覚的に把握する]
  - [例: Amazon Bedrock Guardrailsを作成し、個人情報（PII）のマスキングを体験する]
  - [例: Boto3 SDKを用いた基盤モデルの呼び出しと例外処理]

---

## 2. 前提環境と準備

### 検証環境・前提条件
- AWSアカウント（管理者権限または必要なIAM権限を持つIAMユーザー/ロール）
- 利用リージョン: `us-east-1 (バージニア北部)` または `ap-northeast-1 (東京)`
- **Bedrock モデルアクセス**:
  - AWSマネジメントコンソール > Amazon Bedrock > **Model access** より、利用するモデル（例: Anthropic Claude, Amazon Titan 等）へのアクセスが「Access granted」となっていること。

### 事前準備（ローカル実行 / CloudShell等の場合）
```bash
# AWS CLIの動作確認
aws --version
aws sts get-caller-identity

# 必要パッケージのインストール（Python SDK利用時）
pip install boto3
```

---

## 3. 典型例（Exam Standard）: コンソール操作による基本検証

試験で問われやすい、マネジメントコンソール上での標準的な設定・確認手順です。

### ステップ 1: [サービス・機能の画面へ移動]
1. AWSマネジメントコンソールで **[サービス名 (例: Amazon Bedrock)]** を開きます。
2. 左側ナビゲーションメニューから **[機能名 (例: Playgrounds > Chat/Text)]** を選択します。
3. **[Select model]** をクリックし、対象モデル（例: `Amazon Titan Text G1 - Premier`）を選択します。

### ステップ 2: [基本パラメータの設定とプロンプト入力]
- **パラメータ設定**:
  - Temperature: `0.0` (再現性重視・確定的)
  - Top P: `0.9`
  - Max tokens: `512`
- **プロンプト入力例**:
  ```text
  AWSにおける責任あるAIの原則のうち「公平性」について200字程度で簡潔に説明してください。
  ```

### ステップ 3: [動作確認と挙動の観察]
- **[Run]** をクリックし、生成結果を確認します。
- Temperatureを `0.9` に引き上げ、同一プロンプトで複数回実行した際の回答の揺らぎ（多様性）を観察します。

---

## 4. 実用例（Production Practice）: SDK連携と高度な設定

実務や高難易度問題に対応するための、プログラム連携やガードレール等の堅牢化設定です。

### ステップ 1: [SDK / CLI による呼び出し実装]

```python
import json
import boto3

# Bedrockクライアントの初期化
bedrock_runtime = boto3.client(
    service_name="bedrock-runtime",
    region_name="us-east-1"
)

# リクエストボディの定義
body = json.dumps({
    "anthropic_version": "bedrock-2023-05-31",
    "max_tokens": 300,
    "temperature": 0.1,
    "messages": [
        {"role": "user", "content": "AWS IAMの最小権限の原則を解説してください。"}
    ]
})

# モデルの呼び出し
response = bedrock_runtime.invoke_model(
    modelId="anthropic.claude-3-haiku-20240307-v1:0",
    contentType="application/json",
    accept="application/json",
    body=body
)

# レスポンスの抽出と表示
response_body = json.loads(response.get("body").read())
print(response_body["content"][0]["text"])
```

### ステップ 2: [ガードレール・セキュリティの適用検証]
- 作成した Bedrock Guardrails を指定してリクエストを送信し、禁止ワードや機密情報が正しくブロック/マスキングされることを確認します。

---

## 5. トラブルシューティング

| 症状・エラーメッセージ | 原因 | 対処法 |
| :--- | :--- | :--- |
| `AccessDeniedException: You don't have access to the model with the specified model ID.` | Bedrock の Model access で対象モデルが有効化されていない | コンソールの「Model access」画面で対象モデルのアクセス申請（Request model access）を行う |
| `ThrottlingException: Rate exceeded` | API呼び出し頻度がクォータ（TPS）を超過した | エクスポネンシャルバックオフによるリトライを実装するか、クォータ引き上げを申請 |
| `ValidationException: Malformed request` | モデル固有のペイロード形式（JSONスキーマ）と不一致 | 各FMのAPIリファレンスに沿ってペイロード構造（messages形式等）を修正する |

---

## 6. クリーンアップ

検証完了後、意図しない課金を防ぐためにリソースをクリーンアップします。

```bash
# 作成したエンドポイントやカスタムリソースの削除
# (Bedrock Playgroundの単発呼び出しは従量課金のため停止操作不要ですが、
#  SageMakerエンドポイントやOpenSearch Serverless、Knowledge Basesを作成した場合は必ず削除してください)

# 例: SageMakerエンドポイントの削除 (作成した場合)
# aws sagemaker delete-endpoint --endpoint-name <endpoint-name>
```
