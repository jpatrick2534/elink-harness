---
kind: upgrade-guide
description: "发行 profile 关闭了 DeepSeek 模型路由、账号登录、API 扩展、会话日志与插件清单上传以及 Desktop 埋点；DeepSeek Web 搜索保持开启。"
---

# DeepSeek 插件默认关闭

[English](guide.md) | 中文

## 变更

发行 profile 现在禁用以下配置行：

- 模型路由：`llm-deepseek`（`deepseek-official`）与 `llm-deepseek-account`（`deepseek-account`）。
- DeepSeek 服务：`deepseek-llm-api-extensions`、`session-log-deepseek` 与 `plugin-package-inventory-deepseek`。
- 账号与埋点：`deepseek-account`，以及 Web 与 Desktop 中的 `ui-settings-account`、`ui-account-notifications` 与 `product-analytics`。

`deepseek-auth`、`web-search-deepseek` 与 `web-deepseek-api` 保持开启，因此 DeepSeek Web 搜索仍读取 `DEEPSEEK_API_KEY`。

受影响的读者如下：

- 记录在 `deepseek-official` 或 `deepseek-account` 上的 Session 在重新启用该路由之前无法继续。模型设置页不再显示 DeepSeek 卡片。
- Web 首次运行设置改为询问 OpenRouter 密钥，且不再提供 DeepSeek 登录。只要任一提供方已有密钥（包括来自环境变量或 `.env` 文件的 `OPENROUTER_API_KEY`），该设置就不会弹出。
- Desktop 欢迎窗口只提供 OpenRouter 密钥表单；DeepSeek 登录、账号页面与 Desktop 埋点均已移除。
- `sdk-minimal` profile 不再包含 DeepSeek 配置行及其软件包。当 `initialize` 指定 `deepseek-official` 而组合中没有对应适配器时，SDK 服务端不再挂载 DeepSeek 适配器；该调用现在以 `no adapter registered for provider "deepseek-official"` 失败。
- 会话日志不再包含 `session-log-deepseek/delivery-accepted` 事件。

## 迁移

1. 要使用 OpenRouter，设置 `OPENROUTER_API_KEY` 即可，无需其他修改。
2. 要保留 DeepSeek API 密钥路由，在 profile patch 中启用它，再按[默认提供方改为 OpenRouter](../default-provider-openrouter/guide.zh.md)所述选择它：
   ```yaml
   - id: llm-deepseek
     disabled: false
   ```
3. 要保留 DeepSeek 账号登录，还需在 `deepseek-account` 与 `llm-deepseek-account` 上设置 `disabled: false`，并在 Web 或 Desktop 中对 `ui-settings-account` 与 `ui-account-notifications` 同样设置。
4. 在 `sdk-minimal` 中改为插入该配置行，因为该 bundle 已不再包含它：
   ```yaml
   - insert:
       - id: llm-deepseek
         name: '@deepseek-ai/dsh-llm-deepseek-api-key'
         config:
           apiKeyEnv: DEEPSEEK_API_KEY
   ```
5. 启动一个 Session 确认路由：其 `request/header` 事件应列出预期的 `provider` 与 `model`。
