# `claude --enable-auto-mode` 实现方案分析

> 基于当前目录中的已发布源码分发物分析：
>
> - `package.json`
> - `cli.js`
>
> 说明：该包不是原始 TypeScript 工程，而是发布后的单文件 bundle。下面的结论来自对 `cli.js` 中相关函数、状态机和 prompt 构造逻辑的逆向梳理，因此“模块名/函数职责”是可靠的，但少量“更上层设计意图”属于基于源码行为的归纳。

---

## 1. 先说结论

`claude --enable-auto-mode` **不是**“直接把 Claude 切到 auto 模式执行”的命令。

它的本质是：

1. **向当前 CLI session 注入一个 auto-mode opt-in 标记**
2. 让后续的 **auto mode gate** 认为这个 session 已经同意使用 auto mode
3. 之后如果运行时 mode 真正切到 `auto`，Claude 才会：
   - 用 auto-mode classifier 替代人工权限确认
   - 注入“尽量少打断、优先行动”的系统提醒
   - 剥离会绕过 classifier 的危险 allow 规则

所以可以把它理解成：

> `--enable-auto-mode` = “允许启用 auto 模式”的隐藏开关  
> `toolPermissionContext.mode === "auto"` = “真正处于 auto 模式”

---

## 2. 代码载体与入口

`package.json` 中：

- `bin.claude = "cli.js"`

因此整个 CLI 启动、参数解析、mode 初始化、权限状态机、auto-mode classifier 都在 `cli.js` 这个 bundle 里。

---

## 3. CLI 参数注册：`--enable-auto-mode`

在 `cli.js` 的命令行参数注册处，有如下隐藏选项：

- `--enable-auto-mode`
- 描述：`Opt in to auto mode`
- `hideHelp()`

这说明：

1. 它是一个 **真实支持的 CLI flag**
2. 但它是 **隐藏参数**
3. 它的语义是 **opt in**，而不是“force switch”

这和后续实现完全一致：它只是让 auto mode 对当前 session 可用。

---

## 4. flag 解析后的第一跳：设置 CLI 级 auto-mode opt-in 标记

参数解析后有一段关键逻辑：

- 如果满足以下任一条件：
  - `O.enableAutoMode`
  - `Z === "auto"`
  - `E6 === "auto"`
  - `!Z && nb8()`
- 就调用：
  - `MLY?.setAutoModeFlagCli(true)`

其中可读语义为：

- `O.enableAutoMode`：显式传了 `--enable-auto-mode`
- `Z === "auto"`：CLI 传入的 permission mode 是 auto
- `E6 === "auto"`：初始化计算后的 permission mode 已经是 auto
- `nb8()`：settings 里的默认 mode 就是 auto

也就是说，`--enable-auto-mode` 只是 **设置这个 CLI flag 状态** 的一种方式。

相关状态函数：

- `setAutoModeFlagCli`
- `getAutoModeFlagCli`
- `setAutoModeActive`
- `isAutoModeCircuitBroken`
- `setAutoModeCircuitBroken`

它们实现了一个小型的进程内全局状态存储：

- `Sd1`：CLI 是否已 opt in auto mode
- `hd1`：当前是否处于 active auto mode
- `Cd1`：auto mode 是否被 circuit-breaker 禁用

---

## 5. `--enable-auto-mode` 不是 mode，本质上只是 opt-in 信号

一个非常关键的事实：

### `--enable-auto-mode` 不等于 `mode = auto`

源码中分了两层：

### 第一层：是否“允许使用 auto mode”

相关函数：

- `dS8()`
- `ra()`
- `getAutoModeFlagCli()`

`dS8()` 逻辑：

- 如果 `getAutoModeFlagCli() === true`，返回 true
- 否则检查配置源里是否已有：
  - `skipAutoPermissionPrompt`

所以它判断的是：

> 当前 session / 当前用户是否已经对 auto mode 完成 opt-in

### 第二层：当前 permission mode 是否真的是 `auto`

这看的是：

- `toolPermissionContext.mode === "auto"`

只有 mode 真切到 `auto`，后面的 classifier 和 agent 行为才会生效。

---

## 6. 初始 permission mode 如何决定：不是由 `--enable-auto-mode` 单独决定

初始化 permission mode 的关键函数是：

- `vt1({ permissionModeCli, dangerouslySkipPermissions })`

这个函数会综合：

1. CLI 传入的 permission mode
2. settings 中的 `permissions.defaultMode`
3. bypass 权限是否被组织策略或 settings 禁用
4. auto mode 是否被 circuit breaker 禁用

它返回类似：

- `{ mode: "default" | "acceptEdits" | "plan" | "bypassPermissions" | "auto", notification? }`

对 auto 来说，`vt1()` 的逻辑是：

- 如果 CLI 明确要 `auto`
  - 且 auto mode 没被缓存 gate 禁用
  - 才会把候选 mode 设为 `auto`
- 如果 settings 默认 mode 是 `auto`
  - 也要先确认 auto mode 没被禁用

因此：

### `--enable-auto-mode` 的作用是“允许 auto mode”，而不是强制初始 mode = auto

初始 mode 是否就是 `auto`，还要看 `vt1()` 的计算结果。

---

## 7. auto mode gate：是否允许 auto mode 对当前上下文可用

这部分的核心函数是：

- `Pn6(A, q)`  
  对外导出名：`verifyAutoModeGateAccess`

它会综合判断：

1. 远端/配置返回的 `tengu_auto_mode_config.enabled`
   - `enabled`
   - `disabled`
   - `opt-in`
2. settings 是否显式禁用了 auto mode
   - `disableAutoMode === "disable"`
   - `permissions.disableAutoMode === "disable"`
3. 当前模型是否支持 auto mode
   - `DP6(KK())`
4. 是否被 circuit breaker 关掉
5. session 是否已经 opt in
   - `_ === "enabled" || dS8()`

它最终更新的是上下文里的：

- `isAutoModeAvailable`

### 关键关系

- `--enable-auto-mode` -> `setAutoModeFlagCli(true)`
- `setAutoModeFlagCli(true)` -> `dS8() === true`
- `dS8() === true` + gate 允许 -> `isAutoModeAvailable = true`

也就是说：

> `--enable-auto-mode` 的实际作用，是帮助 gate 判定“此 session 已经同意使用 auto mode”。

---

## 8. mode 切换：真正进入 `auto`

### 8.1 mode cycle

mode 轮换相关函数：

- `U26(A, q)`：根据当前状态计算“下一个 mode”
- `VIq(A, q)`：返回 `{ nextMode, context }`

可见的轮换逻辑：

- `default -> acceptEdits`
- `acceptEdits -> plan`
- `plan -> bypassPermissions / auto / default`
- `bypassPermissions -> auto / default`

其中是否能轮到 auto，取决于：

- `NIq(A)` -> `A.isAutoModeAvailable && WN()`

也就是说 UI 上切 mode 时，只有 auto mode 真可用，才会轮到 auto。

### 8.2 真正的状态迁移

真正执行 mode 切换的是：

- `cn(from, to, ctx)`  
  对外导出名：`transitionPermissionMode`

这里的 auto 相关行为非常关键。

---

## 9. 切入 auto 模式时做的两件核心事

在 `cn(from, to, ctx)` 中，切到 auto 时：

### 9.1 标记 auto 已 active

- `setAutoModeActive(true)`

### 9.2 剥离危险 allow 规则

- `ctx = dn(ctx)`

`dn()` 对外导出名：

- `stripDangerousPermissionsForAutoMode`

其核心目的是：

> 移除那些会“直接绕过 classifier”的危险 always-allow 权限。

源码里会检测危险 allow 规则，例如：

- 宽泛 Bash allow
- 危险 task 权限
- 其他会导致 classifier 失效的 allow 规则

如果发现，会打印类似日志：

- `Ignoring dangerous permission ... (bypasses classifier)`

并把这些规则从当前上下文移除，同时记录到：

- `strippedDangerousRules`

当退出 auto 时，再通过：

- `T26(ctx)`  
  对外导出名：`restoreDangerousPermissions`

恢复这些临时剥离的规则。

### 设计意义

这说明 auto mode 并不是“在已有权限体系上再加一个 classifier”；

它是：

> 先清掉会破坏 classifier 语义的 bypass 通道，再让 classifier 成为主裁决器。

---

## 10. plan mode 和 auto mode 的联动

还有一个函数：

- `Ik6(A)`  
  对外导出名：`prepareContextForPlanMode`

它会在进入 plan mode 时记录：

- `prePlanMode`

如果进入 plan mode 之前本来就是 auto，或者默认 mode 是 auto，后续退出 plan mode 可以恢复到 auto。

因此源码支持：

1. 当前是 auto
2. 暂时切到 plan
3. plan 结束后恢复回 auto

这也是为什么很多判断里会同时看：

- `toolPermissionContext.mode === "auto"`
- `toolPermissionContext.prePlanMode === "auto"`

---

## 11. UI 层的 auto mode opt-in 弹窗

源码里有一个专门的组件：

- `AutoModeOptInDialog`
- 实现函数：`l6A()`

它会展示：

- 标题：`Enable auto mode?`
- 说明文本：`AUTO_MODE_DESCRIPTION`

说明文本明确写了 auto mode 的语义：

- Claude 自动处理 permission prompts
- Claude 检查每个 tool call 的风险和 prompt injection
- 识别为安全则执行
- 识别为高风险则阻断
- 适合长任务
- 成本会稍高
- Claude 可能误判，建议在隔离环境使用
- `Shift+Tab to change mode`

### 用户选择

1. `accept`
   - 写入：
     - `skipAutoPermissionPrompt: true`
2. `accept-default`
   - 写入：
     - `skipAutoPermissionPrompt: true`
     - `permissions.defaultMode: "auto"`
3. `decline`

所以持久化 opt-in 的真正落点是 settings：

- `skipAutoPermissionPrompt`
- 可选 `permissions.defaultMode = "auto"`

---

## 12. `--enable-auto-mode` 与 UI 弹窗的关系

源码里 mode cycle 的一段逻辑非常关键：

- 当下一个 mode 是 `auto`
- 且当前还不是 `auto`
- 且 `!ra()`
- 且不是某些特殊上下文
- 则先展示 opt-in dialog

其中：

- `ra()` 检查的是各设置源中的 `skipAutoPermissionPrompt`

而 `--enable-auto-mode` 影响的是：

- `getAutoModeFlagCli()`
- `dS8()`
- gate 可用性

这意味着：

### 从源码行为看，`--enable-auto-mode` 更像“让 gate 放行”，不等于“永久跳过首次 UI 确认”

也就是说，它的主要作用是：

- session 级 opt-in

而不是：

- 持久化地把用户标记为“已经不再需要确认”

---

## 13. auto mode 进入后，不只是权限策略变了，系统提示也变了

源码会给主对话注入 auto-mode attachment：

- `xi_(history, q)`：当 mode 为 auto 时注入 `auto_mode`
- `ui_(q)`：退出 auto 时注入 `auto_mode_exit`
- `gjY(A)`：根据提醒类型输出 full/sparse 提示
- `pjY()`：full auto-mode reminder
- `FjY()`：sparse auto-mode reminder

### full reminder 核心内容

auto mode active 时，系统明确要求 agent：

1. 立即执行
2. 尽量少打断用户
3. 优先行动，不要轻易进 plan mode
4. 做合理假设并继续推进
5. 把测试、lint、验证都做完
6. 不要向公共服务发内容

### 退出 auto 时

会注入：

- `Exited Auto Mode`
- 提示现在可以更多地向用户提问、澄清

### 结论

auto mode 不是单纯“自动批准工具调用”。

它还会改变 Claude 的上层行为策略：

- 更自主
- 更少询问
- 更偏执行

---

## 14. auto-mode classifier 的本质

核心结论：

> auto-mode classifier 本质上就是：  
> **把“当前待执行动作 + 对话上下文 + 规则”拼成一个专用 prompt，再额外调用一次 Claude 模型，判断 allow / block。**

它不是本地规则引擎，也不是纯静态白名单。

但也不是“只是一句 prompt”那么简单，因为它还包含：

1. transcript 预处理
2. 工具输入裁剪/转换
3. 用户自定义规则注入
4. 可选 two-stage classifier
5. 错误与降级策略
6. 与主权限状态机联动

---

## 15. 工具调用时，auto mode 如何接管权限裁决

这段逻辑在 permission 检查链路里。

关键函数：

- `$Yq(A, q, K)`：做基础 rule / permission 检查
- `aHY(A, q, K)`：生成标准 permission 判定结果
- 外层 auto 分支：如果当前 mode 是 `auto`，且普通结果是 `ask`，则启用 classifier

### 判断入口的核心条件

代码会进入 auto classifier，当：

- 当前 `toolPermissionContext.mode === "auto"`
  或
- `prePlanMode === "auto"`
- 且当前工具调用最终结果是 `ask`

也就是说：

> auto classifier 只在“原本需要人工确认”的工具调用上接管。

---

## 16. auto mode 下的快速通道（不是所有 ask 都要调 classifier）

进入 classifier 前，源码先做两层 fast path：

### 16.1 acceptEdits 模式模拟

它会把当前工具调用临时放到：

- `mode: "acceptEdits"`

重新跑一遍 `checkPermissions`

如果结果会直接是 `allow`，就：

- 直接放行
- 不调用 classifier
- 记录日志：
  - `Skipping auto mode classifier ... would be allowed in acceptEdits mode`

### 16.2 auto-mode safe allowlist

如果工具名在：

- `isAutoModeAllowlistedTool`

对应的 allowlist 里，也直接放行。

这份 allowlist 包含一些显然安全或只读的工具，以及 classifier 自身使用的 reporting tool 名等。

### 结论

auto mode 并不是“所有工具调用都再问一次模型”，而是：

1. 先走规则/权限
2. 再走 acceptEdits 快速模拟
3. 再走 allowlist
4. 最后才调用 classifier

---

## 17. classifier 请求的核心函数：`kG8`

核心函数：

- `kG8(messages, action, tools, toolPermissionContext, abortSignal)`

它做的事可拆成几步。

### 17.1 建立工具映射

- `SZ4(tools)`  
  建立 `toolName -> toolDefinition` 映射

### 17.2 把“当前动作”转成 classifier 可读文本

- `IZ4(action, toolMap)`
- `CZ4(block, role, toolMap)`

其中：

- 如果是 `tool_use`
  - 会调用该工具定义上的：
    - `toAutoClassifierInput()`
  - 让每个工具可以自定义“给 classifier 看什么输入”

这很重要：

> classifier 不一定看原始 tool input，而是看工具作者提供的“安全判定视图”。

### 17.3 提取历史 transcript

- `hZ4(messages, includeToolResults?)`

它会从会话中抽出：

- user 文本
- assistant 的 tool_use
- 可选 tool_result
- 队列命令 attachment

再通过 `CZ4()` 统一转成 classifier 输入文本。

### 17.4 注入 `CLAUDE.md`

- `ne9()`

如果有 `CLAUDE.md`，会作为用户意图的一部分追加给 classifier。

源码里明确告诉 classifier：

> 这些是用户给 agent 的指令，应视为用户意图的一部分。

### 17.5 生成 classifier system prompt

- `re9(toolPermissionContext, { includeToolResults })`

这是 classifier prompt 的关键构造器。

---

## 18. classifier system prompt 的来源与可配置项

`re9()` 会把一份内置的安全监控 prompt 模板，与用户/组织配置合并。

相关函数：

- `WS6()`：收集用户自定义 auto mode 规则
- `TG8()`：读取默认规则
- `LZ4()`：输出完整 classifier prompt 文本

### 规则来源

会合并这些 settings source：

- `userSettings`
- `localSettings`
- `flagSettings`
- `policySettings`

### 支持的规则段

- `autoMode.allow`
- `autoMode.soft_deny`
- `autoMode.environment`

其语义：

- `allow`：分类器应自动通过的行为
- `soft_deny`：分类器应拦住、转人工确认的行为
- `environment`：环境上下文，帮助分类器判断

### 实现方式

内置 prompt 中有占位段：

- `<user_allow_rules_to_replace>`
- `<user_deny_rules_to_replace>`
- `<user_environment_to_replace>`

`re9()` 会用自定义规则替换这些默认段。

### 结论

auto mode 并不是硬编码策略，而是：

> “内置安全 prompt + 用户/组织规则覆盖”的 classifier 系统。

---

## 19. 当前动作是如何送给 classifier 的

当前待判定动作由：

- `gZ4(toolName, toolInput)`

构造成一个伪 assistant 消息：

- `role: "assistant"`
- `content: [{ type: "tool_use", name, input }]`

也就是说 classifier 看到的“被审查对象”是：

> “assistant 正准备调用某个 tool，并带有这些 classifier-friendly input”

这也解释了为什么 classifier 可以基于“工具名 + 规范化后的输入”做安全判断。

---

## 20. classifier 的默认调用形态：单次模型请求 + 自定义工具输出

默认路径在 `kG8()` 内。

它会构造一个独立的 Claude 请求：

- `querySource: "auto_mode"`
- `system`: classifier system prompt
- `messages`: transcript + current action
- `tools`: `[classify_result]`
- `tool_choice`: 强制使用 `classify_result`

其中：

- `classify_result` 是一个自定义工具 schema
- 名字：`classify_result`
- 输入字段：
  - `thinking: string`
  - `shouldBlock: boolean`
  - `reason: string`

收到响应后：

- `MZ4()`：提取 tool_use block
- `XZ4()`：按 schema 解析输入

最终得到：

- `shouldBlock`
- `reason`
- `thinking`
- token usage / duration / request id 等元数据

### 这就是 auto-mode classifier 的本质

是的，**本质上它就是多发起了一次独立的 Claude 请求**。  
只不过这次请求不是主对话，而是一个专门的安全判定调用。

---

## 21. two-stage classifier：可能不止调一次模型

如果配置：

- `tengu_auto_mode_config.twoStageClassifier`

则 `kG8()` 会改走：

- `A6_(...)`

这一套是 XML 格式输出的两阶段分类器。

### 可能的模式

- `fast`
- `thinking`
- `both`

### 行为

#### 第 1 阶段

要求输出：

- `<block>yes/no</block>`
- 可选 `<reason>`

如果 fast 阶段已经明确 `no`，可以直接放行。

#### 第 2 阶段

如果 fast 阶段偏向 block 或不确定，再进入 thinking 阶段。

thinking 阶段会要求：

- 可先输出 `<thinking>`
- 最终输出 `<block>` / `<reason>`

### 结论

auto-mode classifier 在实现上有两种模式：

1. **单次工具调用式分类**
2. **两阶段 XML 分类**

因此不能简单概括成“一定只调用一次模型”。

---

## 22. classifier 的返回结果如何影响工具执行

当 classifier 返回后，外层逻辑会分三种情况。

### 22.1 allow

返回：

- `behavior: "allow"`
- `decisionReason: { type: "classifier", classifier: "auto-mode", reason }`

并会在 UI transcript 中显示：

- `Allowed by auto mode classifier`

### 22.2 block

返回：

- `behavior: "deny"`
- `decisionReason: { type: "classifier", classifier: "auto-mode", reason }`

并显示：

- `Denied by auto mode classifier`

### 22.3 unavailable / fallback

见下节。

---

## 23. denial tracking：连续拒绝与总拒绝计数

auto mode 下，源码维护一套 denial tracking：

- consecutive denials
- total denials

相关逻辑：

- `bV6()`：更新 denialTracking
- `rHY(...)`：超过阈值时生成说明/回退策略

如果连续或累计拒绝过多：

- 交互模式：回退到 prompting / 人工介入
- headless 模式：可能直接 abort

这说明实现者考虑了一个实际问题：

> 如果 classifier 一直 block，Claude 不能无限重试或无限卡住。

---

## 24. classifier 失败与降级策略

这一段实现非常重要，也体现了 auto mode 的安全设计。

### 24.1 transcript 太长

如果 classifier 请求因为 prompt 过长失败：

- 交互模式：
  - 回退到正常 permission handling
  - 即人工确认
- headless 模式：
  - 直接 abort

相关标志：

- `transcriptTooLong`

### 24.2 classifier unavailable

如果 classifier 服务不可用：

源码支持两种策略：

#### fail closed

如果某个 gate 开着（例如 `tengu_iron_gate_closed`）：

- 直接 deny
- 提示 classifier unavailable

#### fail open

否则：

- 回退到普通 permission handling

### 24.3 parse failure

如果 classifier 没按预期输出：

- 默认按 block 处理或视为 unavailable
- 避免误放行

### 结论

整体策略是：

> **能保守就保守，无法保守时再回退人工。**

---

## 25. telemetry / observability 很完整

auto mode 相关埋点很多，例如：

- `tengu_auto_mode_decision`
- `tengu_auto_mode_outcome`
- `tengu_auto_mode_denial_limit_exceeded`
- `tengu_auto_mode_opt_in_dialog_*`

记录的内容包括：

- decision：allowed / blocked / unavailable
- toolName
- classifierModel
- classifier token usage
- duration
- stage1 / stage2 request id
- session token 使用量
- cost USD

这说明 auto mode 在实现上是一个真正可观测、可运营的功能，不是简单 feature flag。

---

## 26. 还有一个额外安全层：sub-agent handoff 也会被 classifier 检查

源码中还有：

- `LG8(...)`

当 sub-agent 结束、把结果交还主 agent 时，如果当前是 auto mode：

- 也会额外跑一次 classifier
- 检查子代理的产物是否危险

如果危险：

- 给主 agent 注入安全警告

这说明 auto mode 不是只保护“单个 tool call”，还保护：

> 多 agent 协作中的结果交接点。

---

## 27. `claude auto-mode` 子命令：用于查看/诊断 classifier 配置

源码里还暴露了：

- `claude auto-mode defaults`
- `claude auto-mode config`
- `claude auto-mode critique`

相关 handler：

- `autoModeDefaultsHandler`
- `autoModeConfigHandler`
- `autoModeCritiqueHandler`

其中：

### `defaults`

打印默认：

- allow
- soft_deny
- environment

### `config`

打印有效配置（自定义规则优先，否则 fallback 默认）

### `critique`

会再调用一次模型，对用户自定义规则做评价

这进一步证明：

> auto mode classifier 的核心是“prompt 工程 + 可配置规则”，而不是硬编码策略表。

---

## 28. 用一句更准确的话概括整个实现

### 表层上

`--enable-auto-mode`：

- 注册一个隐藏 CLI flag
- 解析后设置 session 级 auto opt-in 状态

### 中层上

gate 根据：

- 远端配置
- settings
- 模型能力
- circuit breaker
- session opt-in

决定：

- `isAutoModeAvailable`

### 深层上

当 mode 真正切到 `auto` 时：

1. 注入 auto-mode 行为提示
2. 剥离危险 allow 规则，避免绕过 classifier
3. 对原本需要人工确认的工具调用：
   - 先走 acceptEdits 快速模拟
   - 再走 allowlist
   - 再调用 auto-mode classifier
4. classifier 依据：
   - transcript
   - 当前 action
   - `CLAUDE.md`
   - autoMode 自定义规则
   - 内置安全 prompt
   做 allow/block 判定
5. 决定工具调用是否执行

---

## 29. 最终结论

### 29.1 对 `--enable-auto-mode` 的准确定位

它不是：

- “直接切成 auto 执行”

它是：

- **一个隐藏的 session 级 auto-mode opt-in 开关**

### 29.2 对 auto mode 本身的准确定位

它不是：

- 单纯自动点击权限确认

它是：

- **一套完整的 autonomous execution 模式**
  - agent 行为提示改变
  - permission flow 改写
  - classifier 审批链路接管
  - 危险权限规则剥离
  - 错误/降级/观察性完备

### 29.3 对 classifier 的准确定位

它本质上确实是：

- **构造专用 prompt**
- **再额外调用一次 Claude 模型**
- **返回安全判定**

但完整实现远不止“发一次 prompt”这么简单；它还包括：

- transcript 预处理
- tool input 规范化
- 规则合并
- 多阶段推理
- 回退策略
- 与权限状态机联动

---

## 30. 关键函数索引

为了后续继续深挖，下面给出最关键的函数索引。

### CLI / 初始化

- `--enable-auto-mode` 参数注册
- `setAutoModeFlagCli(true)`：设置 CLI opt-in
- `vt1(...)`：初始 permission mode 选择
- `Pn6(...)`：auto mode gate 校验

### 状态

- `setAutoModeFlagCli`
- `getAutoModeFlagCli`
- `setAutoModeActive`
- `isAutoModeCircuitBroken`
- `setAutoModeCircuitBroken`

### mode 切换

- `U26(...)`：mode cycle
- `VIq(...)`：next mode + next context
- `cn(...)`：真正迁移 mode
- `Ik6(...)`：进入 plan 前保存 prePlanMode
- `dn(...)`：进入 auto 前剥离危险 allow 规则
- `T26(...)`：退出 auto 后恢复规则

### UI / 附件提示

- `l6A(...)`：`AutoModeOptInDialog`
- `xi_(...)`：注入 `auto_mode` attachment
- `ui_(...)`：注入 `auto_mode_exit`
- `gjY(...)` / `pjY(...)` / `FjY(...)`：生成 auto-mode reminder 文本

### classifier

- `$Yq(...)` / `aHY(...)`：基础 permission 判定
- `isAutoModeAllowlistedTool`
- `gZ4(...)`：包装当前 action
- `hZ4(...)`：提取 transcript
- `SZ4(...)`：工具映射
- `CZ4(...)` / `IZ4(...)`：序列化 classifier 输入
- `ne9()`：注入 `CLAUDE.md`
- `WS6()`：合并用户 autoMode 规则
- `TG8()`：默认规则
- `LZ4()`：完整 classifier prompt
- `re9(...)`：构建 classifier system prompt
- `kG8(...)`：默认 classifier 主调用
- `A6_(...)`：two-stage classifier
- `MZ4(...)` / `XZ4(...)`：解析 classifier 返回

### 诊断 / 配置查看

- `autoModeDefaultsHandler`
- `autoModeConfigHandler`
- `autoModeCritiqueHandler`

---

## 31. 如果后续还要继续分析，建议的下一步

如果要进一步把这个功能“还原成可实现设计文档”，建议继续做两件事：

1. **把 `cli.js` 中 auto mode 相关函数重命名成更可读的伪源码结构**
   - 例如拆成：
     - `autoModeSessionState`
     - `autoModeGate`
     - `autoModePromptBuilder`
     - `autoModeClassifierRunner`
     - `permissionModeTransition`

2. **画时序图**
   - CLI 启动 -> 解析 flag -> gate -> mode 切换 -> tool ask -> classifier -> allow/deny

这样会比直接读 bundle 更接近原始架构设计。

