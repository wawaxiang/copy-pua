# copy-pua · 宿主 Hook 对接（v4.5.5）

与 **copy-pua v4.5.5**（及 **`copy-pua-en`**）配套：**三块 + L4 后 `### 后续动作` / DNA 分层闸门 / 人味协议（钉耙·对比·Owner）/ 否决地板 / Banner** 等，语义须与当前 `SKILL.md` **P0** 一致。

实现层范式见 [tanweai/pua](https://github.com/tanweai/pua)：`hooks/flavor-helper.sh`、`hooks/hooks.json`。copy-pua 不要求复刻 shell，**注入语义**须与 SKILL **P0**（入口 · DNA）一致。

---

## Claude Code

1. 在用户目录或项目 `.claude` 中配置 [Claude Code hooks](https://docs.anthropic.com/en/docs/claude-code/hooks)（以官方文档为准）。  
2. **建议事件**：`PostToolUse` 或 `Stop` 时，若检测到 `copy-pua` 或改稿关键词，注入 **system 追加**，核心示例：  
   `copy-pua：须先 Read <项目根>/.copy-pua/writing-dna.md；无文件则 Banner 标未检出并同条追问；Banner 两行各 60 字符宽对齐；下一条须 Banner + ###改稿过程 + ###正文；n≥2 则 L≥L2；Flavor 单稿线锁定；PUA 短段、禁跑字数脚本。`  
3. 完整铁律指向 `~/.agents/skills/copy-pua/SKILL.md` 首节 **入口 · DNA** 与 **否决轮次**（勿整文件塞 hook）。

---

## OpenClaw

1. 查官方「会话结束 / 失败 / 续写」扩展点。  
2. 挂载同语义短注入（含 DNA Read、Banner 宽度）。  
3. 无原生 Hook 时可用外层脚本 prepend 约束文件。

---

## Cursor

依赖 `.cursor/rules` 与 `@` skill；Hook 全量待产品能力。

---

## 与 SKILL 同步

Hook 注入须与 `SKILL.md` **v4.5.5**（DNA 分层、L4 后续动作、人味首段、`copy-pua-en` 镜像）同步更新。
