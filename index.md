---
layout: default
title: "WorkBuddy 接入 GPT-6.3 Astra"
description: "在 WorkBuddy 里给 GPT-6.3 Astra 添加自定义模型，真正要填的只有三项：接口地址、API Key、模型名称。多数人卡住，不是因为步骤多，而是这三项里有一项抄错了：地址少了一段路径、Key 前后多了空格，或者模型名写成了展示名。"
---

# WorkBuddy 接入 GPT-6.3 Astra

在 WorkBuddy 里给 GPT-6.3 Astra 添加自定义模型，真正要填的只有三项：接口地址、API Key、模型名称。多数人卡住，不是因为步骤多，而是这三项里有一项抄错了：地址少了一段路径、Key 前后多了空格，或者模型名写成了展示名。

所以这篇换一个顺序：先把 3 个参数在 TryAllAPI 上备齐、核对好，再回到 WorkBuddy 一次性填完。下面每一步都配了红框编号图，编号和步骤一一对应，照着填就行。

## 先看填写结果

动手之前，先把最终要填的内容放在这里，配置时可以直接对照：

| WorkBuddy 配置项 | 填写内容 |
| --- | --- |
| 提供商 | 自定义 / Custom（在下拉列表最底部的「其他」分组里） |
| 接口地址 | `https://tryallapi.com/v1/chat/completions` |
| API Key | 在 TryAllAPI「API 令牌」页面创建的 `sk-` 开头密钥 |
| 模型名称 | `gpt-6.3-astra` |

> 👉 TryAllAPI 注册入口（邀请链接）：[https://tryallapi.com/register?aff=5A6A](https://tryallapi.com/register?aff=5A6A)

---

## 第一步：注册 TryAllAPI，拿到 sk- 开头的 API Key

GPT-6.3 Astra 通过 TryAllAPI 接入 WorkBuddy，所以第一个参数 API Key 要从 TryAllAPI 获取。

![TryAllAPI 注册页：填写用户名、密码、邮箱，勾选协议后点击注册](https://files.maynor1024.live/uploads/user/5c36eb37-a8d1-4c2e-8703-a9f7894ffd8f/ce32c190-a6de-4b68-ab96-487973dd0ca5.png)

1. 打开邀请注册链接 [https://tryallapi.com/register?aff=5A6A](https://tryallapi.com/register?aff=5A6A)。
2. ① 填写用户名、密码和邮箱，按页面提示完成账号注册。
3. ② 勾选用户协议后点击「注册」。
4. 登录后确认账户有可用额度，然后进入「API 令牌」页面 [https://tryallapi.com/console/token](https://tryallapi.com/console/token)，新建一个令牌。
5. 复制生成的 `sk-` 开头 API Key，先放到本地记事本里备用。

API Key 相当于账户的钥匙，不要出现在截图、聊天记录或公开文档里。

---

## 第二步：在模型广场核对模型名称 gpt-6.3-astra

第二个参数是模型名称。它必须和接口接受的模型 ID 逐字一致，所以不要凭印象写，直接到模型广场复制。

![TryAllAPI 模型广场搜索 gpt-6.3-astra，确认卡片上的模型 ID](https://files.maynor1024.live/uploads/user/5c36eb37-a8d1-4c2e-8703-a9f7894ffd8f/14e3527c-9387-47f5-9e3f-44d1c3abde40.png)

1. 打开模型广场 [https://tryallapi.com/pricing](https://tryallapi.com/pricing)。
2. ① 在搜索框输入 `gpt-6.3-astra`。
3. ② 看卡片标题，确认模型 ID 就是 `gpt-6.3-astra`。

注意区分相近的模型 ID：广场里还有 `gpt-6-astra`、`gpt-6.2-astra`，名字只差一个版本号，填进 WorkBuddy 的必须是 `gpt-6.3-astra`。也不要写成「GPT-6.3 Astra」这种展示名。

---

## 第三步：在模型详情里确认接口地址

第三个参数是接口地址。点开模型卡片，可以看到这个模型支持哪些接口端点。

![gpt-6.3-astra 模型详情：模型 ID、支持的接口端点和能力标签](https://files.maynor1024.live/uploads/user/5c36eb37-a8d1-4c2e-8703-a9f7894ffd8f/0e6a694e-6704-4ae1-ab7e-021199116677.png)

- ① 详情页顶部再次显示模型 ID `gpt-6.3-astra`。
- ② 「API 端点」一栏列出了 `POST /v1/chat/completions`（OpenAI 兼容格式），这正是 WorkBuddy 自定义模型使用的接口，所以接口地址写成：

```text
https://tryallapi.com/v1/chat/completions
```

- ③ 能力标签为「对话、工具、识图、思考、1M、联网」，后面勾选高级配置时会用到。

详情页里还能看到 `/v1/responses` 端点，但本文按 Chat Completions 路径填写，不使用它。如果国内网络访问主域名不稳定，可以改用国内线路 `https://api.tryallapi.com/v1/chat/completions`。

到这里，3 个参数都齐了：接口地址、API Key、模型名称 `gpt-6.3-astra`。

---

## 第四步：在 WorkBuddy 打开自定义模型入口

![WorkBuddy 模型选择器底部的「配置自定义模型」入口](https://files.maynor1024.live/uploads/user/5c36eb37-a8d1-4c2e-8703-a9f7894ffd8f/7985b988-ef7c-4727-a7dc-e9698e768988.png)

1. ① 在 WorkBuddy 对话界面，点开输入框旁的模型选择器，把列表拉到最底部。
2. ② 点击「配置自定义模型」，进入自定义模型设置，然后点击「添加模型」。

也可以从头像进入「系统设置 > 模型」，在「自定义模型」区域点击「添加模型」，两种入口打开的是同一个添加窗口。如果两个入口都找不到，先把 WorkBuddy 更新到较新的版本。

---

## 第五步：提供商选择「自定义 / Custom」

![添加模型窗口的提供商下拉列表，底部「其他」分组里的「自定义 / Custom」](https://files.maynor1024.live/uploads/user/5c36eb37-a8d1-4c2e-8703-a9f7894ffd8f/edc2297f-a1ee-426f-b4f3-e430926afb6b.png)

添加窗口顶部标注「仅支持 OpenAI 兼容协议 API」。点开「提供商」下拉框，① 一直往下拉到最底部的「其他」分组，选择「自定义 / Custom」。

不要选上面的预设提供商。预设项会带出对应平台自己的接口地址，而 TryAllAPI 不在预设列表里，需要选「自定义 / Custom」后手动填写。

---

## 第六步：按对照表填好三项并保存

![添加模型表单：接口地址、API Key、模型名称、高级配置和保存按钮的位置](https://files.maynor1024.live/uploads/user/5c36eb37-a8d1-4c2e-8703-a9f7894ffd8f/4590033a-1e89-4634-873d-ff5c835fbd4d.png)

> 图注：截图来自 WorkBuddy 官方文档，输入框里是官方的占位示例；每一项实际要填的内容标在右侧。

1. ① **接口地址**：填 `https://tryallapi.com/v1/chat/completions`。
2. ② **API Key**：粘贴第一步复制的 `sk-` 开头密钥，前后不要带空格或换行。填好后可以点右侧的「测试连接」做初步检查。
3. ③ **模型名称**：填 `gpt-6.3-astra`。
4. ④ **高级配置**：按下表勾选。
5. ⑤ 点击右下角「保存」。

| 高级配置 | 建议 | 依据 |
| --- | --- | --- |
| 工具调用 | 勾选 | 详情页标签含「工具」 |
| 图片输入 | 勾选 | 详情页标签含「识图」 |
| 思考模式 | 勾选 | GPT-6.3 Astra 是推理模型，标签含「思考」 |
| 允许关闭思考 | 勾选 | 简单任务可以关掉思考 |
| 仅思考模式 | 不勾选 | 保留按需关闭思考的空间 |
| 自定义协议 | 不勾选 | 填的是标准 `/chat/completions` 地址 |
| OpenAI Responses API | 不勾选 | 本文使用 Chat Completions 路径 |

不同版本的窗口里，高级配置的选项名称和数量可能略有不同，以你看到的界面为准。

---

## 第七步：切换到 gpt-6.3-astra

1. 保存后回到对话界面，再次点开输入框旁的模型选择器。
2. 在「自定义模型」分组里选中 `gpt-6.3-astra`。
3. 先发一句简单的问题，确认能正常回复，再交给它实际任务。

保存配置不会自动把当前会话切换到新模型，需要手动在模型选择器里选一次。如果 `gpt-6.3-astra` 在列表里是灰色、无法选中，通常是接口地址或 API Key 没填完整，按提示进入配置页补全并保存即可。

---

## 配置失败，按现象排查

| 现象 | 先检查哪里 |
| --- | --- |
| 提示认证失败或 401 | API Key 是否完整复制、前后是否有空格；账户是否还有可用额度 |
| 测试连接失败或返回 404 | 接口地址是否包含 `/v1/chat/completions`，是否漏了 `/v1`，是否多出 `/v1/v1` |
| 提示模型不存在或无可用渠道 | 模型名称是否为 `gpt-6.3-astra`，有没有误填成 `gpt-6-astra` 或 `gpt-6.2-astra`；令牌所属分组能否使用该模型 |
| 返回内容像网页或报 JSON 解析错误 | 域名是否写成了 `tryallapi.com`，地址是否填错导致返回了网页 |
| 能对话，但图片或工具调用不生效 | 回到编辑页，确认「图片输入」「工具调用」已勾选并保存 |

---

## 常见问题

**Q：接口地址只填到 `/v1` 可以吗？**
本文沿用之前教程的写法，填完整的 `https://tryallapi.com/v1/chat/completions`。不同平台和版本对地址的要求不完全一样，如果连接失败，优先检查路径是否完整、有没有重复。

**Q：用自定义模型会消耗 WorkBuddy 的积分吗？**
自定义模型的调用费用由第三方服务收取。实际扣费以 TryAllAPI 控制台的用量记录为准，价格以模型广场当天显示为准。

**Q：找不到「配置自定义模型」怎么办？**
先从「头像 > 系统设置 > 模型」进入；仍然没有的话，更新 WorkBuddy 后再看。

---

## 小结

WorkBuddy 接入 GPT-6.3 Astra，按这个顺序走一遍：

1. 在 [TryAllAPI](https://tryallapi.com/register?aff=5A6A) 注册，创建并复制 `sk-` 开头的 API Key；
2. 在模型广场搜索并核对模型 ID `gpt-6.3-astra`；
3. 在模型详情里确认支持 `/v1/chat/completions`，记下接口地址 `https://tryallapi.com/v1/chat/completions`；
4. 在 WorkBuddy 模型选择器底部点「配置自定义模型」，添加模型，提供商选「自定义 / Custom」；
5. 依次填入接口地址、API Key、模型名称，按需勾选高级配置，保存；
6. 在模型选择器的「自定义模型」分组里切换到 `gpt-6.3-astra`。

配置时可以把这篇留在旁边，对照红框编号逐项填写。

👉 还没有 TryAllAPI 账号的话，从这里注册：[https://tryallapi.com/register?aff=5A6A](https://tryallapi.com/register?aff=5A6A)

---

资料来源：WorkBuddy 官方文档「模型配置」；TryAllAPI 注册页、模型广场及 gpt-6.3-astra 模型详情（2026 年 12 月 29 日查看）。
