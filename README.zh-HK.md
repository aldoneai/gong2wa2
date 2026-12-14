# gong2wa2：廣東話口語寫作 skill（Cantonese writing skill for AI agents）

[English](README.md)｜繁體中文

令你個 AI agent 覆客寫返港式廣東話口語，唔再出書面語。
一份規則加一份對照表，agent 寫之前載入、寫完自己審一次。唔使 fine-tune、唔使 GPU，MIT 授權。

![同一個回覆，冇裝 skill 同有裝 skill](assets/before-after-zh.png)
[English version](assets/before-after-en.png)

## 安裝

```bash
npx skills add https://github.com/aldoneai/gong2wa2 --skill cantonese-writing
```

## 點用

裝完之後，照平時咁叫 agent 寫廣東話就得，例如：

> 用廣東話口語覆呢個客：佢問張單幾時到。

Agent 會載入對照表、起稿、對清單自己審一次，然後只輸出最終稿。
想驗證有冇生效：同一句指令，裝之前同裝之後各行一次，對比有冇「您」「我們」「現在」呢類書面語字。

## 改前改後

以下兩組出自 repo 嘅 `examples/`，每個檔有齊指令同兩個版本。

**客服語音稿（訂單已寄出）**

> 冇裝：您好，您的訂單已經發出，運費為30元，預計兩至三天內送達，謝謝您的耐心等待。
>
> 有裝：你好呀！你張單已經寄咗出去喇。運費係三十蚊，大約兩三日就到㗎喇。有咩問題隨時搵我哋啊，唔使客氣！

**WhatsApp 通知客人延期**

> 冇裝：您好，關於項目進度，由於部分工作比預期複雜，我們需要延遲一星期交付，不便之處敬請原諒。
>
> 有裝：Hi 你好！同你 update 下個 project 進度。有部分嘢做落發現複雜過預期，想做好啲，所以交貨期需要推遲一個星期。唔好意思要你等多陣！有咩想傾隨時搵我。

更多例子喺 [examples/](examples/)。

## 證據

- 真人盲測未做。

## 入面有乜

- **對照表**（`references/lexicon.md`）：60 行書面語對口語、20 行普通話用語（見到即改）、24 個口語加分詞
- **語氣助詞規則**同 18 組常見書面語陷阱（`SKILL.md` 第 1 節）
- **10 組改前改後示範**（`SKILL.md` 第 2 節）
- **兩段式生成**：起稿，然後對清單自檢，只輸出最終稿（`SKILL.md` 第 3 節）
- **五項評分表**，四分先出得街（`SKILL.md` 第 4 節）
- **粵語 TTS 稿處理規則**：數字讀法、英文詞、短句、移除符號（`SKILL.md` 第 5 節）

## 限制

- 只係提示層嘅規則，model 唔一定每次都跟足；重要嘅對客內容建議有母語者抽查。
- 而家嘅評測係 LLM 評審加自建題庫。真人盲測未做。
- 安裝指令用 skills CLI 實跑過。唔同 agent 框架同 model 嘅表現未有系統性測試。
- 口語用字會過時，對照表要定期更新，歡迎開 PR。
- 語音聽寫同語音合成唔喺呢個開源 skill 入面。

## 求助同貢獻

- 有句子唔自然、有錯字：開 [issue](https://github.com/aldoneai/gong2wa2/issues)。
- 想加詞、加示範：睇 [CONTRIBUTING.md](CONTRIBUTING.md)。
- 維護：Digital Know How Limited。

## 授權

MIT。見 [LICENSE](LICENSE)。
