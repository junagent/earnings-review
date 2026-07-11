# earnings-review

财报精读分析——一手资料深度解读，巴菲特/李录式财报阅读法。追踪管理层承诺、附注隐藏信息挖掘、异常信号检测。触发词：财报、财报分析、earnings、季报、年报、精读财报、财报解读、业绩

本插件是 **Agent Skills 开放标准** 兼容包，可被以下 Agent 直接加载：
- ✅ Hermes Agent（`~/.hermes/skills/`）
- ✅ Claude Code（`~/.claude/skills/`）
- ✅ Cursor / Codex / Gemini CLI
- ✅ OpenClaw（`.agents/skills/`）
- ✅ Google Stitch（`plugins/<name>/skills/`）

---

## 安装方式

### 方式一：一键安装命令（Hermes，推荐）
```bash
hermes-plugin-install junagent/earnings-review --yes
```

### 方式二：手动 clone + cp
```bash
git clone https://github.com/junagent/earnings-review.git
cp -r earnings-review/skills/* ~/.hermes/skills/
```

### 方式三：官方命令
```bash
hermes skills install junagent/earnings-review/earnings-review --yes
```

---

## 格式兼容性

`SKILL.md` 遵循官方 Agent Skills 规范（agentskills.io/specification）：
- `name`：小写连字符，≤64 字符 ✅
- `description`：≤1024 字符 ✅

## License

MIT © junagent
