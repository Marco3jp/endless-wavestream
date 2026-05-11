# [ドラフト] ステップ1: キュー操作全般（永続化・WebSocket）

## 目的

URL をキューに積み、並び替え・削除・先頭挿入・スキップ・割り込み（スタック復帰）が **単一ユーザー・LAN 前提**で動き、状態が SQLite に残り、接続クライアントへ WebSocket で伝わるようにする。

## スコープ外

- YouTube / yt-dlp / 拡張による実再生（プレイヤーはモックまたは最小の「現在 item ID 表示」でよい）。
- 認証・マルチユーザー。
- 本番用 systemd パッケージング（スクリプト雛形のみ可）。

## 依存前提

- なし（リポジトリ最初の縦切り）。Go + SQLite + Chi + coder/websocket の骨格は **本 Issue と同じ PR で最小限用意してよい**。

## 実装タスク

- [ ] `items` / `queue_items`（割り込み列は `paused_for_interrupt` と `interrupts_id`）のスキーマとマイグレーション（`CREATE TABLE IF NOT EXISTS`）。
- [ ] `POST /api/queue`（URL 末尾追加）、`PATCH` 並び替え、`DELETE`、`POST .../insert-next`、`POST .../skip`、`POST .../complete`、`POST .../play-now` のうち、03-initial-design に合わせた最小セット。
- [ ] `GET /api/ws` と `queue_updated` 等の broadcast。
- [ ] メイン画面の最小 UI: キュー一覧 + URL 入力 + 上記 API 呼び出し。

## API / データ契約

- REST: [03-initial-design.md](../03-initial-design.md) §6-2 を正。未実装エンドポイントは 501 ではなく **スコープから外すか** Issue 本文で明示。
- WebSocket: `queue_updated` ペイロードは **キュー全体スナップショット**（03 と同じ方針）。

## E2E 受け入れ条件

- [05-ten-step-roadmap.md](../05-ten-step-roadmap.md) ステップ 1 の箇条書きをすべて手動で満たす（再生はダミーで可だが、**complete / skip が次アイテム選択に進む**ことは実装する）。

## 参照

- [01-requirements.md](../01-requirements.md) §4-1, §4-2, §4-6
- [03-initial-design.md](../03-initial-design.md) §5, §6-2, §6-6, §7-1（レイアウトは最小で可）

## エージェント向けメモ

- 次セッションでモノレポとビルドが整うまで、起動方法は PR 説明に 1 段落書くこと。
