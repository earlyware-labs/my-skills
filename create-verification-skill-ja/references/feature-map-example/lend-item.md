# 備品を貸し出す

在庫のある備品を、借り手と返却予定日を付けて貸出中にする機能である。画面と CLI のどちらからでも貸し出せる。画面では、確定する前に入力を取り消せる。

## 含まれる動作

- `lend-open` は、画面のそれぞれの入り口から貸し出しの入力欄を開く。
- `lend-cancel` は、確定する前の入力を破棄する。
- `lend-save` は、借り手と返却予定日を保存し、備品を貸出中にする。
- `lend-cli` は、画面と同じ内容の貸し出しを端末から記録する。
- `lend-reject` は、貸出中の備品の貸し出しを断る。

## ユーザーから見た入り口

- 備品の詳細画面で `貸し出す` ボタンを選ぶ。
- 備品の一覧で備品の行にフォーカスを置き、`l` キーを押す。
- 端末で `kashidashi lend <備品> --to <借り手> --due <返却予定日>` を実行する。

## control-kashidashi での操作

前提条件:

- 貸出帳が `http://127.0.0.1:4310` で正常に動いていて、備品の一覧を開いている。
- `プロジェクター A` と `延長コード` は在庫があり、`会議用マイク` は田中に貸出中である。
- `control-kashidashi doctor` が、想定どおりの URL と使い捨てのデータフォルダーを報告する。

- **詳細画面から開く。** `プロジェクター A` を開き、`貸し出す` を選ぶ。`control-kashidashi browser click --role link --name "プロジェクター A"` と `control-kashidashi browser click --role button --name "貸し出す"` を実行する。`貸し出しの入力` という名前のダイアログが開き、`借り手` の入力欄にフォーカスがある。
- **取り消す。** 借り手を入力し、`キャンセル` を選ぶ。`control-kashidashi browser fill --role textbox --name "借り手" --value "取り消す人"` と `control-kashidashi browser click --role button --name "キャンセル"` を実行する。ダイアログが閉じ、備品の状態は `在庫あり` のままである。
- **キーボードから開く。** 一覧に戻り、`プロジェクター A` の行で `l` を押す。`control-kashidashi browser click --role link --name "備品の一覧"`、`control-kashidashi browser focus --role row --name "プロジェクター A"`、`control-kashidashi browser press --key "l"` を順に実行する。同じダイアログが開き、`借り手` は空である。
- **入力する。** 借り手と返却予定日を入力する。`control-kashidashi browser fill --role textbox --name "借り手" --value "鈴木"` と `control-kashidashi browser fill --role textbox --name "返却予定日" --value "2099-04-15"` を実行する。`確定` ボタンが有効になる。
- **確定する。** `確定` を選ぶ。`control-kashidashi browser click --role button --name "確定"` を実行する。`貸し出しました` というステータスが表示され、`プロジェクター A` の行が `貸出中` に変わる。
- **保存を確かめる。** 同じ備品を端末で表示する。`control-kashidashi cli -- kashidashi show "プロジェクター A" --format json` を実行する。終了コードは `0` で、標準出力の `borrower` は `鈴木`、`due` は `2099-04-15` である。
- **CLI から貸し出す。** 別の備品を端末で貸し出す。`control-kashidashi cli -- kashidashi lend "延長コード" --to "佐々木" --due 2099-04-20 --format json` を実行する。終了コードは `0` で、標準出力に新しい貸出 ID と `延長コード` がある。
- **貸出中の備品を画面で断る。** `会議用マイク` を開く。`control-kashidashi browser click --role link --name "会議用マイク"` と `control-kashidashi browser snapshot --aria --path artifacts/lend-item/reject.aria.txt` を実行する。スナップショットの `貸し出す` ボタンは無効で、借り手は `田中` である。
- **貸出中の備品を CLI で断る。** 同じ備品を端末で貸し出そうとする。`control-kashidashi cli -- kashidashi lend "会議用マイク" --to "佐々木" --due 2099-04-20` を実行する。終了コードは `1` で、標準エラー出力に `貸出中のため貸し出せません` と出る。続けて `control-kashidashi cli -- kashidashi show "会議用マイク" --format json` を実行する。`borrower` は `田中` のままである。
- **証拠を取る。** 備品の一覧を開き、再読み込みする。`control-kashidashi browser click --role link --name "備品の一覧"`、`control-kashidashi browser reload`、`control-kashidashi browser snapshot --aria --path artifacts/lend-item/list.aria.txt`、`control-kashidashi browser screenshot --path artifacts/lend-item/list.png` を順に実行する。どちらの証拠でも、`プロジェクター A` の借り手は `鈴木`、`延長コード` の借り手は `佐々木` である。

## 落とし穴

- 入力欄にフォーカスがあるときに `l` を押すと、ダイアログは開かず、文字が入力される。
- 借り手の名前の前後にある空白は、保存のときに取り除かれる。入力した値ではなく、表示された名前で判定する。
- `貸し出しました` の表示だけでは、保存の証明にならない。`kashidashi show` で保存された値を確かめる。
- CLI で貸し出しても、開いている画面は更新されない。再読み込みしてから判定する。
- 過去の日付を返却予定日に入れると、`確定` は有効にならない。
- `kashidashi return` で返却しても、貸出記録は残る。後片付けでは返却で済ませず、`control-kashidashi seed --reset` で初期データに戻す。証拠は残す。
