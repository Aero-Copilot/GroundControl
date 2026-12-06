# AeroCopilot 项目约定

- 地面站录音使用一个按钮：开始采音后变绿，再按结束，只生成可编辑草稿。停止录音和确认发送是两个独立操作。前端自动选择可用的本机识别方式，不提供识别源选择器。
- 指令解析按整句抽取唯一一条：句子里带指令或同义说法即可（如「我想让它起飞」「帮我降落一下」）。处理顺序：同音纠正（VARIANTS）→ 同义归一（SYNONYMS）→ 否定/反问拦截 → 只留一条意图 → 解析高度（半米/一米半/一米五/1.5米/厘米）。新增说法在 `protocol.cjs` 的对应表里加一行即可；`/api/preview` 返回 `matched`，界面显示「已识别…」。发送仍需人工确认。
- 模型和依赖放在项目外：`%LOCALAPPDATA%\AeroCopilot\models`（SenseVoiceSmall + fsmn-vad）与 `...\venv`，项目目录只留代码。可用 `AERO_MODELS_ROOT` / `AERO_VENV` 覆盖。`asr_app.py` 监听 `127.0.0.1:8899`，只收 16 kHz 单声道 PCM16 WAV（30 秒内）；地面站经 `/api/asr/audio` 转交，`/api/asr/ready` 表示模型是否就绪。
- 启动顺序：`"%LOCALAPPDATA%\AeroCopilot\venv\Scripts\python.exe" asr_app.py`，然后 `node server.cjs`，打开 http://127.0.0.1/ 。本机脚本执行策略会拦截 `start-asr.ps1`，直接用这两条命令。
- 回归：`node --test test-asr-proxy.cjs test-station.cjs`、`node test-ui.cjs`（模拟识别）；`node test-voice-live.cjs` 需两个服务在运行，用浏览器虚拟麦克风走真实模型，不发送指令。
- 理解分两层：规则先判（毫秒级，含否定/反问/多指令拦截），规则返回 NO_MATCH 才调用本地 AI（`/ai/understand`，Qwen2.5-0.5B-Instruct，CPU 约 2.5 秒）；AI 结论必须命中原文线索（`server.cjs` 的 CUE）才采纳，否则仍判为没听懂。
- 预览由服务端签发 `requestId`，发送必须带回且内容未变，防止绕过核对篡改指令。
- 环境：模型在 `%LOCALAPPDATA%\AeroCopilot\models`（modelscope 新版为 `models/<org>--<name>/snapshots/<rev>` 布局，服务会自动识别）；`transformers==4.46.3` 与 `torch 2.4.1` 搭配；PyPI 需走阿里云镜像，`ollama.com`、`github.com`、`registry.ollama.ai` 在本机不通。
