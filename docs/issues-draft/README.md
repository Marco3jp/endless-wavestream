# Issue ドラフト（仮置き）

GitHub Issue に起票する前の Markdown を置く。レビュー完了後に本起票し、**承認されたドラフトは削除してからコミット**する（運用はルート [README.md](../../README.md) 参照）。

## 通常ドラフト（ステップ 1〜9）

次の見出しを **すべて** 埋める（該当なしは「なし」と明記）。

1. **目的** — 何がユーザーにできるようになるか（1〜3文）。
2. **スコープ外** — やらないこと。
3. **依存前提** — 先にマージされているべき PR / Issue。なければ「共通基盤のみ」等。
4. **実装タスク** — チェックリスト。1〜3 日で終わる粒度。
5. **API / データ契約** — 触る REST・WS イベント・DB。未定なら仮案と「要合意」。
6. **E2E 受け入れ条件** — [05-ten-step-roadmap.md](../05-ten-step-roadmap.md) の該当ステップと接続した具体的手順。
7. **参照** — `docs/` 内の関連ファイルパス。
8. **エージェント向けメモ** — ビルドコマンド未整備の間は「ローカルで backend + frontend を別起動」等、分かった範囲だけ。

## ステップ 10（自動キュー）ドラフトのみ

- 上記テンプレを **フルでは埋めなくてよい**。
- **範囲の箇条書き・未決事項・着手時に子 Issue へ分割する旨**を本文に書く（**最大 ~10 行程度**でよい）。
- 「着手時に分割する」ルールは **このドラフトファイルにだけ** 書く（リポジトリ全体の常時ルールとして `AGENTS.md` 等には書かない）。

## ファイル一覧

| ファイル | 対応ステップ（[05](../05-ten-step-roadmap.md)） |
|---|---|
| [01-queue-core.md](./01-queue-core.md) | 1 |
| [02-tier1-playback.md](./02-tier1-playback.md) | 2 |
| [03-tier2-ytdlp-hls.md](./03-tier2-ytdlp-hls.md) | 3（含: Tier2 直後の可視化） |
| [04-tier3-extension.md](./04-tier3-extension.md) | 4 |
| [05-playback-rate.md](./05-playback-rate.md) | 5 |
| [06-fullscreen.md](./06-fullscreen.md) | 6 |
| [07-quick-ui.md](./07-quick-ui.md) | 7 |
| [08-history.md](./08-history.md) | 8 |
| [09-comment-youtube-live.md](./09-comment-youtube-live.md) | 9 |
| [10-auto-queue.md](./10-auto-queue.md) | 10（軽量ドラフト） |
