# AGENTS.md - AWS Certified AI Practitioner (AIF-C01) 学習ドキュメント作成ガイドライン

このリポジトリは、**AWS Certified AI Practitioner (AIF-C01)** の資格試験合格を目指すための総合学習ドキュメントサイトです。
Material for MkDocs を用いて静的サイトとしてビルド・公開される構成になっています。

---

## 1. ドキュメントの基本方針

以下の4つの柱を中心に構成し、体系的かつ実践的なコンテンツを作成します。

1. **試験概要 (Exam Overview)**:
   - 試験バージョン（AIF-C01）、出題形式、配点・合格基準（700/1,000点）、5つの出題分野（ドメイン）の全体像と配点比率。
2. **出題範囲のまとめ (Topic Summaries)**:
   - 各分野（AI/ML基礎、生成AI基礎、基盤モデルの応用、責任あるAI、セキュリティ・コンプライアンス）の重要概念、仕組み、関連AWSサービス（Bedrock、SageMaker、各種マネージドAIサービス群等）の詳細解説。
3. **分野別用語集 (Glossary)**:
   - 出題範囲に登場するAI/ML専門用語、アルゴリズム、評価指標（Accuracy、Precision、Recall、F1等）、生成AIパラメータ（Temperature、Top-P、Top-K等）、AWSサービス名の要点整理。
4. **ハンズオン・実践例 (Hands-on: Typical & Practical)**:
   - **典型例 (Exam Standard)**: 試験対策として問われやすい基本機能（Bedrock Playground、Prompt Engineering、Bedrock Guardrails、SageMaker Canvas、Amazon A2I 等）のコンソール操作や設定パラメータ。
   - **実用例 (Production Practice)**: 実務で用いられるRAG（Amazon Bedrock Knowledge Bases）、API連携（AWS CLI / Boto3 SDK）、コスト最適化、セキュリティ・ガバナンス設計。

---

## 2. ディレクトリ構成規則

ドキュメントソースはすべて `docs/` ディレクトリ配下に整理します。

```text
docs/
├── index.md                 # トップページ（試験概要とナビゲーション）
├── overview/                # 試験概要・受験ガイド・学習ロードマップ
│   └── index.md
├── topics/                  # 出題範囲ごとの詳細まとめ
│   ├── domain1-ai-ml-fundamentals/      # 第1分野: AIおよび機械学習の基礎 (20%)
│   ├── domain2-generative-ai/           # 第2分野: 生成AIの基礎 (24%)
│   ├── domain3-foundation-models/       # 第3分野: 基盤モデルの応用 (28%)
│   ├── domain4-responsible-ai/          # 第4分野: ガイドラインに沿った責任あるAI (14%)
│   └── domain5-security-compliance/     # 第5分野: セキュリティ、コンプライアンス、ガバナンス (14%)
├── glossary/                # 分野別用語集
│   ├── domain1-ai-ml-fundamentals.md
│   ├── domain2-generative-ai.md
│   ├── domain3-foundation-models.md
│   ├── domain4-responsible-ai.md
│   └── domain5-security-compliance.md
└── handson/                 # 操作ハンズオン（典型例・実用例）
    ├── bedrock/                         # Amazon Bedrock (Playground, Guardrails, Knowledge Bases等)
    ├── sagemaker/                       # Amazon SageMaker (Canvas, Clarify等)
    ├── prompt-engineering/              # プロンプト技法 (Zero-shot, Few-shot, CoT等)
    └── security-governance/             # IAMポリシー, KMS暗号化, CloudTrail監査設定等
```

※ 新規ドキュメントを作成・移動した場合は、必ず `mkdocs.yml` の `nav` 項目も更新してください。

---

## 3. ドキュメント執筆ルール (Markdown / Material for MkDocs)

### 3.1 表現とフォーマット
- **言語**: 日本語（AWSサービス名や専門用語は公式表記・英語略称を併記。例: `Amazon Bedrock`, `検索拡張生成 (RAG: Retrieval-Augmented Generation)`）。
- **Material for MkDocs 機能の活用**:
  - 重要な注意点や試験対策ポイントには **Admonition**（`!!! tip "試験対策のポイント"`, `!!! warning "引っかけポイント"`, `!!! note "補足"` 等）を使用。
  - 詳細情報や参考コードの折りたたみには `??? note` や `??? tip` を使用。
  - MLライフサイクル、生成AIアーキテクチャ、処理フロー、AWSサービス比較は **Mermaid**（`mermaid` コードブロック）や比較表で視覚化。

### 3.2 コード・CLI・ポリシー表記
- AWS CLI や Python (Boto3) コードにはシンタックスハイライト（`bash`, `python`, `json`, `yaml`）を付与。
- IAM ポリシーや設定ファイルは JSON / YAML 形式で記述し、必要最小限の権限（最小権限の原則）を明記。
- プレースホルダー（ユーザーが環境に合わせて置換する値）は `<model-id>` や `<bucket-name>` などの山括弧記法を用います。

### 3.3 ハンズオンの構成必須項目
ハンズオン記事には必ず以下の項目を含めてください：
1. **目的・達成目標**
2. **前提条件・AWS環境**（必要な権限、Bedrockモデルアクセスの有効化有無、利用リージョンなど）
3. **典型例（Exam Standard）**: 試験で頻出のコンソール操作・標準パラメータ設定
4. **実用例（Production Practice）**: AWS CLI / Python SDK を用いた実装例、実務ベストプラクティス
5. **検証・動作確認手順**: 期待される推論結果やレスポンスの確認手順
6. **トラブルシューティング**: よくあるエラー（モデルアクセス未許可、クォータ超過等）と対処法
7. **クリーンアップ**: 課金を防止するためのリソース削除・停止手順

---

## 4. エージェントの運用・検証ルール

- **変更の検証**:
  ドキュメントの新規作成・編集、または `mkdocs.yml` の変更後は、必ず以下のコマンドで厳格モードによるビルド確認を実行してください（リンク切れや構文警告をエラーとして検知）。
  ```bash
  ./venv/bin/mkdocs build --strict
  ```
- **ドキュメントの整合性**:
  用語の定義、AWSサービス仕様、責任共有モデル、モデル評価指標などは、AWS公式ドキュメントおよび AWS Certified AI Practitioner (AIF-C01) 試験ガイドに厳格に準拠し、正確性を担保してください。
