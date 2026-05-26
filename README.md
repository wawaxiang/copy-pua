[English](README.en.md) | **中文**

# **PUA压稿 / Mean Editor** · v4.5.5

> *[tanweai/pua](https://github.com/tanweai/pua) 帮你逼 AI 把代码 debug 完。写口播、改脚本时你缺同款——**PUA压稿**就是那个同款。*

**用了 pua 再用 PUA压稿：同一套「别认输」纪律，场地从终端换到稿件。**

---

## AI 写稿，五种必死局

| 你遇到的 | Agent 在干什么 |
|---------|----------------|
| 改了三轮，还是那个感觉 | 只在换形容词，叙事引擎没动 |
| 「可能观众不喜欢……」 | 甩锅，没指到任何一句具体的问题 |
| 说好跟着你的风格，每次都忘 | DNA 文件从来没读过，Banner 照写「已读」 |
| 说不行，结果还是那版的程度 | 压力档位根本没上去，假装 L1 收敛 |
| 没给素材就生一堆废话 | 不追问，瞎猜主题 |

---

## 五种主编腔，任选一种锁全程

触发之后先定好味道，整条稿线不换：

| | 风味 | 你会看到什么 |
|---|------|-------------|
| 🟠 | **阿里** | 「**底层逻辑**是什么？**抓手**在哪？换了三遍开头还在润色，**闭环**没打开。」 |
| 🟡 | **字节** | 「**ROI** 算过吗？**Always Day 1**，先上两版开头对比，数据说话，别空讲「更好」。」 |
| ⬜ | **Jobs** | 「**A players** 一版打穿钩子。**减法**——哪句非留不可？把**虚荣段**砍了。」 |
| ⬛ | **Musk** | 「**The algorithm**：先质疑这段要不要存在，再**删**，再**简化**，别优化废话。」 |
| 🟤 | **妈味** | 「说过多少遍了，**钩子**先立住。怎么又从头**铺陈**？你**耳朵**呢？」 |

> **妈味也有 L4**。唠叨归唠叨，最后一档一样是：「行我**不管了**，爱发发；丢人不丢人**自己掂量**。」

---

## 一次改稿是怎么发生的

```
触发: /copy-pua 或说「帮我改口播」
          ↓
Read .copy-pua/writing-dna.md（先读你的写作偏好档）
          ↓                              ← 没有DNA / 没素材 → 当场追问，不往下走
Sprint Banner（版本 · Flavor · 否决轮次 n · 真实L）
          ↓
### 改稿过程
  ● L0 成稿思路（结合DNA）
  七维自检 7 行：叙事 / 钩子 / 语气 / 词汇 / 价值观 / 细节 / 口播节奏
  ● 内压站：当前 Flavor 的主编腔施压（狠话只在这里）
  ● 吸收进正文（压完改什么）
          ↓
### 正文（可发布）
  干净稿件。职场汇报体不进来。
```

**你说不行：** 否决轮次 `n` +1 → **最低真实 L** 地板抬升——  
`n=1` → **L1**（换叙事引擎，不是换形容词）  
`n=2` → **L2**（三个假设互殴）  
`n=3` → **L3**（七项清单逐句钉）  
`n≥4` → **L4**（穷尽，只剩一个问题可问）  
禁止 AI 假装 n=2 还在 L1「轻描淡写收敛」。

---

## Writing DNA：它记住你

在项目根建 **`.copy-pua/writing-dna.md`**。请复制本仓库 **`.copy-pua/writing-dna.md.example`** 改名使用；**勿**把含隐私人设的 DNA **提交**到公开仓库（留在本机或私有库即可）。

```markdown
## 1. 人声与禁区   - 不用「赋能」「抓手」
## 2. 结构偏好     - 先情绪后干货
## 3. 签名动作     - 结尾反问
## 4. 平台与形式   - 小红书 45 秒口播
```

每次开稿前，Skill **必须 Read 这个文件**——读到了 Banner 写「已读」，文件不存在就追问，禁止悄悄假装读过。  
换频道或人设？改 DNA 就行，不用每次重解释。

---

## 七维是什么

每一轮的「改稿过程」里，Skill 都要诚实过一遍这七条——不能全打 ✓：

> 叙事 · 钩子 · 语气 · 词汇 · 价值观 · 细节 · 口播节奏

说不行以后，七维**只重评有争议的维度**，不无缘无故翻脸上一轮。

---

## 与 [tanweai/pua](https://github.com/tanweai/pua) 的关系

| | [pua](https://github.com/tanweai/pua) | **PUA压稿** |
|---|----------------------------------------|------------|
| 场景 | 写码、排障、部署 | **口播、脚本、改稿** |
| 「完成」的证据 | 日志 · 测试 · curl | **能发的正文** + Banner / 过程 |
| 风味 | 13+ 全平台 | **5 味**，单 SKILL 文件 |
| 英文 | `pua-en`（PIP 版） | **`copy-pua-en`**（Mean Editor） |

**两个都装**不冲突。工程排障继续用 pua，写稿改稿切 PUA压稿。

---

## 快速安装

**若你已克隆本仓库（根目录文件名为 `SKILL.md`）：**

```bash
mkdir -p ~/.agents/skills/copy-pua
cp SKILL.md ~/.agents/skills/copy-pua/SKILL.md
```

可选英文孪生：

```bash
mkdir -p ~/.agents/skills/copy-pua-en
cp copy-pua-en/SKILL.md ~/.agents/skills/copy-pua-en/SKILL.md
```

**若仍在开发 monorepo 内**，源文件名为 `copy-pua_SKILL_v4.5.5_20260404.md`，同样 `cp` 到上述路径即可。

**Cursor · Claude Code · OpenClaw** 详见 [INSTALL.md](INSTALL.md) · [INSTALL.zh-CN.md](INSTALL.zh-CN.md)。  
IDE 仍显示旧版号 → `SKILL.md` 未换成 **v4.5.5** 全文；替换后**新开**会话。

---

## 不承诺的事

- 不保证十万赞或算法推流。  
- 质量仍受模型、上下文、DNA / 范文质量影响。  
- Sprint Banner 固定列宽，等宽字体看起来最整齐。

---

## 扩展文档

- [README.en.md](README.en.md) — English README  
- [INSTALL.md](INSTALL.md) · [INSTALL.zh-CN.md](INSTALL.zh-CN.md)  
- GitHub **About** 可复制字段见 [ABOUT_GITHUB_COPYPASTE.md](ABOUT_GITHUB_COPYPASTE.md)

---

## License · Credits

MIT。压力梯度与风味方法论致敬 **[TanWei Security Lab / tanweai/pua](https://github.com/tanweai/pua)**。
