# endless-wavestream

自宅 LAN 上で動かす、**URL 一本でキューに積めるプラットフォーム横断プレイヤー**。ながら聴きの前提として、エピソード切替に人間操作を要求しない。バックエンドは **Go + SQLite**、フロントは **Vite + React + TypeScript**、DRM サイト用に **Chrome 拡張（Tier 3）** を想定している。

## ドキュメント

| パス | 内容 |
|------|------|
| [docs/README.md](docs/README.md) | 設計ドキュメント索引 |
| [docs/05-ten-step-roadmap.md](docs/05-ten-step-roadmap.md) | **10 段階の実装順と E2E 完了条件** |
| [docs/03-initial-design.md](docs/03-initial-design.md) | 初期実装の API・データモデル・UI 骨子 |
| [docs/issues-draft/README.md](docs/issues-draft/README.md) | Issue ドラフトの書き方 |

## エージェント

[AGENTS.md](AGENTS.md) を参照。

## 次セッション（基盤セットアップ）

**未着手**: Go モノレポ、`pnpm` フロント、`embed.FS`、最小 `main`、CI の有無などは次セッションで追加する。現時点では **設計と Issue ドラフトのみ**がリポジトリに含まれる。

## Issue ライフサイクル（承認後の流れ）

1. `docs/issues-draft/*.md` をレビューし、内容を確定する。  
2. GitHub Issue を起票する（本文はドラフトをコピーしてよい）。  
3. 承認済みのドラフト Markdown は **削除**する（履歴は Git と GitHub Issue に残る）。  
4. コミットする。  
5. Pull Request を開く。

ドラフトのテンプレ差分（ステップ 10 の軽量枠など）は [docs/issues-draft/README.md](docs/issues-draft/README.md) に書いてある。

## ライセンス

（未設定の場合は別途 `LICENSE` を追加する。）
