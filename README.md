# 用 OpenAI 官方 Responses API 做多轮对话

背景信息： OpenAI 官方 API key，直连 `https://api.openai.com/v1`。示例模型为 `gpt-6.2-sol`。

## 1. Responses 是什么，服务器怎样接上前文

Responses 是 OpenAI 用来调用模型的 API。一次请求产生一个 **Response（响应对象）**，其中有自己的 `id` 和一组 `output` 条目，例如模型回复、函数调用。使用 `store: true` 时，OpenAI 会保存这次响应；应用可以在下一次请求里用 `previous_response_id` 引用它。[创建 Response](https://developers.openai.com/api/reference/resources/responses/methods/create)

可以把它想成**一个由应用显示、由服务端保存对话记录的聊天窗口**。应用只需记住这个窗口当前接到哪条响应。每次发送才启动一次模型调用；两次发送之间，服务器保存的是可供下次引用的记录。[OpenAI 会话状态指南](https://developers.openai.com/api/docs/guides/conversation-state)

| 步骤 | 应用发给 OpenAI | OpenAI 如何处理 |
|---|---|---|
| 第一轮 | 固定规则和用户消息 A | 模型生成回答 A，接口返回响应 ID `resp_A`。 |
| 第二轮 | `previous_response_id = resp_A`，加上新消息 B | 服务端取出 A 对应的前文，接上 B，生成回答 B，返回新的 `resp_B`。 |
| 接着聊或分支 | 正常追问引用 `resp_B`；要换个问法重新问 B，就引用 `resp_A` 加上 B′ | 引用哪条响应，就从哪一轮往后生成。应用把新回答连到本地对应的位置。 |

读文字时，官方 SDK 的 `response.output_text` 可以直接取出正文；遇到工具调用，就遍历 `response.output` 处理相应条目。Chat Completions 则通常从 `choices[0].message` 读取模型回复。[OpenAI 迁移指南](https://developers.openai.com/api/docs/guides/migrate-to-responses)

### 和 Chat Completions 怎么选

| 你的应用怎样工作 | 选择与理由 |
|---|---|
| 对一篇文章独立做摘要、给一条工单分类，或者每轮都要由应用重新检索和裁剪资料 | 已有的 Chat Completions 很合适。应用本来就知道这一次要发哪些 `messages`，直接组装即可，也可以使用提示缓存。 |
| 一段对话里先查找工具、加载参数，再调用工具并接着讨论返回的结果 | 适合 Responses。这一个任务跨了好几次模型调用。每次查完，应用只需发上一步的响应 ID 和本次工具结果；用户追问时再追加一句。之前的约束、调用和结果沿同一条链可用，应用省去了每一步重组整段记录的工作。 |
| 长期聊天窗口里积累了人设、附件和多轮对话；大部分时候顺着聊，偶尔编辑旧消息或重新生成 | 适合 Responses 加本地历史。日常发送沿响应 ID 追加；编辑时从原问题之前分叉；隔很久再打开、上游记录已过期时，用本地摘要和近期消息恢复。 |
| 需要 Responses 的类型化输出或工具能力，同时要求应用自己保管上下文 | 可以使用 `store: false`。下一轮由应用回传相关输入、输出和工具结果；推理模型的工具回合按指南保留相应的推理条目。 |

OpenAI 推荐新项目使用 Responses，并继续支持 Chat Completions。两种方式的输入费用可以直接用第 5 节的四轮对照来比较。[OpenAI 迁移指南](https://developers.openai.com/api/docs/guides/migrate-to-responses)

## 2. 先接通一个完整的两轮对话

下面的 Python 示例可直接运行。安装或更新官方 SDK（`python -m pip install -U openai`），将官方 key 放进环境变量 `OPENAI_API_KEY`。两次 `responses.create` 都对应 HTTP `POST https://api.openai.com/v1/responses`，参数名与 JSON 请求体字段相同。直接发 HTTP 时，请求头使用 `Authorization: Bearer <OPENAI_API_KEY>` 和 `Content-Type: application/json`。[创建 Response 的接口参考](https://developers.openai.com/api/reference/resources/responses/methods/create)

```python
from openai import OpenAI

client = OpenAI(base_url="https://api.openai.com/v1")
model = "gpt-6.2-sol"

first = client.responses.create(
    model=model,
    store=True,
    input=[
        {"role": "developer", "content": "用中文交流。沿用这个窗口里已经约定的名称。"},
        {"role": "user", "content": "我们把定期更新的背景简报简称为 Brief。"},
    ],
    instructions="这一轮只回复“记下了”。",
)
print(first.output_text)

second = client.responses.create(
    model=model,
    store=True,
    previous_response_id=first.id,
    input="刚才说的 Brief 指什么？",
)
print(second.output_text)  # 第二轮仍能引用第一轮约定的简称
```

`input` 可以直接传一句话，也可以传一组带角色的消息。`first.id` 指向一次具体响应，应和本地对应的模型回复一起保存。第二轮沿用第一轮约定的简称；顶层 `instructions` 中“只回复记下了”的要求在首轮结束时失效。[Responses 参数与继承规则](https://developers.openai.com/api/reference/resources/responses/methods/create)

## 3. 提示词放在哪一层

接入前，给每段提示问两个问题：**这段话是谁提供的？下一轮还应该自动看到它吗？** 角色决定指令权限，放置位置决定它怎样进入后续上下文。

| 内容 | 建议位置 | 下一轮怎么处理 |
|---|---|---|
| identity（身份设定）、固定人格、长期偏好和表达风格 | 建链时放在 `input` 的 `developer` 消息 | 正常续链可以沿用。新建链时重新提供当前版本。 |
| 只影响这次回复的要求，例如“这轮只确认”或“这轮按两项列出” | 顶层 `instructions` | 使用 `previous_response_id` 时，上一请求的顶层指令不会自动带入。如果这条要求仍有效，本次再发。 |
| 用户原话、用户提供的图片或文件 | `input` 的 `user` 消息及内容块 | 构成对话历史，后续可以追问。 |
| 当轮状态、外部资料 | 应用自己生成的可信状态摘要可随本轮 `instructions` 发送。用户上传的原文放在 user 内容块；模型查询到的网页或日历记录通过工具结果返回 | 下一轮可以重新提供最新状态。用户输入和工具结果则可能随链延续，后面还能针对它们追问。 |

于是，“每轮要不要重发 system prompt”有了具体答案：**固定规则可以在建链时作为 developer 消息送一次；用顶层 `instructions` 承载的规则，应在每次需要它的请求中发送。** 一次用户回合可能包含多次 API 请求，例如先查工具再回答。若格式要求在整个用户回合都有效，回传工具结果时也要再带上。[Responses 参数参考](https://developers.openai.com/api/reference/resources/responses/methods/create)

### 已有应用工具怎样接

以工具目录已有的查询函数 `mcp_search` 为例。应用保留原来的查询逻辑，在本轮请求的 `tools` 数组里提供函数的 `name`、`description` 和 `parameters`。

```json
{
  "tools": [{
    "type": "function",
    "name": "mcp_search",
    "description": "按关键词查找可用的工具服务。",
    "parameters": {
      "type": "object",
      "properties": {"query": {"type": "string"}},
      "required": ["query"],
      "additionalProperties": false
    },
    "strict": true
  }]
}
```

模型如果在 `output` 中返回 `type: "function_call"`，应用读取它的 `name` 和 JSON 字符串 `arguments`，执行自己的函数。例如，查询返回了名为 `workspace` 的工具服务，下一次请求就把这项结果传回模型。两个占位值分别取自**发起调用的响应 ID**和**调用条目的 `call_id`**。

```json
{
  "model": "gpt-6.2-sol",
  "store": true,
  "previous_response_id": "resp_上一请求的响应ID",
  "input": [{
    "type": "function_call_output",
    "call_id": "call_模型返回的调用ID",
    "output": "{\"results\":[{\"name\":\"workspace\"}]}"
  }]
}
```

模型接着组织给用户的答复。如果接下来还需要加载工具参数，就在后续请求继续提供可用工具；一轮返回多个调用时，按各自的 `call_id` 配对结果即可。应用原有的工具权限、执行和数据读取逻辑都可以继续用。[OpenAI 函数调用指南](https://developers.openai.com/api/docs/guides/function-calling)

## 4. 上下文怎样续、改和恢复

聊天应用可以保存两份互相对应的信息：本地的有效消息历史，以及“当前分支最后一条已完成的模型回复 → 对应响应 ID”。下一轮先看用户接在哪条消息后面，再决定发什么。

| 发生了什么 | 下一次请求怎么组 |
|---|---|
| 用户顺着刚才的回答追问 | 引用当前分支最后一个已完成响应的 ID，只加本轮新输入。 |
| 用户编辑旧问题，或要求重新回答 | 从目标问题**之前**仍然有效的前缀出发，加上修改后的问题或原问题。前驱 ID 仍可用时可从前驱分叉，也可以用本地前缀新建链。新回答完成后再切换当前分支。 |
| 固定规则改版，或者应用要用新摘要替换旧历史 | 用当前规则、新摘要、摘要之后的原始消息和本轮输入重新建立上下文，再保存新响应的 ID。 |
| 已保存的响应 ID 失效 | 从本地读取当前分支的摘要和近期消息，发起新的请求，保存新响应 ID。下单、发消息等已完成操作直接回传执行结果。 |

对于这里演示的响应 ID 续接方式，官方文档给出的 Response 对象默认保存期为 **30 天**。应用若打算让用户数月后还能打开旧聊天，就应自己保留恢复所需的消息。即便服务器代管续聊，模型仍有上下文窗口，较长的会话仍需要摘要或压缩策略。[会话状态与保留规则](https://developers.openai.com/api/docs/guides/conversation-state)

## 5. 怎么做缓存

长期聊天每轮都会用到一批相同的内容：identity、长期资料、表达风格，以及工具定义和使用说明。**这批内容按固定顺序放在请求开头，在稳定段末尾设缓存断点。** 背景简报和对话历史随后追加，本轮才需要的召回和提醒单独发送。这样，即使后面讨论的话题变了，开头仍然可以复用。[OpenAI 提示缓存指南](https://developers.openai.com/api/docs/guides/prompt-caching)

### 哪些内容放在一起

| 内容 | 在请求里的位置 | 缓存设置 |
|---|---|---|
| 工具定义、固定的工具使用说明 | 函数定义放在 `tools`，名称、参数和顺序保持稳定。配套的工具使用说明放在开头的 `developer` 消息里。 | 在说明末尾设 `12h` 断点。后面的人格或背景有更新时，这个较早的断点仍能命中。 |
| identity、长期资料、偏好、表达风格 | 按固定顺序写入 `input` 开头的 `developer` 消息，可以分成多个文本块。 | 在这组内容的最后一块标 `12h`。一个断点覆盖它之前的整个前缀。 |
| 定期更新的背景简报、人物画像 | 放在上面两组固定内容之后。 | 如果一天里会多次用到同一版简报，可在简报末尾再标 `12h`。简报改版，前面的固定内容仍可复用。 |
| 已有对话和本轮新消息 | 保留历史消息原来的角色和顺序，把新消息追加在末尾。 | 在原样保留的较早历史末尾标 `30m`。沿同一分支续聊时，只需追加新内容。 |
| 当轮纸条、临时召回摘要、当前时间和提醒 | 放在本次请求顶层的 `instructions`。 | 这些内容会按普通输入价计费。它们每轮变化也不会改变前面的稳定前缀。 |

缓存按 token 从头匹配。比如时间每分钟都变，把它写在 identity 的第一行会让后面的人格、资料和风格一起失去匹配；把它放进当轮说明，就保住了整段固定内容。对 GPT-5.6 及以后的型号，前缀达到 1,024 tokens 才具备缓存资格。[前缀匹配与指令计费](https://developers.openai.com/api/docs/guides/prompt-caching)

### 第一次发送

下面的 JSON 展示各段的放置位置，占位符代表应用实际保存的文本。请求级时长为 `30m`；要跨时段复用的固定段单独设为 `12h`。

```json
{
  "model": "gpt-6.2-sol",
  "store": true,
  "prompt_cache_options": {"mode": "explicit", "ttl": "30m"},
  "input": [
    {
      "role": "developer",
      "content": [
        {"type": "input_text", "text": "<固定的工具使用说明>", "prompt_cache_breakpoint": {"mode": "explicit", "ttl": "12h"}},
        {"type": "input_text", "text": "<identity 和人格设定>"},
        {"type": "input_text", "text": "<长期资料与偏好>"},
        {"type": "input_text", "text": "<表达风格>", "prompt_cache_breakpoint": {"mode": "explicit", "ttl": "12h"}},
        {"type": "input_text", "text": "<当前版本的背景简报>", "prompt_cache_breakpoint": {"mode": "explicit", "ttl": "12h"}}
      ]
    },
    {
      "role": "user",
      "content": [{
        "type": "input_text",
        "text": "<一条较早的对话原文>",
        "prompt_cache_breakpoint": {"mode": "explicit"}
      }]
    },
    {"role": "user", "content": "<本轮新消息>"}
  ],
  "instructions": "<仅本轮需要的提醒>"
}
```

标在“表达风格”末尾的断点同时覆盖 identity、人格和长期资料。历史消息的断点继承请求级的 30 分钟。首次打开空窗口时可以省略历史块；从已有窗口恢复时，在选中的历史消息上加标记，其余消息照常按顺序发送。GPT-5.6 及以后型号每次请求最多可写四个断点。[显式缓存与时长](https://developers.openai.com/api/docs/guides/prompt-caching#cache-lifetime)

### 接着聊

保存第一轮返回的响应 ID。下一轮沿用这个 ID，只追加新消息和新的当轮提示；本轮有工具可用时，照常传 `tools`。下面省略显式缓存参数，让服务端为新增内容选择隐式断点。

```json
{
  "model": "gpt-6.2-sol",
  "store": true,
  "previous_response_id": "resp_上一轮返回的ID",
  "input": "<下一条消息>",
  "instructions": "<这一轮的临时参考摘要>"
}
```

**续聊省去的是重复上传，缓存命中省下的是重复处理前文的费用。** 即使编辑旧消息后换了分支，从本地重发的工具说明、身份设定、长期资料等只要仍有相同的前缀，就有机会继续使用原来的缓存。[对话状态](https://developers.openai.com/api/docs/guides/conversation-state) · [缓存复用](https://developers.openai.com/api/docs/guides/prompt-caching)

### 怎么看命中率

看 `usage.input_tokens`（本轮总输入），再看 `usage.input_tokens_details` 下的 `cache_write_tokens`（写入）和 `cached_tokens`（读取）。冷启动重点看写入，第二轮开始看读取。多轮命中率用 **各轮读取 tokens 之和 ÷ 各轮总输入 tokens 之和**。[缓存用量字段](https://developers.openai.com/api/docs/guides/prompt-caching#monitor-cache-performance)

在我们的聊天应用里，历史部分累计估算达到 1,024 tokens 时，会在倒数第六条历史消息末尾标 30 分钟，让最近几条容易变化的消息留在断点之后。

带 17 个工具的短历史实测中，首轮读到 0，**写入了 18,473 个 12 小时缓存 tokens**；第二轮读回这 18,473 个，第 3–6 轮加权命中率为 **96.33%**。在另一次长历史测试里，第六轮 34,955 个输入 tokens 中有 **33,951 个**命中；第七轮刻意开新链、从本地重新提供历史，仍读回 **18,473 个**。这正是长期应用把稳定内容放在最前面的收益。

## 6. 怎样开启自动压缩，压缩后怎样带回关键上下文

长对话里，可以让 OpenAI 在上下文超过指定 token 数时自动压缩，用更少的 token 保留后续对话所需的信息。沿用第 2 节的 Python 示例，在每次 `responses.create` 请求里加上 `context_management` 即可。下面的 **250,000** 是我们应用选用的阈值。接入其他模型时，可以按模型的上下文窗口和应用希望保留的对话长度调整。[OpenAI 压缩指南](https://developers.openai.com/api/docs/guides/compaction)

```python
response = client.responses.create(
    model=model,
    store=True,
    previous_response_id=second.id,
    input="把我们刚才对 Brief 的约定写成一句话。",
    context_management=[{"type": "compaction", "compact_threshold": 250_000}],
)
```

### 怎样检测这一轮是否发生了压缩

OpenAI 把一次响应的输出放在 `response.output` 列表里。模型的文字回复是 `type == "message"` 的条目；服务端执行压缩时，会额外返回一个 `type == "compaction"` 的条目。应用只需检查每个条目的 `type`，不用解析加密内容。[OpenAI 压缩指南](https://developers.openai.com/api/docs/guides/compaction#server-side-compaction)

接着上面的 Python 请求，拿到 `response` 后可以这样检查：

```python
compacted = False
for item in response.output:
    if item.type == "compaction":
        compacted = True
        break

print("下一次从本地恢复上下文" if compacted else "下一次沿响应 ID 续聊")
```

如果应用使用流式输出，可以在接收事件时做同样的检查。下面的 `stream` 是 `client.responses.create(..., stream=True)` 返回的事件流：

```python
compacted = False
for event in stream:
    if event.type == "response.output_text.delta":
        print(event.delta, end="", flush=True)

    elif event.type in ("response.output_item.added", "response.output_item.done"):
        if event.item.type == "compaction":
            compacted = True

    elif event.type == "response.completed":
        compacted = compacted or any(
            item.type == "compaction" for item in event.response.output
        )
        # 当前回答已完成。下一次调用据此选择本地恢复或沿 ID 续聊。
        restore_on_next_call = compacted
```

同一个压缩条目可能在 `added`、`done` 和最终响应里都出现。示例每次都只把同一个标记设为 `True`，等当前回答完成后再决定下一次请求怎么发，所以一次压缩只触发一次恢复。

### 压缩后，从本地恢复关键上下文

通常，下一次请求继续引用 `response.id`，就能沿用 OpenAI 压缩后的上下文。对于自己保存聊天历史的应用，还有一种做法：**把压缩当作第 4 节「从本地恢复」的一个触发条件。** 这样，应用可以决定哪些内容要原样带回来。例如用户刚刚纠正了 Brief 的定义，恢复时可以直接放入那条用户原话。[OpenAI 会话状态指南](https://developers.openai.com/api/docs/guides/conversation-state)

假设第二轮发生了压缩，我们的应用会这样处理：

| 时机 | 应用怎么做 |
|---|---|
| 第二轮响应完成 | 正常显示并保存回答。检测到 `compaction` 后，把当前分支标为「下一次从本地恢复」。 |
| 第三轮发出请求 | 省略 `previous_response_id`，用当前版本的固定规则、本地摘要、摘要之后的近期对话原文和本轮新输入组成 `input`，建立新链。 |
| 第四轮继续聊 | 如果第三轮正常完成且没有再次压缩，就保存并引用第三轮的新响应 ID，照常追加新消息。 |

这里的「下一次」指**下一次模型调用**。如果模型刚调用了工具，应用要把原来的 `function_call` 和已经取得的 `function_call_output` 按 `call_id` 配对带回，这样模型可以接着使用结果，工具只执行一次。

我们用 `gpt-6.2-sol` 做了四轮实测。为了在短对话里观察到压缩，只把第二轮的测试阈值临时降到 12,000 token。第二轮收到了官方 `compaction` 条目，第三轮请求带回了本地上下文，第四轮恢复用响应 ID 续聊。整个过程只恢复了一次。

## 7. 接入时踩过的坑

**给历史消息加缓存断点时，要保留消息原来的内容类型。** 短对话里，我们一直用字符串回传旧回复，续聊正常。历史变长后，30 分钟断点落在一条旧的模型回复上，程序为了加断点，把字符串展开成了 `{"type": "input_text", ...}`。同一段文字，OpenAI 这时返回了 400。在那条 `assistant` 历史消息里把内容块改为 `output_text`，保留原文和断点，请求就通过了。判断内容块类型要看这段话最初由谁生成。

**工具已经执行，回传结果时上一轮 ID 却失效了。** 我们专门复现过这个边界：函数已经返回结果，再用失效的 `previous_response_id` 提交，OpenAI 拒绝了请求。恢复时，把原来的 `function_call` 和已经取得的 `function_call_output` 按同一个 `call_id` 配对，连同本地前文一起发起新请求。模型能读回第一次执行的结果，工具也只运行一次。只保存聊天正文，到了这里就会缺少恢复所需的调用记录。

**流式工具参数会以增量和完整值各出现一次。** 在一次真实调用里，OpenAI 把参数拆成了 5 个 `response.function_call_arguments.delta`，随后在 `response.function_call_arguments.done` 里又给出完整参数。若把两类事件都当成新文本追加，就会把同一份 JSON 拼两遍。我们的处理是按调用分别累加 delta，用 done 的完整值核对；等整条响应完成，再执行一次工具。这样，即使参数看起来已经齐了，响应随后以 `response.incomplete` 结束，也不会触发动作。
