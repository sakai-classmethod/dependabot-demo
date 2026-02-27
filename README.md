# dependabot-test

Dependabotによる依存関係の自動更新を紹介するためのデモリポジトリです。

## 目次

- [dependabot-test](#dependabot-test)
  - [目次](#目次)
  - [プロジェクト概要](#プロジェクト概要)
  - [Dependabotが管理する対象](#dependabotが管理する対象)
  - [デモで確認できること](#デモで確認できること)
  - [設定内容](#設定内容)
  - [関連ドキュメント](#関連ドキュメント)

## プロジェクト概要

`dependabot-test` は、GitHub Dependabotによる依存関係の自動更新がどのように動作するかをお見せするためのリポジトリです。

意図的に古いバージョンのnpmパッケージとGitHub Actionsを含んでおり、Dependabotが自動でバージョン更新PRを作成する様子を確認できます。

## Dependabotが管理する対象

| エコシステム   | 対象                                     | 設定ファイル                |
| :------------- | :--------------------------------------- | :-------------------------- |
| npm            | `lodash`, `hot-formula-parser`           | `package.json`              |
| github-actions | `actions/checkout`, `actions/setup-node` | `.github/workflows/ci.yaml` |

## デモで確認できること

- Dependabotによるバージョン更新PRの自動作成
- PR内のリリースノート、変更履歴、互換性情報の自動記載
- ワンクリックでのマージによる依存関係更新

## 設定内容

Dependabotの設定は `.github/dependabot.yaml` で管理しています。

```yaml
version: 2
updates:
  - package-ecosystem: "npm"
    directory: "/"
    schedule:
      interval: "weekly"

  - package-ecosystem: "github-actions"
    directory: "/"
    schedule:
      interval: "weekly"
```

主な設定項目:

- `package-ecosystem`: 監視するエコシステム（`npm`, `github-actions` 等）
- `directory`: 依存関係ファイルの場所
- `schedule.interval`: チェック頻度（`daily`, `weekly`, `monthly`）

## 関連ドキュメント

- [Dependabot クイックスタートガイド](https://docs.github.com/ja/code-security/tutorials/secure-your-dependencies/dependabot-quickstart-guide) - GitHub公式のDependabot入門ガイド
- [Dependabot公式デモリポジトリ](https://github.com/dependabot/demo) - GitHub公式のデモリポジトリ
- [Dependabotオプションリファレンス](https://docs.github.com/en/code-security/reference/supply-chain-security/dependabot-options-reference) - `dependabot.yaml` の全設定オプション（`groups`, `ignore`, `labels`, `schedule` 等）
- [Dependabotバージョンアップデートの設定](https://docs.github.com/en/code-security/how-tos/secure-your-supply-chain/secure-your-dependencies/configuring-dependabot-version-updates#example-dependabotyaml-file) - 設定方法と `dependabot.yaml` の記述例
