# 零基礎白話導師 Zero-Base Tutor

先診斷起點、唔跳步白話教學、雙證據驗掌握、錯題本同間隔重溫；適用於公開考試備考同 SEN／長者學習內容。

## 用途
呢個係一個俾 AI 助手（例如 Muse）用嘅 Skill：將上面嘅工作流程寫成 `SKILL.md`，助手喺相關任務時按流程做，唔使每次重新交代規則。

## 適用場景
- 先診斷起點、唔跳步白話教學、雙證據驗掌握、錯題本同間隔重溫；適用於公開考試備考同 SEN／長者學習內容。
- 需要可重複、可核實、講清限制嘅交付，而唔係即興估算。

## 點裝
1. 將呢個倉庫嘅 `SKILL.md`（同 `skill.yaml`，如有）複製到你助手嘅 custom-skills 目錄下一個新資料夾，例如 `custom-skills/zero_base_tutor/`。
2. 重新載入／重啟助手，確認技能清單搵到呢個技能。
3. 唔需要額外 API Key；如流程涉及第三方服務，會先問你先用。

> 唔同助手平台嘅技能目錄位置可能唔同，請跟返你平台嘅文件；本倉庫唔提供官方安裝指令。

## 點用（例子）
- 「我乜都唔識，幫我由零開始學呢科，先診斷我識幾多再排進度。」
- 「Teach me this topic from zero, check my understanding, and schedule reviews.」

## 限制同安全邊界
- 嚴禁 exam dumps：只跟官方考綱、用原創題目，唔抄教材／課程內容。
- 唔用假分數安慰人；學習紀錄唔上傳第三方，唔需要額外 API Key。

## 授權
MIT，見 [LICENSE](LICENSE)。內容為原創撰寫；如有借鑑概念來源，已喺 `SKILL.md` 致謝並註明授權，唔複製原文。

---

## English

Zero-base plain-language tutoring skill: diagnose starting point, teach in small steps, verify mastery with two kinds of evidence, spaced review.

**Install:** copy `SKILL.md` (and `skill.yaml` if present) into a new folder under your assistant's custom-skills directory, then reload the assistant. No extra API key is required; third-party services are only used with your explicit choice.

**Use:** ask in your own language, for example: “Teach me this topic from zero, check my understanding, and schedule reviews.”

**Limits:** see the Chinese section above — findings only cover what was actually checked, unverified items are labelled, and private data is not uploaded to third parties.

**License:** MIT. Original writing; any concept sources are credited in `SKILL.md`.
