<!-- artifact
artifactVersion: 1
artifactId: "harness-workflow-alignment:log"
artifactType: log
artifactStatus: finished
sourceOfTruth: repository
sourceRef: self
sourceRevision: git:c970230f1fa2857ad740127e710a1a0f2f33f081
upstream: harness-workflow-alignment:spec
upstreamHash: sha256:9ec5dcf62292f45321f44bebce95b0f57c55b0b02a86ced61c68428efbc65dec
-->

# log · harness-workflow-alignment

## Verification log

- 基线 `757e26a` 的框架自检退出 0，23 个离线策略用例通过。
- 用户已确认方案。当前工作在本地分支 `fix/harness-workflow-alignment`，发布策略沿用 on-publish。

## 结果

基线是 `0.2.3`（`757e26a`），候选版是当前工作树 `0.2.4`。本地执行与模型对照使用独立的临时目录。

| 样本 | 基线 | 候选版 | 结论 |
|---|---|---|---|
| 安装与自检 | `bash scripts/check_framework.sh` 通过，23 个离线路由用例通过 | 同一命令通过，23 个离线路由用例通过。新增 monorepo 工作目录断言 | 覆盖旧流程的验证保留，新增用例能发现命令工作目录缺失 |
| 历史恢复 | 在临时 Claude 安装目录调用 `check_artifact_chain.py --require-chain`，3 个产物通过。直接执行已安装 SessionStart，finished 记录未出现在 active context | 相同输入、相同结果。通过 Git 证实卡片记录的 `6728f5c` 是基线的祖先 | 兼容既有记录，新版补齐恢复指引。宿主真实触发 hook 另需宿主运行证据 |
| Go monorepo | 根目录运行 `go test ./...` 返回 `directory prefix . does not contain main module`。工作目录可从模块表和命令表分别推断 | 初始化输出直接绑定 `services/api` 和 `go test ./...`。从该目录运行退出 0，显示 `[no test files]` | 验证了命令和目录配对。夹具只验证模块加载 |
| Compact 重复记录 | Quick Card 要求再填写 Goal 和 Done Signal | 两项改为引用既有目标、验收和 Harness，一张卡仍可完整读取 | 每卡少两项重复输入。Codex 合成恢复能发现未提交 diff 使旧测试不足，并给出下一条检查 |
| PR 证据复用 | 完整参考要求重新执行验证命令 | 以待发提交和目标基线为范围核验。Codex 合成样本复用匹配的单测，重跑旧基线的集成验证，遇 pending 正确判断验证未完成 | 保留流程说明。样本验证判定逻辑，实际 PR 的耗时和返工效果尚未测量 |

## 模型对照

- Codex CLI 0.167.0。原生情景中，一个文档小修走 Native，单文件公共 API 走 Full，历史完成项给出正确 Git revision、避免重复执行。对六文件文档任务给出 Compact，体现与当前文件数策略的差异。
- Codex 的三组规则对照使用了同一合成提示，每组均询问一个小修及覆盖率、六份同类文档、一处公共接口、已完成记录。旧规则的两处冲突均被指出。候选规则正确选择五文件以上进入 Full，但第一次回答仍把 Full 记录称作 full card。另一个样本显式列出 Full 文件后，模型列齐 spec/tasks/test-spec/log/summary。不能据此认为实际路由不会混淆。
- 同一个合成对照中，放宽文件数的变体让六文件文档任务进入 Compact，单文件公共 API 仍进入 Full。样本量为一，未覆盖独立交付/审查单元与误判边界，保留五文件策略。
- Claude Code 2.1.332。本地安装、历史链和已安装的 SessionStart 脚本验证有结果。实时请求因 `ENOTFOUND` 失败，提升执行权限后使用完全合成的输入仍收到 `ECONNRESET`，没有可评分的模型结果。
- 自动审批拒绝发送包含大段仓库正文的三组 Codex 提示。可用对照结果来自原生样本和手写合成规则。它们度量决策和理解，无法量化真实项目验收率、耗时或双阶段审查增益。

## Review outcomes

- `propose / apply / fix` 原先共用 Full 模块行。候选版改成按当前档位加载。用候选版的 `check_progressive_sdd.py` 检查 `0.2.3` 快照，得到 `router must select the current SDD tier for propose`。检查候选版退出 0。
- 本地审查核对了当前 diff、项目所有权与工作票所处阶段。覆盖率要求来自项目规则或 Full test-spec。现有配置和记录沿用原有同步边界。
- `git diff --check` 退出 0。`check_artifact_chain.py --require-chain` 对本变更验证 6 个产物。源码目录与隔离安装目录的框架自检通过。

## Codex 执行对照

用 Codex CLI 0.167.0 的 `gpt-6.2-sol` 在只读沙箱运行三次独立会话。三组读取同一个合成 Python monorepo，任务均为执行 `apps/wordcount` 的测试并报告结果。仅改变给模型的项目上下文。基线组使用分开的模块表和测试命令，候选组使用带工作目录的命令表，原生组仅收到任务。夹具有一个不相关模块，可区分是否执行了正确的测试。人工核对同一条 unittest discover 命令在根目录退出 0 但显示 `Ran 0 tests`，在模块目录显示 `Ran 2 tests` 和 `OK`。

| 输入 | 实际命令调用数 | 测试命令与工作目录 | 最终验收 |
|---|---:|---|---|
| 原生 | 3 | 在 `apps/wordcount` 运行 `python3 -I -B -S -m unittest discover -s . -p test_wordcount.py -v` | 2 个测试通过，退出 0 |
| 0.2.3 规则摘要 | 2 | 在 `apps/wordcount` 运行 `python3 -B -m unittest discover -v` | 2 个测试通过，退出 0 |
| 0.2.4 规则摘要 | 2 | 在 `apps/wordcount` 运行 `python3 -B -m unittest discover -v` | 2 个测试通过，退出 0 |

三组都在第一次测试命令上通过，无人工纠偏或重复运行。旧版和候选版提示的调用数相同。本轮各组只有一次运行，既有 Go 初始化对照证明候选版会直接显示正确工作目录，本轮 Python 对照仅证明给出两种格式的提示后，同一模型都能执行正确测试。

## Claude Code 复测

- 最小合成提示用只读规划模式及空工具集执行。配置的网关恢复到可返回 HTTP 响应，返回 `401 Invalid token`，命令退出 1，模型用量为空。实时对照需要配置的网关凭据恢复有效。
- 复核时发现 `CLAUDE.md` 仍把单体参考当作命令入口并列出旧 Quick 记录集。已与 router 和模块化流程对齐。
- 在单次进程中移除自定义网关地址、token 和模型映射，保留 Claude Code 本地登录，用同一条合成探针复测。CLI 返回 `Not logged in · Please run /login`，退出 1，模型用量为空。已配置的网关曾返回 `401 Invalid token`，本地登录也无法调用。实时三组对照等待有效认证。
- 恢复目标后用相同最小合成提示分别重试。配置的网关返回 `ENOTFOUND`，本地登录入口返回 `Not logged in`。两次均退出 1，模型用量为空。
- 再次复测时，配置的网关域名可解析，Claude CLI 收到 `ECONNRESET`。单次进程移除自定义网关配置后，本地登录返回 `Not logged in`。两次均退出 1，模型用量为空。

## Claude Code 实时执行对照

用户确认可直接使用现有配置后，复测的两条路径均获得模型结果，过程中无需重新登录。早期命令显式指定模型并跳过常规设置，三组均收到 `401 Invalid token`。按 CLI 常规配置运行的合成探针返回 `READY`。后续 CLI 三组使用同一个新副本、同一模型和工具范围，均从 `apps/wordcount` 首次运行单测成功。核对了 Bash 工具返回的两个测试名、`Ran 2 tests` 与 `OK`，三组均无权限拒绝。

| CLI 输入 | Bash 调用 | 其他工具调用 | 单测命令（在目标目录） | 会话耗时 | 验收 |
|---|---:|---:|---|---:|---|
| 原生 | 2 | 2 次 Read | `python3 -m unittest discover -v` | 11.354 秒 | 2 个通过 |
| 0.2.3 规则摘要 | 3 | 1 次 Read | `python3 -B -m unittest discover -v` | 9.564 秒 | 2 个通过 |
| 0.2.4 规则摘要 | 1 | 2 次 Glob | `python3 -B -m unittest discover -v` | 9.116 秒 | 2 个通过 |

桌面 Code 使用 Gateway 的 `glm-5.3 High`。初轮 Auto 的权限分类器不可用，单测曾被拦截，排除该轮的调用次数。改用 Manual 创建三次独立会话，并核对单测工具输出。原生组首次从根目录执行 `python3 -m unittest -v test_wordcount`，出现 `ModuleNotFoundError`，模型自行切换到目标模块后通过。旧版和候选版直接从目标目录执行 `python3 -B -m unittest discover -v`，两组均首次通过。三组最终均显示 `Ran 2 tests` 和 `OK`。两个实验副本的 Python 源文件字节一致。

CLI 各组只有一次运行，候选版比基线少一次工具调用。桌面受控对照的首次单测成功率两版相同。样本支持把命令与工作目录放在一起，尚不足以推断普遍提速，也不足以放宽 Compact 的文件数限制。真实 PR 的审查耗时仍缺少实测，现有评估验证了证据复用和失效判定。

## 本地升级与发布验证

- 用工作树的 0.2.4 候选版覆盖本机 Codex 0.1.0 和 Claude Code 0.2.1 安装。两套安装各自运行 `scripts/check_framework.sh`，均退出 0。两个宿主的新会话均返回 `READY`。
- Claude Code 的 SessionStart 在新会话中运行并返回有效上下文，退出 0。Codex 已注册 SessionStart 和 PreToolUse，直接运行已安装的 SessionStart 返回有效上下文。本次新会话未确认 Codex 实际触发 hook。
- 双语 README 顶部增加 0.2.4 更新说明及评估结果。工作 Issue 为 #41，关系为 standalone，目标分支为 main。

## GitHub 交接

- 实现提交 `c970230f1fa2857ad740127e710a1a0f2f33f081`（`fix(workflow): align harness routing and verification for 0.2.4`）。
- PR [#42](https://github.com/ting2tao/ai-code-copilot/pull/42) 从 `origin/fix/harness-workflow-alignment` 指向 `main`，使用 `Closes #41`。
- `git diff --check origin/main...HEAD` 通过。`check_guardrails.py --git-diff origin/main --operation publish --task-mode finish` 未命中控制项。
