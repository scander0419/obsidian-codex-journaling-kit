# Codex App Automation Setup

このドキュメントは、`Codex App` と `Obsidian` を使ってジャーナリング分析を再現するための設定手順です。

## 1. Obsidian 側

- Vault は `ジャーナリング` ルートを開く
- Daily Notes の保存先は `01_ジャーナリング`
- テンプレートは不要
- 本文は自由にダンピングする

推奨ノート例:

```md
# 2026-06-21

今日は会議のあとを引きずった。
責められたわけではないかもしれないが、かなりしんどかった。

## Codex分析
```

## 2. Codex App 側

### プロジェクト

- `ジャーナリング` ルート全体をプロジェクトとして開く

### 権限

- 対象ノートへ追記できる書き込み権限を許可する
- `read-only` では動かない

## 3. 日次 Automation

- Project:
  - `ジャーナリング` ルート
- Schedule:
  - Daily
- Execution:
  - local project
- Prompt:
  - `01_自動分析/codex_app_daily_automation_prompt_final.md` の全文

### 日次の対象ロジック

- `今日` のノートが未分析なら対象
- さらに `今日より前` のノートのうち、もっとも新しい `未分析ノート` も対象
- 両方あれば両方分析する
- 対象がなければ何もしない

## 4. 週次 Automation

- Project:
  - `ジャーナリング` ルート
- Schedule:
  - Weekly
- Execution:
  - local project
- Prompt:
  - `01_自動分析/codex_app_weekly_review_prompt.md` の全文

### 週次の出力先

- `02_分析/weekly-review-YYYY-MM-DD.md`

### 週次の分析方針

- 主対象は `直近7日`
- ただし比較対象として `00_手帳の` と `01_ジャーナリング` の全履歴を参照する
- 目的は全件要約ではなく、`最近の変化` と `長期傾向` を分けること
