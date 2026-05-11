# [ドラフト] ステップ3: Tier 2（yt-dlp + HLS プロキシ + hls.js）および再生経路可視化

## 目的

- yt-dlp で取得したマニフェストを **バックエンドプロキシ**経由で `hls.js` 再生する。
- DRM や解決失敗時に `extension_tab` へ降格するサーバ処理。
- **Tier 2 完了直後の最小可視化**: 現在の再生経路（Tier）と、直近のフォールバック理由をユーザーが読める UI（バナー・1 行テキスト等で可）。

## スコープ外

- Tier 3 のタブ操作。
- マニフェスト書換の高度最適化（まず動くこと優先）。

## 依存前提

- [02-tier1-playback.md](./02-tier1-playback.md) 完了。`PlayerAdapter` に `HlsVideoAdapter` を追加できること。

## 実装タスク

- [ ] `POST /api/items/:id/resolve` と `resolution_status` / `resolved_at` の更新。
- [ ] `GET /api/stream/:itemId/manifest.m3u8` と `segment` プロキシ、許可ホストの SSRF 対策（03 §6-4）。
- [ ] `HlsVideoAdapter` と TTL 超過時の再解決。
- [ ] UI: 現在 Tier + 直近理由（例: `embed denied → Tier2`, `DRM → Tier3候補`）。

## API / データ契約

- [03-initial-design.md](../03-initial-design.md) §6-4, §7-3, §7-6

## E2E 受け入れ条件

- [05-ten-step-roadmap.md](../05-ten-step-roadmap.md) ステップ 3 本文 + 「直後の可視化」の E2E を同一 PR または直列 PR で満たす。

## 参照

- [02-research.md](../02-research.md) §2-3

## エージェント向けメモ

- 外部ネットワークに依存するテストは、**サンプル m3u8 をリポジトリに置けるか**は別 Issue で検討。まず手元 URL で手動 E2E 記載を必須とする。
