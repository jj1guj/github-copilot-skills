# github-copilot-skills

[English README](README.md)

このリポジトリは、GitHub Copilot Chat で利用するカスタム Skill を管理するためのリポジトリです。

## 目的

- Skill 定義をバージョン管理する
- チームや個人で再利用できるワークフローを蓄積する
- 変換ルールや運用ルールを一元化する

## ディレクトリ構成

```text
.github/
  skills/
    markdown-to-textile-codeclass/
      SKILL.md
```

## Skill のインストールと利用方法

1. 使いたい Skill ディレクトリを、利用先プロジェクトの `.github/skills/` にコピーします。
2. ディレクトリ名と `SKILL.md` の frontmatter `name` を一致させます。
3. Copilot Chat が有効な VS Code で対象プロジェクトを開きます。
4. Skill の `description` に含まれるキーワードで Copilot に依頼します。

コピー例:

```bash
mkdir -p /path/to/your-project/.github/skills
cp -R .github/skills/markdown-to-textile-codeclass /path/to/your-project/.github/skills/
```

### 個人用に使いたい場合

注意:

- Copilot の Skill はユーザープロファイル配下からは直接読み込まれません。
- そのため、Skill は利用したい各プロジェクトの `.github/skills/` に配置する必要があります。

個人用の実運用としては、次の方法がおすすめです。

1. このリポジトリを個人用 Skill カタログとして保持する。
2. 新しいプロジェクト開始時に、必要な Skill だけをコピーする。

例:

```bash
mkdir -p /path/to/your-project/.github/skills
cp -R /path/to/github-copilot-skills/.github/skills/markdown-to-textile-codeclass /path/to/your-project/.github/skills/
```

補足:

- ユーザープロファイルで常時使いたい場合は、Skill ではなく `prompt` や `instructions` として `VSCODE_USER_PROMPTS_FOLDER` 配下に置く運用が適しています。

## 登録済み Skill

| Skill 名                      | パス                                                    | 詳細                                                        |
| ----------------------------- | ------------------------------------------------------- | ----------------------------------------------------------- |
| markdown-to-textile-codeclass | `.github/skills/markdown-to-textile-codeclass/SKILL.md` | `.github/skills/markdown-to-textile-codeclass/README.ja.md` |

## メンテナンス方針

- 1 Skill = 1 ディレクトリ
- Skill 名とディレクトリ名を一致させる
- `description` にはトリガーとなるキーワードを明記する
- 変更時は README の Skill 一覧も更新する

## TODO

- Skill を指定してプロジェクトへコピーできるインストール用スクリプトを追加する（例: `scripts/install-skill.sh`）
