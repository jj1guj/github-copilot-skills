# markdown-to-textile-codeclass

[English README](README.md)

この Skill は、日本語の技術 Markdown を Textile に変換し、コードブロックを明示的な class 付きタグで出力します。

## 配置

- Skill 定義ファイル: `SKILL.md`
- フルパス: `.github/skills/markdown-to-textile-codeclass/SKILL.md`

## 使いどころ

- Markdown を Textile に変換したい
- レンダラーが `<pre><code class="...">` 形式を要求する
- `javascript` や `shell` など class 名を指定したい

## 変換内容

- 見出し (`#`, `##`, `###`) を Textile 見出し (`h1.`, `h2.`, `h3.`) に変換
- インラインコード（バッククォート）を Textile の `@...@` に変換
- Markdown リンクを Textile リンクに変換
- 箇条書きを Textile のリスト記法に変換
- フェンスコードブロックを次の形式に変換

```html
<pre><code class="CLASS">
...</code></pre>
```

## class 名の決定ルール

1. ユーザー指定がある場合はその値を最優先で使用
2. 指定がなければフェンス言語ヒントから推定
3. あいまいな場合は以下を既定値として使用

- `js` -> `javascript`
- `sh` / `bash` -> `shell`

## プロンプト例

- 「textileに変換して」
- 「この markdown を textile に変換して、js は javascript class にして」

## 検証チェックリスト

- トリプルバッククォートのフェンスが残っていない
- すべての `<pre><code ...>` に対応する `</code></pre>` がある
- インラインのバッククォートが `@...@` に変換されている
