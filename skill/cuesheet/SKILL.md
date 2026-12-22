---
name: cuesheet
description: 派工前先看額度。要把工作交給 Codex（Astra、Sol）、agy／Gemini（Neon、Helium）或其他本機 AI 代理之前，或使用者問「還剩多少額度」「該用哪個模型」「誰還有額度」時使用。執行 CueSheet 讀三端（Claude Code、Codex、agy）的即時額度，依剩餘量選代理。
---

# CueSheet：派工前看額度

## 1. 讀額度

```powershell
python "{{CUESHEET_HOME}}\cue.py" --max-age 600 --json
```

- 10 分鐘內查過就用快取，不會重查；要最新數字就拿掉 `--max-age 600`（約 10～20 秒）。
- 只看 `agents` 陣列：每個代理有 `remaining_percent`（相關額度裡剩最少的那個）、`level`（`ok`／`low`／`exhausted`／`unknown`）、`resets_at`（UTC）、`notes`。
- `remaining_percent` 為 `null` 代表**讀不到**，不是 0。不要自己猜數字，照 `notes` 講原因。
- 只想確認單一代理：`python "{{CUESHEET_HOME}}\cue.py" --agent astra --max-age 600`，結束碼 0 正常、1 偏低、2 用完、3 未知。

## 2. 選代理

依 `agents.json` 的 id。首選和備選放在不同額度組，首選偏低時備選才接得上。括號裡是 Artificial Analysis（AA）指數與每題成本，2026-12-22 版；榜單會變，不確定時先跑下面的 `cue tiers`。

| 工作類型 | 首選 | 首選偏低或用完時 |
|---|---|---|
| 最難的工作、整合、寫檔、最後判斷 | `claude`（主控自己）：Opus 5.6 medium（59，$1.62），更難用 high（61，$2.20） | 先告訴使用者，再派 `astra` |
| 深度查重、資料驗收、第二意見（要和主控不同家） | `astra`：Codex `gpt-6.3-astra`，強度 high（58，$2.39） | `neon`：agy `gemini-4-neon-high`（57，$4.39） |
| 一般、要判斷但不難的工作 | `sol`：Codex `gpt-6.2-sol`，強度 medium（48，$0.47） | `neon`：agy `gemini-4-neon-medium`（51，$2.18） |
| 大量、規則明確、不需要判斷的整理（目錄掃描、欄位整理） | `helium`：agy `gemini-helium-medium`（40，$0.91） | `sol`：Codex `gpt-6.2-sol`，強度 low（36，$0.22） |

agy 的強度寫在模型 id 裡；Codex 用 `-m gpt-6.3-astra -c model_reasoning_effort="high"` 指定。每題成本是 API 牌價算的，同一家訂閱裡比較才準，跨家只能參考。

不要用的（除非使用者指定）：
- Opus 5.5、Fable 5.2：Opus 5.6 low 就有 59 分、$1.44。Opus 5.5 medium 只有 45 分、$2.91；Fable 5.2 max 62 分要 $32.63，Opus 5.6 xhigh 同分只要 $3.48。
- Carbon（`gemini-4-carbon-*`）：最高的 high 是 55 分、$8.80，不如 Neon high。
- Hydrogen（`gemini-4-hydrogen-*`）：每個強度都有 Neon 或 Helium 可以用差不多或更低的成本拿到同分或更高分。
- Luna（`gpt-6-luna`）：max 只有 24 分、$0.27，同一份 Codex 額度裡 Sol low 有 36 分、$0.22。
- Argon、Gemini 3.8 Flash：agy 已經下架。舊指令寫到它們的，照上表換。

要比較模型能力和成本時，用 `python "{{CUESHEET_HOME}}\cue.py" rank <模型> --effort <強度>`：每個榜一張表，列出同等級或更強、更省、使用者能不能用。不同榜的分數不能相加，回報時要說是哪個榜。

要知道「某個分數上下有哪些模型能用」，用 `python "{{CUESHEET_HOME}}\cue.py" tiers`：依 Artificial Analysis 指數分成 L1（55 以上）、L2（50）、L3（45）、L4（35）、L5，只列使用者訂閱裡有的模型。難的任務找等級不低於目前模型的；簡單的任務從低等級往上找，省下高階模型的額度。回報時要說分數來自 Artificial Analysis。

接力預設三棒：Claude Opus 5.6 medium（AA 59）→ Astra high（58）→ Neon high（57）。三個分屬不同額度，都是 L1、分數相近，所以互為替補。

規則：
- 別人額度不夠時，不要降級改派低強度（low）的模型去做難的工作。
- `level` 是 `exhausted` 的代理不要派工。改派同等級的替補，並在回覆裡說一句為什麼換。
- `low`（低於 20%）的代理只派短任務。大任務改派同等級的替補，或等 `resets_at` 之後再派。
- Astra、Sol、Luna 共用 Codex 的 `codex` 額度，一個偏低其他的也一樣，不能互相替補。
- Neon、Helium 和其他 Gemini 模型共用同一份 Gemini 組額度，一個偏低其他的也一樣，不能互相替補。
- 回報選了誰時，分數要說是哪個榜的。
- `agy-3p`（agy 裡的 Claude）額度很少，除非使用者指定，否則不用。
- `claude` 偏低時要先告訴使用者，因為主控停了，整個流程都會停。

## 3. 回報

派工前用一行告訴使用者選了誰、剩多少，例如：

> 派給 Neon（Gemini 組剩 85%）。Codex 本週已用完，這次先跳過 Astra。

## 4. 排程任務

排程或無人看管的任務用 `cue relay`，不要自己寫重試邏輯。預設接力順序是 `claude` → `astra` → `neon-high`，額度用完會自動換下一位。任務也可以寫 `"difficulty": "hard"／"normal"／"easy"` 讓它依等級自動挑：難的只派基準等級以上、分數高的先上；簡單的從最弱的先上。要跑 shell 的任務加 `"requires_shell": true`（只有 Codex 做得到）。寫好先用 `--dry-run` 看挑選理由。說明見 CueSheet 的 README「排程接力」一節。

重置時間要換成本機時間（台灣 UTC+8）再講。

## 注意

- 不要使用 Codex 的「額度全重置」點數。CueSheet 只顯示剩幾次，要不要用由使用者自己決定。
- 在 Git Bash 裡手動打 `agy -p "/usage"` 會被改寫成路徑、變成一般提問（會花額度）。要查 agy 額度一律用 CueSheet。
