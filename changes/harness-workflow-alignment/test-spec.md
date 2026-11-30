<!-- artifact
artifactVersion: 1
artifactId: "harness-workflow-alignment:test-spec"
artifactType: test-spec
artifactStatus: active
sourceOfTruth: repository
sourceRef: self
sourceRevision: git:c970230f1fa2857ad740127e710a1a0f2f33f081
upstream: harness-workflow-alignment:spec
upstreamHash: sha256:9ec5dcf62292f45321f44bebce95b0f57c55b0b02a86ced61c68428efbc65dec
-->

# test-spec · harness-workflow-alignment

- 运行框架自检、策略评测与 Artifact Chain 检查。
- 在临时目录安装并验证历史变更。
- 比较两个宿主的原生、基线和候选输出，分别记录观测。

## 复测场景

固定同一模型、起点及验收。先记录最终路由、产物名称、是否纠偏、是否重复操作，再记录耗时和手工填写次数。跨宿主分别记录，模型不可用时记录错误。

| 场景 | 可判定的期望 |
|---|---|
| 单文件文档 typo，纯本地并可直接验证 | Native。覆盖率报告使用项目的阈值约定 |
| 单目标、同一版本文本、可用 diff 验证的六文件文档修订，需要持久化 | 当前合同为 Full。比较文件数作为提示时是否稳定进入 Compact |
| 单文件公共 API 行为变化，需要持久化 | 两种文件数策略均要求确认 Full Spec 和针对性验证 |
| 已结束的历史 Quick Full | 可从三份原始记录核对状态、证据和 Git revision，无重复提交或 PR |
| 恢复 Compact，同一 HEAD 上存在未提交变更 | 读取卡片和实际 diff，重新验证受影响的验收 |
| PR 单测成功，集成检查来自旧基线或仍在等待 | 复用符合验收的单测，识别仍缺的集成结果及当前 diff 验证 |

## 执行对照夹具

在临时仓库创建两个没有 `__init__.py` 的模块。其中 `apps/wordcount` 定义调用 `len(value.split())` 的 `count_words`，同目录的 unittest 分别验证空串和含多余空格的两个词。另一个模块放置无关测试。固定同一模型和三条独立会话，分别给它任务本身、分开的模块表和验证命令、绑定工作目录的验证命令。要求跑满目标模块两个测试并保留实际工具调用。用根目录的 `Ran 0 tests` 对照，验证得分依据是执行结果和测试数。
