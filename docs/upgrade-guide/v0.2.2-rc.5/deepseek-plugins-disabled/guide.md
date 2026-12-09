---
kind: upgrade-guide
description: "Shipped profiles turn off the DeepSeek model routes, account sign-in, API extensions, session-log and plugin-inventory uploads, and Desktop analytics; DeepSeek web search stays on."
---

# DeepSeek plugins are off by default

English | [中文](guide.zh.md)

## Change

The shipped profiles now disable these rows:

- Model routes: `llm-deepseek` (`deepseek-official`) and `llm-deepseek-account` (`deepseek-account`).
- DeepSeek services: `deepseek-llm-api-extensions`, `session-log-deepseek`, and `plugin-package-inventory-deepseek`.
- Account and analytics: `deepseek-account`, and in Web and Desktop `ui-settings-account`, `ui-account-notifications`, and `product-analytics`.

`deepseek-auth`, `web-search-deepseek`, and `web-deepseek-api` stay on, so DeepSeek web search still reads `DEEPSEEK_API_KEY`.

These readers are affected:

- Sessions recorded on `deepseek-official` or `deepseek-account` cannot continue until that route is enabled again. The Models page no longer shows the DeepSeek cards.
- Web first-run setup asks for the OpenRouter key and offers no DeepSeek sign-in. It stays closed when any provider already has a key, including `OPENROUTER_API_KEY` from the environment or a `.env` file.
- The Desktop welcome window offers only the OpenRouter key form; DeepSeek sign-in, the account pages, and Desktop analytics are gone.
- The `sdk-minimal` profile no longer contains the DeepSeek rows or their packages. The SDK server no longer mounts the DeepSeek adapter when `initialize` names `deepseek-official` without one; that call now fails with `no adapter registered for provider "deepseek-official"`.
- Session logs no longer contain `session-log-deepseek/delivery-accepted` events.

## Migration

1. To use OpenRouter, set `OPENROUTER_API_KEY`. No other change is needed.
2. To keep the DeepSeek API-key route, enable it in a profile patch, then select it as [The default provider is OpenRouter](../default-provider-openrouter/guide.md) describes:
   ```yaml
   - id: llm-deepseek
     disabled: false
   ```
3. To keep DeepSeek account sign-in, also set `disabled: false` on `deepseek-account` and `llm-deepseek-account`, and in Web or Desktop on `ui-settings-account` and `ui-account-notifications`.
4. In `sdk-minimal`, insert the row instead, because the bundle no longer carries it:
   ```yaml
   - insert:
       - id: llm-deepseek
         name: '@deepseek-ai/dsh-llm-deepseek-api-key'
         config:
           apiKeyEnv: DEEPSEEK_API_KEY
   ```
5. Confirm the route by starting one Session: its `request/header` event names the expected `provider` and `model`.
