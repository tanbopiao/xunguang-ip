# AGENTS.md — 给智能体的仓库说明

**xunguang-ip**：蟳光：泉州蟳埔渔女习俗「簪花围」与《山海经》《搜神记》鲛人谱系相遇的产物——头戴花环即「行走的花园」，身负海丝记忆的鲛人小娘。

## 仓库结构

- `assets/（形象基准与创意资产，已锁档）`
- `docs/`
- `evolution/ ledger/ seeds/`
- `tests/`

## 常用命令

```bash
# IP 资产归档仓：assets/ 为形象基准与创意资产；阅读 README.md 创作与合规口径节后再做衍生
```

## 自检

```bash
python3 tests/test_evolution.py
```

## 约定

- 修改内容后先跑自检（如有）再提交；自检命令见上。
- 只注入缺失项，已有内容只增不改不删。
- 公开仓不含凭据、内部标识与数据目录；push 前核对 `git status`。

## 给智能体的提示

- 本仓定位与用法以 README 为准；接入步骤见 `docs/agent-setup.md`；声称与对账见 `docs/EVIDENCE.md`。
