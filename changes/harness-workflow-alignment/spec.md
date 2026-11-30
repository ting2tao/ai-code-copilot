<!-- artifact
artifactVersion: 1
artifactId: "harness-workflow-alignment:spec"
artifactType: spec
artifactStatus: approved
sourceOfTruth: repository
sourceRef: self
sourceRevision: git:c970230f1fa2857ad740127e710a1a0f2f33f081
upstream: harness-workflow-alignment:design-brief
upstreamHash: sha256:af37cd0f29dc69a721643b291f1b203e350ac0d3e69c63f122b18c08df3f1840
-->

# spec · harness-workflow-alignment

## Goal Contract

- Goal：让新建、恢复、验证和交接在文档与运行入口产生一致结果。
- Done Signal：新小变更使用 Compact，超出边界或涉及公共合同使用 Full。历史 Quick Full 可读取。测试覆盖率来自项目合同。记录实际安装、自检、恢复和宿主对照结果。
- Guardrails：使用既有风险和权限边界，用户要求避免新增护栏和环境变量。
- Fallback：验证环境不可用时记录具体失败。样本不足以支持更改的默认策略保留，记录原因。
- Memory：将命令、差异和结论写入本变更日志。

## Acceptance

1. README 两种语言、AGENTS、CLAUDE、规则和完整参考与模块化合同一致。
2. 0.2.3 的历史记录可按原结构恢复，已完成记录可追溯。
3. 代表性样本覆盖低风险、跨模块或公开合同、恢复和安装。记录实际输出、覆盖范围和限制。
4. 对工作目录和验证入口、Compact 重复字段、交接复用以及文件数阈值逐项评估。仅采用证据支持的调整。
