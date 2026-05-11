# [ドラフト] ステップ2: Tier 1 再生（YouTube + 音声）

## 目的

YouTube URL を **IFrame Player API** で再生し、音声直リンを `<audio>` で再生する。終了時にキューが **自動で次へ**進む。埋め込み拒否等は **Tier 2 へフォールバック**するフックまで含める（Tier 2 本体は別 Issue）。

## スコープ外

- Tier 2 の HLS プロキシ実装（フォールバック先の URL 解決はスタブ可だが、イベントは飛ばす）。
- Tier 3。

## 依存前提

- [01-queue-core.md](./01-queue-core.md) 相当が完了し、`PlayerAdapter` 相当の差し込み口が存在すること。

## 実装タスク

- [ ] `YouTubeEmbedAdapter`: cue/play/pause、`onStateChange` ENDED、`onError` 101/150 で `fallback_required`。
- [ ] `AudioFileAdapter`: 直リン再生と ENDED。
- [ ] メタ: YouTube oEmbed、音声は HEAD 相当（03 のフロー）。
- [ ] 初回ユーザー操作による再生開始（自動再生ポリシー）。

## API / データ契約

- `items.source_kind`: `youtube_embed` / `audio_file`。
- メタ失敗時もキュー行は残る（01-requirements の方針）。

## E2E 受け入れ条件

- [05-ten-step-roadmap.md](../05-ten-step-roadmap.md) ステップ 2 を満たす代表 URL で確認。

## 参照

- [02-research.md](../02-research.md) §1-1, §2-1, §2-2, §3
- [03-initial-design.md](../03-initial-design.md) §7-3, §7-5

## エージェント向けメモ

- `origin` クエリと `allow="autoplay"` を忘れないこと（02-research）。
