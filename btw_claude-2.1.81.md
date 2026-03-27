# Claude Code `/btw` 实现分析

## 结论

`/btw` 不是操作系统层面的线程或进程 fork，而是 **在同一个 Node.js 进程里，fork 一份隔离的 agent 上下文**，再发起一次独立的 Claude API 查询。  
主对话继续运行，`/btw` 这次查询作为一个“轻量 side question agent”并行执行。

---

## 整体调用链

```text
用户输入 /btw <question>
    ↓
Skill 注册表命中 "btw"
    ↓
module_o24.js: skill 元信息
    ↓
module_r24.js: call(sendMessage, context, question)
    ↓
React 组件 Mr_ 挂载
    ↓
eC8({ question, cacheSafeParams })
    ↓
GZ(...)            ← fork agent 的核心封装
    ↓
lS(...)            ← async generator 主消息循环
    ↓
JU_(...)           ← 查询执行器
    ↓
H.callModel(...)
    ↓
Zv6(...)
    ↓
Anthropic SDK: beta.messages.create(...)
```

---

## 1. `/btw` skill 的定义

`/btw` 在 `module_o24.js` 里注册为一个 `local-jsx` skill：

```js
{
  type: "local-jsx",
  name: "btw",
  description: "Ask a quick side question without interrupting the main conversation",
  isEnabled: () => true,
  isHidden: false,
  immediate: true,
  argumentHint: "<question>",
  load: () => Promise.resolve().then(() => (r24(), n24)),
  userFacingName() { return "btw"; }
}
```

含义：

- `local-jsx`：本地 React/Ink UI 组件来渲染
- `immediate: true`：输入后立即执行
- `load()`：懒加载具体实现模块

---

## 2. `call()` 入口

`module_r24.js` 中：

```js
async function call(sendMessage, context, question) {
  let q = question?.trim();
  if (!q) {
    sendMessage("Usage: /btw <your question>", { display: "system" });
    return null;
  }

  saveGlobalConfig((cfg) => ({
    ...cfg,
    btwUseCount: cfg.btwUseCount + 1,
  }));

  return <Mr_ question={q} context={context} onDone={sendMessage} />;
}
```

它做三件事：

1. 校验参数
2. 记录 `btwUseCount`
3. 返回一个 JSX 组件，真正开始 side question 的请求

---

## 3. React 组件如何工作

`Mr_` 是 `/btw` 的 UI 组件，负责：

- 显示问题
- 显示 “Answering...” 的 spinner
- 在 `useEffect` 中发起 side question 请求
- 展示返回内容或错误
- 支持按 `Space / Enter / Escape / Ctrl+C / Ctrl+D` 关闭

它不会阻塞主会话；只是额外渲染一块 UI。

---

## 4. `eC8()`：side question 的核心封装

这是 `/btw` 的真正“子 agent 请求”入口：

```js
async function eC8({ question, cacheSafeParams }) {
  let prompt = `<system-reminder>This is a side question from the user...
  ...
  You have NO tools available
  ...
  maxTurns: 1
  ...</system-reminder>\n\n${question}`;

  let result = await GZ({
    promptMessages: [U8({ content: prompt })],
    cacheSafeParams,
    canUseTool: async () => ({
      behavior: "deny",
      message: "Side questions cannot use tools",
      decisionReason: { type: "other", reason: "side_question" },
    }),
    querySource: "side_question",
    forkLabel: "side_question",
    maxTurns: 1,
    skipCacheWrite: true,
  });

  return { response: Jr_(result.messages), usage: result.totalUsage };
}
```

这里明确限定了 `/btw` 的行为：

- **不能用工具**
- **只能回答一轮**
- **共享上下文，但作为独立实例运行**
- **不写缓存**

这说明 `/btw` 的本质是：  
**基于当前上下文，发起一次受限的独立 Claude 查询。**

---

## 5. `GZ()`：fork agent 的核心

`GZ()` 是 Claude Code 内部真正的 “forked agent query” 封装。

关键代码结构：

```js
async function GZ({
  promptMessages,
  cacheSafeParams,
  canUseTool,
  querySource,
  forkLabel,
  overrides,
  maxOutputTokens,
  maxTurns,
  onMessage,
  skipTranscript,
  skipCacheWrite,
}) {
  let collected = [];
  let usage = { ...xW };

  let {
    systemPrompt,
    userContext,
    systemContext,
    toolUseContext,
    forkContextMessages,
  } = cacheSafeParams;

  let forkedToolUseContext = fo6(toolUseContext, overrides);
  let messages = [...forkContextMessages, ...promptMessages];
  let transcript = skipTranscript ? undefined : hI(forkLabel);

  for await (let msg of lS({
    messages,
    systemPrompt,
    userContext,
    systemContext,
    canUseTool,
    toolUseContext: forkedToolUseContext,
    querySource,
    maxOutputTokensOverride: maxOutputTokens,
    maxTurns,
    skipCacheWrite,
  })) {
    ...
    collected.push(msg);
    onMessage?.(msg);
    ...
  }

  forkedToolUseContext.readFileState.clear();

  return { messages: collected, totalUsage: usage };
}
```

### 关键点

- 它把原始上下文拆成：
  - `systemPrompt`
  - `userContext`
  - `systemContext`
  - `toolUseContext`
  - `forkContextMessages`
- 然后调用 `fo6(...)`，生成一份 **fork 后的工具上下文**
- 再用 `lS(...)` 跑一套完整但独立的 agent 消息循环

所以，“fork” 的本质不是线程，而是：

> **复制/隔离一份 agent 运行时上下文，然后在同一进程里启动一条新的异步查询流。**

---

## 6. `fo6()`：真正的“上下文 fork”

`fo6()` 是最关键的函数。它负责从父 agent 的 `toolUseContext` 生成子 agent 的上下文。

核心逻辑：

```js
function fo6(parent, overrides) {
  let abortController =
    overrides?.abortController ??
    (overrides?.shareAbortController
      ? parent.abortController
      : sp(parent.abortController));

  let getAppState = overrides?.getAppState
    ? overrides.getAppState
    : overrides?.shareAbortController
      ? parent.getAppState
      : () => {
          let state = parent.getAppState();
          if (state.toolPermissionContext.shouldAvoidPermissionPrompts) return state;
          return {
            ...state,
            toolPermissionContext: {
              ...state.toolPermissionContext,
              shouldAvoidPermissionPrompts: true,
            },
          };
        };

  return {
    readFileState: qx(overrides?.readFileState ?? parent.readFileState),
    nestedMemoryAttachmentTriggers: new Set(),
    dynamicSkillDirTriggers: new Set(),
    discoveredSkillNames: new Set(),
    toolDecisions: void 0,
    contentReplacementState: overrides?.contentReplacementState ??
      (parent.contentReplacementState ? vzq(parent.contentReplacementState) : void 0),
    abortController,
    getAppState,
    setAppState: overrides?.shareSetAppState ? parent.setAppState : () => {},
    setAppStateForTasks: parent.setAppStateForTasks ?? parent.setAppState,
    localDenialTracking: overrides?.shareSetAppState ? parent.localDenialTracking : IS8(),
    setInProgressToolUseIDs: () => {},
    setResponseLength: overrides?.shareSetResponseLength ? parent.setResponseLength : () => {},
    pushApiMetricsEntry: overrides?.shareSetResponseLength ? parent.pushApiMetricsEntry : void 0,
    updateFileHistoryState: () => {},
    updateAttributionState: parent.updateAttributionState,
    addNotification: void 0,
    setToolJSX: void 0,
    setStreamMode: void 0,
    setSDKStatus: void 0,
    openMessageSelector: void 0,
    options: overrides?.options ?? parent.options,
    messages: overrides?.messages ?? parent.messages,
    agentId: overrides?.agentId ?? hI(),
    agentType: overrides?.agentType,
    queryTracking: {
      chainId: fU_(),
      depth: (parent.queryTracking?.depth ?? -1) + 1,
    },
    ...
  };
}
```

### 它具体做了什么

#### 6.1 深拷贝/隔离的部分

- `readFileState`
- `contentReplacementState`
- `nestedMemoryAttachmentTriggers`
- `dynamicSkillDirTriggers`
- `discoveredSkillNames`
- `localDenialTracking`

这些是 **子 agent 的独立可变状态**。

#### 6.2 共享的部分

- `options`
- `messages`
- `updateAttributionState`
- `fileReadingLimits`

这些是 **共享的只读或安全共享状态**。

#### 6.3 被禁用的副作用

子 agent 的很多 setter 被替换成空函数：

- `setAppState: () => {}`
- `setInProgressToolUseIDs: () => {}`
- `updateFileHistoryState: () => {}`
- `addNotification: void 0`
- `setToolJSX: void 0`
- `setStreamMode: void 0`

这意味着：

> fork 出来的子 agent 不能直接修改主 agent 的 UI 和运行时状态。

#### 6.4 独立身份

每个 fork agent 都有：

- 新的 `agentId`
- 新的 `queryTracking.chainId`
- `depth + 1`

也就是说，系统明确把它看作主查询链上的“子查询”。

---

## 7. `sp()`：AbortController 的单向继承

`sp()` 用来从父 agent 生成子 agent 的 abort controller。

```js
function sp(parentController) {
  let child = Z5();
  if (parentController.signal.aborted) {
    child.abort(parentController.signal.reason);
    return child;
  }

  let childRef = new WeakRef(child);
  let parentRef = new WeakRef(parentController);
  let onAbort = VR9.bind(parentRef, childRef);

  parentController.signal.addEventListener("abort", onAbort, { once: true });
  child.signal.addEventListener("abort", ER9.bind(parentRef, new WeakRef(onAbort)), {
    once: true,
  });

  return child;
}
```

含义：

- 父取消时，子也会取消
- 子的生命周期结束时会清理监听器
- 用 `WeakRef` 防止内存泄漏

这是一种 **单向继承取消信号** 的实现。

---

## 8. 真正的模型调用：`lS()` → `JU_()` → `callModel()`

`GZ()` 本身不直接请求模型，而是进入内部 agent 消息循环：

```js
async function* lS(A) {
  let tasks = [];
  let result = yield* JU_(A, tasks);
  for (let t of tasks) ag(t, "completed");
  return result;
}
```

`JU_()` 里维护完整的回合状态：

- 历史消息
- 自动 compact
- 工具权限
- thinking config
- tool execution streaming
- query tracking

在循环里真正调用模型：

```js
for await (let chunk of H.callModel({
  messages: CS8(messages, userContext),
  systemPrompt,
  thinkingConfig,
  tools,
  signal: abortController.signal,
  options: {
    model,
    fallbackModel,
    querySource,
    agents,
    allowedAgentTypes,
    maxOutputTokensOverride,
    queryTracking,
    agentId,
    skipCacheWrite,
  },
})) {
  ...
}
```

底层 `callModel` 实际实现是 `Zv6()`，最终会调用 Anthropic SDK：

```js
j.beta.messages.create(...)
```

所以 `/btw` 的“子线程”本质上是：

> **一条独立的 async generator 消息流，跑在同一个事件循环里，但拥有自己的上下文、agentId、abortController、query chain 和权限限制。**

---

## 9. 为什么 `/btw` 不会打断主任务

因为它根本没有去复用主 agent 的执行栈，而是：

1. 复制出一份 fork context
2. 在 React 组件里新发起一条异步查询流
3. 禁止子 agent 改主 agent 的状态
4. 工具权限全 deny
5. 只执行 1 turn

因此主 agent 继续原来的任务，`/btw` 只是额外并行跑一次轻量查询。

---

## 10. `/btw` 的实现本质

可以概括为：

### 不是

- 不是 `child_process.fork`
- 不是 `worker_threads`
- 不是系统线程

### 而是

- **context fork**
- **query fork**
- **async generator based concurrent execution**

即：

> 在同一个 Node.js 进程中，通过拷贝并约束 `toolUseContext`，再启动一条新的异步查询循环，模拟出一个“独立的子 agent”。

---

## 11. 简化模型

```js
async function btw(question, parentContext) {
  const childContext = forkContext(parentContext);   // fo6()

  const result = await runAgentQuery({               // GZ() + lS()
    context: childContext,
    messages: [...parentContext.messages, user(question)],
    canUseTool: denyAll,
    maxTurns: 1,
    label: "side_question",
  });

  return extractAnswer(result);
}
```

---

## 一句话总结

Claude Code 的 `/btw` 是通过 **fork 一份隔离的 agent 上下文（而不是 fork 线程）**，在同一个 Node.js 进程里启动一条新的异步消息循环，发起一次 **无工具、单轮、独立 query chain** 的 Claude 请求来实现的。
