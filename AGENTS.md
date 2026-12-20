# 云龙TG · Telegram WEB 代理管理脚本

> 这个文件由 agent 自动读取（进 tg-script 目录时自动加载）。
> **项目记忆在 `docs/project-memory.md`**（不进仓库，先读它）。
> 通用守则在 magpie 全局指令，个人经验在 magpie 记忆，这里不重复。

## 项目记忆

动手前先读：`docs/project-memory.md`。里面有硬约束、共存规则、技术要点。

## 验收标准

- 改动先在 `docs/sim-*.sh` 模拟测试脚本里跑过
- 脚本语法检查：`bash -n tg.sh install.sh`
- 涉及真实 VPS 的改动必须实测，并把输出贴出来

## 收口检查

1. `git status` 只有预期改动，**没有 `docs/` 下的本地文件**
2. `bash -n` 通过
3. 模拟测试脚本通过
4. 真实域名、密钥、IP 没有进提交
