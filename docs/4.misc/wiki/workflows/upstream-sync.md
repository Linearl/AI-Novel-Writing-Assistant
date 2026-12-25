# 上游版本同步机制（upstream-baseline 维护 SOP）

> 建立：2026-12-25 | 关联任务：项目 tl #3 | 节奏拍板：每 1-2 周或上游大版本（0.x.0）发布时

## 背景

`upstream-baseline` 分支 = 上游 `ExplosiveCoderflome/AI-Novel-Writing-Assistant` main + 我方线性追加（docs/skills/配置）。上游日更节奏（4 个月 60+ releases），需定期快进避免再次落后。

## 同步步骤（标准流程）

```bash
# 1. 拉取上游最新（本仓 upstream remote 已配置）
git fetch upstream main

# 2. 查看上游新增（我们的基线基于上游 719860cc9）
git log --oneline upstream-baseline..upstream/main | head -20

# 3. 在 worktree 中 rebase 我方提交到新上游之上
#    （我方提交线性叠在上游之上，rebase 保持"上游 + 我方追加"结构）
cd ../wt-ai-novel-baseline
git rebase upstream/main upstream-baseline

# 4. 验证（我方独有目录无冲突即通过）
git diff HEAD~N --stat   # N=我方提交数，应只有 docs/skills/配置类路径

# 5. 推送（rebase 后需 force）
git push --force-with-lease origin upstream-baseline

# 6. 快进本地默认分支引用
cd ../ai-novel && git fetch origin upstream-baseline:upstream-baseline
```

## 冲突预期

- 我方仅追加 docs/3.analysis|2.tech|4.misc|8.test、skills/、CLAUDE.md、LOCAL_DEV.md、.editorconfig、eslint.config.mjs、.ll-workflow.yaml、scripts/req-sync.js|data|analysis —— 上游无同路径，**预期零冲突**
- 若上游未来新建同路径文件（如他们的 CLAUDE.md）→ 逐文件人工合并，我方内容优先保留

## 首次演练记录

- 2026-12-25：upstream/main = 719860cc9（与基线的上游部分一致，gh api 核对过），无新增可同步——**基线即最新**。演练止于步骤 2（步骤 3-5 待上游有新提交时首次实跑）。
- 网络备忘：git 直连 github 间歇超时，git fetch 失败时重试即可（gh api 通常仍可用，可先 `gh api repos/.../commits/main --jq .sha` 判断上游是否有更新）。

## Non-goals

- 不做自动定时任务（先手动跑通节奏，稳定后再考虑 heartbeat）
- 不把上游历史合并进 main（legacy 分支保持不动）
