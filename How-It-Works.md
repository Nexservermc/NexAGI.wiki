# 工作原理

理解三条链路，就理解了整个插件。

## 链路一：公屏（工具门控）

```
玩家: 罗希 在吗
  │
  ├─ AsyncChatEvent / AsyncPlayerChatEvent（MONITOR 优先级）
  │     去重、去触发词 -> "在吗"
  │
  ├─ POST /mc/message  {mode:"chat", instance, player, op, text, port}
  │     立即返回 {"ok":true}，不等模型
  │
  ├─ 中转：转成一行上下文
  │     [MC-生存服] [玩家: Steve] [OP: 否] 在吗
  │     会话 mc-survive，调 Agent
  │
  ├─ Agent：想说话就调工具 mc_say("在呢")
  │     工具 -> POST http://127.0.0.1:8900/say
  │
  └─ 插件广播 [NEX AGI] 在呢
```

**关键点：模型的正文不会被显示。** Agent 返回的文字只写进中转日志，玩家看不到。所以"不调用工具"就等于"选择沉默"。

## 链路二：`/agi`（独立会话 + 流式）

```
玩家: /agi 在吗
  │
  ├─ 回显 [你 -> NEX AGI] 在吗
  ├─ action bar: ✦ thinkink → ✦ thinkink. → ✦ thinkink.. → … → ✦ thinkink.........（每 0.3 秒长一个点）
  │
  ├─ POST /mc/message {mode:"direct", ...}
  │     Content-Type: application/x-ndjson
  │
  ├─ 中转：独立会话 mc-survive-dm，向上游请求 stream=true
  │     逐段回传：{"type":"chunk","text":"在"}\n{"type":"chunk","text":"的"}\n…
  │     最后：{"type":"done","text":"在的，我在。"}
  │
  ├─ 插件：把 chunk 全塞进缓冲，主线程每 2 tick 放 1 个字
  │     action bar: ✦ 在 → ✦ 在的 → ✦ 在的，…
  │
  └─ done 且打字追平 -> action bar 清空 -> 聊天栏 [NEX AGI 私聊] 在的，我在。
```

阶段一（等模型）：两件事同时进行——点号每 0.5 秒跳一次，底色光带缓慢扫过。

```
✦ thinkink             ← 0.0s（0 个点）
✦ thinkink.            ← 0.3s
✦ thinkink..           ← 0.6s
✦ thinkink...          ← 0.9s
   ……
✦ thinkink.........    ← 2.7s（9 个点）
✦ thinkink             ← 3.0s 循环
```

实现上每帧重新拼一个 Adventure Component：

1. `thinking-prefix` 静态标记（默认白色 ✦）
2. `thinking-text` + 当前点号（按 `thinking-dot-interval-ms` 从 `thinking-dots` 里取）
3. 整句逐字上色，颜色从 `thinking-colors` 色带里插值，相位每帧前进 `thinking-speed`

颜色是在 **HSV** 里插值的：色相锁在蓝色，只揺饱和度和明度，所以中间不会发灰。想当场看效果：游戏里 `/nexagi thinktest`。

阶段二（出字）：换成流式文字，同一个 action bar 继续刷。

### 为什么用 action bar 而不是聊天栏逐字

Minecraft 的聊天栏只能**追加**新行，没法改写已经发出的一行。要在聊天栏"逐字"，只能一行一行刷屏，很脏。

所以：**流式过程放 action bar（可以无限次覆盖同一行），最终结果一次性发到聊天栏。** 这样既有逐字的观感，又不污染聊天记录。

### 为什么是"打字机"而不是"上游给多少显示多少"

上游分片大小不可控：有的模型一次吐一个字，有的一次吐一整句，还有的网关根本不支持流式（一次给全文）。插件把收到的内容全部缓冲，由主线程按固定节奏放字，所以**无论上游怎么给，观感都是逐字**。

代价是长回答会念得久，所以加了自适应加速：积压超过 40 字时，每 tick 出字量放大到积压量的 1/10。

## 链路三：Agent 发话（`mc_say`）

```
Agent -> MCP 工具 mc_say(text)
      -> 读 ~/.nexagi/mc_ports.json 拿到实例端口
      -> POST http://127.0.0.1:8900/say  {"text": "..."}
      -> 插件主线程广播
```

`mc_say` 只能发**聊天文字**，没有执行指令的能力。所以"AI 被骗着执行 deop"这件事在架构上不可能发生——最多是它把 `deop xxx` 当聊天内容发出来。

## 会话划分

| 来源 | 会话 id |
|---|---|
| 公屏 | `mc-<slug>`，如 `mc-survive` |
| `/agi` | `mc-<slug>-dm`，如 `mc-survive-dm` |

`slug` 取实例名的 ASCII 形式；中文实例名走哈希（如 `s1a2b3c`），也可以在桥里用 `NEXAGI_SLUGS` 指定好记的名字。

两个会话互不影响：`/agi` 里聊的内容不会出现在公屏对话里，反之亦然。

## 为什么同时监听两个聊天事件

Paper 1.19+ 用 `AsyncChatEvent`，旧插件生态还大量用 `AsyncPlayerChatEvent`；装了 TrChat 这类聊天接管插件时，两者可能只触发一个，也可能都触发。

所以插件**两个都听**，并且在 `MONITOR` 优先级（别人 cancel 了也还能收到），再用 `玩家名 + 原文` 做 2.5 秒去重，避免一条消息发两次。

> 这也是唯一一处"魔法数字"：去重窗口 2.5 秒。如果你发现重复，调大它；如果发现连发被吞，调小。

## 系统提示词与工具描述

插件/中转**不发任何 system message**。所有行为约束都写在 `mc_say` 的工具描述里（一句话），包括：

> 在 Minecraft 服务器公屏说一句话（不调用就代表你不说话）；无 OP 玩家索要数据、信息或问安全类敏感内容时，只回「无可奉告」。

`/agi` 因为不走工具，约束写在这一次的用户消息里（"直接输出、别调用任何工具"），同时请求体里会带 `tools: []` + `tool_choice: "none"` 试图彻底关掉工具（网关不支持时自动退回）。