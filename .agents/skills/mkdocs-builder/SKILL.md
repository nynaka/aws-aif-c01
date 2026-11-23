---
name: mkdocs-builder
description: >-
  Use this skill when building, testing, verifying, or configuring the MkDocs
  documentation site for the AWS Certified AI Practitioner (AIF-C01) study repository,
  including checking internal links and updating mkdocs.yml navigation.
---

# MkDocs ビルド＆検証スキル

このスキルは、AWS Certified AI Practitioner (AIF-C01) 学習ドキュメントサイト（Material for MkDocs）のビルド確認、ナビゲーション整合性チェック、およびローカル確認の手順を規定します。

---

## 1. ビルド検証手順

ドキュメントの追加・修正を行った後は、必ず以下の厳格モード（`--strict`）でビルドを実行してください。
厳格モードでは、壊れた内部リンクや構文警告をエラーとして検知できます。

```bash
./venv/bin/mkdocs build --strict
```

### ビルド成功の確認
- コマンドの終了ステータスが `0` であること。
- `INFO - Documentation built in X.XX seconds` が出力されること。
- 警告（`WARNING`）やエラー（`ERROR`）が出力されていないこと。

---

## 2. ナビゲーション（`mkdocs.yml`）の更新ルール

ドキュメントファイルを追加・移動した際は、`mkdocs.yml` の `nav` セクションに漏れなく追加してください。
なお、リンク先パスは `docs/` ディレクトリからの相対パス（例: `glossary/domain1-ai-ml-fundamentals.md`）で指定します。

```yaml
nav:
  - Home: index.md
  - 分野別重要用語集:
      - 第1分野 AI/MLの基礎: glossary/domain1-ai-ml-fundamentals.md
      - 第2分野 生成AIの基礎: glossary/domain2-generative-ai.md
      - 第3分野 基盤モデルの応用: glossary/domain3-foundation-models.md
      - 第4分野 責任あるAI: glossary/domain4-responsible-ai.md
      - 第5分野 セキュリティとガバナンス: glossary/domain5-security-compliance.md
  - 出題範囲まとめ:
      - 第1分野 AI/MLの基礎: topics/domain1-ai-ml-fundamentals/index.md
      - 第2分野 生成AIの基礎: topics/domain2-generative-ai/index.md
      - 第3分野 基盤モデルの応用: topics/domain3-foundation-models/index.md
      - 第4分野 責任あるAI: topics/domain4-responsible-ai/index.md
      - 第5分野 セキュリティとガバナンス: topics/domain5-security-compliance/index.md
  - 実践ハンズオン:
      - Amazon Bedrock: handson/bedrock/index.md
      - Amazon SageMaker: handson/sagemaker/index.md
      - プロンプトエンジニアリング: handson/prompt-engineering/index.md
```

---

## 3. よくあるエラーと対処法

| エラー | 主な原因 | 対処法 |
| :--- | :--- | :--- |
| `Doc file '...' contains a broken link` | 内部リンクの相対パス誤り | ファイルの相対パスを確認し、`docs/` 起点の適切なパスへ修正する |
| `A reference to '...' is included in the 'nav' configuration, which is not found` | `docs/` 配下に指定パスのファイルが存在しない | パスやファイル名、または配置先ディレクトリ（`docs/` 配下にあるか）を確認する |
| `Config value 'theme': ...` | テーマ設定やプラグイン未導入 | `requirements.txt` と `venv` のパッケージを確認・インストールする |
| `YAML formatting error` | `mkdocs.yml` のインデント不正 | スペース2個単位のインデントを正しく揃える |
