# エージェント向け開発メモ

このリポジトリ **endless-wavestream** は、LAN 内で動かす「プラットフォーム横断の手動キュー＋ながら再生」アプリである。設計の正本は [docs/README.md](docs/README.md)。

## 読む順番

1. [docs/01-requirements.md](docs/01-requirements.md) — 必達条件とスコープ境界  
2. [docs/05-ten-step-roadmap.md](docs/05-ten-step-roadmap.md) — 実装順と E2E 単位  
3. 担当 Issue が指す [docs/03-initial-design.md](docs/03-initial-design.md) の該当節  

## Issue を実装するときの DoD

- **strict_e2e**: その Issue の説明に書いた **E2E 受け入れ条件**をすべて満たす（後続 Issue の未完成に依存した完了にしない）。
- **スコープ外**に書いたことを触らない。必要なら別 Issue へ。
- **依存前提**を満たさない状態でマージしない（ブロックなら PR 本文に明示）。
- 外部サービスに依存する手順は、**再現可能な手順**を PR 説明に残す（秘密情報は書かない）。

## 依存の考え方

- 共通基盤（SQLite スキーマ・キュー REST・WebSocket イベント形・`PlayerAdapter`）だけ先行。それ以外は [docs/issues-draft/](docs/issues-draft/) の該当ドラフトに沿って縦切りする。

## コードとレビュー

- 既存の言語・ディレクトリ構成に合わせる（未整備の間は PR で合意形成）。
- 設計ドキュメントと矛盾するなら、**要件（01）とロードマップ（05）を先に更新**し、03 を追随させる。

## 載せないこと

- 特定ステップだけで効く運用ルール（例: あるドラフト Issue の分割方針の全文）は **ここに複製しない**。該当 Issue / ドラフト Markdown を正とする。
