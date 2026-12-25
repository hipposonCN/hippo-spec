# Hippo Spec

让不同 Agent 在改动长期行为约定、接手任务、跨仓协作或执行高风险操作时，共用同一份目标、授权和验收依据。产品决策由项目保存，执行者自行选择合适的实现方法。

## 什么时候用

普通单仓开发、修复、审查和调查直接按项目约定完成。无需选择模式、加载方法包或增设任务记录。用户点名或项目明确要求时遵照执行。工作中发现以下情况，再读 [SKILL.md](SKILL.md) 中的相关部分。

| 场景 | 要保留的信息 | 例子 |
| --- | --- | --- |
| 长期行为约定变化 | 现行要求、变更范围和验收例子 | 修复偏离约定的实现可以直接做。改变公开 API 的默认值，即使只改一行，也要同步原约定。 |
| 跨会话接手或委派 | 有效任务、负责人、版本、可写范围和回传位置 | 接手者复核当前指派。已有记录能说明的内容直接引用。 |
| 多仓协同交付 | 受影响的接口、固定版本组合和联合验证 | 两边各自通过测试后，仍要验证实际组合。 |
| 权限、正式数据写入、对外交付、发布等高风险工作 | 明确授权、项目门禁、真实回执和必要的读回 | 要求验证本地候选时，停在本地。只有获得发布授权，才执行对应发布操作。 |

只读请求始终保持只读。加载 Skill 不授予推送、合并、上线、发送或委派权限。项目原有的验收和审查要求对普通工作同样有效。

## 接手一个任务

可以自然描述任务，也可以显式调用。

```text
$hippo-spec 接手这个跨仓修复。沿用已有任务和验收要求，核对两个仓的版本。
本次仅交付本地验证结果，说明哪些证据可以复用、哪些需要补验。
```

只在跨执行者或会话时传递 [交接信息](SKILL.md#hand-off)。把当前目标、禁止事项、基线、负责人、相关标准和地图修订、验收及回传位置放入原任务或消息。已有交接格式可继续使用，旧记录的 `lane` 不要求重填。接手者应能访问所引用的输入，交接中不传凭据或正式业务数据。

并行范围和人数由本次授权、宿主和项目约束决定。只有协调者拆分任务，每个工作树和共享可写资源同一时间只有一名写入者。独立审查只读。原负责人跟进到约定终点，普通返修沿用原任务和 PR。

## 什么算完成

从实际受影响的用户入口验证结果和副作用。已有证据需要对应仍然适用的代码、依赖、测试数据、检查逻辑和环境。保留原始运行身份，注明复用或新跑。缺少有效证据的必需检查即使以零退出码跳过，该项仍然未通过。

- 功能地图只维护本次受影响的入口、前置条件、操作、预期结果和证据。新验证方法至少跑通一个适用路径，未实跑的仍标为草稿。
- 本地通过、当前提交的 CI、合并、实际激活和运行读回分别举证。只要求交付目标涉及的层级。等待中的会话、已配置的定时任务和真实唤醒也分别确认。
- 研究结论的证据质量、真实设备上的体验和真人评价各有自己的验收依据。工程测试只能证明它实际覆盖的部分。

## 按需查阅

| 当前问题 | 资料 |
| --- | --- |
| 哪份行为约定仍然有效，怎样更新已有 OpenSpec | [行为记录](references/full-lifecycle.md) |
| 需要验证哪条路径，地图或工具失效怎么办 | [工程验收](references/engineering-discipline.md#agent-operated-verification)、[验证入口维护](references/project-verification.md) |
| 交付需要宿主的 PR、CI、浏览器或等待能力 | [通用交付](references/generic-delivery.md)，再按需查看 [Codex](references/codex-delivery.md) 或 [Cursor](references/cursor-delivery.md)。Claude Code 使用通用说明。 |
| 遇到难以判断的边界，或需要专项方法 | [判断示例](references/routing-examples.md)、[和其他工具配合](references/skill-composition.md)、[诊断](references/diagnosing-bugs.md)、[领域建模](references/domain-modeling.md) |

## 安装和更新

在宿主不会扫描的地方保留一份固定版本的干净检出。通过 [宿主配置](references/hosts.md) 选择目标。已有个人配置请直接复用。全局只需保留[短入口](references/host-pointer.md)，项目细则留在项目中。

```bash
# 首次使用时按需复制并编辑示例，检查 source 和 hosts
cp -n profiles/example.json ~/.agents/hippo-spec.profile.json
python3 scripts/install_hosts.py          # 预览
python3 scripts/install_hosts.py --apply  # 同步选定的包与入口
python3 scripts/install_hosts.py --check  # 检查差异
```

复制安装会写入 `.hippo-spec-pin`。以文件内容和版本共同核对安装状态。先保留本机差异，再从固定源更新。手写入口由使用者合并，界面中的规则需另行核实。已在执行的任务沿用约定版本。

## 检查改动

```bash
python3 scripts/validate_package.py
python3 -m unittest discover -s tests -v
python3 scripts/prepare_method_case.py handoff --output /tmp/example-01
```

最后一条命令需要一个尚不存在的目录。它只生成离线工作区、请求和独立评分依据。检查包和案例工具不会调用模型。评估触发与实际效果时，按[行为评测说明](references/method-evaluation.md)隔离安装和任务，比较真实动作、产物和人工介入。

MIT 许可。诊断和领域建模参考 Matt Pocock 的方法，验证与评测参考 pstack。详见[来源和许可](THIRD_PARTY_NOTICES.md)。
