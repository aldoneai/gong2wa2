# Tested

What was actually run, with dates. Anything not listed here has not been tested.

## Install: 2026-12-14 22:55 HKT

- Command: `npx skills add https://github.com/aldoneai/gong2wa2 --skill cantonese-writing`, run non-interactively (`-y -p -a claude-code --copy --full-depth`) with skills CLI 1.11.0, in an empty project folder with a temporary home directory.
- Result: exit code 0. One skill installed, 10 files copied to `.claude/skills/cantonese-writing/` (every file in the repository at that point).
- Security panel shown by the CLI at install time (third-party assessments from skills.sh; not re-run here): "Agent Trust Hub: WARN, MEDIUM (privilege escalation, external downloads, indirect prompt injection)" and "Snyk: WARN, MEDIUM, 2 issues". The Trust Hub text refers to experimental speech-processing tools that need sudo and download a model from Hugging Face. Those tools were removed from this repository on 2026-12-14, so the assessment may describe an older snapshot.
- An earlier install of the pre-cleanup repository (2026-12-10) copied 13 files.

## Skill selection: 2026-12-14 22:56 HKT

- Method: a stand-in model (deepseek-flash, temperature 0.3) was given only this skill's `description` and asked, for each request below, whether the skill applies. This tests the description text only. It is not an end-to-end agent test.
- Requests: (1) a Cantonese request to write a local-sounding WhatsApp reply to a customer; (2) the same request in English; (3) a control request for a formal English press release.
- Result, 3 runs each: (1) use the skill, (2) use the skill, (3) do not use it. The previous English-only description gave the same answers in the same test, so the test does not show a difference between the two descriptions.

## Not tested

- Behaviour across agent frameworks and models.
- The audio produced from the TTS script examples.
