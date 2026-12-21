# horse_race_advisor

Claude Code の Routine（スケジュール済みタスク）で、JRA の当日レースの馬券予想を実行するためのルール集である。プログラムは含まず、予想の手順・判断基準と、過去の予想から得た反省点を Markdown で管理する。

## ファイル構成

| ファイル | 内容 |
| --- | --- |
| [rules/prediction_method.md](rules/prediction_method.md) | 予想の手順（レースの絞り込み → 複勝率の算出 → 買い目の作成）と判断基準 |
| [rules/prediction_lessons.md](rules/prediction_lessons.md) | 過去の予想の振り返りから得たルール。各項目に根拠となったレースの事例を添えている |
| [rules/course_analytics.md](rules/course_analytics.md) | 競馬場・距離ごとのコース特性（枠順、ペース、血統の傾向） |
| [rules/course_comment.md](rules/course_comment.md) | 競馬場ごとの脚質・枠順の有利不利の要点 |
| [rules/jockey.md](rules/jockey.md) | 騎手ごとの得意・不得意（コース、季節、距離、脚質） |
| [prediction_records/](prediction_records/) | 過去の予想と結果の記録。開催日ごとに1ファイル（predictions_YYYYMMDD.md）で、予想の後にレース結果と振り返りを追記している |

prediction_method.md が予想全体の手順を定め、rules 内の残りのファイルはその判断材料になる。prediction_records は判断材料ではなく記録であり、振り返りで得た教訓は prediction_lessons.md に移す。

## Routine での使い方

Routine の対象リポジトリにこのリポジトリを指定し、次のプロンプトを登録する。

```text
netkeibaやYahooスポーツナビ、https://github.com/rftgy-bow/horse_race_advisor の「rules」フォルダ内のmdファイルを活用して、本日13:00以降の競馬レースの馬券予想をお願いします。

- 予算：5,000円
- 方針：的中率よりも回収率を重視
- 手順・判断基準：rules/prediction_method.md に従う
- 過去の反省点：rules/prediction_lessons.md を反映する
- 予想の保存：prediction_records/predictions_YYYYMMDD.md（YYYYMMDD は本日の日付）に保存し、コミットしてプッシュする
```

予算と方針はプロンプトで渡す。手順や判断基準を変えたいときは、プロンプトではなく rules 内のファイルを編集する。

Routine の実行環境は実行後に破棄されるため、予想はファイルに保存するだけでは残らない。プロンプトでコミットとプッシュまで指示している。

実行は開催日（主に土・日曜）の12時台に設定するとよい。当日の午前のレース結果を馬場傾向の判断に使うため（prediction_method.md の「当日傾向の更新」）、13:00に近いほど材料が増える。また、実行環境の時計が UTC の場合、日本時間9:00より前に実行すると「本日」が前日と解釈されるおそれがある。

出馬表やオッズは netkeiba と Yahoo!スポーツナビから取得する。実行環境からこれらのサイトにアクセスできる必要がある。

## ルールの追加・更新

- 過去の予想と結果は prediction_records フォルダに保存する。ファイル名は predictions_YYYYMMDD.md（YYYYMMDD は開催日）とし、レース後に結果と振り返りを同じファイルに追記する。
- 予想を振り返って得た教訓は、prediction_lessons.md の末尾に番号を続けて追記する。見出しには「何をどうするか」を書き、根拠となったレースを事例として添える。
- prediction_method.md は prediction_lessons.md の項目を番号で参照している（例：「12.」）。既存の項目の番号は振り直さない。

## 注意

このリポジトリの予想は的中や利益を保証しない。馬券の購入は自己責任で行う。
