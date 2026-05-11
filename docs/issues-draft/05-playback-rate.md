# [ドラフト] ステップ5: 再生速度コントロール

## 目的

Tier 1〜3 すべてで、ユーザーが再生速度を変更でき、可能な範囲でプレイヤーに反映される。

## スコープ外

- サイトごとの許容レート一覧の厳密保証（取得できない場合は無言無効でよいが、UI 表示は Issue で決める）。

## 依存前提

- Tier 1〜3 の各 Adapter が存在すること（ステップ 2〜4）。

## 実装タスク

- [ ] `PlayerAdapter.setRate` の各実装（YouTube API、`playbackRate`、拡張経由の DOM 操作）。
- [ ] メイン UI のレート UI と設定の保持（`settings` またはローカル state の方針を本文で決める）。

## API / データ契約

- サーバ永続化が不要なら REST 不要。必要なら `PATCH settings`。

## E2E 受け入れ条件

- [05-ten-step-roadmap.md](../05-ten-step-roadmap.md) ステップ 5: 各 Tier で 1 本ずつ代表 URL を変えて確認。

## 参照

- [01-requirements.md](../01-requirements.md) §4-3 の表
- [03-initial-design.md](../03-initial-design.md) §7-3

## エージェント向けメモ

- Tier 3 はユーザー操作コンテキストが切れるケースがあるため、失敗時の UI を必ず書くこと。
