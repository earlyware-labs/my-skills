# 貸出記録を CSV に書き出す

貸出記録を CSV ファイルに保存する機能である。すべての記録、貸出中の記録、1 つの備品の記録のどれかを選べる。書き出しても、貸出記録は変わらない。

## 含まれる動作

- `export-all` は、すべての貸出記録を書き出す。
- `export-on-loan` は、貸出中の記録だけを書き出す。
- `export-item` は、1 つの備品の記録だけを書き出す。
- `export-empty` は、対象の記録がないことを知らせ、ファイルを作らない。
- `export-cli` は、画面と同じ内容のファイルを端末から書き出す。
- `export-keep-existing` は、CLI の出力先にファイルがあれば、上書きせずに断る。

## ユーザーから見た入り口

- 貸出記録の画面で `CSV に書き出す` ボタンを選ぶ。
- 備品の詳細画面で `その他` メニューを開き、`この備品の記録を書き出す` を選ぶ。
- 端末で `kashidashi export --out <ファイル>` を実行する。貸出中の記録に絞るときは `--status on-loan` を付ける。

## control-kashidashi での操作

前提条件:

- 貸出帳が `http://127.0.0.1:4310` で正常に動いていて、備品の一覧を開いている。
- 貸出記録は初期データの 3 件だけである。`会議用マイク` が 2 件、`プロジェクター A` が 1 件で、`延長コード` の記録はない。
- `artifacts/export-loans/` に、前回の CSV ファイルが残っていない。
- `control-kashidashi doctor` が、想定どおりの URL とデータフォルダーを報告する。

- **設定を開く。** 貸出記録の画面で `CSV に書き出す` を選ぶ。`control-kashidashi browser click --role link --name "貸出記録"` と `control-kashidashi browser click --role button --name "CSV に書き出す"` を実行する。`書き出しの設定` という名前のダイアログが開き、`すべての記録` が選ばれている。
- **すべて書き出す。** `書き出す` を選ぶ。`control-kashidashi browser click --role button --name "書き出す" --save-download artifacts/export-loans/all.csv` を実行する。`3 件を書き出しました` というステータスが表示される。
- **ファイルの中身を確かめる。** 保存したファイルを読む。`control-kashidashi csv --path artifacts/export-loans/all.csv` を実行する。列名は `備品,借り手,返却予定日,状態` で、記録は 3 行ある。
- **貸出中だけを書き出す。** もう一度設定を開き、`貸出中の記録` を選んで書き出す。`control-kashidashi browser click --role button --name "CSV に書き出す"`、`control-kashidashi browser click --role radio --name "貸出中の記録"`、`control-kashidashi browser click --role button --name "書き出す" --save-download artifacts/export-loans/on-loan.csv`、`control-kashidashi csv --path artifacts/export-loans/on-loan.csv` を順に実行する。記録は `会議用マイク` と `田中` の 1 行だけである。
- **詳細画面から書き出す。** `会議用マイク` の `その他` メニューから書き出す。`control-kashidashi browser click --role link --name "備品の一覧"`、`control-kashidashi browser click --role link --name "会議用マイク"`、`control-kashidashi browser click --role button --name "その他"`、`control-kashidashi browser click --role menuitem --name "この備品の記録を書き出す" --save-download artifacts/export-loans/item.csv`、`control-kashidashi csv --path artifacts/export-loans/item.csv` を順に実行する。記録は 2 行で、備品はどちらも `会議用マイク` である。
- **記録のない備品を書き出す。** `延長コード` で同じメニューを選ぶ。`control-kashidashi browser click --role link --name "備品の一覧"`、`control-kashidashi browser click --role link --name "延長コード"`、`control-kashidashi browser click --role button --name "その他"`、`control-kashidashi browser click --role menuitem --name "この備品の記録を書き出す"`、`control-kashidashi browser downloads --format json` を順に実行する。`書き出す記録がありません` というステータスが表示され、ダウンロードの一覧は前の 3 件から増えない。
- **CLI から書き出す。** 端末ですべての記録を書き出す。`control-kashidashi cli -- kashidashi export --out artifacts/export-loans/cli.csv` と `control-kashidashi csv --path artifacts/export-loans/cli.csv` を実行する。書き出しの終了コードは `0` で、列名と 3 行の記録は `all.csv` と同じである。
- **既存のファイルを守る。** 同じ出力先に、貸出中の記録だけを書き出そうとする。`control-kashidashi cli -- kashidashi export --status on-loan --out artifacts/export-loans/cli.csv` を実行する。終了コードは `1` で、標準エラー出力に `出力先のファイルがすでにあります` と出る。続けて `control-kashidashi csv --path artifacts/export-loans/cli.csv` を実行する。記録は 3 行のままである。
- **証拠を取る。** 貸出記録の画面を開く。`control-kashidashi browser click --role link --name "貸出記録"`、`control-kashidashi browser snapshot --aria --path artifacts/export-loans/records.aria.txt`、`control-kashidashi browser screenshot --path artifacts/export-loans/records.png` を順に実行する。どちらの証拠にも貸出帳の名前と元の 3 件の記録があり、CSV ファイルの中身と照合できる。

## 落とし穴

- 件数のステータスは、ダウンロードが終わる前に表示される。決まった秒数を待たず、`--save-download` のコマンドが終わるのを待ってからファイルを読む。
- ファイルの先頭には BOM が付く。BOM を取り除かずに読むと、最初の列名が `備品` と一致しない。`control-kashidashi csv` は BOM を取り除く。
- 記録の並び順は決まっていない。行の位置ではなく、備品と借り手の組で照合する。
- 「備品を貸し出す」の手順を先に実行すると、記録の件数が増える。`control-kashidashi seed --reset` で戻してから始める。
- 前回の `cli.csv` が残っていると、最初の CLI の書き出しが失敗する。前回の証拠は消さず、別の場所に移してから始める。
