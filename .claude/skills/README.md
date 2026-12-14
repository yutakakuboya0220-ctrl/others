# 導入スキル一覧

導入日: 2026-12-14。いずれもMITライセンスで、各フォルダに原典のLICENSEを同梱しています。

| スキル | 用途 | 出典（取得時のコミット） |
|---|---|---|
| grill-me / grilling | 計画・意思決定を質問攻めで詰める。`/grill-me` で起動（自動起動しない）。grilling は「詰めて」等の依頼で自動起動もあり | mattpocock/skills @ dc4eb4d |
| pricing | 価格・プラン設計、値上げ、支払意思額の調査 | coreyhaines31/marketingskills @ 64d38bd |
| content-strategy | 発信テーマの優先順位付け、編集カレンダー | coreyhaines31/marketingskills @ 64d38bd |
| video-lens | YouTube動画の要約をHTMLレポートで作成 | kar2phi/video-lens @ d89286f |

## 確認結果（安全面）
- grill-me / grilling / pricing / content-strategy: 指示文（Markdown）のみ。スクリプト・外部通信なし。
- video-lens: Pythonスクリプトあり。通信先はYouTube、PyPI（初回の導入時、要同意）、GitHub（1日1回の更新確認）。
  共有リンク作成（作者運営の video-lens.org へアップロード）は、ユーザーが「share」と頼んだ時のみ、規約同意後に実行される設計。
  依存パッケージは ~/.local/share/video-lens/venv に入り、システムのPythonは変更しない。レポートは ~/Downloads/video-lens/reports/ に保存。

## 原典からの変更点
- video-lens/SKILL.md: スクリプト探索パスに `./.claude` を追加（原典はホーム配下のみ探索するため、このリポジトリ内に置いた場合に動かない）。
