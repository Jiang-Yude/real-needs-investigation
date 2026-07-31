# 真實需求調查法 ｜ Real Needs Investigation Skill

> **客戶都說很棒，但就是不買單？** 一套幫你問出客戶真心話的訪談與問卷設計工具。

這是一個 [Claude Skills](https://docs.claude.com/en/docs/agents-and-tools/agent-skills/overview) 技能包，整合自《The Mom Test》方法論 + 江江教練多年訪談實戰，封裝成可以直接用的 AI 顧問。

---

## 這個技能包要解決什麼問題

很多人推產品、推服務、推合作，都會遇到同一個現象：

> 客戶都說很棒，但就是不買單。

這不是客戶說謊，是「**問題問錯了**」。

如果你問「你覺得這個怎麼樣？」「你會買嗎？」「這個功能重要嗎？」,你拿到的永遠都是客套話、善意的鼓勵、抽象的猜測。

真實需求調查法要做的事,就是把這類「自嗨型問題」轉成「**能挖出客觀事實的問題**」。

---

## 三大核心原則

| 原則 | 壞問題 | 好問題 |
|---|---|---|
| **問過去具體事實** | 「你覺得這 App 怎麼樣？」 | 「你上次處理會議記錄是怎麼做的？花多久？」 |
| **問過往案例,不問未來意圖** | 「如果有這功能,你會付費嗎？」 | 「過去一年,你曾付費買過工具來解這個問題嗎？預算多少？」 |
| **專注問題與代價,不問意見與讚美** | 「這功能重要嗎？」 | 「上次發生時,直接造成什麼後果？」 |

---

## VJPD 框架

把訪談拆成四個維度,系統化挖出真實需求:

- **V (Verb)**: 動詞 - 客戶過去做了什麼具體行動?
- **J (Job)**: 任務 - 他真正想完成的核心任務是什麼?
- **P (Pain)**: 痛點 - 過程中卡在哪?付出了什麼代價?
- **D (Decision)**: 決策 - 誰主導決定?預算從哪來?

詳細展開請看 `references/02-vjpd-framework.md`。

---

## 承諾訊號分級（怎麼判斷客戶是不是真的有需求）

| 分數 | 訊號類型 | 範例 | 價值 |
|---|---|---|---|
| **0 分** | 無效訊號 | 「這點子真棒!」 | ❌ 毫無價值 |
| **1 分** | 興趣訊號 | 「有試用包嗎?我有空來試試」 | ⚠️ 僅供參考 |
| **2 分** | 時間承諾 | 「我願意下週安排一小時聽你簡報」 | ✅ 有意義 |
| **3 分** | 名聲承諾 | 「我可以介紹給我們主管」 | ✅✅ 很有價值 |
| **4 分** | 金錢承諾 | 「有早鳥價嗎?怎麼付款?」 | ✅✅✅ 最有價值 |

**判斷規則:**
- 只有 0-1 分 → 你的想法可能只是「自嗨」
- 有 2-3 分 → 值得繼續探索,但還需驗證
- 有 4 分 → 真實需求,可以動手做

---

## 怎麼用這個技能包

**選項 1: 安裝到 Claude / Codex**

把整個資料夾複製到你的 Claude / Codex 技能包目錄下,啟動 Claude 後說「幫我用真實需求調查法檢查這個點子」即可。

**選項 2: 直接拿提示詞用**

打開 `references/05-ai-consultant-prompt.md`,複製整段提示詞貼到任何 AI(ChatGPT、Claude、Gemini),它就會用真實需求調查的視角拷問你的點子。

**選項 3: 對著手冊自己學**

從 `SKILL.md` 開始讀,然後依序看 `references/01` 到 `references/06`,完整學完整套方法論。

---

## 檔案結構

```
real-needs-investigation/
├── SKILL.md                          # 技能包主文件
└── references/
    ├── 01-three-principles.md        # 三大原則完整解釋
    ├── 02-vjpd-framework.md          # VJPD 框架
    ├── 03-four-steps-workflow.md     # 四步驟操作流程
    ├── 04-commitment-signals.md      # 承諾訊號分級
    ├── 05-ai-consultant-prompt.md    # AI 顧問完整提示詞
    └── 06-case-studies.md            # 案例研究
```

---

## 搭配閱讀

📖 方格子文章: [客戶都說很棒,但就是不買單?一招「真實需求調查法」,問出用戶真心話](https://vocus.cc/article/68c12abbfd89780001ed3ce2)

---

## 維護者

江昱德（Jiang Yude）<br>
隱性知識提煉師<br>
AI 知識架構師

- 知識官網：[jiangyude.com](https://jiangyude.com/)
- Threads: [@jiang_yude_coach](https://www.threads.com/@jiang_yude_coach)
- 方格子: [vocus.cc/user/@jiang-yude-coach](https://vocus.cc/user/@jiang-yude-coach)

---

## License

MIT
