---
artifactVersion: 1
artifactId: "project-aware-coding:quick-card"
artifactType: quick-card
artifactStatus: finished
sourceOfTruth: repository
sourceRef: self
sourceRevision: git:5e6ea718f42c5a7ee038cd3fc57dfce955617c66
upstream: none
upstreamHash: none
change: project-aware-coding
status: finished
recordMode: compact
promotedFrom: none
specHash: "sha256:2c266f5d05c79edd7f8ec5acc8eaed7d7d2de491e183b6ee53a0cb9b50258ccc"
parentIssue: none
workIssue: "#43"
issueRelationship: standalone
closeTarget: workIssue
branch: fix/project-aware-coding
---

# 项目上下文、注释与诊断日志

## 目标与范围

更新通用编码规则、Java 编码及 MVC 规则和 Code Quality Reviewer，并同步框架版本。用户要求把项目全局观、项目注释语言和可定位故障的日志纳入框架。以仓库的实际上下游和项目约定为准，优先使用已有日志设施。

## 验收

- 改动前能从项目上下文和调用链识别受影响的调用方、边界及验证范围。
- 注释遵循项目或当前模块语言。新增关键注释解释业务原因、约束与取舍。
- 关键失败日志沿用项目 logger，提供足以定位操作、调用和失败原因的上下文。Java 同一异常在负责处理的边界记录一次。
- 现有 Java 项目同步后获得同样的规则。框架自检和当前记录链通过。

## 非目标与风险

本次范围是框架规则。验证关注项目约定优先级和 Java 日志规则冲突。可通过还原本次规则文件和版本号回滚。

## Agent Harness 与 Goal Contract

- Goal、Done Signal 见目标和验收。
- Guardrails 沿用现有项目级规则优先级和敏感数据限制。
- Fallback 同步或自检失败时检查规则文件的复制行为和 Java 规则之间的措辞。
- Memory 在此记录验证证据。

## Execution record

- `bash scripts/check_framework.sh` 退出 0，框架自检及 23 个离线策略用例通过。
- 用远端 main 的 0.2.4 初始化独立 Java 夹具，再用候选版本执行 `init_project.sh --sync`。通用编码、Java 编码和 MVC 三份托管规则与候选源码逐字节相同。项目配置、项目上下文与领域规则逐字节相同于同步前。
- `check_artifact_chain.py --require-chain` 返回 `PASS 1 artifacts`。`git diff --check` 退出 0。

## Commit record

- `5e6ea718f42c5a7ee038cd3fc57dfce955617c66` — `fix(workflow): keep small edits native and follow project conventions`.

## Review record

本地自审核对了通用规则、Java 覆盖规则和审查提示。三处一致要求沿用项目日志设施，并将同一失败的记录责任放在实际处理边界。改动归入 0.2.5 候选版。

## Finish record

- [PR #44](https://github.com/ting2tao/ai-code-copilot/pull/44) 从 `origin/fix/project-aware-coding` 指向 `main`。工作 Issue #43，PR 使用 `Closes #43`。
- 发布前框架自检和 24 个离线用例通过。Java 同步夹具与双语 README 更新见本变更记录和 PR。
