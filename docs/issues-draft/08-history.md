# [ドラフト] ステップ8: 履歴

## 目的

完了・スキップ・削除を履歴に残し、一覧表示とキューへの再投入ができる。

## スコープ外

- 重複検出 UI（[04-roadmap.md](../04-roadmap.md) R3）。
- 続きから再開（R4）は別 Issue 可。

## 依存前提

- キュー完了・スキップが `history` へ書けること（ステップ 1 で土台があれば本 Issue は薄くなる）。

## 実装タスク

- [ ] `GET /api/history`、`POST /api/history/:id/requeue`（03 のパスに合わせる）。
- [ ] `/history` ページ。

## API / データ契約

- [03-initial-design.md](../03-initial-design.md) §5 `history` テーブル、§6-3

## E2E 受け入れ条件

- [05-ten-step-roadmap.md](../05-ten-step-roadmap.md) ステップ 8。

## 参照

- [01-requirements.md](../01-requirements.md) §4-4

## エージェント向けメモ

- ステップ 1 と同時実装するなら、本ファイルは「差分のみ」に縮小してよい。
