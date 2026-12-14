# gong2wa2: Cantonese writing skill for AI agents

English | [繁體中文](README.zh-HK.md)

Makes your AI agent write colloquial Hong Kong Cantonese instead of written Chinese.
A rules file plus a lexicon. The agent loads them before writing and audits its own draft. No fine-tuning, no GPU. MIT licensed.

![Same customer reply without the skill (written-style Chinese) and with the skill (spoken Cantonese)](assets/before-after-en.png)
[中文對比圖](assets/before-after-zh.png)

## Install

```bash
npx skills add https://github.com/aldoneai/gong2wa2 --skill cantonese-writing
```

## Usage

After installing, ask your agent for Cantonese as usual, for example:

> Reply to this customer in colloquial Cantonese: they are asking when their order will arrive.

The agent loads the lexicon, drafts, checks the draft against a checklist, and outputs only the final text.
To check that it works, run the same prompt before and after installing and compare.

## Before and after

Without the skill, models often produce written Chinese: formal pronouns (您), written function words (的, 是, 我們) and Mandarin vocabulary. With the skill, the agent uses the forms Hongkongers actually type (你, 嘅, 係, 我哋).

Customer voice reply, order shipped:

> Without: 您好，您的訂單已經發出，運費為30元，預計兩至三天內送達，謝謝您的耐心等待。
>
> With: 你好呀！你張單已經寄咗出去喇。運費係三十蚊，大約兩三日就到㗎喇。有咩問題隨時搵我哋啊，唔使客氣！

More examples are in [examples/](examples/).

## Evidence

- No human blind test has been run yet.

## What is inside

- **Lexicon** (`references/lexicon.md`): 60 written-to-colloquial mappings, 20 Mandarin-isms to replace, 24 colloquial words
- **Particle rules** and 18 common written-Chinese traps (`SKILL.md` section 1)
- **10 before/after pairs** (`SKILL.md` section 2)
- **Two-pass generation**: draft, self-audit against a checklist, output only the final text (`SKILL.md` section 3)
- **5-point QC rubric** with a shipping threshold of 4 (`SKILL.md` section 4)
- **Pre-processing rules for Cantonese TTS scripts** (`SKILL.md` section 5)

The skill body is written in Cantonese because the rules need Cantonese examples.

## Limitations

- These are prompt-level rules. A model will not follow them every time. Have a native speaker spot-check important customer-facing text.
- Evaluation so far is LLM-judged on a self-built question set. No human blind test has been run yet.
- The install command was verified with the skills CLI. Behaviour across agent frameworks and models has not been tested systematically.
- Slang expires. The lexicon needs regular updates. PRs welcome.
- Speech recognition and speech synthesis are not part of this open-source skill.

## Help and contributing

- Unnatural sentence or typo: open an [issue](https://github.com/aldoneai/gong2wa2/issues).
- New entries or examples: see [CONTRIBUTING.md](CONTRIBUTING.md).
- Maintained by Digital Know How Limited.

## License

MIT. See [LICENSE](LICENSE).
