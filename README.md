# Obsidian + Codex Journaling Kit

Obsidian のデイリーノートに自由にジャーナリングを書き、Codex App の Automations で日次・週次の分析を自動追記するための最小セットです。

## できること

- 毎日のダンピング本文をそのまま残す
- Codex が `事実 / 解釈 / 認知の偏り / 次の一手` を後から整理する
- 直近の未分析ノートを取りこぼさずに補完する
- 週次レビューで `最近の変化` と `長期傾向` を分けて見る
- Obsidian Graph で人・案件・認知パターンのつながりを見る

## 想定フォルダ構成

```text
ジャーナリング/
  00_手帳の/
  01_ジャーナリング/
  01_自動分析/
  02_分析/
```

- `00_手帳の`
  - 過去の手書き手帳の文字起こし
- `01_ジャーナリング`
  - Obsidian の日次ノート
- `01_自動分析`
  - Codex App に貼るプロンプト
- `02_分析`
  - 週次レビューの保存先

## セット内容

- `01_自動分析/codex_app_daily_automation_prompt_final.md`
- `01_自動分析/codex_app_weekly_review_prompt.md`
- `01_ジャーナリング/999_タグ辞書.md`
- `AUTOMATION-SETUP.md`
- `SECURITY.md`

## 前提

- ジャーナリング本文は `自由なダンピング` 前提です
- テンプレート準拠は不要です
- 構造化は Codex が後から行います

## 使い方

1. Obsidian で Vault を開く
2. 日次ノートを `01_ジャーナリング` に作る
3. 本文を自由に書く
4. Codex App の日次 Automation を設定する
5. Codex が `## Codex分析` を追記する
6. 週次 Automation で `02_分析` に週次レビューを保存する

詳しい設定は `AUTOMATION-SETUP.md` を見てください。
