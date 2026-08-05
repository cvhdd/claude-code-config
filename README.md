# Claude Code 配置

个人 Claude Code 配置文件，使用小米 MiMo 大模型。

## 文件说明

- `settings.json` — Claude Code 主配置（权限、功能开关等）
- `CLAUDE.md` — 全局偏好指令

## 使用方法

```bash
# 复制配置
cp settings.json ~/.claude/settings.json
cp CLAUDE.md ~/.claude/CLAUDE.md

# 替换 API key
sed -i 's/YOUR_MIMO_API_KEY/你的真实key/' ~/.claude/settings.json
```
