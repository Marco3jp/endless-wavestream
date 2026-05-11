# [ドラフト] ステップ4: Tier 3（Chrome 拡張）と再生不可ポリシー

## 目的

- MV3 拡張が `externally_connectable` 経由で本体と連携し、別タブで公式プレイヤーを再生・`ended` をサーバへ返す。タブ再利用で連鎖再生を維持。
- **再生不可アイテム**（期限切れ・地域・拡張未導入等）について、キューが黙って止まらないよう **設定可能なポリシー**（例: 自動スキップ / 停止して通知）を実装する。

## スコープ外

- Chrome Web Store 公開。
- コメントオーバーレイ（ステップ 9）。

## 依存前提

- [03-tier2-ytdlp-hls.md](./03-tier2-ytdlp-hls.md) 完了。`extension_tab` 判定がサーバに存在すること。

## 実装タスク

- [ ] `ExtensionTabAdapter` と `POST /api/extension/play` / `POST /api/extension/event`。
- [ ] コンテンツスクリプトの `video` 監視（最低 TVer + YouTube で検証計画を Issue 本文に書く）。
- [ ] `settings` または同等で「再生不可時の挙動」を保持。
- [ ] UI: 拡張未インストール時の案内。

## API / データ契約

- [03-initial-design.md](../03-initial-design.md) §6-5, §7-4

## E2E 受け入れ条件

- [05-ten-step-roadmap.md](../05-ten-step-roadmap.md) ステップ 4 を満たす。TVer の **配信期限切れ直前/切れ後**の挙動をテスト観点に含める（実 URL は共有不要、手順だけで可）。

## 参照

- [02-research.md](../02-research.md) §2-4

## エージェント向けメモ

- `manifest.json` の `matches` は開発時のオリジンと一致させること。
