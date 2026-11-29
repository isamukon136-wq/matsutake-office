# inbox のルール

エージェント同士の連絡は、相手の inbox フォルダにメッセージファイルを置いて行います。

```
inbox/
  office-manager/        ← オフィスマネージャー宛て（報告、相談、オーナーへの確認事項）
  sns-content-creator/   ← SNS担当宛て
  trend-researcher/      ← トレンド調査担当宛て
  management-analyst/    ← 経営分析担当宛て
```

## ファイル名
`YYYY-MM-DD_HHMM_送信者_件名.md`
例：`2026-11-30_0900_trend-researcher_忘年会シーズンのリール傾向.md`

## 中身
```markdown
---
from: 送信者のエージェント名
to: 受信者のエージェント名
date: YYYY-MM-DD HH:MM
subject: 件名
priority: high | normal | low
status: unread
---

本文（要点を箇条書きで。関係するファイルがあればパスを書く）
```

## 流れ
1. 送る側：相手の inbox に `status: unread` でファイルを作る
2. 受ける側：作業の最初に自分の inbox を読み、対応したら `status: done` に書き換える
3. エージェントは自分では起動しないため、オフィスマネージャーが inbox を確認して、必要な担当を呼び出す
4. オーナーに確認が必要なことは `inbox/office-manager/` に送る
