# 開発 phase 一覧

YuGiOh-Scraping の開発 phase、現 phase、各 phase の完了条件、次 phase への残件をまとめる索引。

根拠は PR #1 から #7、`tasks/todo.md`、`docs/` 配下、`README.md` の記録のみ。記録から判断できない項目は「不明」と書く。この repo には開発計画書（phase を定義した文書）が無く、以下の phase 区分は PR の記録から後付けで整理したもので、正式な phase 定義は不明。

## 現 phase

| 項目 | 内容 |
|------|------|
| 現 phase | Phase 3（運用・データ品質改善）。ただし正式な phase 判定の記録は無く、判定は不明 |
| 根拠 | PR #7（文字化けデータの再取得、2025-12-22 merge）が直近の merge。PR #3、#4、#6、#7 が自動配布の不具合とデータ品質の修正で占められている |

## phase 一覧

| phase | 内容 | 状態 | 根拠 |
|-------|------|------|------|
| 0 | スクレイピング基盤（cards、detail、FAQ の取得、TSV 化、biko 対応） | 完了 | 初期 commit（`feat: Add Yu-Gi-Oh card database scraping scripts`、`feat: Add incremental fetch and biko field support`）、`tasks/todo.md`（増分取得・biko の項目が全て完了） |
| 1 | 取得オプション拡張（`--top`、`--range`、`--ids`、引数解析の共通化） | 完了 | PR #1（2025-12-18 merge） |
| 2 | 自動配布（週次 GitHub Actions、GitHub Releases、日付バージョン、最新 3 世代保持） | 完了 | PR #2（2025-12-18 merge）、PR #3（ワークフロー修正とスキーマ文書）、PR #4（zip 生成と detail-all 命名の統一） |
| 3 | 運用・データ品質改善（TSV の列ずれ、文字化け、ブランチ保護） | 進行中 | PR #7（merge 済み）、PR #6（close、列ずれ修正。内容の反映経路は不明）、`.github/branch-protection-*.json` |
| 4 以降 | 記録なし | 不明 | - |

## 各 phase の完了条件

phase を定義した文書が無いため、完了条件は各 PR の記録から読み取れる達成内容を載せる。数値基準による完了条件は記録に無く、不明。

| phase | 完了条件（記録上の達成内容） |
|-------|------------------------------|
| 0 | cards、detail、FAQ の 3 種を取得して TSV に出力でき、既存 ID を検知する増分取得が動く。biko（備考）と `isNotLegalForOfficial` を取得できる |
| 1 | `--top N`、`--range START LENGTH`、`--ids` で取得範囲を指定できる。引数解析が `src/utils/helpers.ts` に共通化されている |
| 2 | 毎週土曜 05:00 JST に workflow が走り、前回リリースからの差分で TSV を更新して Release に tar.gz と zip を添付する。リリースノートに各 TSV の行数とスキーマ文書へのリンクが載る。初回リリース手順が `docs/INITIAL_RELEASE.md` にある |
| 3 | 配布済みの TSV に列ずれと文字化けが無く、再発防止の検証が自動化されている。後者の自動化は記録に無く、達成は不明 |

## 次 phase への残件

記録上に現れる tm ID（TASK-3、TASK-4、PR #7 本文）のみ載せる。この環境には tm の台帳（`.git/task-memory.json`）が無く、状態を確認できなかった。そのため不明項目の tm は起票していない（下記「不明点」参照）。

| 残件 | tm ID | 根拠 | 備考 |
|------|-------|------|------|
| detail-all.tsv の文字化け行の再取得 | TASK-3 | PR #7 | PR 本文では完了。台帳での状態は未確認 |
| faq-all.tsv の文字化け行の再取得 | TASK-4 | PR #7 | 同上 |
| 文字化けを生む原因の特定と再発防止（取得時の検出・検証） | 不明（未起票） | PR #7 は事後の再取得のみ | 要起票 |
| 列ずれ（PR #6 の cardInfoToTsvRow）の修正が dev に反映されたかの確認 | 不明（未起票） | PR #6 は close、PR #7 の変更ファイルに `fetch-incremental.ts` と `scripts/fix-tsv-columns.ts` がある | 要起票。反映有無は未確認 |
| TSV の列数・文字化けを検証するテストまたは CI | 不明（未起票） | `src/cards-data/parse-to-tsv.test.ts` のみ存在 | 要起票 |
| `tasks/todo.md` と tm の二重管理の解消 | 不明（未起票） | `tasks/todo.md` は初期の増分取得項目のみで更新が止まっている | 要起票 |
| docs 索引（`docs/README.md`）の維持 | 不明 | 本 PR で新設 | 保守は継続 |

## 不明点

- tm の台帳が無い。`tm ls` は空で、この checkout の `.git` は共有 checkout 側の `.git/task-memory.json` を指すが、そのファイルも存在しない。台帳の所在が分かるまで起票せず、起票すべき項目は上表の「要起票」に列挙した。
- phase を定義した計画書が無く、現 phase の正式判定と各 phase の完了判定の記録が無い。
- PR #6（列ずれ修正）が close された理由と、同内容が別経路で dev に入ったかは不明。
- Release のタグは `2026.12.xx` 形式で表示され、PR #7 本文は `2025.12.20` リリースと書くなど、年表記が記録間で食い違う。どちらが正しいかは不明。
