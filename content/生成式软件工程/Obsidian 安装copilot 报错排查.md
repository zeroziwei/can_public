---
created: 2026-12-12T09:57
updated: 2026-12-12T09:58
tags:
  - bugfix
---
**适配器装上了，但它依赖的 Windows Codex 程序没装完整。** 所以路径能识别，点 Sign in 却启动不了登录。

我做了这些：

1. **检查本机环境**
    
    确认 Node.js、npm 已安装，本机有 `codex-acp 2.13.0`，全局 Codex 也已登录 ChatGPT。
    
2. **让 Copilot 找到适配器**
    
    在你截图的窗口里选择 **My own installation → Auto-detect**，自动检测并保存了这个入口：
    
    ```
    C:\Users\Omni\AppData\Roaming\npm\node_modules\@agentclientprotocol\codex-acp\dist\index.js
    ```
    
3. **运行 Copilot 实际调用的程序，找出报错**
    
    ACP 适配器带有自己依赖的 Codex。直接运行这一份，才看到真正原因：
    
    ```
    Missing optional dependency @openai/codex-win32-x64
    ```
    
    这也解释了为什么全局 `codex login status` 正常，Copilot 仍然无法登录：**它们调用的是两份 Codex 安装。**
    
4. **补齐缺失依赖**
    
    我先尝试重新安装并包含可选依赖：
    
    ```
    npm.cmd install -g @agentclientprotocol/codex-acp@2.13.0 --include=optional
    ```
    
    npm 下载停滞后，我用 `curl` 下载了对应的 Windows 包，校验 SHA-512，再放入 npm 缓存，通过离线重装补齐依赖。
    
5. **验证登录和启动**
    
    修复后，适配器内部的 Codex 能正常启动，账号查询也返回已登录 ChatGPT Plus。重新打开配置窗口后显示 **Ready / Signed in**，再点聊天面板的 **Retry**，面板就正常打开了。
    

你下次自己装，按这个流程就行：

1. **先装 Node.js**，确认终端能执行：
    
    ```
    node --version
    npm.cmd --version
    ```
    
2. **安装 ACP 适配器**：
    
    ```
    npm.cmd install -g @agentclientprotocol/codex-acp --include=optional
    ```
    
3. **在 Copilot 里选择**：
    
    ```
    Configure Codex
    → My own installation
    → Auto-detect
    ```
    
    若没自动找到，就填上面那个 `dist\index.js` 路径，再点 **Apply**。
    
4. **如果 Sign in 失败，直接检查它内部那份 Codex**：
    
    ```
    $codexEntry = "$env:APPDATA\npm\node_modules\@agentclientprotocol\codex-acp\node_modules\@openai\codex\bin\codex.js"
    
    node $codexEntry --version
    node $codexEntry login status
    ```
    
    - 报 `Missing optional dependency`：安装不完整，先修复依赖。
    - 显示未登录：执行下面的命令，再自行完成浏览器登录。
    - 显示已登录：重新打开 Copilot 配置窗口刷新状态。
    
    ```
    node $codexEntry login
    ```
    

**最有用的排查习惯：界面只说“登录失败”时，复制它提供的终端命令直接运行，通常就能看到真正的错误。**


