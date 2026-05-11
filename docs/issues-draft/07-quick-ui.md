# [ドラフト] ステップ7: 補助 UI（/quick）

## 目的

スマホ想定の軽量 UI から **末尾追加 / 次に再生 / 今すぐ割り込み** ができ、メイン UI に WebSocket で即反映される。

## スコープ外

- `registerProtocolHandler` 等の共有強化（[04-roadmap.md](../04-roadmap.md) R2）。
- メイン UI のスマホ最適化。

## 依存前提

- ステップ 1 の WebSocket とキュー API が安定していること。

## 実装タスク

- [ ] `/quick` ページと大きめボタン UI。
- [ ] `/quick?url=` クエリ初期値（[03-initial-design.md](../03-initial-design.md) §7-2）。
- [ ] `manifest.webmanifest` 最小（PWA インストール可能まで任意）。

## API / データ契約

- 既存 REST のみ使用。新規エンドポイントが必要なら理由を書く。

## E2E 受け入れ条件

- [05-ten-step-roadmap.md](../05-ten-step-roadmap.md) ステップ 7。実機または DevTools デバイスモードで操作確認。

## 参照

- [01-requirements.md](../01-requirements.md) §4-5

## エージェント向けメモ

- 同一オリジンで `/quick` が開けること（リバースプロキシ設定があれば README に）。
