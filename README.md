# my-skills

日本語で使うエージェント向けのスキルを 9 つ収めています。Claude Code、Codex、GitHub Copilot で使えます。

| スキル | 用途 |
|---|---|
| [technical-writing-ja](technical-writing-ja/SKILL.md) | 日本語の技術文書を書く、直す、レビューする。README、設計書、手順書、PR の説明文、コミットメッセージを対象とする |
| [unslop-ja](unslop-ja/SKILL.md) | 日本語の文章から AI 特有の癖を取り除く。文章の種類は問わない |
| [how-ja](how-ja/SKILL.md) | コードベースを調べ、仕組みや処理の流れを日本語で説明する |
| [why-ja](why-ja/SKILL.md) | コードや設計が今の形になった理由を、コミットと PR の記録から調べて日本語で説明する |
| [teach-ja](teach-ja/SKILL.md) | `how-ja` と `why-ja` で調べた結果を、一つの平易な説明にまとめて日本語で教える |
| [bro-ja](bro-ja/SKILL.md) | エージェントの直前の返答を、専門用語を使わない平易な日本語で言い直す |
| [create-verification-skill-ja](create-verification-skill-ja/SKILL.md) | アプリをユーザーと同じように動かして確かめる手順を、そのリポジトリ専用の検証スキルとして生成する |
| [maintain-verification-skill-ja](maintain-verification-skill-ja/SKILL.md) | 生成した検証スキルと機能マップを点検し、アプリの現状に合わせて直す |
| [delegate-review](delegate-review/SKILL.md) | 成果物の作成を別のエージェントに任せ、さらに別のエージェントのレビューを通してから仕上げる |

`technical-writing-ja` は、扱うすべての文書に `unslop-ja` を適用します。`technical-writing-ja` を使うときは、`unslop-ja` も入れます。

`teach-ja` は、`how-ja`、`why-ja`、`unslop-ja` の `SKILL.md` を読んで使います。`teach-ja` を使うときは、この 3 つも同じフォルダーに入れます。

`delegate-review` は、作成役に Claude Code、レビュー役に Codex を使います。`claude` と `codex` のコマンドが要ります。[Herdr](https://github.com/herdrdev/herdr) の中で使うと、作成役とレビュー役がペインで動きます。

## インストールする

インストールには [skills](https://github.com/vercel-labs/skills) を使います。Node.js が必要です。

次のコマンドを実行します。

```
npx skills add earlyware-labs/my-skills -g -a claude-code codex github-copilot -s '*'
```

skills は、9 つのスキルを次のフォルダーに入れます。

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

`bro-ja` も、名前を指定したときだけ動きます。直前の返答が分かりにくいときに、`/bro-ja` と入力します。Codex では `$bro-ja` です。

`create-verification-skill-ja` と `maintain-verification-skill-ja` も、名前を指定したときだけ動きます。検証スキルを作りたいリポジトリで `/create-verification-skill-ja` と入力します。検証スキルは、そのリポジトリの `.claude/skills/verify-<アプリ名>/` にできます。Claude Code と GitHub Copilot は、どちらもこの場所を読みます。

## delegate-review を自動で使う

`delegate-review` を入れただけでは、エージェントが自分で作業を進めて、スキルを使わないことがあります。対象の依頼で毎回使わせるには、[delegate-review/always-on.md](delegate-review/always-on.md) の決まりを、エージェントが毎回読む指示ファイルに入れます。

指示ファイルは、すべてのプロジェクトの会話に効きます。対象は、ファイルを新しく作る依頼と、大きく書き換える依頼です。

指示ファイルがすでにあるときは、次のコマンドを実行せず、同じ内容をファイルの末尾に足します。

Claude Code では、`~/.claude/CLAUDE.md` から決まりを取り込みます。macOS、Linux、Windows の Git Bash で、次のコマンドを実行します。

```
echo '@~/.claude/skills/delegate-review/always-on.md' > ~/.claude/CLAUDE.md
```

GitHub Copilot CLI では、決まりを `~/.copilot/copilot-instructions.md` にコピーします。このファイルは別のファイルを取り込めないので、`always-on.md` を更新したら、コピーし直します。

```
cp ~/.agents/skills/delegate-review/always-on.md ~/.copilot/copilot-instructions.md
```

確実に使わせたい依頼では、`/delegate-review 依頼の内容` のようにスキルを指定します。

## スキルを編集する

スキルを編集するマシンでは、skills を使わず、エージェントのフォルダーからこのリポジトリへリンクを張ります。リポジトリを編集すると、どのエージェントにもその場で反映されます。

リンクを張ったマシンでは、このリポジトリを対象に `npx skills add` を実行しません。skills がリンクを通して、リポジトリのファイルを上書きするおそれがあります。

Windows の PowerShell では、リポジトリのフォルダーで次のコマンドを実行します。

```
foreach ($s in "technical-writing-ja", "unslop-ja", "how-ja", "why-ja", "teach-ja", "bro-ja", "create-verification-skill-ja", "maintain-verification-skill-ja", "delegate-review") {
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
	ln -s "$PWD/technical-writing-ja" "$PWD/unslop-ja" "$PWD/how-ja" "$PWD/why-ja" "$PWD/teach-ja" "$PWD/bro-ja" "$PWD/create-verification-skill-ja" "$PWD/maintain-verification-skill-ja" "$PWD/delegate-review" "$d/"
done
```

## 出典とライセンス

`delegate-review` を除く 8 つのスキルは、[cursor/plugins](https://github.com/cursor/plugins) の pstack にある次のスキルを元に、日本語向けに作り直したものです。

- [technical-writing](https://github.com/cursor/plugins/blob/main/pstack/skills/technical-writing/SKILL.md)
- [unslop](https://github.com/cursor/plugins/blob/main/pstack/skills/unslop/SKILL.md)
- [how](https://github.com/cursor/plugins/blob/main/pstack/skills/how/SKILL.md)
- [why](https://github.com/cursor/plugins/blob/main/pstack/skills/why/SKILL.md)
- [teach](https://github.com/cursor/plugins/blob/main/pstack/skills/teach/SKILL.md)
- [bro](https://github.com/cursor/plugins/blob/main/pstack/skills/bro/SKILL.md)
- [create-verification-skill](https://github.com/cursor/plugins/blob/main/pstack/skills/create-verification-skill/SKILL.md)
- [maintain-verification-skill](https://github.com/cursor/plugins/blob/main/pstack/skills/maintain-verification-skill/SKILL.md)

原文は MIT License、Copyright (c) 2026 Lauren Tan です。原文のライセンスの全文は、各スキルのフォルダーの `LICENSE` にあります。

このリポジトリも MIT License で公開します。全文は [LICENSE](LICENSE) にあります。
