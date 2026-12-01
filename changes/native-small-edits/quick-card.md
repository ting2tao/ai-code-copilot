---
artifactVersion: 1
artifactId: "native-small-edits:quick-card"
artifactType: quick-card
artifactStatus: finished
sourceOfTruth: repository
sourceRef: self
sourceRevision: git:5e6ea718f42c5a7ee038cd3fc57dfce955617c66
upstream: none
upstreamHash: none
change: native-small-edits
status: finished
recordMode: compact
promotedFrom: none
specHash: "sha256:760a1fe2164d7138556a033d1b12d15e6242c4554fa4ef11529053d06a1933b6"
parentIssue: none
workIssue: "#43"
issueRelationship: standalone
closeTarget: workIssue
branch: fix/project-aware-coding
---

# 简单改动直接执行

## 目标与范围

在 skill 注册描述、完整流程参考、双语 README 和离线用例中说明小改动直接走 Native。当前 policy 和 router 已经表达按风险和生命周期意图区分，复用该路由。规则改动随当前 0.2.5 候选版交付。

## 验收

- 私有字段、局部显示文案等可直接验证的低风险修改，由 Native 查看直接影响、修改并验证。无需框架持久记录。
- 单文件的公开 API 或数据库字段改动仍按实质影响走 Full，明确要求持久记录时按现有档位判断。
- 加入内部字段用例，保留公开 API 字段的 Full 用例。框架自检和当前产物链通过。

## 非目标与风险

复用现有 Native、Compact、Full 三条路径。回滚可以还原本次五个文件的新增段落和用例。

## Agent Harness 与 Goal Contract

Goal 与 Done Signal 见目标和验收。Guardrails 沿用现有风险判断和用户明确生命周期意图。Fallback 以已有 policy 核对读到的规则。Memory 在此记录自检和用例结果。

## Execution record

- `bash scripts/check_framework.sh` 退出 0。
- `scripts/run_agent_evals.py` 的 24 个离线用例通过。单文件内部字段改动判为 Native，单文件公开 API 字段改动判为 Full。
- Quick Card 的 Artifact Chain 校验通过。`git diff --check` 退出 0。

## Commit record

- `5e6ea718f42c5a7ee038cd3fc57dfce955617c66` — `fix(workflow): keep small edits native and follow project conventions`.

## Review record

本地自审对照 skill 描述、完整参考、双语 README 与现有 policy。入口文案强调针对性验证，仍由实际合同影响和明确生命周期意图决定是否升档。

## Finish record

- [PR #44](https://github.com/ting2tao/ai-code-copilot/pull/44) 从 `origin/fix/project-aware-coding` 指向 `main`。工作 Issue #43，PR 使用 `Closes #43`。
- 发布前框架自检和 24 个离线用例通过。Java 同步夹具与双语 README 更新见本变更记录和 PR。
