---
created: 2026-12-12T09:58
updated: 2026-12-19T15:52
tags:
  - bugfix
---
Warning: Falling back from WebSockets to HTTPS transport. request timed out codex

原因是 **WebSocket 连接持续超时，重试 5 次后才切到可用的 HTTPS**。现在给 Copilot 保存了专用 HTTPS 配置，关闭 WebSocket，继续使用原来的 ChatGPT 登录。[配置项说明](https://learn.chatgpt.com/docs/config-file/config-reference)

在obisidian 中配置了这样的环境变量

![[Pasted image 20261212100335.png]]




```
CODEX_CONFIG

{"model_provider":"openai_https","model_providers":{"openai_https":{"name":"OpenAI HTTPS","base_url":"https://chatgpt.com/backend-api/codex","wire_api":"responses","requires_openai_auth":true,"supports_websockets":false}}}
```


