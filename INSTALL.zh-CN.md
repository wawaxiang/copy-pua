# 安装说明 · **PUA压稿 / Mean Editor**

**Skill 版本：v4.5.5**（IDE 显示旧版 → 请替换 `SKILL.md` 全文并**新开**会话）。

---

## 从 GitHub 仓库安装（推荐）

克隆后，仓库根目录有 **`SKILL.md`**（中文），可选 **`copy-pua-en/SKILL.md`**（英文）。

```bash
mkdir -p ~/.agents/skills/copy-pua
cp SKILL.md ~/.agents/skills/copy-pua/SKILL.md

mkdir -p ~/.agents/skills/copy-pua-en
cp copy-pua-en/SKILL.md ~/.agents/skills/copy-pua-en/SKILL.md
```

---

## 从 monorepo 镜像安装（维护者）

- **中文：** `big_ideas/copy-pua/copy-pua_SKILL_v4.5.5_20260404.md`  
- **英文：** `big_ideas/copy-pua/copy-pua_SKILL_v4.5.5_en_20260404.md`  

复制到上述 `~/.agents/skills/.../SKILL.md` 路径即可（内容即当前 release 全文）。  
版本说明：`process/V4.5.4_vs_V4.5.5.md`、`V4.5.3_vs_V4.5.4.md`

---

## 各宿主

**Cursor** — `~/.agents/skills/copy-pua/SKILL.md` 或项目内 `.agents/skills/copy-pua/SKILL.md`。可选 `.cursor/rules`，见仓库 `copy-pua-hooks/README.md`。

**Claude Code** — 同路径；可选 **Hooks**（结束或提交前注入 DNA / Banner 短提醒，见 `copy-pua-hooks/README.md`）。

**OpenClaw** — 将 Skill 放到 OpenClaw 文档约定的 `skills/` 目录。

**Codex CLI** — `~/.codex/skills/copy-pua/SKILL.md` 或项目 `.codex/skills/`。

---

## Writing DNA

路径：**`<项目根>/.copy-pua/writing-dna.md`**。  
输出 **Sprint Banner 前**须尝试 Read；**禁止**未读却在 Banner 写「已读」。  
可从本仓库 **`.copy-pua/writing-dna.md.example`** 复制改名使用。

---

## 自检

1. 准备最小 DNA；说「帮改口播」或 `/copy-pua`（英文孪生用其触发语）。  
2. 输出须含：**Banner** → `### 改稿过程` 或 `### Rewrite trace` → `### 正文（可发布）` 或 `### Body (publishable)`。  
3. 连续两次明确「不行」，交付声明里的 **L** 应随否决轮次 **n** 抬升（详见 `SKILL.md`）。

---

[English: INSTALL.md](INSTALL.md)
