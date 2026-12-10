# Express License

**Get your business idea licensed before you build it.**

Express License is a free, open-source [Claude skill](https://docs.claude.com/en/docs/agents-and-tools/agent-skills/overview)
that pressure-tests a business idea in one short conversation. It scores your idea on
five checks, fixes the weakest one with you, and sends you off with **one cheap
real-world test to run this week**.

No 40-page business plan. No pep talk. About five questions, then go do something.

```
EXPRESS LICENSE: Breed-specific pendant dog collars     Model: B (distribution)
             strength         proof            next
N  Need     [██████░░░░] 3   [████░░░░░░] 2   test
E  Entry    [████░░░░░░] 2   [████░░░░░░] 2   redesign
C  Control  [████░░░░░░] 2   [░░░░░░░░░░] 0   redesign
S  Scale    [██████░░░░] 3   [░░░░░░░░░░] 0   test
T  Time     [████████░░] 4   [░░░░░░░░░░] 0   test
GRADE: Back to the Garage
```

---

## Why

Most founders don't fail because they work too little. They fail because they spend a
year building something that was never going to work, and nobody told them early.

Express License tells you early. It's built on a few blunt ideas from M. J. DeMarco's
*The Millionaire Fastlane*, turned into a scorecard you can run in ten minutes.

## How it works

### 1. Score it
Describe your idea in one line: **who it's for, what they get, how money comes in.**
Claude scores all five checks straight away and only asks about the ones it's unsure of.

| Check | The question that decides it |
|---|---|
| **N · Need** | Who exactly pays, for a problem they already complain about? |
| **E · Entry** | What stops a smart stranger from copying this in 30 days? |
| **C · Control** | Who could shut it down tomorrow: a platform, a supplier, one client? |
| **S · Scale** | Units × profit per unit, after costs: does it reach your goal? |
| **T · Time** | Does money keep coming if you stop working for 3 months? |

### 2. Fix the weakest
Claude names the weakest check in one sentence and offers 2–3 concrete changes to the
model: who it serves, what's sold, the channel, who does the work. You pick one.

### 3. One test
You leave with a single test for this week (10 stranger interviews, a pre-order page,
one market stall) and a clear pass/fail line.

## Two scores, never one

Every check gets **two** scores, because *"bad idea"* and *"unproven idea"* are
different problems with different fixes.

- **Strength (0–5)** is how good the design is. Vague claims like "great content" or
  "strong brand" cap at 2.
- **Proof (0–5)** is what the real world has said:
  `0` nothing · `1` you and friends believe it · `2` desk research ·
  `3` strangers engaged · `4` strangers paid · `5` strangers paid again.

Arguing harder never raises Proof. Only evidence does.

| Low Strength | High Strength, low Proof |
|---|---|
| **Redesign** | **Go test** |

## License grades

| Grade | Means |
|---|---|
| 🟢 **Express License** | Every Strength ≥4 and every Proof ≥3. Go build. |
| 🟡 **Learner's Permit** | The design holds (every Strength ≥3). Go prove it. |
| 🟠 **Back to the Garage** | A check is still weak (Strength ≤2). Redesign first. |
| ⚪ **Parked** | Nobody's asking for this yet (Need ≤1). |

## It interrupts you (on purpose)

Express License doesn't wait for you to ask. When you say something that usually
kills a business, it drops a one-line reminder and keeps going:

> **You:** I just need one viral video and it'll take off.
> **Claude:** Wealth is a process, not an event. What happens in month 2?

> **You:** We did $40k in sales last quarter.
> **Claude:** Revenue isn't profit. What's left per unit after costs?

> **You:** It all runs through my Amazon store.
> **Claude:** Whoever can switch you off owns your business.

Ten of these nudges are built in. See [`SKILL.md`](express-license/SKILL.md).

## Install

The skill is one file: [`express-license/SKILL.md`](express-license/SKILL.md).
Pick your tool below.

### Claude Code

```bash
git clone https://github.com/vatican-cameo-2020/express-license.git
mkdir -p ~/.claude/skills
cp -r express-license/express-license ~/.claude/skills/
```

Restart Claude Code, then type `/express-license` or just ask *"is this a good business idea?"*

### Claude.ai / Claude desktop app

1. Download [`express-license/SKILL.md`](express-license/SKILL.md), or the repo ZIP
   (green **Code** button → **Download ZIP**).
2. Put the `express-license` folder (with `SKILL.md` inside) into a ZIP file.
3. In Claude's settings, find the **Skills** section and upload the ZIP.

Skills on claude.ai need a paid plan with code execution turned on.

### OpenAI Codex (CLI, IDE extension, app)

```bash
git clone https://github.com/vatican-cameo-2020/express-license.git
mkdir -p ~/.agents/skills
cp -r express-license/express-license ~/.agents/skills/
```

Restart Codex, then type `$express-license` (or run `/skills` and pick it).
To share it with one project only, copy it into that project's `.agents/skills/` folder instead.

### Any other agent that reads `SKILL.md`

Gemini CLI, Cursor, GitHub Copilot and other tools that follow the open
[Agent Skills](https://agentskills.io) standard: copy the `express-license/` folder
into that tool's skills folder.

### ChatGPT, Gemini, or any chatbot (no install)

Open [`SKILL.md`](express-license/SKILL.md), copy everything below the `---` header,
and paste it into a Project's instructions, a custom GPT, a Gem, or the first
message of a chat. Then describe your idea.

### Update to the latest version

```bash
cd express-license && git pull
# then copy the folder again, as above
```

## Use

Just talk to Claude:

- *"Is this a good business idea? A subscription box for…"*
- *"Rate my idea"*
- *"Compare these three ideas"*
- `/express-license`

During a session:

| Say | To |
|---|---|
| `board` | see the scorecard |
| `just tell me` | get Claude's answer instead of a question |
| `compare` | score several ideas side by side |
| `save` | get a compact block to paste into a later chat |
| `resume:` + block | pick up where you left off |

See a full walkthrough in [`examples/sample-session.md`](examples/sample-session.md).

## What it isn't

- **Not financial or investment advice.** It's a thinking tool. Talk to a professional
  before you quit your job or put money in.
- **Not affiliated with M. J. DeMarco, *The Millionaire Fastlane*, or Jane Street.**

## Credits

This open-source skill stands on two shoulders:

- **[*The Millionaire Fastlane*](https://www.themillionairefastlane.com/) by M. J. DeMarco.**
  Express License is based on ideas from the book: the NECST checks (Need, Entry,
  Control, Scale, Time), the Money Tree model ranking, and principles like
  *"wealth is a process, not an event."* The wording, scoring and structure here are
  original; no text from the book is reproduced. If you find this useful, buy the book.
- **[Socratic Tutor](https://github.com/janestreet/agent_skills/tree/master/socratic-tutor)
  by Jane Street.** A free, MIT-licensed AI agent skill published by the trading firm
  Jane Street. Its coaching style (one question at a time, 0–5 level maps, no flattery,
  help after repeated "I don't know") shaped how Express License talks to founders.

## Contributing

Issues and pull requests are welcome, especially:
- new principle nudges that catch common founder mistakes
- example sessions from real ideas (anonymize them)
- translations

Keep it short. The whole point is fewer steps.

## Author

Created by [vatican-cameo-2020](https://github.com/vatican-cameo-2020).

## License

[MIT](LICENSE) © 2026 vatican-cameo-2020
