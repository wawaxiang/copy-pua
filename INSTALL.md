# Installation · **PUA压稿 / Mean Editor**

**Skill version:** **v4.5.5** (if IDE shows an older version string, replace `SKILL.md` and start a **new** session).

---

## From this GitHub repo (recommended)

After clone, the repo root contains **`SKILL.md`** (Chinese) and optional **`copy-pua-en/SKILL.md`** (English).

```bash
mkdir -p ~/.agents/skills/copy-pua
cp SKILL.md ~/.agents/skills/copy-pua/SKILL.md

mkdir -p ~/.agents/skills/copy-pua-en
cp copy-pua-en/SKILL.md ~/.agents/skills/copy-pua-en/SKILL.md
```

---

## From the monorepo mirror (maintainers)

- **中文：** `big_ideas/copy-pua/copy-pua_SKILL_v4.5.5_20260404.md`  
- **English:** `big_ideas/copy-pua/copy-pua_SKILL_v4.5.5_en_20260404.md`

Copy to the paths above as `SKILL.md`.  
Version notes: `big_ideas/copy-pua/process/V4.5.4_vs_V4.5.5.md` · `V4.5.3_vs_V4.5.4.md`

---

## Host notes

**Cursor** — use `~/.agents/skills/copy-pua/SKILL.md` or project `.agents/skills/copy-pua/SKILL.md`. Optional: `.cursor/rules` snippet in `copy-pua-hooks/README.md`.

**Claude Code** — same paths; optional **hooks** for banner / DNA reminders (`copy-pua-hooks/README.md`).

**OpenClaw** — place skill under your OpenClaw `skills/` layout (see their docs).

**Codex CLI** — `~/.codex/skills/copy-pua/SKILL.md` or project-local `.codex/skills/`.

---

## Writing DNA

Path: **`<project_root>/.copy-pua/writing-dna.md`**.  
The agent must **attempt Read before Sprint Banner**; banner must **not** claim “read” if the file was not read.  
Copy **`.copy-pua/writing-dna.md.example`** from this repo as a starter.

---

## Verify

1. Add minimal DNA; say “help me rewrite this hook” or `/copy-pua` (or EN twin triggers).  
2. Output must include: **Banner** → `### 改稿过程` **or** `### Rewrite trace` → `### 正文（可发布）` **or** `### Body (publishable)`.  
3. Veto twice with “still no” — **L** in the ship note should step up with **n** (see `SKILL.md`).

---

[中文说明见 INSTALL.zh-CN.md](INSTALL.zh-CN.md)
