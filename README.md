# my-skills

日本語の文章を書くための Claude Code 用スキルを 2 つ収めています。

| スキル | 用途 |
|---|---|
| [technical-writing-ja](technical-writing-ja/SKILL.md) | 日本語の技術文書を書く、直す、レビューする。README、設計書、手順書、PR の説明文、コミットメッセージを対象とする |
| [unslop-ja](unslop-ja/SKILL.md) | 日本語の文章から AI 特有の癖を取り除く。文章の種類は問わない |

`technical-writing-ja` は、扱うすべての文書に `unslop-ja` を適用します。`technical-writing-ja` を使うときは、`unslop-ja` も入れます。

## インストールする

1. リポジトリを取得します。

	```
	git clone https://github.com/earlyware-labs/my-skills.git
	```

2. 2 つのフォルダーを、Claude Code のスキル用フォルダーにコピーします。

	macOS と Linux では、次のコマンドを実行します。

	```
	mkdir -p ~/.claude/skills
	cp -r my-skills/technical-writing-ja my-skills/unslop-ja ~/.claude/skills/
	```

	Windows の PowerShell では、次のコマンドを実行します。

	```
	New-Item -ItemType Directory -Force "$HOME\.claude\skills"
	Copy-Item -Recurse my-skills\technical-writing-ja, my-skills\unslop-ja "$HOME\.claude\skills\"
	```

特定のプロジェクトだけで使うときは、コピー先をそのプロジェクトの `.claude/skills/` にします。

## 使う

スキルは、依頼の内容に合うと Claude Code が自動で読み込みます。次の依頼が当てはまります。

- 「この README を読みやすくして」
- 「設計書をレビューして」
- 「この文章の AI っぽさを消して」

スキルを指定して使うときは、`/technical-writing-ja` か `/unslop-ja` と入力します。

## 試験の結果と既知の問題

実在のプロジェクト文書 7 件をスキルで書き直し、別のモデルに元の文書と比べさせました。書き直すモデルと評価するモデルの組み合わせを替えて、2 回行いました。

| 書き直したモデル | 評価したモデル | 元より読みやすい | 情報の抜け | 重大な指摘 |
|---|---|---|---|---|
| Claude Opus 5.6 | GPT 6.3 Astra | 7 件中 7 件 | 0 件 | 3 件 |
| GPT 6.2 Sol | Claude Fable 5.2 | 7 件中 6 件 | 4 件 | 0 件 |

指摘を受けて規則を直しましたが、次の問題が残っています。

- 文を分けたときに、条件のかかる範囲が元の文と変わることがあります。
- 元の文書にない説明を足すことがあります。

書き直した結果は、元の文書と見比べてから採用します。

## 出典とライセンス

2 つのスキルは、[cursor/plugins](https://github.com/cursor/plugins) の pstack にある次のスキルを元に、日本語の文章向けに規則と例を作り直したものです。

- [technical-writing](https://github.com/cursor/plugins/blob/main/pstack/skills/technical-writing/SKILL.md)
- [unslop](https://github.com/cursor/plugins/blob/main/pstack/skills/unslop/SKILL.md)

原文は MIT License、Copyright (c) 2026 Lauren Tan です。原文のライセンスの全文は、各スキルのフォルダーの `LICENSE` にあります。

このリポジトリも MIT License で公開します。全文は [LICENSE](LICENSE) にあります。
