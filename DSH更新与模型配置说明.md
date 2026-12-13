# DSH 更新检查与模型配置更新

日期：2026-12-13

## 1. DSH 版本检查

- 当前版本：`0.2.2-rc.5`
- npm 最新稳定版（`latest`）：`0.2.2-rc.5` —— 已是最新稳定版，无需更新
- 预发布通道：`0.3.0-rc.1`（next）、`0.3.0-alpha.1`（alpha）存在，但属预发布版
- 结论（已按你的选择）：**保持 0.2.2-rc.5，不升级本体**

## 2. 现有模型配置（profile: web）

- 默认模型：`openrouter` / `meta/muse-ember-1.1:free`
- llm-pi-ai providers：
  - `huggingface`（https://router.huggingface.co/v1，模型目录很长）
  - `yueyuollama`（Ollama 本地，见下）
  - `openrouter`（OPENROUTER_API_KEY）
  - `locmodel`（本次新增，见下）

## 3. Ollama 本地模型（已接入，验证可用）

- Ollama CLI：0.40.21，服务运行中（127.0.0.1:11434）
- 本地模型：`qwen3.8:latest`（16.52GB）、`gemma4:latest`（6.13GB）
- DSH 中已配置为 provider `yueyuollama` → `http://127.0.0.1:11434/v1`
- 本次实测 `/v1/models` 正确返回上述 2 个模型，无需改动

## 4. LocModel（本次新增接入）

探查结果：

- 本机已安装 LocModel（进程运行中，安装于 `%LOCALAPPDATA%\LocModel`）
- 其配置（`%LOCALAPPDATA%\LocModelData\settings.json`）：推理端口 **8686**、`lan_access: true`，引擎为 llama.cpp 的 `llama-server.exe`
- 实际存在于磁盘的 GGUF（桌面一键包目录）：
  - `Qwen3.8-27B-Uncensored-IQ4_XS.gguf`（14.26GB）
  - `Qwen3.8-27B-Uncensored-noMTP-IQ4_XS.gguf`（14.05GB）
  - `Qwen3-4B-Q4_K_M.gguf`（2.33GB）
  - 注：设置中另有 8 条导入记录指向已不存在的文件（Downloads\、D:\ 根目录等），本次未加入配置

验证：临时用 llama-server 在 8686 端口起 Qwen3-4B，`/v1/models` 与 `/v1/chat/completions` 均正常响应（模型字段不敏感，任意字符串都会由当前加载的模型服务）；验证后已关闭临时服务，8686 端口现为空闲，留给 LocModel 自身启动使用。

已写入 DSH 配置（`cordis.patch.yml` 的 llm-pi-ai 配置，`dsh --profile web --dump-config` 验证退出码 0 且包含新 provider）：

- provider：`locmodel`，`api: openai-completions`，`baseURL: http://127.0.0.1:8686/v1`，`apiKeyEnv: LOCMODEL_API_KEY`（本地服务无需真实密钥）
- 模型（contextWindow 16384 / maxTokens 4096）：
  - `locmodel/Qwen3.8-27B-Uncensored-IQ4_XS`
  - `locmodel/Qwen3.8-27B-Uncensored-noMTP-IQ4_XS`
  - `locmodel/Qwen3-4B-Q4_K_M`

## 5. 怎么用

1. Ollama：直接在模型选择器里选 `yueyuollama/qwen3.8:latest` 或 `yueyuollama/gemma4:latest`（Ollama 服务保持运行即可）。
2. LocModel：先在 LocModel 应用里点“启动”运行某个模型（它会占用 8686 端口），再在 DSH 模型选择器里选对应 `locmodel/<模型名>`。注意所选条目应与 LocModel 里实际启动的 GGUF 一致（服务端只服务一个已加载模型）。
3. 若模型列表没刷新，刷新浏览器页面；配置热重载通常会自动生效，个别情况重启 `dsh web` 即可。

## 未做事项

- 未升级 DSH 到 0.3.0-rc.1 预发布（按你的选择保持稳定版）
- 未改动默认模型（仍为 openrouter / muse-ember-1.1:free）
- 未改动原有 `yueyuollama`（Ollama）配置条目，因已验证可用
