# Cherry Studio Session Tools

维护 Cherry Studio agent 会话数据的命令行工具集。

## 安装

```bash
git clone https://github.com/Love-JourneY/cherry-studio-tools.git ~/projects/cherry-studio-tools
for f in ~/projects/cherry-studio-tools/cherry-studio-session*; do
  ln -s "$f" ~/.local/bin/"$(basename "$f")"
done
```

## 使用

```
cherry-studio-session              # 交互菜单
cherry-studio-session status       # 审计：哪些会话健康、损坏、残留
cherry-studio-session doctor       # 修复孤儿会话（需先关 Cherry Studio）
cherry-studio-session export [名]  # 导出会话历史为 Markdown
cherry-studio-session backup       # 备份 agents.db + SDK jsonl
```

## 工具

| 脚本 | 功能 | 需关 Cherry Studio？ |
|---|---|---|
| `status` | 双向交叉审计 agents.db ↔ .claude/projects/，检测：健康会话、丢失 jsonl、路径损坏、孤儿 jsonl、已删会话残留 | 不用 |
| `doctor` | 交互式等待用户关闭 Cherry Studio → 诊断 → 修复孤儿 agent_session_id 和路径损坏 | **必须** |
| `export` | 从 agents.db 提取会话消息（支持 thinking/main_text），输出 Markdown，用于重新投喂丢上下文后的模型 | 不用 |
| `backup` | 备份 agents.db + .claude/projects/ → tar.gz，防止 SDK session jsonl 在恢复后丢失 | 不用 |

## 背景

Cherry Studio agent 会话有两个数据源：

- `~/.config/CherryStudio/Data/agents.db` — UI 消息（SQLite）
- `~/.config/CherryStudio/.claude/projects/` — SDK 会话记忆（jsonl）

备份恢复、跨平台迁移时，两者可能不一致。这套工具帮助诊断和修复这些问题。

## 相关上游 PR

- [#15450](https://github.com/CherryHQ/cherry-studio/pull/15450) — SDK resume 验证（jsonl 丢失时不崩溃）
- [#15477](https://github.com/CherryHQ/cherry-studio/pull/15477) — 备份包含 .claude/projects/
- [#15480](https://github.com/CherryHQ/cherry-studio/pull/15480) — 跨平台路径归一化
