**English** | [中文](README.md)

# **PUA压稿 / Mean Editor** · v4.5.5

> *[tanweai/pua](https://github.com/tanweai/pua) makes the model finish the **debug loop**. When you write **scripts / hooks / captions**, you want the same discipline — **Mean Editor** (and **PUA压稿** in Chinese sessions) is that pair.*

**Already run pua on code? Same “don’t tap out” rulebook — battlefield switches from the terminal to the page.**

---

## Five ways “helpful” AI copy dies

| What you feel | What the agent is doing |
|---------------|-------------------------|
| Three passes, same soup | Only swapping adjectives; story engine never moves |
| “Maybe the audience…” | Hand-waving, never a sentence-level diagnosis |
| “Follow my voice” — never does | Never **Read** your DNA; banner still claims it did |
| You push back — nothing steps up | Floor **L** doesn’t rise; fake “L1 converged” |
| No brief, no reference — still a wall of text | Doesn’t interview; guesses the topic |

---

## Five editor flavors — pick one, lock the line

After trigger, choose a flavor once; same draft line stays on that flavor:

| | Flavor | What you’ll hear in `### Rewrite trace` |
|---|--------|-------------------------------------------|
| 🟠 | **Alibaba** | “What’s the **underlying logic**? Where’s the **lever**? You’re polishing line three again — the **loop** never closed.” |
| 🟡 | **ByteDance** | “What’s the **ROI** on second one before the punchline? **Always Day 1** — two cold opens, A vs B, evidence not vibes.” |
| ⬜ | **Jobs** | “**A players** ship the hook in one beat. **Subtraction** — what stays? Cut the **vanity** graf.” |
| ⬛ | **Musk** | “**The algorithm**: question whether this graf should exist — **delete**, **simplify**, don’t tune filler.” |
| 🟤 | **Mom** | “How many times — **hook** first. Why the **exposition** again? Are you **listening**?” |

> **Mom still has L4.** Last notch is still: “Fine, **I’m out** — post if you want; **you** own how it lands.”

---

## What one rewrite pass looks like

```
Trigger: /copy-pua-en or "punch up this cold open"
          ↓
Read <project-root>/.copy-pua/writing-dna.md (your prefs file)
          ↓              ← missing DNA / samples → ask; do not draft
Sprint Banner (build · Flavor · veto round n · real L)
          ↓
### Rewrite trace
  ● L0 plan (DNA-aware)
  Seven visible lines: narrative / hook / voice / diction / values / detail / spoken rhythm
  ● Internal pressure: current flavor’s editor voice (tough love **only** here)
  ● Absorb into body (what actually changes)
          ↓
### Body (publishable)
  Clean copy. No standup-meeting jargon.
```

**You say “still no”:** veto count `n` +1 → **minimum real L** rises —  
`n=1` → **L1** (new engine, not new adjectives)  
`n=2` → **L2** (three hypotheses fight)  
`n=3` → **L3** (seven-item checklist, line by line)  
`n≥4` → **L4** (exhausted; one question left)  
The model must **not** pretend `n=2` stuck in L1 “gentle wrap-up.”

---

## Writing DNA — it remembers you

Create **`.copy-pua/writing-dna.md`** at the project root. Copy **`.copy-pua/writing-dna.md.example`** from this repo and fill it in locally — **do not commit** a DNA file with private persona / client details to a public repo.

```markdown
## 1. Voice & bans   - no "leverage", no "north star" filler
## 2. Structure      - feeling first, then takeaway
## 3. Signature move  - end on one question
## 4. Platform        - 45s Shorts script
```

Before the banner, the skill **must Read** this file — banner says **read** only if the file was read; if missing, it **asks**; silent “loaded” lies are forbidden.

---

## The seven dimensions

Every `### Rewrite trace` walks these honestly — not default all ✓:

> Narrative · Hook · Voice · Diction · Values · Detail · Spoken rhythm  

After pushback, only **re-grade the axes that moved** — no random reset of last pass.

---

## Relationship to [tanweai/pua](https://github.com/tanweai/pua)

| | [pua](https://github.com/tanweai/pua) | **PUA压稿 / Mean Editor** |
|---|----------------------------------------|---------------------------|
| Job | Code, incident response, proof | **Scripts, captions, rewrites** |
| “Done” | Logs, tests, curls | **Publishable body** + banner / trace |
| Flavors | 13+ & hooks | **Five**, single `SKILL.md` |
| English | `pua-en` (PIP voice) | **`copy-pua-en`** (Mean Editor) |

**Install both** — pua for engineering closures; this skill for **稿**.

---

## Quick install

```bash
mkdir -p ~/.agents/skills/copy-pua
cp SKILL.md ~/.agents/skills/copy-pua/SKILL.md

mkdir -p ~/.agents/skills/copy-pua-en
cp copy-pua-en/SKILL.md ~/.agents/skills/copy-pua-en/SKILL.md
```

**Cursor · Claude Code · OpenClaw** — see **[INSTALL.md](INSTALL.md)** · **[INSTALL.zh-CN.md](INSTALL.zh-CN.md)**.

---

## What we don’t promise

- No viral or algorithm guarantees.  
- Output quality still depends on model, context, and DNA / sample strength.  
- Sprint Banner uses fixed column widths — monospace looks best.

---

## More docs

- [README.md](README.md) — Chinese README (shown on GitHub repo home)  
- [INSTALL.md](INSTALL.md) · [INSTALL.zh-CN.md](INSTALL.zh-CN.md)  
- [ABOUT_GITHUB_COPYPASTE.md](ABOUT_GITHUB_COPYPASTE.md) — copy-paste GitHub **About** fields  

---

## License · Credits

MIT. Ladder and flavor methodology inspired by **[TanWei Security Lab / tanweai/pua](https://github.com/tanweai/pua)**.
