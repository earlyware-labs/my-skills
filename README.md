# my-skills

日本語で使うエージェント向けのスキルを 5 つ収めています。Claude Code、Codex、GitHub Copilot で使えます。

| スキル | 用途 |
|---|---|
| [technical-writing-ja](technical-writing-ja/SKILL.md) | 日本語の技術文書を書く、直す、レビューする。README、設計書、手順書、PR の説明文、コミットメッセージを対象とする |
| [unslop-ja](unslop-ja/SKILL.md) | 日本語の文章から AI 特有の癖を取り除く。文章の種類は問わない |
| [how-ja](how-ja/SKILL.md) | コードベースを調べ、仕組みや処理の流れを日本語で説明する |
| [why-ja](why-ja/SKILL.md) | コードや設計が今の形になった理由を、コミットと PR の記録から調べて日本語で説明する |
| [teach-ja](teach-ja/SKILL.md) | `how-ja` と `why-ja` で調べた結果を、一つの平易な説明にまとめて日本語で教える |

`technical-writing-ja` は、扱うすべての文書に `unslop-ja` を適用します。`technical-writing-ja` を使うときは、`unslop-ja` も入れます。

`teach-ja` は、`how-ja`、`why-ja`、`unslop-ja` の `SKILL.md` を読んで使います。`teach-ja` を使うときは、この 3 つも同じフォルダーに入れます。

## インストールする

インストールには [skills](https://github.com/vercel-labs/skills) を使います。Node.js が必要です。

次のコマンドを実行します。

```
npx skills add earlyware-labs/my-skills -g -a claude-code codex github-copilot -s '*'
```

skills は、5 つのスキルを次のフォルダーに入れます。

| エージェント | フォルダー |
|---|---|
| Claude Code | `~/.claude/skills/` |
| Codex、GitHub Copilot | `~/.agents/skills/` |

特定のプロジェクトだけで使うときは、そのプロジェクトのフォルダーで `-g` を付けずに実行します。インストール先は `.claude/skills/` と `.agents/skills/` です。

一部のエージェントだけで使うときは、`-a` のあとに使うエージェントだけを書きます。

## 更新する

次のコマンドを実行します。

```
npx skills update -g
```

## 使う

`technical-writing-ja` と `unslop-ja` は、依頼の内容に合うとエージェントが自動で読み込みます。次の依頼が当てはまります。

- 「この README を読みやすくして」
- 「設計書をレビューして」
- 「この文章の AI っぽさを消して」

Claude Code でスキルを指定して使うときは、`/technical-writing-ja` か `/unslop-ja` と入力します。

`how-ja`、`why-ja`、`teach-ja` は、エージェントが自動では読み込みません。質問のたびに調査が始まるのを避けるためです。使うときは、スキルを指定して質問します。

| エージェント | 入力の例 |
|---|---|
| Claude Code、GitHub Copilot | `/how-ja 認証はどう動いているの`、`/why-ja なぜセッションを Redis に置いたの`、`/teach-ja この変更を教えて` |
| Codex | `$how-ja 認証はどう動いているの`、`$why-ja なぜセッションを Redis に置いたの`、`$teach-ja この変更を教えて` |

## スキルを編集する

スキルを編集するマシンでは、skills を使わず、エージェントのフォルダーからこのリポジトリへリンクを張ります。リポジトリを編集すると、どのエージェントにもその場で反映されます。

リンクを張ったマシンでは、このリポジトリを対象に `npx skills add` を実行しません。skills がリンクを通して、リポジトリのファイルを上書きするおそれがあります。

Windows の PowerShell では、リポジトリのフォルダーで次のコマンドを実行します。

```
foreach ($s in "technical-writing-ja", "unslop-ja", "how-ja", "why-ja", "teach-ja") {
	foreach ($d in "$HOME\.claude\skills", "$HOME\.agents\skills") {
		New-Item -ItemType Directory -Force $d | Out-Null
		New-Item -ItemType Junction -Path "$d\$s" -Target "$PWD\$s"
	}
}
```

macOS と Linux では、リポジトリのフォルダーで次のコマンドを実行します。

```
for d in ~/.claude/skills ~/.agents/skills; do
	mkdir -p "$d"
	ln -s "$PWD/technical-writing-ja" "$PWD/unslop-ja" "$PWD/how-ja" "$PWD/why-ja" "$PWD/teach-ja" "$d/"
done
```

## 試験の結果と既知の問題

### technical-writing-ja と unslop-ja

実在のプロジェクト文書 7 件をスキルで書き直し、別のモデルに元の文書と比べさせました。書き直すモデルと評価するモデルの組み合わせを替えて、2 回行いました。

| 書き直したモデル | 評価したモデル | 元より読みやすい | 情報の抜け | 重大な指摘 |
|---|---|---|---|---|
| Claude Opus 5.6 | GPT 6.3 Astra | 7 件中 7 件 | 0 件 | 3 件 |
| GPT 6.2 Sol | Claude Fable 5.2 | 7 件中 6 件 | 4 件 | 0 件 |

指摘を受けて規則を直しましたが、次の問題が残っています。

- 文を分けたときに、条件のかかる範囲が元の文と変わることがあります。
- 元の文書にない説明を足すことがあります。

書き直した結果は、元の文書と見比べてから採用します。

### how-ja、why-ja、teach-ja

`teach-ja` を Claude Code(v2.1.358、Claude Fable 5.2)で 1 回試しました。このリポジトリで `/teach-ja how-ja スキルがサブエージェントを起動する仕組みを教えて` と入力し、続けて質問を 1 つ送りました。`teach-ja` は `how-ja` と `why-ja` を読んで実行するので、この 2 つも同じ試験で動いています。

次の動きを確かめました。

- `teach-ja` が、隣のフォルダーにある `how-ja`、`why-ja`、`unslop-ja` の `SKILL.md` を読む。
- `how-ja` の指定どおり、`Agent` ツールに `subagent_type: "Explore"` を渡してサブエージェントを起動する。
- サブエージェントが動いている間に、コミットと PR の記録を読む。
- 記録から分からない理由を、分からないと述べる。
- 続きの質問に、図を 1 つずつ足しながら答える。

次の問題が残っています。

- 最初の返答が、1〜2 文の答えで止まりません。試験では約 810 字になりました。

次の条件では試していません。

- Codex と GitHub Copilot
- PR のあるリポジトリと、コードの多いリポジトリ
- `/how-ja` と `/why-ja` を直接呼び出す使い方

## 出典とライセンス

5 つのスキルは、[cursor/plugins](https://github.com/cursor/plugins) の pstack にある次のスキルを元に、日本語向けに作り直したものです。

- [technical-writing](https://github.com/cursor/plugins/blob/main/pstack/skills/technical-writing/SKILL.md)
- [unslop](https://github.com/cursor/plugins/blob/main/pstack/skills/unslop/SKILL.md)
- [how](https://github.com/cursor/plugins/blob/main/pstack/skills/how/SKILL.md)
- [why](https://github.com/cursor/plugins/blob/main/pstack/skills/why/SKILL.md)
- [teach](https://github.com/cursor/plugins/blob/main/pstack/skills/teach/SKILL.md)

原文は MIT License、Copyright (c) 2026 Lauren Tan です。原文のライセンスの全文は、各スキルのフォルダーの `LICENSE` にあります。

このリポジトリも MIT License で公開します。全文は [LICENSE](LICENSE) にあります。
