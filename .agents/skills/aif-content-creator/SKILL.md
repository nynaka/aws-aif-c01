---
name: aif-content-creator
description: >-
  Use this skill when creating, updating, or reviewing AWS Certified AI Practitioner (AIF-C01)
  study materials, including exam domain topic summaries, terminology glossaries, and hands-on
  guides (covering both typical exam patterns and practical production use cases).
---

# AWS AI Practitioner (AIF-C01) コンテンツ作成スキル

このスキルは、AWS Certified AI Practitioner (AIF-C01) の試験対策ドキュメントを体系的かつ高品質に作成・拡充するための標準手順とテンプレートを提供します。

---

## 1. コンテンツ作成フロー

1. **ドメイン（試験分野）の特定**:
   - 以下の5つの出題分野のいずれに該当するかを確認します：
     - **第1分野**: AIおよび機械学習の基礎 (20%)
     - **第2分野**: 生成AIの基礎 (24%)
     - **第3分野**: 基盤モデルの応用 (28%)
     - **第4分野**: ガイドラインに沿った責任あるAI (14%)
     - **第5分野**: AIソリューションにおけるセキュリティ、コンプライアンス、ガバナンス (14%)
2. **対象コンテンツ種別の選定**:
   - **出題範囲まとめ (`docs/topics/...`)**: 概念、アーキテクチャ、処理フロー、AWSサービス比較、試験対策ポイントの一覧解説。
   - **用語集 (`docs/glossary/...`)**: 重要用語、評価指標、生成AI制御パラメータ、AWSサービスの簡潔かつ明確な解説。
   - **ハンズオン・実践例 (`docs/handson/...`)**: 典型例（試験対策基本）と実用例（現場プラクティス）の両面をカバーする実践手順。
3. **テンプレートの利用**:
   - `resources/` フォルダ配下のテンプレート構造をベースに執筆します。
4. **ナビゲーション登録**:
   - `mkdocs.yml` の `nav` セクションに対応するページパスを追加します。
5. **ビルド検証**:
   - `./venv/bin/mkdocs build --strict` を実行してリンク切れや記法エラーがないことを確認します。

---

## 2. テンプレート参照

- [出題範囲まとめテンプレート](./resources/topic_template.md)
- [ハンズオン・実践例テンプレート (典型例・実用例)](./resources/handson_template.md)
- [用語集テンプレート](./resources/glossary_template.md)

---

## 3. 執筆時の品質基準

- **試験対策としての正確性**:
  - AWS Certified AI Practitioner (AIF-C01) 試験ガイドに正確に準拠。
  - 各種AWSサービス名（Amazon Bedrock、Amazon SageMaker、AWS KMS、Amazon Rekognition 等）は公式の正確な表記を使用。
  - 識別モデル vs 生成モデル、過学習 vs 未学習、適合率 vs 再現率、マネージドAIサービス vs カスタムモデル など、試験頻出の対比概念を明確化。
- **視認性と可読性**:
  - 設定例、プロンプト例、CLI/SDKコードには適切なシンタックスハイライト（`python`, `bash`, `json`, `yaml` 等）を付与。
  - 生成AIアーキテクチャやRAG、MLライフサイクルの流れは `mermaid` で図解。
  - 試験頻出の重要ポイントは `!!! tip "試験対策のポイント"` や `!!! warning "引っかけポイント"` などのアドモニションを活用。
- **再現可能なハンズオン**:
  - 前提となるIAM権限、Bedrockのモデルアクセス有効化、リージョン制約などを明記。
  - 検証後の意図しない課金を防ぐための **クリーンアップ手順** を必ず記載。
