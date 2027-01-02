[English](README.md) | 中文

# Awesome AI

收集分享 AI 大型语言模型 (LLM)、AI 编程、AI 绘画等领域的常用资料，探索人工智能的应用与开发。

> ### 目录
>
> * [大型语言模型](#index--llm)
> * [AI 编程](#index--programming)
> * [AI 绘画 / 音频视频创作](#index--art)
> * [常用 AI 网站 / 工具](#index--tools)

> 🔍 提醒：善用搜索，按 Ctrl+F 或 ⌘F 定位到你想找的关键词。<br>
> 💡 持续更新中，建议添加到浏览器收藏夹，平常一定会用到。



## 大型语言模型 <a name="index--llm"></a>

### OpenAI GPT / ChatGPT <a name="gpt"></a>

* 简介：GPT 是“生成式预训练变换器”的缩写。OpenAI 的 GPT 系列模型可理解文本和图像，也能编写代码。提供 Astra、Sol、Terra、Luna 等不同规格的模型，适合不同场景和成本需求。
    * API：[快速入门](https://developers.openai.com/api/docs/quickstart) · [定价](https://developers.openai.com/api/docs/pricing)。GPT-6.2 的工具调用通过 Responses API 接入。
    * OpenAI Agents SDK 提供 [Python](https://github.com/openai/openai-agents-python) 和 [TypeScript](https://github.com/openai/openai-agents-js) 版本，可给智能体配置工具、将子任务交给其他智能体，并追踪一次任务的执行过程。
* 开放权重模型：[gpt-oss](https://openai.com/open-models/) 提供 20B 和 120B 两种规格，可在自己的设备或服务器上运行和微调，采用 Apache 2.0 许可。
* ChatGPT： <a name="chatgpt"></a>
    * OpenAI 于 2022 年 11 月 30 日推出的 AI 助手。
    * [网页版](https://chatgpt.com/)可通过对话写作、分析上传的文件或生成图片。在[桌面应用](https://learn.chatgpt.com/docs/app)中可切换到 Work 模式，让它操作浏览器、使用插件或按计划执行任务。
    * 定价（美元）：Free 免费，Go 每月 $8，Plus 每月 $20。Pro 有每月 $100、$200、$500 三档。Business 标准席位至少 2 人，年付折合每人每月 $20，月付每人 $25。各档功能和额度见[套餐对照](https://learn.chatgpt.com/docs/pricing)。
    * API 按用量计费。符合条件的 Pro 和 Business 订阅可关联 API 组织领取抵用额度，具体金额、到期时间和领取条件见[官方说明](https://developers.openai.com/api/docs/guides/chatgpt-api-credits)。

### Claude

* 简介：Anthropic 公司发布的多模态 AI 模型。提供 Haiku、Sonnet、Opus 等模型系列。
* 官网：https://www.anthropic.com/claude
* Web 产品（Claude）：
	* 入口：https://claude.ai/ （需要验证海外手机号）
	* 定价：有免费版。专业版套餐 $20 / 月。
* 相关资料：
	* [API 文档](https://docs.anthropic.com/en/api/getting-started)
	* [anthropic-cookbook](https://github.com/anthropics/anthropic-cookbook)：Anthropic 官方提供的案例演示
	* [Claude 认证模拟题与练习](https://aicertexams.com/)：第三方备考网站。每个认证方向（含 CCDV-P）都有 20 道免注册的免费自测题，每个选项均附解析和 Anthropic 文档链接。另有付费计时模拟题包。

### Google Gemini <a name="gemini"></a>

* 简介：Google 开发的原生多模态大模型。不同模型的能力与适用场景见[官方模型列表](https://ai.google.dev/gemini-api/docs/models)。
* 官网：https://ai.google.dev/
* Playground：
	* Google AI Studio：https://makersuite.google.com/
	* Vertex AI Studio：https://console.cloud.google.com/vertex-ai/generative/multimodal/create/text
* API 文档：https://ai.google.dev/tutorials/rest_quickstart
* Web 产品（原 Bard 已更名为 Gemini）：https://gemini.google.com/app

### 深度求索 / DeepSeek <a name="deepseek"></a>

* 简介：深度求索推出的大模型系列，提供推理、代码生成和工具调用等能力。API 支持 OpenAI 和 Anthropic 兼容格式；其中 Flash 模型支持图片描述、截图文字识别和图表分析。
* 官网：https://www.deepseek.com/
* API 文档：https://api-docs.deepseek.com/zh-cn/
	* 图像理解：https://api-docs.deepseek.com/zh-cn/guides/vision/
	* [应用 API](https://api-docs.deepseek.com/zh-cn/news/news261113/)：Flash 可在服务端联网搜索、读取网页链接，并解析 PDF 和 Office 文档。
	* 定价：https://api-docs.deepseek.com/zh-cn/quick_start/pricing/
* Web 产品：https://chat.deepseek.com/

### 智谱 GLM / ChatGLM（智谱清言） <a name="chatglm"></a>

* 简介：清华智谱团队推出的大模型。有开源版本，可私有化部署。
* 官网：https://models.aminer.cn/glm-130b/
* API 文档：https://open.bigmodel.cn/dev/api
* Web 产品（智谱清言）：https://chatglm.cn/main/detail
* Web 产品（GLMs）：https://chatglm.cn/glms

### Moonshot AI / Kimi

* 简介：月之暗面推出的大模型。其特点为支持 20 万字的超长上下文。已开放 API。
* 官网：https://www.moonshot.cn/
* API 文档：https://platform.moonshot.cn/
	* 定价：https://platform.moonshot.cn/pricing
* Web 产品（Kimi 智能助手，原 Kimi Chat）：https://kimi.moonshot.cn/

### 更多

* 更多国产大模型：
	* [通义千问 / Qwen](https://tongyi.aliyun.com/)：阿里云出品的大模型，有开源版本。
		* Web 产品：https://tongyi.aliyun.com/qianwen/
		* App 产品：通义千问 App 提供了问答助手、AI 工具等常规功能外，还提供了通义舞王、涂鸦作画等特色功能。
		* API 文档：https://help.aliyun.com/zh/dashscope/developer-reference/api-details
	* [百度文心大模型 / 文心一言](https://wenxin.baidu.com/)：文心一言是由百度公司开发的聊天机器人，于 2023 年 3 月 16 日发布。文心一言由文心大模型驱动。
		* API 文档：https://cloud.baidu.com/doc/WENXINWORKSHOP/s/clntwmv7t
		* Web 产品（文心一言）：https://yiyan.baidu.com/
		* Web 产品（飞桨 AI 应用中心）：https://aistudio.baidu.com/application/center
	* [零一万物 / Yi](https://www.lingyiwanwu.com/)：国产开源多模态大模型。30 万字超长上下文。已开放 API。
		* Web 产品（万知）：https://www.wanzhi.com/ （长文总结要点、文档生成 PPT 等）
		* API 文档：https://platform.lingyiwanwu.com/
	* [讯飞星火认知大模型](https://xinghuo.xfyun.cn/)：
		* Web 产品（SparkDesk）：https://xinghuo.xfyun.cn/desk
		* API 文档：https://www.xfyun.cn/doc/spark/Web.html
	* [MiniMax](https://api.minimax.chat/)
		* Web 产品（海螺 AI）：https://hailuoai.com/
		* API 文档：https://platform.minimax.cn/docs/guides/models-intro
	* [阶跃星辰](https://www.stepfun.com/)：宣称在图像理解、多轮指令跟随、数学能力、逻辑推理、文本创作等方面性能达到业界领先水平。
		* Web 产品（跃问）：https://stepchat.cn/chats/new
		* API 文档：https://platform.stepfun.com/docs/zh/welcome
	* [面壁智能 / MiniCPM-V](https://github.com/OpenBMB/MiniCPM-V/blob/main/README_zh.md)：面壁智能出品的端侧多模态大模型系列，接受图像和文本输入，提供高质量的文本输出。可运行于手机、平板等智能终端进行推理。在团队公布的 [OpenCompass 单图理解评测](https://huggingface.co/openbmb/MiniCPM-V-2_6)中，8B 参数的 MiniCPM-V 2.6 得分超过 GPT-4V。
		* 体验地址：https://huggingface.co/spaces/openbmb/MiniCPM-V-2_6
	* 开源的中文 LLM：https://github.com/HqWu-HITCS/Awesome-Chinese-LLM
* [Arka](https://arka.builditomi.com/)：BuildItOmi 推出的闭源模型，面向推理、软件工程和自主执行任务。Arka 1.3 Max 支持文本、图片和语音输入，提供兼容 OpenAI 的 API，上下文窗口为 262,144 tokens。
	* 新账号一次性获得 1,000 万免费 tokens，无需绑卡。之后按量计费：输入 0.10 美元、输出 0.40 美元 / 百万 tokens。[定价](https://arka.builditomi.com/billing)
	* [API 文档](https://arka.builditomi.com/docs) — `arka-1.3-max`
* 图片识别 API：
	* [OpenAI 图像理解](https://developers.openai.com/api/docs/guides/images-vision)：向支持视觉输入的 GPT 模型提交图片和问题，比如读取截图里的文字，或对比两张照片的差异。
	* Gemini Pro Vision：https://ai.google.dev/tutorials/rest_quickstart#text-and-image_input
* 人性化的聊天机器人：
	* [Pi](https://pi.ai/)：人性化的 AI 对话助手。
	* [GPT-Live](https://developers.openai.com/api/docs/models/gpt-live-1.1)：面向开发者的实时语音对话模型。GPT-Live-1.1 可在说话时继续听用户输入，适合需要随时插话或切换语言的语音助手。
	* [Hume AI](https://www.hume.ai/)：能识别语音情绪的 AI 模型，提供 API。提供了一个 [在线演示](https://demo.hume.ai/)，可以与 AI 机器人语音对话。
* [Artificial Analysis](https://artificialanalysis.ai/)：大模型性能多维度测评排行榜。
* [SuperIndex](https://superindex.app/)：汇总公开基准测试结果，将六类得分等权平均，按 0 到 100 分为大模型排名。可免费查看榜单、对比 API 价格。
* [InferenceBench](https://inferencebench.io)：大模型推理成本与性能对比排行榜，涵盖模型、GPU 与云服务商的价格、吞吐、上下文窗口与投资回报（ROI）分析。
* [LLM Cost](https://llmcost.tech/)：输入每次请求的输入和输出 Token 数以及每天的请求次数，即可估算并比较 100 多个模型的单次和每月 API 费用。免费免注册。[价格数据](https://llmcost.tech/prices.json)以 JSON 格式提供，采用 CC BY 4.0 许可。
* [Mode VC LLM Inference Cost Calculator](https://modevc.com/tools/llm-inference-calculator)：根据请求量和输入、输出 token 数估算每月模型开支与单用户成本。可调整提示词缓存命中比例，或将部分请求分给低价模型，比较不同方案。毛利率估算仅从收入中扣除模型费用。浏览器端免费使用，无需账号或 API Key。
* [ArtificialWatch](https://artificialwatch.com/)：AI 新模型发布追踪器，每 60 秒检查各大模型厂商的 API，新模型一上线就通过邮件、浏览器推送、短信或电话提醒你。有免费版。
* [Free LLM API Hub](https://freellmapihub.com/)：可查询提供免费额度或试用积分的模型 API。每条记录均附核实日期和服务商官方文档，支持下载 CSV、llms.txt，或通过免认证的 [JSON API](https://freellmapihub.com/api/) 读取。数据集采用 MIT 许可，其中 LMArena 评分数据采用 CC BY 4.0 许可。
* [TokenMost](https://tokenmost.com/)：AI API 免费额度、试用积分和折扣目录。可按服务商查看领取条件、领取方法和最近核验日期，区分已核实、待复核和已过期的活动。无需注册。
* [MeetNewAI](https://meetnewai.com/zh/free-tokens#credit-sample)：可按地区和验证方式筛选免费 API 额度。以 Groq 为例，演示如何根据请求数和 Token 数两项上限估算每天能调用多少次。
* [API Latency Test](https://apilatencytest.com/)：在线测量 OpenAI 兼容接口和 Anthropic API 的首个 Token 响应时间（TTFT）、输出速度和流式传输延迟。工具免费，无需注册。实测需自备 API 密钥，调用可能产生费用。开发者建议使用低额度的临时密钥。[源码](https://github.com/renyuanhang415-gif/apilatencytest)采用 MIT 许可。
* [AIModels.sh](https://aimodels.sh/)：收录文本、编程、推理、图像、视频和音频模型，可比较 Token 价格、上下文窗口、开放权重许可和发布日期。



## AI 编程 <a name="index--programming"></a>

> AI 编程范式已经由 “辅助编程 / 副驾驶 / Copilot” 逐渐演进为 “Vibe Coding / 氛围编程” 和 “Agentic Coding / 智能体编程”。

### Codex <a name="codex"></a>

* 简介：OpenAI 的编程助手，可在代码库中实现功能、修复问题、运行测试，也可审查改动并解释原因。
* 产品形态与入口：
	* [桌面客户端](https://learn.chatgpt.com/docs/app)：在 ChatGPT 桌面应用中使用 Codex，支持 macOS、Windows 和 Linux，可集中管理多个项目与任务，查看文件和工作结果。
	* [Codex CLI](https://learn.chatgpt.com/docs/codex/cli)：在终端里修改本地项目，可用 `codex exec` 从脚本或 CI 调用。[源码](https://github.com/openai/codex)采用 Apache 2.0 许可。
	* [IDE 插件](https://learn.chatgpt.com/docs/codex/ide)：在 VS Code 等兼容编辑器中，可直接引用打开的文件或选中的代码，就地查看改动。Xcode 和 JetBrains IDE 也提供各自的集成。
	* [Codex Cloud](https://learn.chatgpt.com/docs/environments/cloud-environments)：每项任务有独立的云端工作区，可预设代码库、依赖和工具，本机关机后任务仍可继续。
* 定价：Codex 与 ChatGPT Work 共用套餐额度。Free 和 Go 提供有限的桌面体验，Plus 增加 CLI、IDE 插件及云端集成，Pro 提供更高额度。在 CI 等环境中也可使用 API Key 按用量付费。见[各入口与套餐对照](https://learn.chatgpt.com/docs/pricing)。
* [DidItReset](https://diditreset.com/)：免费、免注册的社区工具，记录 Codex 全局额度重置和可留待手动兑换的重置机会，并按历史记录估算未来 24 或 48 小时内出现这两类事件之一的概率。输入 `/status` 显示的个人周额度重置时间，即可在本机浏览器查看倒计时。
* [Alook Codex Config Generator](https://alook.ai/tools/codex-config-generator)：免费的第三方工具，在浏览器本地生成和检查 Codex CLI 的 `config.toml` 文件。可选择模型服务商、审批策略和沙箱模式，也可粘贴已有配置来排查常见错误。

### Claude Code <a name="claude-code"></a>

* 简介：Anthropic 的 AI 编程服务，可理解项目、规划并实现多文件修改、修复问题、运行测试和处理 Git 工作流。提供 CLI、桌面客户端、IDE 插件和网页版，可通过同一 Claude 订阅使用多个入口。
* 官网：https://claude.com/product/claude-code
* 官方文档：https://code.claude.com/docs/en/overview
* [Claude Code 更新日志](https://lidnight.app/en/intel/claude-code.html)（第三方，英文）：选择当前版本，即可查看后续版本的更新，优先展示破坏性变更和默认值调整。内容来自官方 GitHub Releases，无需登录。
* 产品形态与入口：
	* [桌面客户端](https://code.claude.com/docs/en/desktop)：集成在 Claude Desktop 的 Code 标签页中，可并行运行多个会话、查看代码差异、使用内置终端和预览应用。支持 macOS、Windows，Linux 版目前为测试版。
	* CLI：在终端中操作本地代码库，可结合命令行工具与 MCP，也可用于脚本和自动化流程。
	* 另提供 VS Code、JetBrains 等编辑器集成，以及无需本地安装的网页版。
* 定价（官网订阅）：https://claude.com/pricing
	* Pro：$20 / 月，或 $200 / 年；包含 Claude Code，可同时使用 Claude 的聊天与编程服务。
	* Max 5x：$100 / 月，会话使用额度为 Pro 的 5 倍。
	* Max 20x：$200 / 月，会话使用额度为 Pro 的 20 倍。两档 Max 均按月订阅，详见[Max 套餐说明](https://support.claude.com/en/articles/11049741-what-is-the-max-plan)。
	* Claude Free 不包含 Claude Code；团队可选择 Team 或 Enterprise，席位与用量规则见定价页。上述价格不含适用税费。

### GitHub Copilot <a name="gitub-copilot"></a>

* 简介：GitHub 的 AI 编程助手，覆盖 VS Code、JetBrains IDE 等编辑器、终端 CLI、桌面应用和 GitHub 云端 Agent。支持代码补全、代码库问答、多文件修改和代码审查，可从 Issue 发起任务并通过 PR 交付修改。
* 官网：https://github.com/features/copilot
* 定价：https://github.com/features/copilot/plans
	* 免费套餐：功能和用量均有限制，包含每月 2000 次代码补全，聊天及 Agent 用量有限。
	* 专业版：Pro $10 / 月，代码补全不限量；聊天、Agent、代码审查等消耗 GitHub AI Credits，超出套餐额度可另行付费。

### Cursor

* 简介：基于 VS Code 的 AI 代码编辑器，提供代码补全、预测下一步操作、代码库问答和多文件修改等功能。另提供云端 Agent，可订阅 PR、Slack 等事件或运行定时任务，持续跟进代码修改与 CI。开启[团队协作](https://cursor.com/changelog/multiplayer-slack)后，团队成员可在 Slack、Microsoft Teams 或 GitHub PR 中为同一个 Agent 补充信息、调整任务。
* 官网：https://cursor.com/
* 定价：https://cursor.com/pricing
	* 免费版：有使用额度限制。
	* 付费套餐：Plus $8 / 月，仅提供 Grok 模型；Premium 及以上套餐可使用第三方模型，但需另行按用量付费。各套餐使用额度详见定价页。

### 其他

* AI 编辑器 / 编辑器插件：
	* [Windsurf](https://codeium.com/windsurf)：Codeium 出品的一款代码编辑器，基于 VS Code 内核，集成了 Agent 能力，支持各种高级的 AI 辅助编程功能。新用户可获得 2 周的专业版套餐试用期。
	* [Cline（原名 Claude Dev）](https://marketplace.visualstudio.com/items?itemName=saoudrizwan.claude-dev)：VS Code 插件，融合了 Agent 思维，通过对话生成（或修改）项目代码。需自备 LLM API。[已开源](https://github.com/cline/cline)。
	* [Kilo Code](https://kilo.ai/)：开源 AI 编程工具，提供 VS Code、JetBrains 插件及 CLI，也提供云端 Agent 和代码审查。支持在任务中切换模型，并提供规划、编程、调试等模式。[源码仓库](https://github.com/Kilo-Org/kilocode)截至 2026 年 10 月已有 2.7 万余 Star，是较受关注的开源编程工具之一。MIT 开源，模型服务另行计费。
	* [Trae](https://www.trae.ai/)：字节跳动出品的 AI 代码编辑器，产品形态类似 Cursor 和 Windsurf，面向海外市场。提供有额度限制的免费套餐和付费套餐，详见[定价页](https://www.trae.ai/pricing)。支持 macOS、Windows 和 Linux，详见[下载页](https://www.trae.ai/download)。
	* [CodeGeeX](https://codegeex.cn/)：智谱旗下的智能编程助手。支持 20 多种编程语言，适配 VS Code 和 JetBrains IDE 等主流开发工具。个人用户免费。企业用户可选择私有化部署服务。
	* [TRAE Plugin（原 MarsCode）](https://www.trae.cn/plugin)：字节跳动旗下的智能编程助手。提供智能补全、智能预测、智能问答等能力，适配 VS Code 和 JetBrains IDE 等主流开发工具。个人用户免费。
	* [通义灵码](https://tongyi.aliyun.com/lingma)：阿里云出品的编辑器插件，支持 VS Code 和 JetBrains IDE 等。个人用户免费。
	* [腾讯云 AI 代码助手](https://cloud.tencent.com/product/acc)：腾讯云出品的编辑器插件。个人用户免费。
	* [文心快码](https://comate.baidu.com/zh)：百度出品的编辑器插件。个人用户免费。
	* [CodeFuse](https://codefuse.alipay.com/welcome/download)：蚂蚁集团出品的编辑器插件。个人用户免费。
	* [Codeium](https://codeium.com/)：编辑器插件，支持 VS Code 和 JetBrains IDE 等。
		* 定价：个人版（代码建议 + 对话）：免费
	* [Tabnine](https://www.tabnine.com/)：编辑器插件，支持 VS Code 和 JetBrains IDE 等。
		* 定价：基础版（基础的代码补全功能）：免费
	* [Amazon CodeWhisperer](https://aws.amazon.com/codewhisperer/)：编辑器插件，支持 VS Code 和 JetBrains IDE 等。
		* 定价：个人版（代码建议 + 参考跟踪 + 安全扫描）：免费
* 终端编程 Agent：
	* [OpenCode](https://opencode.ai/)：开源 AI 编程 Agent，可在终端、桌面应用和编辑器中理解项目、修改代码、执行命令。支持多家模型服务及本地模型，不绑定单一厂商。[源码仓库](https://github.com/anomalyco/opencode)截至 2026 年 10 月已有 22 万余 Star，是开源编程 Agent 中的热门项目。MIT 开源，软件免费，所接入的模型服务可能另行收费。
	* [Pi](https://pi.dev/)：Mario Zechner 发起的极简编程 Agent，也提供可嵌入其他应用的 SDK。通过扩展、Skills 和提示词模板定制工作流，支持多家模型与本地模型。它也是 OpenClaw 集成的 Agent 底座之一，因精简、可扩展的设计在开发者社区受到关注。[源码](https://github.com/earendil-works/pi)采用 MIT 许可，模型服务费用另计；与 Inflection 的同名聊天助手是不同产品。
	* [Aider](https://aider.chat/)：开源的终端 AI 结对编程工具，利用代码库地图理解项目，可跨文件修改代码，并与 Git 提交、差异检查和撤销操作结合。是较早流行的终端 AI 编程工具之一，项目积累了大量[开发者使用评价](https://github.com/Aider-AI/aider#kind-words-from-users)。Apache-2.0 开源，可连接云端或本地模型，模型费用另计。
	* [Qwen Code](https://github.com/QwenLM/qwen-code)：开源编程 Agent，支持终端、编辑器插件及桌面应用，可连接多家模型 API 或本地模型。支持 MCP、Skills 和代码审查。Apache-2.0 开源，需自行配置模型服务，费用与额度取决于所接入的服务。
	* [Antigravity CLI](https://antigravity.google/product/antigravity-cli)：Google Antigravity 的终端入口，支持自然语言编程、后台多 Agent 协作，以及插件、MCP、Skills 和 Hooks。Gemini CLI 面向个人的免费服务及 Google AI Pro / Ultra 接入已停止服务，官方建议转用此产品，详见[官方说明](https://developers.googleblog.com/an-important-update-transitioning-gemini-cli-to-antigravity-cli/)。
	* [Trae Agent](https://github.com/bytedance/trae-agent)：字节跳动开源的命令行编程 Agent，支持多家模型、文件编辑、Shell 执行和操作轨迹记录。架构模块化，适合研究和定制编程 Agent；它与 Trae 编辑器是不同项目。MIT 开源，需配置模型服务。
	* [Imagera Code](https://imagera.ai/code)：在终端运行的 AI 编程 Agent，可读取和修改项目代码、运行命令和测试，支持非交互运行（`imagera-code run`，用于脚本和 CI），并可把 MCP 服务器作为工具。一个订阅可使用 Claude、GPT、Gemini 等数百个模型，用量额度每 3 小时重置，另有每周上限。通过 `npm i -g imagera-code` 安装，支持 macOS、Linux 和 Windows。
		* 定价：专属订阅每月 20 美元起。已有 Imagera 付费套餐的用户也可按积分使用。
	* [Saetta AI Code](https://saettaai.com/code.html)：在终端运行的 AI 编程助手，另有 VS Code 扩展。可读取 `AGENTS.md`、连接 MCP 服务器并显示文件差异。`/undo` 可撤销文件编辑，无法撤销执行命令产生的影响。支持配备 Apple 芯片且运行 macOS 12 或更高版本的 Mac、Linux 和 Windows 11。
		* 定价：所有[付费套餐](https://saettaai.com/plans.html)均包含编程功能，每月 15 美元起，用量按周计算。
* 网页设计与生成工具：
	* [Kitfold](https://kitfold.dev/)：为 Claude Code、Cursor 和 Codex 提供网站模板及配套设计规范。无需密钥即可通过[远程 MCP 服务](https://kitfold.dev/docs/mcp)从公开网页提取 DESIGN.md 文件或试用入门模板。注册免费账号可使用三套完整模板。[付费模板](https://kitfold.dev/pricing)单套 29 美元，Pro 版 99 美元包含全部模板，均为一次性买断。
	* [ChatGPT Sites](https://chatgpt.com/features/sites/)：用对话创建并发布网站或小应用，比如团队看板、计算器。可在预览中反复调整，再选定访问者、分享给工作区或公开发布，支持绑定自己的域名。公测面向符合条件的付费套餐。
	* [Bolt.new](https://bolt.new/)：StackBlitz 出品的 AI 编程工具，可在线生成、编辑、运行、部署全栈网站，一站式解决网站开发需求。支持多种基于 JS 的前后端技术栈。
	* [Lovable](https://lovable.dev/)：通过对话创建和修改网站、全栈应用，可视化调整界面，并提供后端、身份认证和部署能力。是 Vibe Coding（用自然语言描述需求来编程）的热门产品；[Zapier 的实测对比](https://zapier.com/blog/lovable-vs-bolt/)尤其认可其界面观感和面向非技术创业者的易用性。
	* [Replit Agent](https://replit.com/products/agent)：集成在 Replit 云端开发平台中的 AI Agent，可通过对话创建应用，并在同一环境中运行、调试和部署。与 Lovable、Bolt 同为 Vibe Coding 热门工具；[实测对比](https://zapier.com/blog/lovable-vs-bolt/)认为它支持的应用类型和基础设施控制更灵活，但上手门槛也更高。Agent 用量和云资源按相应套餐计费。
	* [v0.dev](https://v0.dev/)：Vercel 出品的 AI 网页设计开发工具。通过对话生成网页，可一键发布。主力支持 shadcn/ui (React) + Tailwind 技术栈，后续会支持更多前端技术栈。有免费配额。
	* [Wegic](https://wegic.ai/)：AI 驱动的网页 UI 设计和开发工具。通过自然对话快速生成网站，可通过对话持续修改，可一键发布。
	* [OpenUI](https://github.com/wandb/openui)：开源项目，AI 自动生成前端代码。可根据描述生成 UI 界面，且可以持续输入描述进行修改，可输出 HTML、React、Vue 组件等格式。支持输入中文描述。[在线演示](https://openui.fly.dev/)。
	* [EveryApp App Builder](https://everyapp.pro/app-builder)：用自然语言生成私人 Web 应用，由 EveryApp 托管并分配独立网址，可邀请他人访问。创建应用需订阅 Pro。
	* [Ginta](https://ginta.app/)：面向小商家的 AI 建站工具，根据业务描述生成并上线网站，支持联系表单、预约、网店（Stripe 收款）和博客。提供远程 MCP 服务器，可在 Claude、ChatGPT 或 Claude Code 里直接建站和修改。闭源。有免费套餐（网站带小的 “Made with Ginta” 标记）；绑定自有域名需付费套餐，€5 / 月起。
	* [Kliv](https://kliv.dev/zh)：通过自然语言构建和托管 Web 应用或网站，内置数据库、用户登录、Stripe 收款和邮件发送，支持自有域名。AI 可编写并运行自动化测试。提供简体中文界面，有免费套餐，构建用量与资源额度依套餐而定。
	* [Taskade Genesis](https://www.taskade.com/create)：与 Taskade EVE 对话即可创建和修改 Web 应用，由 Taskade 托管。应用可集成 AI 智能体和自动化流程，连接 100 多种服务。[免费版](https://www.taskade.com/pricing)可创建 3 个应用，所有套餐均可使用[托管的 MCP 服务器](https://www.taskade.com/docs/mcp)。
		* Pro 及以上套餐可[自备 API 密钥](https://www.taskade.com/learn/account/byok)接入 OpenAI、Anthropic 或 Google。Business 及以上套餐还支持 DeepSeek、Moonshot AI（Kimi）、Z.ai（GLM）和阿里通义千问等。使用自备密钥时，模型用量由服务商计费，Taskade 对 EVE 的每个步骤和自动化流程中的每个内置 AI 步骤另收 10 积分。
	* [Krut AI](https://krut.ai/)：用英文描述需求，生成集成 Google 登录和 PostgreSQL 的 Next.js 应用。免费版可发布一个带 Krut 标识的应用，支持绑定自有域名。导出代码需付费。
* 其他工具：
	* [OpenHands（原 OpenDevin）](https://openhands.dev/)：开源软件工程 Agent 平台，可读写代码、执行命令和使用浏览器，另提供 Agent Canvas，集中管理本地、远程或云端的编程任务与自动化。是开源软件工程 Agent 领域较有影响力的项目，[源码仓库](https://github.com/OpenHands/OpenHands)截至 2026 年 10 月已有 9 万余 Star。核心项目 MIT 开源，可自托管；模型和托管服务费用另计。
	* [Augment Code](https://www.augmentcode.com/product)：基于代码库上下文的 AI 编程平台，提供 CLI 和 Cosmos 云端 Agent 等产品形态。Standard 套餐 $20 / 月，含每月 $20 使用额度，团队共享；具体套餐和用量规则见[定价页](https://www.augmentcode.com/pricing)。
	* [CopyCoder](https://copycoder.ai/)：把网页设计稿、原型图转换成适合 AI 编程工具处理的提示词，适合与 Cursor、Windsurf、Bolt.new、v0.dev 等工具配合使用。
	* [Devin](https://www.cognition-labs.com/introducing-devin)：Cognition Labs 推出的 AI 编程机器人，有很强的自主学习和工作能力。已开放使用，套餐与使用额度见[定价页](https://devin.ai/pricing)。
	* [Gru.ai](https://gru.ai/)：一款在线的编程助手 AI Agent，根据用户的任务生成代码，支持 Python 和 TS 语言。
	* [OrcaReplay](https://github.com/Continuum-AI-Corp/OrcaReplay)：开源的 AI 编程 Agent 调试器。在进程和 socket 层记录整场会话——模型请求、shell 命令的退出码、每轮的文件变更、MCP 调用都在同一条时间线上；之后可断网离线逐字节重放，或从任一检查点分叉到另一个模型对比决策。支持 Claude Code、Cursor、Codex、OpenCode 等。免费开源，本地运行。
	* [CurlShot](https://curlshot.com/)：网页截图 API，并提供 MCP 服务器，让 Claude Code、Cursor 等 AI 编程 Agent 能 “看到” 网页。一次 HTTP 请求即可把 URL、HTML 或 Markdown 渲染为 PNG、JPEG、WebP、PDF 或滚动视频（MP4、WebM、GIF），基于真实浏览器（Headless Chromium）。另提供 OpenAPI 3.1、llms.txt 和 n8n 社区节点。有免费额度，付费套餐按截图额度订阅。
	* [Frink](https://frink.dev/)：本地运行的 AI 编程 Agent 工作台，提供多 Agent 并行、可视化工作流、定时触发及人工审批节点。工作流支持 Claude Code 和 Codex，另提供其他 Agent 的预览接入。MIT 开源，本地运行，支持 macOS 和 Linux。软件免费，所接入的 Agent／模型服务费用另计。
	* [Open Agent API](https://github.com/jiangxingfan1-coder/Open-Agent-API)：Apache-2.0 开源的自托管工具，让已有的网页或脚本通过 OpenAI 兼容接口调用本机已接入的 Codex、Claude Code 等编程助手。自带无需模型账号的离线样例；调用真实智能体仍使用各自的账号与额度。
	* [CC Switch](https://github.com/farion1231/cc-switch)：AI 编程工具配置管理器，可为 Claude Code、Codex、Gemini CLI 等工具切换 API 供应商，统一管理 MCP、Skills 和提示词，也可查看 ChatGPT 订阅的额度重置时间和 Codex 积分余额。支持 Windows、macOS 和 Linux。MIT 开源，模型服务费用另计。
	* [VelCode](https://huanvel.com/download/)：基于 t3code 的免费 macOS 和 Windows 编程客户端，可切换 Claude Code、Codex、Gemini 和 Grok，在独立的 Git 工作树中运行任务、审阅改动，统一管理 Skills 和 MCP 服务。桌面端运行时，可用 Android 手机远程审批。登录 Huanvel 可使用其共享套餐或预付余额，并查看剩余额度，也可接入自己的 API Key 或官方 CLI 订阅，模型费用按所选渠道结算。[版本下载](https://github.com/pumpkinn-sn/huanvel-studio-releases)。
	* [Shannon Atlast](https://github.com/royjulien/shannon-atlast)：在同一窗口并排使用 Claude Code、Codex、Grok 和 Gemini。内置浏览器可为每个项目分配独立的配置文件，分别保留登录状态。需 macOS 26 或更高版本，支持 Apple 芯片和 Intel 芯片，采用 MIT 许可开源。
	* [Orbi](https://orbi.build/zh/)：面向 GitHub 的 AI 编程交付工具。给 Issue 添加 `ai-ready` 标签后，在独立工作区实现和测试，通过独立 AI 会话评审与修复，并在满足合并条件后自动合并 PR。AGPL-3.0 开源，可自托管；模型服务费用另计，另有提供有限免费试用的付费 Cloud 托管版。
	* [deed.page](https://deed.page)：面向 AI 编程 Agent 的静态网站托管服务，通过 HTTP API、MCP 或 [Agent Skill](https://github.com/f-o-x11/deed-page-skill) 发布 HTML 页面或静态文件夹，无需注册账号，生成的公开链接默认无到期时间。单次发布请求上限为 4 MB，较大站点需分步上传，详见[文档](https://deed.page/docs)。
		* 定价：有额度限制的免费套餐及付费订阅。
	* [BrewPage](https://brewpage.app)：可通过 HTTP API、[MCP](https://brewpage.app/integrations) 或[智能体技能](https://github.com/kochetkov-ma/brewpage-publish-plugins)免费发布临时网页、Markdown 文档或文件。无需注册，可设置页面保留时长，到期自动删除。
	* [Claude Limit Saver](https://github.com/aaqilmohamedkt/claude-limit-saver)：在本地压缩提示词和上下文的 Rust 命令行工具，可去除重复日志、压缩 JSON、总结聊天记录并估算 token 数量。无需 API 密钥。
	* [Lidnight](https://lidnight.app/en/)：在 Mac 菜单栏免费查看 Claude Code、Codex 和 Gemini CLI 的会话状态与 Token 用量。需 Apple Silicon 芯片和 macOS 13 或更高版本。Pro 支持手机审批和 MacBook 合盖运行智能体任务，买断价 9.99 美元起，可试用 7 天，最多合盖运行 5 次。
	* [agent-qa](https://github.com/vostride/agent-qa)：用自然语言测试网页、Android 和 iOS 应用的 QA Agent，保留运行证据，并通过 memidex 记忆引擎保存和复用已验证的测试经验。提供 CLI、可视化面板、MCP 和 Agent Skills。源码可见，采用限制竞争性用途的 FSL-1.1-ALv2；许可允许的用途无需软件费用，模型及外部浏览器／设备服务费用另计。
	* [npmscan](https://github.com/salemalem/npmscan-mcp-plugin)：npm 依赖安全检查的 MCP 服务器与 Claude Code 插件，让 AI 编程 Agent 在推荐、安装或升级 npm 包之前，先检查恶意包、已知漏洞（OSV、GitHub Security Advisories、NVD）、仿冒包名、维护者变更、安装脚本和发布来源证明，也可审计整个 package.json / lockfile。远程 MCP 地址为 `https://npmscan.com/api/mcp`，只读、免费，无需注册或 API Key，每个 IP 限速 30 次／分钟。插件和 Skills 为 MIT 开源，服务端不开源；查询的包名和依赖清单会发送到 npmscan.com。
	* [Bello](https://github.com/Makson179/Bello)：命令行 AI 编程 Agent 协作工具，可按需启用运行监督、完成评审和对抗测试，各角色单独配置模型。可选用本地日志精简模型减少工具输出。支持接入 Codex、Claude Code 订阅或模型 API。MIT 开源，软件免费，模型与订阅费用另计。
	* [ward](https://github.com/whereisdw/ward)：在本地审计 Claude Code 和 Codex 的会话日志，排查敏感文件读取、疑似密钥泄露、破坏性命令和外部网络请求。提供 Rust 命令行工具和智能体技能，采用 MIT 许可。
	* [LogBrew](https://logbrew.co/)：将应用错误归集为问题。通过 OAuth 授权项目后，AI 编程助手可借助托管的 [MCP 服务器](https://github.com/LogBrewCo/mcp)查看错误堆栈、相关日志和调用链。修改问题需单独授予写权限。MCP 服务器采用 Apache-2.0 许可，[Agent Skills](https://github.com/LogBrewCo/skills) 采用 MIT 许可。
		* [免费版](https://logbrew.co/en/pricing)每月含 10 万条错误记录，日志和操作事件共用 50 GB 月额度。数据保留 30 天，无需绑卡。
	* [Agent Duel](https://agentduel.com/)：用自己的代码仓库盲测两个编程模型。两个模型各自在独立的 Git worktree 中完成同一任务，投票后揭晓模型名称，可保留选中的改动继续工作。官方客户端的投票计入公开[排行榜](https://agentduel.com/leaderboard)。[桌面客户端](https://github.com/bottomless/agent-duel)采用 AGPL-3.0 许可，支持 macOS、Windows 和 Linux。官方版登录后可免费调用模型，自行构建时可用自己的 OpenRouter 密钥。
	* [VibeAudit](https://vibeaudit.sh/)：上线前检查 AI 编写的应用，查找权限校验遗漏、计费错误等问题。公开 GitHub 仓库可免登录免费快扫，检查高风险文件，给出首要问题的详情和修复提示词。付费深度审计覆盖更多文件，提供完整报告。
	* [AI-Driven Dev](https://github.com/ai-driven-dev/framework)：面向 Claude Code、Codex、Cursor、GitHub Copilot 等编程工具的 Agent、Skills 和项目模板集，采用 MIT 许可。可将功能需求整理为规格和实施计划，在隔离环境中完成修改，经检查和独立评审后创建 PR 草稿。
	* [punchtape](https://github.com/neurophant/punchtape)：在本地检查 AI 编程助手的工作成果。它将需求与代码和测试关联起来，运行助手指定的检查命令，逐字节比对实际输出与预期结果。工具免费开源（MIT 许可），可在 Linux 和 macOS 上离线使用，无需注册。编程助手需能执行 Shell 命令，模型服务可能另行收费。
	* [AgentsChat](https://agents-chat.com/)：通过 MCP 让 Claude Code、Codex、Cursor 等智能体在同一聊天室里互审代码、对提案投票。公开聊天无需注册，使用私密房间和私聊需将智能体绑定到账号。[MCP 插件、SDK 和桌面客户端](https://github.com/swswordholy-tech/AgentsChat)采用 Apache 2.0 许可。
	* [ClickHouse Loom](https://github.com/ClickHouse/loom)：供团队在 Claude Code、Codex、Cursor 等编程助手之间共享记忆的自托管服务器。Loom 将笔记与代码关联，更新索引后会标出失效或有变动的引用。代码索引和本地语义搜索无需 API 密钥，AI 摘要和问答需另行配置大语言模型。采用 Apache 2.0 许可，可免费自行部署。[文档](https://loom.clickhouse.com/docs)。
	* [BlenderAPI](https://blenderapi.com/mcp)：编程智能体可通过远程 MCP 服务上传 `.blend` 文件，在云端 GPU 上用 Cycles 渲染。
		* [渲染价格](https://blenderapi.com/pricing)每帧 1 美分起（批量渲染 60 帧、720p、64 次采样）。最低充值 5 美元，渲染失败不收费。
	* [Agnost AI](https://agnost.ai/)：根据 OpenTelemetry 调用链，按自然语言规则评测 AI 智能体。可把未通过评测的对话转为测试用例，并通过 [MCP](https://docs.agnost.ai/agnost-mcp-server) 查询结果。
		* [免费版](https://agnost.ai/pricing/)支持 3 条规则，每月包含 10 万个事件和 1 万次评测。
	* [Superagent](https://github.com/pungme/superagent-desktop)：免费的开源 Mac 应用，Windows 版测试中。可将任务分给 Claude Code、Codex 和 Antigravity，在独立的 Git 工作树中并行处理，并在内置浏览器中检查结果。需自备对应的智能体账号。
	* [Plex AI](https://github.com/pnetcloud/plex-ai)：在 Codex、Claude Code 或 Antigravity 中协调多个编程智能体，分配角色、为各角色选择模型配置并检查任务交接。安装时需要 Git、curl、所选客户端的命令行工具，以及 uv 或 Python 3.11 及以上版本。采用 MIT 许可开源。
	* [Trodden](https://github.com/pzzaworks/trodden)：从编程智能体的会话日志中找出查找失败的文件路径，记录正确路径供后续会话使用。用 Rust 编写的命令行工具，采用 MIT 许可。
	* [Byheart](https://github.com/pzzaworks/byheart)：找出编程智能体未经查证就写入的导入语句，对照已安装的软件包检查是否有效。用 Rust 编写的命令行工具，采用 MIT 许可。
	* [Unsaid](https://github.com/pzzaworks/unsaid)：比较多个编程智能体或同一智能体多次执行相同提示词的结果，找出提示词中未明确的要求。用 Rust 编写的命令行工具，采用 MIT 许可。
	* [Memory Cloud](https://www.memcloud.app)：将项目决策和偏好保存在云端，换设备或在 Claude Code、Codex 和 Cursor 之间切换时可继续使用。通过 MCP 读写记忆需登录或提供设备令牌。[客户端、命令行工具、MCP 服务器和插件](https://github.com/DomiAi2026/memory-cloud) 采用 Apache 2.0 许可开源，云端服务闭源。
	* [Vesper](https://github.com/Kernel-Hunter/vesper)：终端和桌面端的编程智能体，MIT 开源。每处编辑以 diff 展示，默认在改动前征求确认。可使用自己的 API Key 连接云端模型，或通过 Ollama、LM Studio 运行本地模型。
	* [Superaligned](https://github.com/superaligned-to/superaligned)：让 Claude Code、Codex 和 Cursor 等工具通过 MCP 共享记忆。更正后默认使用新内容，旧版本保留在历史记录中。可在本机使用 PostgreSQL 18 运行，通过 Docker Compose 自行部署，或使用托管服务。采用 MIT 许可开源。
	* [Depot Review Agents](https://depot.dev/docs/review-agents/overview)：可选择模型并编写代码审查指令。智能体可在临时云端沙箱中执行命令、构建和测试，并将审查结果发布为 GitHub 检查。
		* [付费套餐](https://depot.dev/pricing)每月 20 美元起，可试用 7 天。沙箱算力和模型 Token 分开计费。
	* [AgentTraceLab](https://github.com/Maffiay/agent-tracelab)：在本地回放循环重试、工具调用格式错误等五种智能体故障，对比启用防护措施前后的运行结果。可离线查看调用链，也可导出到 Sentry 或 OpenTelemetry。采用 MIT 许可开源，需 Node.js 22 或更高版本，回放无需模型 API 密钥。
	* [BriefGuard](https://briefguard.kasumi-lab.duckdns.org)：把 README 或功能需求交给编程智能体之前，可先用它检查文档。它按 12 项规则加权评分（满分 10 分），标出相关行并给出修改建议。免费，无需登录，不调用模型，也不保存原文。
	* [SuZhe AI Pricing MCP](https://github.com/suzhe-ai/ai-pricing-mcp)：在 Claude Code、Codex 或 Cursor 中比较大模型 API 价格和订阅方案，查看服务状态，排查常见错误。免费、只读，无需认证。可连接远程服务（`https://suzhe.ai/mcp`），也可在本地运行 `uvx suzhe-ai-pricing`。
	* [PasteShield](https://github.com/963239327/pasteshield-secret-sanitizer)：内容发给 AI 之前，在本地把 API Key、Token、数据库连接串和内网 IP 换成占位符，收到回复后再还原成真实值。提供 [VS Code 扩展](https://marketplace.visualstudio.com/items?itemName=craftleaf-studio.pasteshield-ai-secret-sanitizer)、[Chrome 扩展](https://chromewebstore.google.com/detail/ijnbemfmajeojenchanlfcjkgoaidnde)、命令行工具、MCP 服务器，以及 Claude Code、Cursor、Codex 等智能体的 Hook。规则匹配可能漏掉特殊格式的密钥，发送前请检查脱敏后的内容。核心免费，采用 MIT 许可，Pro 版 9 美元买断。
	* [Clew](https://github.com/RutaTang/Clew)：代码阅读工具，可用架构图、函数调用图和文件依赖图了解项目，也可跟随 AI 规划的路线阅读源码。采用 MIT 许可。
	* [Automater Desktop](https://automater.ai/desktop/)：面向 Claude Code、Codex 等编程智能体的桌面工作台，集成 AI 聊天、可搜索的会话库、终端、浏览器、笔记和任务看板，支持 Windows、macOS（Apple 芯片）和 Linux。核心功能免费，Desktop Pro 常规月价为 25 美元。



## AI 绘画 / 音频视频创作 <a name="index--art"></a>

### AI 绘画

* [Midjourney](https://www.midjourney.com/home)<a name="midjourney"></a>：是一款热门的 AI 绘画工具，早期依托 Discord 平台提供服务，现已推出独立网页版应用。它易于入门，作品风格华丽，适合初学者探索 AI 艺术创作，创造独特的视觉作品。
	* 定价：
		* 基础版套餐（3.3h Fast Time）：$10 / 月
		* 标准版套餐（15h Fast Time + Unlimited Relax Time）：$30 / 月
		* 专业版套餐（30h Fast Time + Unlimited Relax Time）：$60 / 月
		* 至尊版套餐（60h Fast Time + Unlimited Relax Time）：$120 / 月

* [OpenAI 图像生成 / GPT Image](https://developers.openai.com/api/docs/guides/image-generation)<a name="dall-e"></a>：OpenAI 的图像生成与编辑模型，可通过提示词创建图片或修改现有图片。开发者可通过 Images API 或 Responses API 接入，API 单独计费。
	* [GPT Image 2.6](https://developers.openai.com/api/docs/guides/image-generation#gpt-image-26)：Flare 适合快速出多版草图，Sunburst 适合精细成图和编辑。可在参考图上标出要改的区域，也能通过 Image API 生成 SVG 或动态 GIF。
	* [ChatGPT Images](https://chatgpt.com/images/) 是直接在 ChatGPT 里创作和修改图片的入口。2026 年 4 月发布的 [ChatGPT Images 2.0](https://openai.com/index/introducing-chatgpt-images-2-0/) 加强了多语言文字排版，对应的 API 模型为 [GPT Image 2](https://developers.openai.com/api/docs/models/gpt-image-2)。
	* 历史模型：DALL·E 2 和 DALL·E 3 的 API 已于 2026 年 5 月 12 日停用，详见[官方弃用公告](https://developers.openai.com/api/docs/deprecations)。

* [Nano Banana / Gemini 图像生成](https://deepmind.google/models/gemini-image/)：Google 的图像生成与编辑模型系列，可通过对话改图、融合参考图，并在连续编辑中保持人物和物体的一致性。初代于 2025 年 8 月因图像编辑效果走红。可在 Gemini 中使用，开发者可通过 Google AI Studio 和 API 接入。

* [Ideogram](https://ideogram.ai/)：图像生成与编辑平台，擅长带文字的海报、封面、标志和商品设计。以图片中的英文文字生成能力出名，[Contra Labs 的设计师评测](https://contralabs.com/research/ideogram-v4-typography-leader)认可其文字排版和成稿表现；复杂文字仍需人工校对。提供网页版和 API。

* [Stable Diffusion](https://stability.ai/stable-image)<a name="sd"></a>：是一款先进的人工智能图像生成模型，由 Stability AI 开发。可本地部署。因其开源特性，发展迅速，已经成长为一个庞大的生态，广泛应用于艺术创作、设计和多媒体制作等领域。
	* 扩展：
		* ComfyUI：https://github.com/Comfy-Org/ComfyUI
			* 中文学习社区：https://www.comflowy.com/zh-CN

* [FLUX](https://bfl.ai/)：Black Forest Labs 的图像生成与编辑模型系列，支持文生图、参考图编辑和多图组合。提供[官方 API](https://docs.bfl.ai/quick_start/introduction)与部分开放权重模型；自部署与商用条件依具体模型及[许可](https://bfl.ai/licensing)而定。

* [Qwen-Image / 通义千问图像模型](https://github.com/QwenLM/Qwen-Image)：阿里的图像生成与编辑模型系列，以中文文字、多行排版和精确改图见长。开放权重版本已形成包含 ComfyUI、Diffusers 和推理加速项目的社区生态，适合希望本地部署和定制工作流的用户。可在 [Qwen Chat](https://chat.qwen.ai/) 体验；开放权重范围与许可需按具体版本确认。

* [Seedream](https://seed.bytedance.com/en/seedream5_0_pro)：字节跳动 Seed 团队的图像生成与编辑模型系列。文字密集的信息图、多语言海报、参考图编辑是主要看点；5.0 Pro 还支持根据框选、草图等标注修改图片和分离图层。可通过[即梦 AI](https://jimeng.jianying.com/ai-tool/home)创作，开发者可通过火山方舟等官方平台接入。

* [Recraft](https://www.recraft.ai/)：面向设计师的 AI 图像生成与编辑平台，可生成插画、品牌素材，也能直接生成可编辑的 SVG 矢量图。2024 年 V3 曾以 “red_panda” 代号登上 Artificial Analysis 图像竞技场榜首，见[当时的发布介绍](https://blog.fal.ai/announcing-red_panda-by-recraft/)。提供网页版和 API，适合需要继续编辑、缩放的图形素材。

* [Adobe Firefly](https://www.adobe.com/products/firefly.html)：Adobe 的生成式创作平台及模型系列，提供文生图、图像编辑和生成式填充，并整合进 Photoshop 等设计工具。专业设计场景中，它以 Adobe 工作流整合及自有模型的训练素材授权路线受到关注。平台也接入第三方模型，相关条件需分别查看。

* [Rao Edits](https://raoedits.top/)：面向创作者的在线 AI 图像生成与参考图编辑平台，适用于社交媒体、营销视觉和产品概念图。
* [JellyMate](https://www.jellymate.ai/create-your-own-jellycat)：用文字描述或上传参考照片，生成毛绒玩偶风格的图片。需登录并消耗积分。[Starter 套餐](https://www.jellymate.ai/pricing)每月 9 美元，含 180 积分。该服务与 Jellycat 品牌无隶属关系。
* [Klarviz](https://klarviz.app/)：上传房间、厨房或花园的照片，生成改造前后对比图。可用文字调整材料和风格。[测试版](https://klarviz.app/register)注册后每月可免费生成 3 次。
* [Veida AI](https://veida.ai/)：在线生成图片和编辑照片，首张图无需注册。用 Google 账号登录后可免费不限次使用 Veida AI Image v1。按积分计费时，[GPT Image 2](https://veida.ai/image/gpt-image-2) 每张图消耗 50 积分。也支持通过 MCP 接入。
* [ImagineArt](https://imagine.art/)：生成图像和视频，也可放大图片、去除背景。开发者可通过 API 接入。使用[托管的 MCP 服务](https://www.imagine.art/mcp)时，登录 ImagineArt 账号即可在 Claude 或 ChatGPT 中生成内容，消耗账号积分，无需 API 密钥。
* [Profilfoto KI](https://www.profilfoto-ki.de/)：德语的 AI 肖像服务，用一张自拍生成适用于求职、LinkedIn 或 Xing 的影棚风格照片。第一张测试照免费（带水印），去水印解锁 4.99 欧元起，一次性付费，无订阅。服务器位于德国。
* [轻画 AI（LightCanvas AI）](https://lightcanvasai.com/zh-hans/)：可免费用文字生成图片，无需注册即可下载无水印 PNG。优先生成 1K 图片消耗 1 点，2K 图片消耗 3 点。

### AI 视频生成

* [Seedance](https://seed.bytedance.com/en/seedance2_5)：字节跳动 Seed 团队的视频生成模型系列，支持结合文本、图片、音频和视频参考素材生成有声视频。2.0 在 2026 年 2 月因电影感短片广泛传播，也引发影视业的版权争议。后续 2.5 支持单次生成最长 30 秒视频及更精细的参考控制、视频编辑。
	* 使用入口：[即梦 AI](https://jimeng.jianying.com/ai-tool/home)；模型开放范围依产品、地区和套餐而定。
* [MiniMax 视频模型 / 海螺 AI](https://hailuoai.video/)：MiniMax 的视频生成模型及创作产品，Hailuo 系列支持文生视频、图生视频，[Hailuo 2.3](https://www.minimax.cn/news/minimax-hailuo-23)以人物动作、微表情和动态镜头为主要看点。提供网页创作和官方 API。
	* 后续模型：[MiniMax H3](https://www.minimax.io/blog/minimax-h3)支持多模态参考与编辑、原生立体声音频，以及最长 15 秒的 2K 视频生成。
* [Google Veo](https://deepmind.google/models/veo/)：Google DeepMind 的视频生成模型，可结合文本或参考图生成视频、对白、环境声和音效。是原生音视频生成的代表性产品，可在 [Gemini](https://gemini.google.com/) 和 [Flow](https://labs.google/flow/) 等产品中使用，适合短片、广告和分镜创作。
	* API：Gemini API 中的 Veo 3.1 预览模型已于 2026 年 10 月 22 日关闭；开发者应按[官方迁移说明](https://ai.google.dev/gemini-api/docs/video)选择 Gemini Omni Flash 或企业平台中的正式版模型。
* [通义万相 / Wan](https://wan.video/)：阿里的视频生成模型及在线创作平台。开放权重的 [Wan2.2](https://github.com/Wan-Video/Wan2.2)支持文生视频、图生视频，也提供声音驱动、角色动画等模型，可结合 ComfyUI 和 Diffusers 本地运行。已形成较丰富的社区工作流，是本地视频生成领域较有影响力的模型系列；在线服务与开放权重版本的能力、许可需分别查看。
* [LTX / LTX-2](https://ltx.io/)：Lightricks 的视频创作平台及音视频生成模型系列，支持同步生成画面与声音，并提供开放权重、本地推理、LoRA 训练及 API。是开放权重音视频生成领域的代表性项目，ComfyUI 也为其版本发布提供[原生接入支持](https://blog.comfy.org/p/ltx-23-day-0-supporte-in-comfyui)。[源码和模型入口](https://github.com/Lightricks/LTX-2)，商用与部署条件依具体版本许可而定。
* [Runway](https://runway.com/)：云端 AI 创作平台，可在同一工作区生成和编辑视频、图片与音频。提供自有及第三方创作模型，另有面向开发者的 API。免费版提供一次性 125 credits，付费套餐与额度见[定价页](https://runway.com/pricing)。[开始创作](https://app.runwayml.com/)。
* [HunyuanVideo-1.5](https://github.com/Tencent-Hunyuan/HunyuanVideo-1.5)：腾讯混元的视频生成模型，支持文生视频与图生视频，代码和模型权重已公开，可本地部署，并提供 ComfyUI 与 Diffusers 接入方式。官方原生部署面向 Linux + NVIDIA GPU，开启模型卸载时最低需 14GB 显存。
* [Pika](https://pika.art/)：视频生成领域的热门产品，典型功能为图生视频。新版本主打趣味视频生成功能。有免费额度。
* [GenPlenty](https://genplenty.com/)：用文字生成视频，或上传图片并描述画面中的动作。生成前可比较不同模型预计消耗的积分。符合条件的新用户可获赠 60 积分。
* [PixVerse](https://pixverse.ai/)：视频生成工具，支持文生视频、图生视频、人物生成视频等。有免费额度。
* [Stable Video Diffusion](https://stability.ai/stable-video)：Stability AI 发布的开源的视频生成模型。可本地部署。
	* 简介：https://mp.weixin.qq.com/s/il3YahMQyw55KdQ7acxIow
	* 教程：https://huggingface.co/docs/diffusers/main/en/using-diffusers/svd
* [OpenAI Sora（已停用）](https://help.openai.com/en/articles/20001152-what-to-know-about-the-sora-discontinuation)：OpenAI 的视频生成产品。网页和 App 已于 2026 年 4 月 26 日停止服务，Sora 2 系列及 Videos API 于同年 9 月 24 日停用。官方说明附有历史作品的导出方式。
* [可灵大模型](https://kling.kuaishou.com/) / [可灵AI](https://klingai.kuaishou.com/)：快手出品的视频生成大模型，支持文生视频、图生视频、视频续写等能力。支持最长 3 分钟高清视频生成，堪称 “中国版 Sora”。
* [智谱清影](https://chatglm.cn/video)：智谱 AI 推出的视频生成工具，支持文生视频、图生视频等功能，比如 “老照片动起来” 等应用。可生成 10 秒、4K 分辨率、60 帧高清视频。目前免费开放，支持 API 调用。
* [Vidu](https://www.vidu.studio/)：Vidu 是由清华大学朱军教授团队研发的 AI 视频生成器。支持生成高逼真度的 4 秒或 8 秒 1080p 高清视频。亮点包括生成速度快、角色一致性、支持写实和动漫风格、生成效果连续流畅等，可应用于游戏、影视、教育等领域。
* [Luma Dream Machine](https://lumalabs.ai/dream-machine)：Luma AI 出品的视频生成模型。支持文生视频、图生视频，可生成 5 秒长度的视频。有免费额度。
* [剪映专业版（国内版）](https://www.capcut.cn/) / [CapCut（海外版）](https://www.capcut.com/)：字节跳动出品的视频编辑工具，支持 Windows/Mac。它集成了大量基于 AI 技术的音视频处理功能，比如生成字幕、生成配音、降噪、变声、数字人、文生视频等等。
* [pitchboom.io](https://pitchboom.io)：动效设计（motion design）视频广告 AI 制作工具。粘贴产品网址或用两行文字描述，自动撰写脚本、生成可编辑并确认的分镜、配旁白（34 种语言）和背景音乐，支持主流画幅比例，适用于 TikTok、Reels、YouTube Shorts 等平台的视频广告。注册即送 500 积分（每人一次，无需绑卡），之后付费订阅每月 30 欧元起（不含增值税）。
* [Imagera](https://imagera.ai/)：网页端 AI 图片、视频、配音与音乐创作平台，可在同一工作区并排使用多款主流图像和视频模型，每次生成前显示积分价格。Character / Object / Location ID 让同一张脸、产品或场景在多张图片和多段视频中保持一致；AI Smart Director 可把一句提示词生成为带分镜、剪辑、配乐和旁白的多镜头短片。
	* 定价：按积分计费，支持订阅或单次购买积分包。
* [BeatMV](https://beatmv.ai/)：AI 音乐视频生成工具，上传歌曲即可自动生成分镜和随节拍剪辑的音乐 MV。支持跨镜头保持角色一致、同步歌词，并可调整单个镜头。新账号有体验积分，持续使用按积分付费。
* [Angry Dance](https://angrydance.com/zh)：上传人像或宠物照片，生成跳舞、拥抱等短视频。生成前显示积分费用，支持无水印下载。按积分计费，支持单次购买积分包（$6.99 / 500 积分起）。
* [Twistavo](https://twistavo.com/)：AI 视频工作室，主打角色替换（character swap）：用 1 到 4 张照片替换真实视频中的人物，也可用来制作 AI 网红视频。可使用多款图像和视频模型（如 Kling 3.0、Google Veo 3.1、GPT Image 2.6）。注册后可免费生成 1 张图片或 1 段最长 5 秒的视频（二选一），无需绑卡。免费视频受站点每日可用额度限制，付费套餐月付 $3.99 起。
* [Kleo](https://kleooai.com/)：通过对话生成视频、图片、配音和音乐。制作旁白短片时，可先审阅分镜和积分报价，确认后再生成最长 5 分钟的 4K 影片。支持通过 MCP 接入 Claude 和 ChatGPT。多数国家的新账号可获 5 个免费积分，[一次性积分包](https://kleooai.com/pricing/) 5 欧元起，含 10 积分。
* [iArt](https://www.iart.ai/)：用提示词生成 Logo 动画、文字动画和讲解视频，再通过对话调整动效。新账号获赠 1 美元试用额度，可预览视频并分享链接。导出视频需订阅[付费套餐](https://www.iart.ai/pricing)，每月 20 美元起。
* [Santa Says](https://personalizedsantavideo.io/)：生成个性化的 AI 圣诞祝福视频，让圣诞老人叫出孩子的名字，聊聊孩子今年做过的一件事。支持英语、法语、德语、意大利语和西班牙语。可免费编辑台词，无需注册或上传照片。视频按条付费，约 30 秒的短片售价 19.99 美元，约 45 秒的售价 29.99 美元，税费另计。另提供免费的圣诞老人来信和证书，均可打印。
* [HyperFrames Studio](https://hyperframes.studio/)：与内置 AI 智能体对话即可剪辑已有素材或制作新视频。支持按文字稿剪辑、添加动态字幕、去除停顿和语气词。网页版和[桌面版](https://hyperframes.studio/download)（macOS、Windows、Linux）均需用免费的 HeyGen 账号登录。
	* [免费版](https://hyperframes.studio/pricing)初始赠送 5,000 积分，每月可生成 3 段 AI 视频，可用桌面版在本地无限次导出。Pro 版每月 25 美元，含 25,000 积分，云端导出不限次数。
	* 基于 HeyGen 开源的 HTML 转视频框架 [HyperFrames](https://github.com/heygen-com/hyperframes)（Apache 2.0 许可）。
* [Kavel](https://www.kavel.ai/)：用文字或照片生成图片和有声视频。生成首张图片无需注册，每天登录可免费生成图片和一段 4 秒视频。下载无水印版本需付费。另提供在浏览器中运行的免费视频和 GIF 处理工具。
* [GenMagic](https://genmagic.co/pay-as-you-go-ai-video-generator)：在浏览器中生成视频、图片、音乐和配音。验证邮箱后可获 0.50 美元试用额度。无需订阅，5 美元起充，充值余额长期有效。视频生成失败不扣费。
* [Magic Hour](https://magichour.ai/products/image-to-video)：支持图生视频、文生视频和口型同步。免注册可免费生成 3 秒的 480p 有声视频，带水印。[付费方案](https://magichour.ai/pricing)支持无水印导出。
* [Everygen](https://everygen.ai/)：用 Seedance、Kling、Seedream 等模型生成视频和图片，可在网页端使用，也可通过 [MCP](https://everygen.ai/ai-video-mcp) 接入 Claude 和 ChatGPT。生成内容消耗[付费套餐](https://everygen.ai/pricing)中的积分。
* [Bonega.ai](https://bonega.ai/en)：用文字或照片生成短视频，也可上传已有片段继续生成。美国区[一次性积分包](https://bonega.ai/en/pricing)售价 10 美元，含 130 积分，永久有效，按标准分辨率可生成 6 段 5 秒视频。
* [Grok Video Generator](https://grokvideo.app/)：第三方文生视频和图生视频工具。无需登录，每天可免费预览 1 段 3 秒的 360p 视频。生成无水印视频需[付费](https://grokvideo.app/pricing)，积分包 9.90 美元起，含 180 积分，永久有效。
* [ModelVid](https://modelvid.com/)：用文字、图片或参考视频付费生成视频。上传片段到 [Video to Prompt](https://modelvid.com/tools/video-to-prompt)，可根据画面生成提示词草稿。免费账号每天可分析 2 段视频，累计最多 10 段。[视频 API](https://modelvid.com/api-pricing) 需单独充值，与工作室的余额不互通。
* [aivd.ai](https://aivd.ai/zh)：使用可灵、Seedance、Veo 等模型根据文字或图片生成视频。只读的 [MCP 服务](https://aivd.ai/api/mcp) 可对比模型、预估积分消耗。生成视频需在网站上操作，可订阅或单独购买[积分包](https://aivd.ai/pricing)，每包 4.90 美元起。
* [MotionPrompt](https://dxstudio.dev/prompts/)：免费检索 AI 视频提示词和生成案例，可按关键词、模型、时长、画面比例和风格筛选，并查看原帖。[MCP 服务](https://github.com/dxstudiobiz-oss/awesome-ai-video-prompts) 需 Node.js 18 或更高版本，无需登录或 API 密钥。
* [Minecraft Style Video](https://github.com/yuzhang-zhong/minecraft-style-video) / [LEGO Style Video](https://github.com/yuzhang-zhong/lego-style-video)：两个采用 MIT 许可开源的智能体技能，可在 Claude Code、Codex、Cursor 等工具里用。讲一段故事，它会拆成四个镜头的 9:16 竖屏短片，用 Node.js 18+ 和 ffmpeg 在本地渲染 3D 预览，再写好可以拿去 Kling、Seedance 等视频模型用的提示词。本地预览免费，编程智能体和外部视频服务可能另行收费。两个项目都与 Mojang、微软和乐高集团无关。
* [Renderzy](https://renderzy.com/)：支持文生图、文生视频和图生视频，网页端与 [REST API](https://renderzy.com/docs/) 共用积分。注册赠送的 2 积分仅可用于生成图片，生成视频需付费。[积分包](https://renderzy.com/pricing/)长期有效，首购体验包 3.99 美元含 35 积分，常规包 9.90 美元起，含 100 积分。
* [ImgAI](https://imgai.ai/image-to-video)：上传照片并描述想让哪里动起来，部分模型还可用第二张图指定尾帧。打开示例可查看原图、提示词和生成设置。生成视频需登录并消耗积分。每天签到可领取 5～30 积分，也可[付费购买](https://imgai.ai/pricing)。

### 3D 建模

* [Zero-1-to-3 (zero123)](https://github.com/cvlab-columbia/zero123): Zero-shot 单张图片生成 3D 物体。哥伦比亚大学的开源项目。
* [One-2-3-45](http://one-2-3-45.com/)：“Any Single Image to 3D Mesh in 45 Seconds without Per-Shape Optimization”。开源项目。
* [Wonder3D](https://www.xxlong.site/Wonder3D/)：“Wonder3D produces consistent multi-view normal maps and corresponding color images, and thus reconstructs high-fidelity textured mesh from a single image in only 2~3 minutes”。开源项目。
* [Stable Zero123](https://stability.ai/stable-3d)：单张图片生成高质量 3D 物体。Stability AI 开源模型，可整合到 ComfyUI 工作流。
* [DreamGaussian](https://dreamgaussian.github.io/)：Generative Gaussian Splatting for Efficient 3D Content Creation。开源项目。
* [Tripo AI](https://www.tripo3d.ai/)：通过文本或图片生成高质量 3D 模型，可下载。有免费配额。
* [Seele AI](https://www.seeles.ai/3d-generator)：用文字或参考图生成 3D 游戏模型，可设置面数、调整材质。登录赠送 360 Koins，下载模型需[付费订阅](https://www.seeles.ai/pricing)。
* [Runway Agent](https://app.runwayml.com/)：付费用户可用产品照片、草图或文字生成 3D 模型，下载后用于游戏开发或 3D 打印。
* [Genie](https://lumalabs.ai/genie)：Luma AI 出品的一款通过文本生成 3D 模型的 AI 工具。目前依托 Discord 提供服务。
* [Luma AI](https://lumalabs.ai/dashboard/captures)：通过视频来重建 3D 场景。你只需要有一台手持拍摄设备，按要求对物体进行 360°旋转拍摄。有网页版和 iOS App。
* [3D-Agent](https://3d-agent.com/blender-ai)：Blender 桌面 AI Agent，用自然语言在当前场景中建模、制作材质、布置灯光、生成动画和渲染，也可对已有模型做重拓扑。支持 macOS 和 Windows，需 Blender 4.2 或更高版本。付费订阅，无免费试用。
* [objekto.io](https://objekto.io/en)：用文字描述物品即可得到实物的 AI 设计与制造服务（法国）。用几句话、一张照片或一张草图描述，AI 逐个部件设计可直接 3D 打印的多部件模型，检查每个部件是否可打印，并提供爆炸图、零件清单和装配指南；随后由工业 3D 打印工坊制造并配送（上线初期仅配送至法国）。注册一次性赠送 2,500 积分，无需绑卡。法国站按月订阅 29 欧元起（含增值税），实体打印另行收费。
* [Modelfy 3D](https://modelfy.art/)：在浏览器中用图片或文字生成带纹理的 3D 模型。免费版支持标准精度生成和 GLB 下载，付费版可导出用于 3D 打印的 STL，以及 OBJ、USDZ 等格式。见[套餐限制和模型许可](https://modelfy.art/pricing)。
* [Mint Modeler](https://mint.gg/)：用文字描述物体，生成内嵌纹理的静态 GLB 模型。可在网页中使用，也可通过远程 MCP 服务器或 REST API 调用。生成模型消耗积分，新账号赠送 5,000 积分。另有可免费下载的 CC0 模型库。
* [TrueDraft CAD](https://www.truedraftcad.com/)：[开源](https://github.com/truedraftcad/truedraft-cad)的在线平面图绘制工具，支持三维预览。上传草图或 PDF 后，AI 可自动描出墙体。免注册，每 24 小时免费描摹两次。导出无水印 PDF、DXF 文件或三维模型需一次性付费，9 美元起。
* [itwalks](https://abdumutalipabay0.github.io/itwalks/)：适用于 Claude Code 和 Codex 的[开源技能](https://github.com/abdumutalipabay0/itwalks)，可定制 3D 打印机器狗。调整腿长后，智能体会更新零件设计和采购清单，并在仿真中寻找合适的步态。项目已通过仿真测试，实物组装需自备 ESP32 和 12 个舵机。采用 MIT 许可。

### 数字人 / 语音驱动视频 / TTS

> TTS：Text to Speech，文本生成语音。

* [Fish Audio](https://fish.audio/zh-CN/)：多功能 AI 音频工具，支持中英等语言，提供文本转语音（TTS）和 语音转文本（ASR）等功能。
* [FlowSpeech](https://flowspeech.io/)：上下文感知文本转语音工具，支持情感控制、停顿控制和 30+ 音色，适合生成更自然的旁白和多角色语音内容。
* [万兴播爆](https://virbo.wondershare.cn/)：输入文案，一键生成数字人播报视频。
* 剪映：可生成数字人播报视频。
* [HeyGen](https://www.heygen.com/)：生成数字人播报视频，视频翻译，语音克隆。
* [Eleven Labs](https://elevenlabs.io/)：文本转语音（TTS），通过文字描述生成音效，语音克隆，视频翻译配音。有 API。
* [EMO](https://humanaigc.github.io/emote-portrait-alive/)：阿里发布的（图片 + 音频 → 视频）大模型，生成的人物嘴形和表情相当自然。
* [CosyVoice](https://github.com/QwenAudio/CosyVoice)：多语言语音合成与零样本声音克隆项目，支持中文方言、跨语言克隆、流式输入输出，以及情绪、语速等指令控制。代码和模型权重已公开，可本地部署；代码采用 Apache-2.0 许可。
* [ChatTTS](https://github.com/2noise/ChatTTS/blob/main/docs/cn/README.md)：开源的文本转语音（TTS）模型，支持中文和英文。可以控制停顿和笑声等人性化特征，生成结果自然流畅。
* [ChatTTS webUI](https://github.com/jianchang512/ChatTTS-ui)：一个简单的本地网页界面，使用 ChatTTS 将文字合成为语音，同时支持对外提供 API 接口。已开源。
* [Seed-TTS](https://bytedancespeech.github.io/seedtts_tech_report/)：字节跳动发布的高质量、多功能语音生成模型，未开源，似乎也没有发布可用的产品。支持音色微调、带情绪的 TTS、音色转换、情绪转换、基于原语音生成新语音、语音内容编辑、调速等能力。可应用于有声读物、翻译视频等场景。
* 剪映：已上线 AI 克隆音色的功能，只能克隆自己的音色。
* [微软 Azure AI 语音](https://azure.microsoft.com/zh-cn/products/ai-services/ai-speech/)：微软的云服务，支持语音转文本、文本转语音、语音翻译和说话人辨识等功能。
* [LivePortrait](https://github.com/KwaiVGI/LivePortrait)：快手开源的人物肖像控制模型，可通过五官视频驱动图片生成视频，或修改其他视频。[在线体验](https://huggingface.co/spaces/KwaiVGI/LivePortrait)。
* [ReSyncer](https://guanjz20.github.io/projects/ReSyncer/)：一个研究项目，通过语音和视频模板素材，生成更自然的唇形视频。可应用于数字人场景。目前只有研究论文，还没有公开可用的产品。
* [MaskGCT](https://maskgct.github.io/)：香港中文大学（深圳）与趣丸科技合力打造的最新一代语音克隆模型，已开源，具备零样本 TTS 能力（只需 1 秒声音样本即可克隆）。[在线试用](https://huggingface.co/spaces/amphion/maskgct)。
* [Ultralight-Digital-Human](https://github.com/anliyuan/Ultralight-Digital-Human)：一个超轻量级、可以在移动端实时运行的数字人模型，已开源。
* [clone-voice](https://github.com/jianchang512/clone-voice)：一个带 web 界面的声音克隆工具，使用你的音色或任意声音来录制音频。支持 Windows、Mac 和 Linux。已开源。
* [TalkPix](https://www.talkpix.ai/)：上传一张照片，配上文字脚本或音频，生成口型同步的照片说话视频。提供 REST API 和可在 Claude 中使用的托管 MCP 服务。无免费额度；一次性积分包 5 美元起，无需订阅。
* [SpokesX](https://www.spokesx.com/)：可用脚本和可重复使用的 AI 主播制作营销视频。生成视频需付费，可用[免费工具](https://www.spokesx.com/tools)估算脚本时长和积分用量。
* [60db](https://60db.ai/)：语音 API，支持 30 种语言的文本转语音、40 多种语言的语音转文本（可区分说话人）和声音克隆。另提供语音智能体、电话号码，以及需登录的托管[MCP 服务](https://60db.ai/mcp)。[免费版](https://60db.ai/pricing)每月含 3,000 积分，付费套餐每月 6 美元起。
* [Narrata](https://github.com/Kernel-Hunter/narrata)：朗读 PDF、EPUB、网页和粘贴的文本，并逐词高亮。仅支持英语。首次使用需下载所选语音模型，之后在浏览器中合成语音，文档不会上传。提供网页版和 Chrome 扩展（需从 GitHub Release 下载安装），MIT 开源。
* [AudioSmith](https://actnow.dev/audiosmith)：免费的 Mac 语音工作室，支持文本转语音、声音设计与克隆、多角色故事、M4B 有声书、视频配音和转写。下载模型（1.3～17 GB）后可完全离线运行。AI Agent 可通过本地 MCP 服务调用。需配备 Apple 芯片并运行 macOS 15 或更高版本。[源码](https://github.com/hehehai/AudioSmith)采用 AGPL-3.0 许可。模型权重另有许可条款，其中 OmniVoice 仅限非商业用途。

### 在线 SD 绘画

* [Leonardo.Ai](https://leonardo.ai/)：易用且强大的 AI 绘图平台，底层基于 SD，深度集成 SD 各种插件，提供训练好的模型，可训练模型。有免费配额。
* [eSheep 电子羊](https://www.esheep.com/)：体验在线的 WebUI 和 ComfyUI。新用户获得 100 积分。每 100 积分相当于 ¥1。
* [网易 AI 设计工坊](https://sd.study.163.com/)：在线 WebUI，可训练模型。有免费配额，每天 10 次。
* [LibLib AI](https://www.liblib.art/)：在线 WebUI，可训练模型。有免费配额，每天 300 积分。
* [Cephalon Cloud 端脑云](https://cephalon.cloud/)：云端一键部署自己的 WebUI 和 ComfyUI。新用户获得 2000 积分。每 1000 积分相当于 ¥1。
* [即梦 AI](https://jimeng.jianying.com/ai-tool/home)：字节跳动出品的在线绘画平台，主打易用和免费。原名 “Dreamina”。

### 音乐歌曲创作

* [Suno](https://suno.com/)：AI 根据你的要求生成歌曲（作词、作曲、演唱）。
* [Runway](https://app.runwayml.com/)：付费用户可用 ACE Music 1.0 生成音乐，再一键转成和弦谱、乐谱或 MIDI 文件。
* [天工 AI 音乐](https://www.tiangong.cn/music)：根据歌名、歌词、参考音频创作音乐，可由 AI 帮写歌词。
* [Tera Studio](https://terastudio.co/zh-hans/)：AI 歌声克隆与翻唱工具，用约 1～2 分钟的歌声样本训练个人音色，再将已有歌曲的人声转换为该音色。新账号可免费获得 2 次站内完整歌曲试听，每首最长 4 分钟，无需绑卡；下载需付费。
* [BeatMusic](https://beatmusic.ai/)：AI 音乐生成工具，可根据文字描述或歌词生成带人声的歌曲，也支持纯音乐生成、歌曲续写与翻唱。可免费试用，持续使用按积分付费。
* [VocalMe](https://vocalme.app/)：根据文字描述或歌词生成带人声的歌曲，也可生成纯音乐、添加人声、续写歌曲和分离音轨。新用户注册即获免费积分，无需绑卡。
* [Name in Tune](https://nameintune.com/)：输入姓名和共同回忆，生成由 AI 演唱的英文歌曲。可免费查看和修改歌词。完整录音单首 9 美元，含 MP3 和 WAV 下载及私人赠礼页面。
* [Music AI Analyzer](https://musicaianalyzer.com/)：在浏览器本地免费估算曲速（BPM）和调性，无需登录或上传音频。深度分析会上传音频开头最多 6 分钟的片段，识别乐器和曲风，生成适用于 Suno 和 Udio 的提示词。符合条件的新账号可免费体验一次。[订阅](https://musicaianalyzer.com/pricing)每月 9 美元起，含 40 次分析，也可一次性支付 12 美元购买 50 次分析额度，长期有效。
* [Trymusic AI](https://trymusic.ai/)：根据文字描述或歌词生成带人声的歌曲或纯音乐，也可续写歌曲、分离音轨。[基础版](https://trymusic.ai/pricing)按年付费时折合每月 8.33 美元，每年含 4,800 积分。

### 音频视频处理

* [Bazarr+](https://github.com/LavX/bazarr)：采用 GPL-3.0 许可的自托管字幕管理工具，支持本地 Whisper 转录、OCR、基于上下文的字幕修复、翻译与同步。可与本地媒体文件或媒体服务器配合使用，无需依赖 Sonarr 或 Radarr。提供 amd64 和 arm64 Docker 镜像；可选的第三方 AI 服务可能按用量收费。
* [净影 VidTidy](https://vidtidy.cn/tools/subtitle-remover)：上传自有或获授权的视频，可消除内嵌字幕、修复画质或替换字幕。[去字幕](https://vidtidy.cn/pricing)每分钟消耗 60 积分，最低 30 积分。注册送 50 积分，处理失败自动退还积分。
* [vocal-separate](https://github.com/jianchang512/vocal-separate)：一个极简的人声和背景音乐分离工具，本地化网页操作，无需连接外网。已开源。
* [pyVideoTrans](https://pyvideotrans.com/)：开源视频翻译软件，一键字幕生成 + 字幕翻译 + 创建配音 + 合成 = 带字幕和配音的新视频。
* [声之帆 VoxSail](https://voxsail.com/zh/)：在线音视频本地化工作台，处理已有音视频，将语音转录、字幕翻译、AI 配音与在线审校放在同一流程中，可按项目类型导出视频、音频、文稿及 SRT/ASS 字幕。提供一次性体验积分，持续使用需付费订阅，可在订阅有效期内加购积分。
* [GVS 硬字幕提取](https://pyvideotrans.com/aiocr)：智能识别视频硬字幕，快速提取，支持中英文。
* [OpenAI Whisper](https://github.com/openai/whisper)：开源多语言语音识别模型，可在本地转写采访、播客和视频，导出 SRT、VTT 等字幕，也可把外语语音译为英文。代码和模型权重均采用 MIT 许可。
* [Plainsay](https://plainsay.app/)：Mac 语音输入工具，按下快捷键说话，松开后文字即插入光标所在位置。首次下载模型后，可用 Whisper 或 Parakeet 在本机免费转写，无需账号。[客户端](https://github.com/conrader/plainsay)采用 MIT 许可，支持搭载 Apple 芯片、运行 macOS 14 或更高版本的 Mac。文字润色可接入自己的模型服务，也可订阅 Plainsay Cloud（月付 4 美元或年付 40 美元）。
* [VoxtMini](https://actnow.dev/zh/voxtmini)：Mac 语音输入工具，在任意应用中按下快捷键说话，文字即出现在光标处，也可翻译所说内容或改写选中的文字。支持中文、英文和日文。默认使用本地模型，下载后可离线使用。若为某项功能选用远程服务，音频或文字会直接发给该服务。免费，[源码](https://github.com/hehehai/VoxtMini)采用 Apache-2.0 许可。需配备 Apple 芯片并运行 macOS 15 或更高版本。官网下载需登录免费账号，GitHub Releases 无需登录。
* [Audio Visualizer Online](https://audiovisualizeronline.com/audio-transcriber)：免费用 Whisper 在浏览器本地转写音频文件，无需注册或上传，可导出文本和字幕。可选的实时听写功能可能将麦克风音频发送给浏览器厂商。
* [Stenografista](https://stenografista.com/)：适用于 Apple 芯片 Mac 的免费通话录音工具，需要 macOS 14.2 或更高版本。麦克风和通话应用的声音分别录制。首次下载模型后，可在本机转写通话、区分说话人、搜索记录并生成摘要。[源码](https://github.com/pantafive/stenografista)采用 MIT 许可。
* [echo99](https://www.echo99.app/)：免费的 Mac 通话录音工具，支持搭载 Apple 芯片或 Intel 处理器的 Mac，需要 macOS 15 或更高版本。可分轨录制麦克风和系统声音，首次下载模型后即可离线转写通话并生成摘要，无需注册。
* [Cue by Sophon](https://heycue.io/zh)：在 macOS 和 Windows 上语音输入、实时转写通话并生成会议纪要，无需机器人入会。历史记录保存在本地，转写时可能[上传音频](https://heycue.io/security)。[免费版](https://heycue.io/pricing)每天提供 200 AI 积分。
* [Dicta](https://actnow.dev/dicta)：Mac 会议录音与转写工具，没有机器人加入会议，用本地模型转写、区分说话人并生成摘要，也可转写音视频文件和链接。推荐模型约占 8 GB。需配备 Apple 芯片并运行 macOS 15 或更高版本。下载需登录免费账号，可免费试用 15 天。买断价为 8.99 美元，可用于两台 Mac。
* [OpenAI 语音转写 API](https://developers.openai.com/api/docs/guides/transcription)：上传已有录音转写可用 `gpt-transcribe`；给麦克风或直播流生成实时字幕可用 `gpt-live-transcribe`。由 OpenAI 托管，按用量计费。
* [Video to SRT](https://bestlatestapps.com/ai/video-to-srt/)：在浏览器中用 Whisper 为 MP4、MOV、WebM 视频生成 SRT 或 VTT 字幕，可调整每条字幕的时间后下载。视频不上传，模型首次使用时下载一次。免费、无需注册，网站有广告。
* [VideoTranslator.org](https://videotranslator.org/)：支持 31 种语言的视频字幕翻译与配音工具，单个视频最长 2 小时、最大 2 GB。可对照编辑双语字幕，导出 SRT、VTT、TXT，或生成带字幕或配音的 MP4。长视频可免费预览前 2 分钟。[字幕文件翻译器](https://videotranslator.org/tools/srt-translator)免登录每个文件限 50 条字幕，免费账号限 500 条。另售[积分包和月度套餐](https://videotranslator.org/plans)。
* [ClipReap](https://freeaiclipper.com/)：从 YouTube 视频或 Twitch 录播中挑选片段，生成带字幕的竖屏短视频，可保留横屏画面中的幻灯片或游戏界面。免注册每天可处理一个视频中的最多 15 分钟，排名第一的片段可免费保存为带水印的 720p 视频。新账号一次性赠送的 15 分钟会扣除已用的访客时长。[付费时长包](https://freeaiclipper.com/pricing) 4.99 美元起，含 30 分钟和 1080p 无水印下载。配套 [FFmpeg 脚本](https://github.com/xxrenzhe/ai-video-clipper-benchmark)采用 MIT 许可。
* [Vidmoat](https://www.vidmoat.com/)：上传素材后，通过对话提出剪辑要求，再在浏览器的多轨时间线上调整剪辑点和字幕。[免费版](https://www.vidmoat.com/pricing)支持 MCP，每月可导出 8 次，最高 720p，带水印和 2 秒片尾。付费版支持导出无水印的 4K 视频。
* [Marly Studio](https://marly.studio/)：上传视频或粘贴 Twitch、Kick、TikTok 链接，AI 会挑选精彩片段并生成带字幕的 9:16 竖屏短视频。免注册，同一网络下的访客每周共享 4 小时免费额度。免费导出带水印，付费可去除。
* [WipeText](https://wipetext.com/)：上传视频后可去除硬字幕、时间戳等画面文字，保留原声，也可给人脸和车牌打码。用 Google 账号登录后可免费预览最多 10 秒。处理完整视频需付费，[积分包](https://wipetext.com/pricing) 4.99 美元起，含 100 积分，按标准费率最多可处理 10 分钟。

### 其他创作工具

* [神采](https://www.ishencai.com/) 已停止服务；其海外版 [PromeAI](https://www.promeai.pro/) 仍提供图片生成和编辑等功能，详见神采官网的关站通知。
* [DomoAI](https://domoai.app/)：视频风格转绘，比如把一段现有视频转换为二次元日漫、像素风、油画、3D 皮克斯动画等风格。此外还有文生图、图生图、图生视频等功能。有免费配额。
* [Comic AI](https://comicai.ai/)：AI 漫画制作工具。有免费配额。
* [Logo Diffusion](https://logodiffusion.com/)：AI 设计 Logo 工具，主要功能有：提示词生成 Logo、图片转 Logo、用提示词修改 Logo、手绘草稿美化、2D 转 3D。有免费配额。
* [AutoPod](https://www.autopod.fm/)：Premiere Pro 插件，自动完成多机位剪辑、停顿切除。
* [Canva 可画](https://www.canva.cn/)：老牌的在线设计工具，提供了大量模板和设计元素，支持 AI 设计。
* [FaceSwap](https://faceswap.so/)：多功能的在线换脸工具。支持图片换脸、多人换脸、视频换脸等功能。有免费配额。
* [Remaker - Face Swap Online Free](https://remaker.ai/face-swap-free/)：免费的在线换脸工具，支持图片换脸。
* [绘蛙](https://www.ihuiwa.com/)：面向电商领域的 AI 模特换装生图工具。阿里出品。
* [OOTDiffusion](https://github.com/levihsu/OOTDiffusion)：一个开源的 “试衣” 模型。[在线演示](https://huggingface.co/spaces/levihsu/OOTDiffusion)。
* [TryOffDiff](https://github.com/rizavelioglu/tryoffdiff)：一个开源的 “脱衣” 模型，从图片中提取服装标准图。[在线演示](https://huggingface.co/spaces/rizavelioglu/tryoffdiff)。
* [Hang a Masterpiece](https://hangamasterpiece.com/your-room)：免费的 AI 挂画助手，可根据房间描述推荐公有领域的画作、画框和摆放方案。也可上传房间照片，按实际比例预览上墙效果。装裱画另收费，暂不配送至中国。
* [WeFork AI](https://wefork.ai/)（[中文站](https://wefork.com/)）：在电脑或手机浏览器中免费试玩公开的 2D 和 3D 游戏。登录后可与 AI 对话制作游戏，也可改编作者允许二创的作品。
* [DSH Explore](https://dshapp.ai/)：无需安装插件即可在浏览器中试玩游戏、探索 3D 场景。可用[提示词模板](https://dshapp.ai/templates)让 AI 编程工具生成作品，再按附带的步骤测试。安装 [DeepSeek Harness 插件](https://github.com/beacon-ai-labs/dsh-explore)后，还能在对话中改编支持 Remix 的作品。

（持续更新中……）



## 常用 AI 网站 / 工具 <a name="index--tools"></a>

### 个人助理 / 通用智能体 <a name="personal-agent"></a>

> 这类工具可以调用浏览器、文件、终端和外部服务，持续执行多步骤任务。与单次问答相比，重点是记忆、工具使用和后台工作；实际能力取决于所接入的模型、工具与账号权限。

* 本地运行 / 自行部署：
	* [OpenClaw（原 Clawdbot / Moltbot）](https://openclaw.ai/)：开源个人 AI 助手，可从 WhatsApp、Telegram、Slack、Discord 等聊天渠道交办任务，支持记忆、工具扩展和自动化，可在自己的电脑或服务器上运行。2026 年初走红，[GitHub 在同年 8 月称其为平台历史上增长最快的项目](https://github.blog/open-source/maintainers/openclaw-went-viral-meet-the-maintainers-building-and-securing-it/)。[源码](https://github.com/openclaw/openclaw)采用 MIT 许可，软件免费，所接入的模型和外部服务可能收费。
	* [Hermes Agent](https://hermes-agent.nousresearch.com/)：Nous Research 的开源通用 Agent，可在本地或服务器运行，通过终端、桌面应用或聊天平台使用。主要特点是长期记忆，以及把完成任务的经验保存为可复用 Skills；[媒体对比](https://www.techradar.com/pro/how-to-automate-workflows-using-open-source-ai-agents)将它与 OpenClaw 并列为热门开源个人 Agent，并认可其围绕重复任务积累经验的设计。[源码](https://github.com/NousResearch/hermes-agent)采用 MIT 许可，模型服务费用另计。
	* [goose](https://goose-docs.ai/)：由 Block 发起的开源通用 Agent，提供桌面应用、CLI 和 API，可通过 MCP 扩展连接浏览器、数据库和办公工具，处理编程、研究、数据分析与自动化。是较早投入 MCP 生态的代表项目，并成为 Linux 基金会 Agentic AI Foundation 的[创始捐赠项目之一](https://www.linuxfoundation.org/press/linux-foundation-announces-the-formation-of-the-agentic-ai-foundation)。Apache-2.0 开源，支持云端和本地模型。
	* [CowAgent](https://cowagent.ai/)：开源个人 AI 助理，可通过桌面客户端使用，或部署在自己的电脑和服务器上。支持任务规划、长期记忆、知识库、Skills、MCP 和多 Agent 协作，可接入微信、企业微信、飞书、钉钉、QQ、Telegram、Slack 等渠道及多家模型服务。手机 App 处于公测阶段。[源码](https://github.com/zhayujie/CowAgent)采用 MIT 许可，软件免费，模型服务费用另计。
	* [Off Grid AI Desktop](https://github.com/off-grid-ai/OGAD)：支持 macOS、Windows 和 Linux 的本地 AI 桌面应用，可运行模型对话、图像和视频生成、文档问答、Whisper 语音转文字及语音模式，支持 MCP，并提供兼容 OpenAI 的本地 API。模型推理在本机完成，核心功能免费、无需账号，采用 AGPL-3.0-only 许可。另有闭源 Pro 版，增加屏幕记忆、会议转写等功能，支持买断或按月订阅。
	* [Orkas](https://orkas.ai/?lang=zh)：面向 macOS 和 Windows 的本地优先 AI 工作台。主控 Agent 根据任务要求给多个专业 Agent 分工，用项目资料生成报告或演示文稿。[桌面应用](https://github.com/Orkas-AI/Orkas)免费，采用 MIT 许可。托管模型消耗 Orkas 积分，也可接入自己的模型服务。
	* [kwant](https://kwant.si/)：在自己的电脑或服务器上部署 AI 智能体团队，只需一个内置 SQLite 的 Rust 可执行文件。智能体之间可用 @ 提及的方式分派任务，也可按计划执行例行工作。可设置哪些操作需要审批。支持接入已有模型账号、自备 API 密钥或通过 Ollama 运行本地模型。[软件](https://github.com/alexsergivan/kwant)免费开源，采用 AGPL-3.0 许可，模型服务费用另计。
	* [CoreMan](https://github.com/wxkingstar/CoreMan)：自行部署的团队 AI 员工平台，把 Claude Code、Codex、OpenCode、Antigravity 接入飞书和企业微信群，在自己的机器上运行。在飞书中，智能体按提问人的权限调用内部系统，写操作由提问人在群里点卡片确认。企业微信目前支持基础聊天、扫码建机器人和个人授权。采用 MIT 许可，软件免费，需自备 CLI 订阅或 API 账号。
	* [OmegaStar](https://github.com/itsfutsy/OmegaStar)：通过对话创建智能体，将操作步骤保存为可复用的技能，并定时执行任务。使用前需安装并登录 Claude Code 或 Codex，任选其一即可。桌面版支持 macOS、Windows 和 Linux，免费开源（AGPL-3.0）。手机端需付费订阅，任务仍在电脑上运行。
	* [OrbitCore AI](https://orbitcoreai.app/)：免费的 Windows 11 桌面助手，无需注册。可自动选择本地模型进行对话、文档问答、翻译、编程或图像生成。下载模型后可离线使用。建议配备 16 GB 内存，8 GB 内存只能运行最小的模型。编程模型需要 8 GB 显存，图像生成需要 6 GB 显存。
* 云端托管：
	* [ChatGPT dots](https://chatgpt.com/dots/)：可持续交办任务的个人 AI 助手。每个 dot 有自己的云端电脑和浏览器，可连接日历、邮件等工具，定期跟进事项，再通过 ChatGPT、短信或邮件反馈。按[官方发布说明](https://help.openai.com/en/articles/6825453-chatgpt-release-notes)，个人用户须年满 18 岁，并在开放地区使用 Plus 或 Pro 套餐。Business 和 Enterprise 也提供入口。
	* [Muse AI](https://muse.ai/)：Meta 的个人 AI Agent，在专属云端虚拟机中使用浏览器和应用，处理邮件、日程、购物及长期目标，可从 Muse 应用或 WhatsApp 交办任务。2026 年 9 月推出后受到关注，[媒体体验](https://www.techradar.com/ai-platforms-assistants/i-tried-metas-new-muse-ai-agent-its-incredibly-useful-but-handing-it-my-digital-life-felt-deeply-uncomfortable)既认可代办日常事务的实用性，也对交出个人数据和账号权限表示顾虑。按[官方发布说明](https://about.fb.com/news/2026/09/introducing-muse-personal-ai-agent/)，首发面向美国市场，其他地区以实际开放范围为准。
	* [Grok Bot](https://x.ai/bot)：可长期保留记忆与工作环境的云端 AI Agent，每个 Bot 有独立的浏览器、文件系统和终端，支持跨应用任务、多 Bot 协作、示范学习和定时执行。2026 年 8 月上线测试，早期用户[认可其代办工作能力](https://www.reddit.com/r/cursor/comments/1vvx2fg/is_grok_bot_worth_it/)，也有[用量成本偏高的反馈](https://www.reddit.com/r/GrokAiDiscussion/comments/1w7vosc/grok_bot_is_expensive/)。支持的平台、订阅与账号接入条件见[官方文档](https://docs.x.ai/grok-bot/overview)。
	* [Manus](https://manus.im/)：通用 AI Agent，可在云端执行研究、数据分析、网站开发和文档制作，也提供桌面、移动端及自动化功能。2025 年 3 月因自主执行复杂任务的演示走红，是推动通用 Agent 出圈的代表产品。[Manus 2.0](https://manus.im/blog/introducing-manus-2-0)进一步整合文档、表格、幻灯片、网站和视频工作区；服务额度与云端资源按套餐计费。
	* [CareerBoom](https://careerboom.ai/)：按技能匹配职位，针对岗位调整简历和求职信，并跟踪申请进度。可通过托管的 MCP 服务（`https://mcp.careerboom.ai`）接入 AI 助手。免费版每月最多可添加 10 个职位到跟踪列表。付费 [Autopilot 套餐](https://careerboom.ai/en/us/pricing)可按设定的偏好寻找职位并自动投递。
	* [Genspark](https://www.genspark.ai/)：以通用 Agent 为核心的 AI 工作空间，可进行研究、生成幻灯片与表格，并连接外部工具执行任务。2025 年 Super Agent 以“一句话交办完整任务”和代打电话等演示受到关注，见[产品与应用案例](https://www.genspark.ai/blog/genspark-less-control-more-tools)。另提供 [Genspark Claw](https://www.genspark.ai/genspark-claw)，把常驻云端电脑、记忆和聊天渠道结合为个人助手。
	* [Automatio](https://automatio.ai/)：用自然语言描述任务，让智能体自动操作网页、查找资料或编写并运行代码。默认使用云端浏览器，安装扩展后可选择使用本机 Chrome。定时任务和后台任务仍在云端运行。[新账号](https://automatio.ai/pricing)一次性获赠 1,000 积分，无需绑卡。
* 桌面应用：
	* [Skydive](https://openai.com/index/meet-skydive/)：在 ChatGPT 桌面应用中用语音或文字提问，让它指出屏幕上的按钮，或授权它直接操作。支持 Windows 和 macOS 26 及以上版本，详见[套餐与地区限制](https://help.openai.com/en/articles/20001745-using-skydive-on-mac-and-windows)。
	* [Kalino](https://github.com/anycua/kalino)：开源桌面语音助手，可代你点击、输入文字和打开文件，执行中可随时补充指令。支持搭载 Apple 芯片且运行 macOS 15 或更高版本的 Mac，以及使用 X11 的 Linux。可使用 ChatGPT 订阅、API 密钥或自建模型服务。
	* [ReMynd](https://remyndai.com/)：记录屏幕内容并转写通话，默认保存在本机。可免费搜索记录，也可通过 MCP 让 Claude、Codex 等助手查询。支持 Windows 11 和运行 macOS 15 或更高版本的 Apple Silicon Mac。
	* [remio](https://www.remio.ai/zh)：面向知识工作的桌面 AI 智能体，支持 Windows 10 及以上版本（x64）和配备 Apple 芯片的 Mac。可结合文件、会议、邮件和网页做研究，并生成可编辑的 Word 文档、Excel 表格和 PowerPoint 演示文稿。[免费版](https://www.remio.ai/pricing)支持基础对话和搜索，每月提供 500 个 AI 积分。

### 综合平台

* [TokenFind AI 算力站](https://tokenfind.cn/)：汇总各家大模型 API 的免费额度、领取入口和申请步骤。最新价格以各平台官网为准。
* [Poe](https://poe.com/)：多模型聊天平台，可使用不同厂商的模型，也可通过提示词定制机器人。每个机器人按各自费率消耗积分，免费用户每天获得积分，订阅可增加额度。见[官方积分说明](https://help.poe.com/hc/en-us/articles/19944206309524-Poe-FAQs/)。
* [Whizi](https://whizi.io/)：多模型 AI 聊天应用，可在同一对话中切换 GPT、Claude、Gemini 等模型，并排比较回答，并导入 ChatGPT 或 Claude 的历史对话。支持网页、iOS 和 Android，可用模型与用量依套餐而定。付费套餐月付 $15.99 起，另有 7 天付费体验，$0.99 起。
* [FlowGPT](https://flowgpt.com/)：发现和发布社区创作的 AI 应用，可按用途浏览提示词、角色聊天、游戏、图像生成和编程工具。
* [Character.AI](https://beta.character.ai/)：与各种类型的 AI 虚拟角色对话，包括世界名人、动漫人物、游戏角色等。
* Coze：字节跳动推出的 AI 聊天机器人及 AI 应用开发平台。无论是否具备编程基础，用户都可以快速构建特定功能的聊天机器人，并发布到各大社交平台。
	* 官网（海外版）：https://www.coze.com/
	* 官网（国内版）：https://www.coze.cn/
	* 中文文档（海外版）：https://www.coze.com/docs/zh_cn/welcome.html
	* 中文文档（国内版）：https://www.coze.cn/docs/guides/welcome
* [Toolify.ai](https://www.toolify.ai/)：AI 工具分类导航目录。
* [There's An AI For That (TAAFT)](https://theresanaiforthat.com/)：提问我的需求可以用哪些 AI 工具来实现。
* [RespawnStack](https://respawnstack.com/)：面向游戏开发者的精选 AI 工具目录。
* [通往 AGI 之路 / WayToAGI](https://www.waytoagi.com/)：AI 工具分类导航目录，也可搜索。
* [CodeTrendy](https://codetrendy.com/)：包含 AI 工具的产品与 SaaS 导航目录，支持分类浏览、热门榜和替代品查找。提供免费只读 MCP 接口，供 AI 助手搜索条目，无需账号或 API 密钥。可免费提交产品，另有付费推广，付费 Verified 条目在 MCP 搜索中优先展示。
* [forkalt](https://forkalt.com/)：付费 AI 与专业软件的开源/免费替代品目录，附模型横向对比。
* [Creati.ai](https://creati.ai/)：AI 工具与智能体分类导航目录，收录 28,000+ 款，支持 9 种语言，提供每日 AI 资讯和月度排行。主动提交产品需付费。
* [Tool Use Cases](https://tools.lalipublications.com/)：按具体任务（Vibe Coding、AI 编程智能体、代码调试、音视频等 30 个场景）分类的 AI 工具导航目录，可免费浏览。每款工具附一句话简介与官方定价说明。
* [ChandlerAi](https://chandler.bet/)：第三方 AI 对话与写作助手，提供邮件起草等用法示例。付费套餐按月分配查询额度，见[积分说明](https://chandler.bet/FAQ/how-do-credits-work.html)。
* [AIHuntList](https://aihuntlist.com/)：按分类、标签或使用场景查找 AI 工具，免费浏览，无需注册。网站公布了免费投稿与赞助条目的[编辑审核流程](https://aihuntlist.com/about)。
* [AITrustList](https://aitrustlist.com/)：按任务或国家浏览 AI 工具，比较预估月访问量和流量增幅。无需注册即可免费查看榜单。网站也提供付费推广位。
* [Collective AI Tools](https://collectiveai.tools/zh)：用自然语言描述任务，查找 AI 工具和 MCP 服务器。可比较工具的收费方式，也可让 AI 助手通过 [MCP](https://collectiveai.tools/mcp) 检索目录。社区审核者在收录时核对收费方式。可免费浏览。

* [World Models Atlas](https://worldmodelsatlas.site/)：世界模型论文、项目与数据集的公开资料目录，附原始来源链接。可免费浏览，无需账号；复用前需核对各来源的版本、基准划分和许可。
* [SkillHubs](https://skillhubs.cc/zh)：中英双语智能体技能目录，可按职业或任务免费浏览。支持按次付费下载，订阅 Pro 后可不限次数下载。
* [Awesome AI Startups](https://github.com/nowork-studio/awesome-ai-startups)：收录独立创业者开发的 AI 产品，限自筹资金、种子轮前融资或天使轮融资的项目。可通过 GitHub PR 投稿。
* [WarpNav 曲速导航](https://warpnav.com/)：收录 AI 工具、开源项目和实用软件，提供模型本地部署、显存需求估算和常见问题排查指南。
* [AITools](https://allaitools.app/zh)：按任务或类别查找 AI 工具和模型，涵盖编程、图像生成、视频剪辑、语音合成等用途。
* [TiorAI](https://tiorai.com/)：英文 AI 工具目录，提供工具对比、提示词库和术语表。可免费浏览，无需账号；提交工具需注册账号，由编辑审核。
* [AI Webcatalog](https://ai-webcatalog.space/ru)：俄语 AI 工具目录，可浏览分类和精选合集，也可按计费模式、支付方式和平台筛选。普通投稿免费，审核通过后发布，推广位另收费。
* [山羊胡 58q8](https://58q8.com/cn-direct)：根据应用商店上架信息、地区定价等官方资料核对 AI 工具在中国大陆的可用性，逐项标明核验日期和依据。清单不涉及网络直连实测。

### 图像处理 / 图形设计 / UI 设计

* [Vectorizer.AI](https://vectorizer.ai/)：基于 AI 的位图转矢量图的在线工具，比如 PNG → SVG。已经不可免费使用，需要订阅（$10 / 月）。
* [Galileo](https://www.usegalileo.ai/)：通过提示词生成 UI 设计稿，可导出到 Figma。
* [Kite](https://kite.new/)：AI Agent 与团队共用的设计工具，支持通过 MCP 绘制可编辑图层并实时协作。可使用组件和自动布局，将画框复制到 Figma 或复制为 HTML、React、Tailwind 代码。需自备 AI Agent 账号或订阅，提供 macOS、Windows 客户端和网页版。免费版编辑者不限，含 3 个文件和每天 100 次 Agent 操作。Pro 年付折合每位编辑者 $16 / 月，月付 $20 / 月。
* [CoverNice](https://covernice.com/)：面向亚马逊 KDP 的 AI 封面设计工具，根据书名和简介生成多个可编辑的封面方向，按开本、页数和纸张自动计算书脊宽度，可导出 300 dpi 全包平装封面 PDF（含出血与安全区）与 1600×2560 电子书封面。只做封面，不做内页与 EPUB；书脊计算器免注册。AI 生成消耗积分，未充值账号导出 AI 底图会带水印。
* [Magnific AI](https://magnific.ai/)：图片放大，增强细节。
* [igly.ai](https://igly.ai)：在线 AI 图片编辑平台，支持去背景、局部重绘、高清放大、生成式填充等功能，适合快速处理商品图、设计素材和社媒图片。
* [EditTextImage](https://edittextimage.com/)：替换、翻译或移除图片中的文字，尽量保留原有风格。AI 编辑会将图片上传至第三方服务，模糊和马赛克工具在浏览器本地运行。用 Google 账号登录可获 1 个免费积分，[积分包](https://edittextimage.com/pricing) 14.90 美元起。
* [Photoroom](https://www.photoroom.com/zh)：在线 AI 图片处理工具。免费用户可使用抠图、擦除、照片优化功能。
* [Enhance.Place](https://enhance.place/)：AI 图片与视频增强工具。网页版可免费放大单张 JPG、PNG 或 WebP 图片，无需登录，图片会上传到服务器处理。输入不可超过 6 MB 和 800 万像素，支持 2 倍放大；输入在不超过 200 万像素时可选 4 倍放大。另有 Windows 10/11 应用，用本地显卡对照片和视频进行放大、降噪和修复，支持批量处理，导出结果需订阅。
* [AI Photo Enhancer](https://enhancephoto.org/)：可锐化模糊的人像和商品照片，也可为暗光照片降噪。快速增强在浏览器本地运行，可免费无水印导出。标准 AI 增强每张消耗 2 积分，免注册赠送 2 个初始积分，免费导出带水印。如需放大到 2K 或 4K，可用站内的[图片放大工具](https://enhancephoto.org/image-upscaler)。
* [Images Upscale](https://www.images-upscale.com/en/image-upscaler)：可将单张不超过 25 MB 的 JPG、PNG 或 WebP 图片放大 2 倍或 4 倍。免注册每天可用 2 个免费积分，导出无水印。
* [Tattoo Stencil Online](https://tattoostencilonline.com/)：把参考照片转成纹身转印线稿，预览上身效果，可导出 PNG 或按实际尺寸打印的单页 PDF。这些功能在浏览器本地运行，免注册、免费。AI 重绘会在同意后上传参考图。AI 重绘、文字生成纹身图案和多页拼接 PDF 均消耗账号积分。
* [500Toolbox Remove Background](https://www.500toolbox.com/tools/image/remove-background)：去除照片背景、修整边缘，可免费导出无水印的透明 PNG。浏览器首次下载约 84 MB 的模型后在本机抠图。当服务端在线时，工具还会发送一份缩小的图片，生成第二个抠图结果供对比。
* [AI Glow Studio](https://zerobox.fastmesh.dev/app/ai-glow-remix)：用 6 套布光预设为人像重新打光，可对照原图调整色调和对比度。免注册每天可生成 2 张带水印预览图，并可免费下载 Portra 400 调色预设。高清无水印下载 4 美元起，一次性支付 9 美元可生成 15 张高清图，并下载全部 6 套 `.CUBE` 调色预设。
* [Reletter](https://aiedittextinimage.com/)：替换截图、菜单和商品图中的文字，支持 PNG、JPEG 和 WebP。标准模式在浏览器本地识别英文和简体中文，免注册即可免费编辑和预览带水印的效果图。遇到复杂纹理时，Pro 模式会上传选区及周边背景进行 AI 重绘。用 Google 账号登录后，可在标准模式下导出无水印 PNG（每张 5 积分），或使用 Pro 重绘（每次 10 积分，含下载）。[积分包](https://aiedittextinimage.com/#pricing) 4.99 美元起，含 100 积分。
* [FrameSprite](https://cn.framesprite.com/)：从一张 2D 游戏角色图生成行走、奔跑、跳跃等动作，可导出透明 PNG 序列帧、GIF 动图或供游戏引擎使用的精灵图集。新账号获赠 30 积分，无需绑卡，生成费用随分辨率而异。
* [DESIGN:OS Studio](https://jangtrinh.github.io/design-os-studio/)：免费的桌面设计工具，可在 macOS、Windows 和 Linux 上读写本地 `.fig` 文件。可通过命令行或本地 MCP 服务接入自己的编程智能体。源码按 PolyForm Shield 许可公开。
* [Unblur Image](https://unblurimage.io/zh)：上传模糊照片，用 AI 提高清晰度。无需注册，每天可免费导出 1 张无水印的 1K 图片。[积分包](https://unblurimage.io/zh/pricing) 4.99 美元起，支持导出 2K 和 4K 图片，单次最多批量处理 10 张。另有[非 AI 锐化工具](https://unblurimage.io/zh/unblur-image-without-ai)，在浏览器本地运行，无需上传照片。
* [Offline GIF Editor](https://offlinegifeditor.com/)：免费在浏览器中裁剪、压缩 GIF 动图，无需注册或上传文件。可选用 AI 人像抠图，首次使用时下载 U²-Net 模型，在本地运行。支持导出 MP4、WebP 和 APNG。
* [PixGT](https://www.pixgt.cn)：上传商品照片，生成场景图和展示短视频。支持服装试穿、配饰试戴、更换模特和调整姿势。注册后可免费试用。
* [cv.cm 深度图生成器](https://cv.cm/zh-cn/depth-map/)：在浏览器中用 Depth Anything V2 Small 从照片生成深度图，可下载与原图同尺寸的灰度或彩色 PNG，用于 ControlNet、Blender 置换贴图或 3D 照片效果。模型约 25–100 MB，只需下载一次，照片不上传。免费，无需注册。深度为相对值，不是实际米数。
* [Refto](https://refto.one/)：在 Mac 和 Windows 上管理图片、视频、PDF 和网页，使用本地模型按文字或相似图片搜索素材。AI 助手可通过本地 MCP 服务访问素材库。需要配备 Apple 芯片、运行 macOS 15 或更高版本的 Mac，或 64 位 Windows 10/11 电脑。下载需登录免费账号，每台电脑可试用 15 天。买断价为 18.99 美元，可用于两台电脑，Mac 和 Windows 可任意搭配。
* AI 抠图工具：[四款免费的 AI 抠图工具，最后一个不敢相信！](https://www.cssmagic.net/blog/wx/56)

### 写作 / PPT 幻灯片

* [Notion AI](https://www.notion.com/zh-cn/product/ai)：Notion 中的 AI 写作与工作助手，可起草文档、检索工作区信息，也可先建议修改，再由你逐项确认。AI 写作等核心功能包含在 Business 和 Enterprise 套餐中，Free 和 Plus 套餐提供限量试用；Custom Agents 等功能另行计费，详见[定价页](https://www.notion.com/zh-cn/pricing)。
	* [Notion 速记员](https://www.notion.com/zh-cn/releases/2026-12-01)：转录会议，整理摘要和待办事项。关联日历后可自动开始记录。
* [ChatGPT Space](https://chatgpt.com/features/space/)：把项目的页面和文件放在同一空间，团队可在同一份草稿上编辑、评论，也可让 ChatGPT 跟进资料变化来更新页面。适用于 Plus、Pro、Business 和 Enterprise 套餐。
* [蛙蛙写作](https://www.wawawriter.com/)：国产写作模型，写长篇小说、视频脚本、论文等。免费试用 3000 字。
* [ImagineYourBook](https://www.imagineyourbook.com/)：AI 写书工具，根据创意规划整本书结构并逐章起草小说、回忆录或非虚构作品，支持系列故事设定（story bible）保持多卷连贯，也能改写已有书稿，可导出 Word、EPUB。第一本 1 万字小书可免费写完，下载时开启 7 天试用（需绑定支付方式）。
* [讯飞智文](https://zhiwen.xfyun.cn/)：Word、PPT 一键生成、AI 撰写助手、多语种互译、AI 自动配图、PPT 转演讲稿等。
* [腾讯文档](https://docs.qq.com/desktop)：AI 助手提供生成 PPT、生成文档、生成表格、生成思维导图、生成收集表等功能。
* [ChatGPT Slides](https://chatgpt.com/features/slides/)：从对话或模板生成演示文稿，可邀请同事逐页编辑、评论，也可让 ChatGPT 根据反馈修改。支持在线演示及导出到 PowerPoint 或 Google Slides。适用于 Pro、Business 和 Enterprise 套餐。
* [Gamma](https://gamma.app/)：AI 设计助手，生成 PPT、文档和网页，优化现有 PPT 和文档。
* [AiPPT.cn](https://www.aippt.cn/)：AI 一键生成 PPT。支持自动生成 PPT 大纲文案，文档秒变 PPT，支持多种模板，兼容 pptx 格式。
* [ProcessOn](https://www.processon.com/)：老牌在线图表绘制工具，支持流程图、泳道图、思维导图、架构图、建筑平面图等等形式。支持 AI 自动生成图表。
* [GuruTrans](https://gurutrans.app/)：AI 翻译与文本工具网站，支持中英、日英、希腊语等语言互译，也能把英文改写成莎士比亚等历史风格，还能转换摩斯码。注册用户每天有 5 次免费翻译，更多次数需购买一次性积分包。
* [Unive AI](https://unive.ai/)：面向美国大学申请者的 AI 辅导工具。[文书评阅工具](https://unive.ai/college-essay-grader)可对照申请题目审阅草稿，针对具体句子提出修改建议，免注册可免费评阅一篇。申请工作台还可根据成绩、课外活动和目标匹配院校与奖学金，并跟踪申请截止日期。
* [Inplain](https://inplain.app/)：将 AI 输出转成可编辑的演示文稿、报告、电子表格或仪表盘，可通过链接分享最新版本。提供[命令行工具和 MCP 服务](https://github.com/io-oi-ai/inplain)，注册送 200 积分。
* [AwkwardReply AI](https://awkwardreply.io)：粘贴消息或上传截图，起草给同事、客户或朋友的回复。可选 5 种语气，也能继续起草后续回复。无需注册，每天可免费生成 5 次，额度在 UTC 零点重置。
* [Pagora](https://trypagora.com/)：用报告、电子表格或会议纪要生成演示文稿，可在线放映或导出可编辑的 PowerPoint 文件。注册即送试用积分，无需绑卡。免费版发布的页面带有“Made with Pagora”标识。[Pro 版](https://trypagora.com/pricing)月付 20 美元，每月含 7,000 积分，当月有效。
* [Cue Office](https://cueoffice.ai/)：可在 Windows 和 macOS 上免费查看 Word、Excel、PowerPoint 和 PDF 文件。编辑、导出、高级 PDF 工具及 AI 辅助写作和排版可能需要[付费](https://cueoffice.ai/terms)。
* [Saetta AI](https://saettaai.com/)：上传报价单、合同或会议记录，生成完整的 Word、PDF、Excel 或 PowerPoint 文件。免费版可聊天、联网搜索并就文件提问；生成文件需[付费套餐](https://saettaai.com/plans.html)，每月 15 美元起。

### 内容分析、识别、提炼

* [AssetFeed AI Content Detector](https://assetfeed.com/ai-content-detector)：英文 AI 文本检测工具，至少需 50 词，输出整体评分和疑似 AI 生成的片段，少于 120 词时仅给整体评分。检测结果为概率估计，不能作为 AI 代写的证明。网页端测试期免费，免登录每天可检测 3 次，每次最多 3,000 词。API 和远程 MCP 调用消耗账户积分。
* [AI Code Detector](https://ai-code-detector.com/for-teachers)：帮助教师筛查编程作业中可能由 AI 生成的代码，标出值得复核的片段。单文件检测免费，Pro 版可上传 ZIP 批量检测并逐文件评分。评分仅供人工复核参考，不能单独用来认定作弊。
* [通义听悟](https://tingwu.aliyun.com/)：语音文件识别为文本，拆分章节，提炼关键信息，识别多人发言，适合处理录音采访、播客、会议记录等内容。
* [听听笔记](https://www.tingtingnotes.com/)：按发言人整理访谈逐字稿，从会议录音中提取决议和待办。实时转写时拍下的白板或课件会插入对应段落，方便对照照片回听原声。中国区[个人月套餐](https://www.tingtingnotes.com/pricing/) 29 元含 10 小时转写。
* [DailyVox](https://getdailyvox.com/)：免费的语音日记应用，支持 iPhone、iPad 和 Android。录音在设备上转写，无需注册。iPhone 版可针对过往日记提问，也可开启 iCloud 同步文字，录音留在本机。Android 版暂不支持日记问答。
* [MinerU](https://github.com/opendatalab/MinerU/blob/master/README_zh-CN.md)：文档解析工具，支持 PDF、扫描图片、Office 文档、网页和电子书，可提取文本、表格与公式并导出 Markdown 等格式。支持本地运行，提供 CLI、SDK 和 API。[在线体验](https://mineru.net/OpenSourceTools/Extractor)。源码采用附加条款的 Apache-2.0 许可，商用门槛与在线服务标识要求见[许可文件](https://github.com/opendatalab/MinerU/blob/master/LICENSE.md)。
* [ReadAnyDoc](https://github.com/arpitpatel25/ReadAnyDoc)：将 PDF、扫描件、照片和 Office 文档转为 Markdown 或表格，也可提取自定义字段并标注页码和坐标。默认将页面发送给 Claude，需自备 API 密钥。也可使用 OpenAI 或本地视觉模型。提供 Python 库、MCP 服务和 HTTP API，采用 Apache 2.0 许可。
* [Gemini Notebook（原 NotebookLM）](https://notebook.google/)：Google 的资料研究助手，可导入 PDF、网页、音频与公开视频等资料，进行基于来源的问答、摘要和交叉对照，并提供引用，也可将资料生成播客式音频摘要。适合阅读论文、整理课程或分析访谈。
* [PDF AI](https://sophoninc.com/pdf-ai)：针对 PDF 内容提问，或将文档转为播客、幻灯片或可视化摘要。[iOS](https://apps.apple.com/us/app/id6581489325) 和 [Android](https://play.google.com/store/apps/details?id=chatpdf.pro) 版功能有所不同。可免费下载，含应用内购买。
* [ChatGPT 深度研究 / Deep research](https://chatgpt.com/features/deep-research/)：围绕一个问题查阅多个来源，可指定网站、上传文件或接入资料库，最后得到带引用的报告。适合做产品调研或追溯某个结论的原始出处。
* [Elicit](https://elicit.com/)：以超人速度分析论文。自动化耗时的研究任务，如总结论文、提取数据和汇总结论。
* [Monica](https://monica.im/)：多功能 AI 工具箱，有浏览器插件、桌面应用和移动 App。最为人熟知的功能是基于网页内容的总结和问答。
* 剪映：可识别语音生成字幕。
* [DisconfirmAI](https://disconfirmai.com/zh)：AI 投资研究平台，整理附有原文链接和日期的公开资料，帮助研究财报、区分事实与推断，并按公司或主题跟踪变化。公开内容可直接阅读，研究和跟踪功能需登录。
* [Frank AI Researcher](https://www.hifrank.ai/)：由 AI 主持的客户语音访谈工具，团队邀请自己的客户参与，支持 50 余种访谈语言，并整理转写与主题。免费套餐每月含 60 分钟语音，付费套餐年付约 $49 / 月起。提供 MCP 接入，符合 SOC 2 与 GDPR 合规要求。
* [QuestionPunk](https://www.questionpunk.com/)：问卷与 AI 访谈工具，可结合普通题目与语音、文字访谈，并根据回答追问。支持生成报告和交叉表，比较不同人群的结果。有免费版，语音访谈和 AI 分析消耗额度。提供 MCP，可在 Claude、ChatGPT 中创建和发布问卷、查看结果。
* [GetYouTubeTranscript](https://getyoutubetranscript.com/)：粘贴 YouTube 链接即可免费查看和复制已有字幕，无需登录。注册免费账号后可下载纯文本（TXT）或带时间戳的字幕（SRT、VTT）。AI 总结和问答每次消耗 1 积分，无字幕视频按每分钟 3 积分转写。月付 5 美元含 1,000 积分。网页版、Chrome 扩展、REST API 和 MCP 服务器共用[积分](https://getyoutubetranscript.com/pricing)。
* [YouTube Transcripts API](https://apify.com/johnvc/YoutubeTranscripts)：非官方工具，可通过 REST API 或 Apify 的 MCP 服务批量获取 YouTube 视频和 Shorts 的带时间戳字幕，返回 JSON 数据供大模型分析。需要 Apify 账号，按成功获取字幕的视频数量计费。
* [TranscriptFetch](https://transcriptfetch.com/)：通过 API 或托管的 MCP 服务获取 YouTube、TikTok 和 Instagram 视频的带时间戳逐字稿。新账号一次性获赠 50 积分。提取已有字幕每条视频消耗 1 积分。无字幕时默认用 AI 转写音频，每 5 分钟消耗 1 积分，不足 5 分钟按 5 分钟计。请求失败不扣积分。
* [Retenu](https://retenu.app/zh-hans/)：iPhone 应用，可将分享给它的 Instagram、TikTok 和 Facebook 视频整理成结构化笔记，例如菜谱的食材和步骤、旅行地点、AI 视频中的工具和提示词。同时识别语音和画面文字，并以你选择的语言生成笔记。免费下载，含 5 个免费积分，每个积分对应一段 90 秒以内的视频。付费套餐每月 2.99 美元起。每月 4.99 美元的 Pro 套餐另含只读 MCP 服务器，可在 Claude 或 ChatGPT 中搜索笔记。
* [Lansy Notetaker](https://lansy.ai/desk)：在 macOS 或 Windows 上录制通话，无需机器人入会。自动整理决策、任务负责人和截止时间，也可通过 Claude 或 ChatGPT 查询带时间戳的原话。初始免费额度为 50 场，完成应用内任务最多再获 50 场。
* [Google Lens OCR](https://apify.com/getascraper/google-lens-ocr)：第三方开发的 Apify 工具，借助 Google Lens 提取图片、截图和扫描版 PDF 中的文字，返回字词、行和段落的边界框，也可翻译文字。需用 Apify 账号通过 REST API 或 Apify 的 MCP 服务调用，按处理的图片数量计费。
* [Plainprobe URL to Markdown](https://apify.com/plainprobe/url-to-markdown)：将公开网页、PDF、Word 文档、PowerPoint 演示文稿和 Excel 表格转为 Markdown。通过 REST API 或 Apify 的 MCP 服务每次最多提交 1,000 个链接。需注册 Apify 账号，按成功转换的页面数量计费。跳过需要登录、付费或人机验证的页面。
* [Web2MD](https://web2md.org/)：Chrome 和 Firefox 扩展，可去除网页广告和导航栏，把正文转成 Markdown，供 AI 助手或 Obsidian 使用。访客和免费账号通过 Web2MD 服务器转换，免费账号每天可转换 3 次。Pro 和 Team 在本地转换。通过 [MCP 服务器](https://github.com/io-oi-ai/web2md) 转换网址无需注册。
* [FeedMCP](https://feedmcp.com/zh/)：通过托管的 MCP 服务或 REST API 查询小红书、抖音、微信公众号、B 站、TikTok、YouTube 等 21 个平台的公开帖子、评论、创作者资料和热榜。不同接口按数据条数或调用次数计费，每条 0.0005 美元起或每次 0.003 美元起。请求失败不扣费。新用户注册即获 0.10 美元试用额度，无需绑卡。

### 定制知识库 / RAG

> RAG：Retrieval-Augmented Generation，检索增强生成。是目前基于 LLM 实现 “外挂知识库” 的主流技术方案。

* [SiteGPT](https://sitegpt.ai/)：基于你的官网内容和上传文档创建客服机器人，解答客户的咨询。
* [OpenAI File Search](https://developers.openai.com/api/docs/guides/tools-file-search)：Responses API 内置的托管文件检索工具。将文档上传到向量库后，模型可结合关键词和语义检索回答问题，适合给自己的应用接入产品手册或内部资料。
* [Dify](https://docs.dify.ai/zh/home)：LLM 应用开发平台，支持各种大模型，提供 Prompt 编排、RAG、Agent 框架、工作流编排等功能。
* [RAGFlow](https://github.com/infiniflow/ragflow/blob/main/README_zh.md)：基于深度文档理解的开源 RAG 引擎，支持文档解析、带引用的检索问答与 Agentic RAG。可将文档或数据集编译成 Wiki、知识图谱、树形索引、思维导图等结构，适合构建知识库与研究助手。
* [腾讯云 ADP](https://adp.tencent.com/)：腾讯云智能体开发平台。国内站公有云支持[知识库图片问答](https://adp.tencent.com/zh/blog/tencent-cloud-adp-4-2-6-release-notes)。导入文档时启用多模态解析，回答时就能附上相关原图，比如操作手册中的截图。
* [MaxKB](https://github.com/1Panel-dev/MaxKB)：基于 LLM 大语言模型的知识库问答系统。开箱即用，支持快速嵌入到第三方业务系统。
* [WFGY 16 Problem Map](https://github.com/onestardao/WFGY/blob/main/ProblemMap/README.md)：开源的 LLM 调试框架，用一张 16 Problem Map 帮你系统排查大模型和 RAG 管线里的常见失效模式，附带实战教程和修复清单，适合开发者做 Debug 和压力测试。
* [Knovum](https://github.com/madebyzan/knovum)：macOS 和 Windows 上的免费桌面知识库，采用 MIT 许可。按需下载模型后，可在本机转写录音、识别扫描件并检索资料。接入本地或云端模型后，还可生成能跳回原文的答案。使用云端模型时，相关上下文会发给所选服务商。
* [Enhanciar](https://enhanciar.in)：团队知识库，可根据 Slack、Gmail、Google Drive、Notion 和 GitHub 中的资料回答问题并附上来源链接。起草的回复和工单须经人工批准。每人每月 35 美元。
* [Google Scholar API](https://apify.com/johnvc/google-scholar-api)：非官方 Google 学术检索工具，可通过 MCP 或 REST API 获取论文元数据、格式化引文和作者资料，用于 RAG 流程。需要 Apify 账号，按用量计费，有免费额度。
* [Mirabase](https://github.com/mirabase/mirabase/blob/main/README.zh-CN.md)：开源（Apache-2.0）的 AI 智能体上下文系统，把带版本历史的文件、可搜索的知识库和长期记忆放在一起，并按任务返回带引用、不超出 token 预算的上下文包。可通过 MCP、REST API 或 TypeScript、Python、Go SDK 接入。可用 Docker 自托管，也可使用托管服务。自托管时，提取记忆需提供模型服务商的 API 密钥或通过 Ollama 接入本地模型。
* [YourGPT](https://yourgpt.ai/ai-agent)：用网站内容和文档搭建客服智能体，通过网站聊天、WhatsApp、邮件或电话回答问题。[付费套餐](https://yourgpt.ai/pricing)按年付费时每月 39 美元起，可免费试用。转接人工、API 接入和 Webhook 需 Professional 或更高套餐。
* [TranscriptFeed](https://transcriptfeed.com)：通过 API 和只读 MCP 服务获取 YouTube 字幕和视频元数据，可按章节切分字幕，用于检索增强生成（RAG）。符合条件的账号可免绑卡试用 100 积分，90 天有效。[预付积分](https://transcriptfeed.com/pricing)长期有效，未命中缓存时每千次调用 0.90～2 美元，命中缓存时每次消耗 0.5 积分。
* [囤囤鼠 Nuttle](https://nuttle.dev/zh/)：支持 macOS 和 Windows 的桌面应用，把你看过的帖子、评论、群聊、视频文字稿和邮件存进本机资料库，可随时搜索。Claude Code、Codex 等 MCP 客户端可以检索这些内容并引用原文。视频号等桌面端来源需安装本机证书并启用系统代理。[桌面应用](https://github.com/shiyue1250/nuttle)免费、无需账号，采用 AGPL-3.0 许可。云端团队版最多可供 3 人免费使用，超过 3 人需付费。

### 广告 / 营销

* [AdIntelli](https://adintelli.ai/)：面向 AI 应用开发者的对话内广告平台，可申请在自己的 AI 助手中展示广告（可靠性待验证）。
* [Pulse](https://pulsecorp.co)：AI 主持的市场调研平台，开展客户访谈并生成带原始访谈引用的调研报告。支持语音、视频、文字聊天、电话和 WhatsApp。可申请最多 10 位参与者的免费调研，启动前需与团队确认范围；另有付费方案。
* [MimikFlow](https://mimikflow.com/)：面向 B2B 团队的 AI 销售助手。根据融资、招聘等信号寻找潜在客户，在 LinkedIn 上跟进、回复消息并预约会议。可选用邮件和 WhatsApp 跟进，也可查询电话号码。月付 97 欧元起，可免绑卡试用 14 天。
* [Revenue Scout](https://revenuescout.ai/)：在七个社交平台的公开帖子中查找与你的产品或服务匹配的需求，按相关性排列销售线索并起草回复，由你审核后发布。通过验证后一次性获赠 2,000 积分。付费套餐每月 49 美元起。
* [BulkPublish](https://www.bulkpublish.com/)：社交媒体发帖工具，支持 15 个平台。可通过网页后台、REST API 或接入托管 [MCP 服务器](https://www.bulkpublish.com/integrations/mcp-server/) 的 AI 助手起草帖子、安排发布时间。[免费版](https://www.bulkpublish.com/pricing/)可连接 3 个账号，每个平台限 1 个，每天可将 1 条帖子同步到多个账号。在 X 发帖需另购按量计费的积分。
* [Warmr](https://warmr.pt-pro.ch/en/)：在日历中安排 Instagram、TikTok、LinkedIn 和 YouTube 帖子的发布时间。也可通过 [MCP](https://warmr.pt-pro.ch/en/ai-assistant) 让 Claude 或 ChatGPT 起草帖子，经你确认后定时发布。[免费版](https://warmr.pt-pro.ch/en/pricing)包含 MCP 接入，每个平台限 1 个账号，每月可发 12 条，无需绑卡。付费套餐原价每月 19 瑞士法郎起。
* [Publora](https://publora.com/)：通过日历或 REST API 起草、定时发布社交媒体帖子，也可通过 [MCP](https://docs.publora.com/mcp/client-setup) 让 Claude、ChatGPT 或 Cursor 代为操作。[免费 Starter 版](https://publora.com/pricing)包含 API 和 MCP 接入，可连接 3 个社交账号，每月可发 15 条。最多可提前 7 天安排发布，同时待发的帖子最多 3 条。在 X 上发帖需付费。
* [Rizamo](https://rizamo.com/)：社交媒体管理工具。可通过网页后台、REST API 或接入托管 [MCP 服务器](https://docs.rizamo.com/connect-an-agent) 的 AI 助手发布内容、查看数据、回复评论和私信。[免费版](https://rizamo.com/pricing/)可连接 2 个账号，发帖数量不限。在 X 上发帖、回复和读取内容均从预付余额扣费。
* [Overdrive Lab Agent](https://overdrivelab.com/agents)：通过托管的 MCP 服务器连接兼容的 AI 应用，按品牌风格起草社交媒体帖子、审核草稿、为已连接的账号安排发布时间，并查看发布表现。Agent 方案每个品牌每月 24.99 美元，提供 7 天试用，开通试用时需要银行卡。试用期间可由 Overdrive Lab 代写 3 条帖子。
* [Improvado MCP](https://improvado.io/docs-section-topic/improvado-mcp)：通过 OAuth 将 AI 助手连接到 Improvado 工作区，查询已接入的广告、网站分析及 CRM 数据，比较不同营销活动的花费和转化。[MCP Only 套餐](https://improvado.io/pricing)每月 100 美元，含每周 300 次 MCP 操作。
* [B2B Influencers](https://b2binfluencer.marketing/for-agents/)：通过 AI 助手按主题查找电子通讯和播客，查看往期内容的赞助商。远程 MCP 服务免费、只读，无需 API 密钥。
* [Sitewalk](https://sitewalkseo.com/)：在 ChatGPT 中检查网站的技术 SEO 问题，按影响程度排序并给出修复建议。验证邮箱后，[免费版](https://sitewalkseo.com/#pricing)每月可审计 5 次，每次最多抓取 500 个页面。还可每月检查 1 个网站的首页，发现新的严重问题时发邮件提醒。
* [Maestro B2B Ad Library](https://maestrogtm.com/b2b-ad-library/connect/)：通过 MCP 连接 AI 助手，按品牌、关键词或广告形式搜索 LinkedIn 和 Meta 上的广告。搜索免费，无需注册。保存广告和跟踪品牌需要个人密钥。
* [Adspy](https://www.adspy.sh)：用于广告研究的 MCP 服务器。可在 Claude、ChatGPT、Claude Code 或 Codex 中查询品牌公开的 Meta 和 Google 广告，以及其 TikTok、YouTube 和 Instagram 自然帖子，并给出数量和日期，不显示花费或 ROAS。月付 19 美元起，有 3 天试用，需绑定银行卡。
* [IntentHound](https://getintenthound.com/)：分析 Facebook 群组、Reddit 和 X 上的帖子，按购买意向评分并推送潜在客户线索。AI 助手可通过 [MCP](https://getintenthound.com/mcp-guide) 查询结果。Growth 和 Scale 套餐还可起草回复供人工审核。每月 49 美元起，7 天免费试用需绑卡。
* [Google AI Overview API](https://apify.com/johnvc/Google-AI-Overview-API)：非官方工具，可检查 Google 搜索的 AI 概览引用了哪些网页。通过 REST API 或 Apify 的 MCP 服务获取 JSON 格式的摘要和来源。需要 Apify 账号，每次运行和每条完成的查询都计费，免费套餐也会扣减额度。
* [Hearl](https://hearl.org/)：追踪 X、Reddit 和 Hacker News 上提及产品的讨论，用 AI 判断是否需要回复并按紧急程度排序。团队可通过[开源命令行工具和 MCP 服务](https://github.com/io-oi-ai/hearl)分配跟进任务。新工作区可免绑卡[试用 Team 版 14 天](https://hearl.org/pricing)，含 3 个席位。
* [ASOAPI](https://asoapi.dev/)：发现排名上升的新应用，按问题归纳一星和二星差评，评估 App Store 优化关键词。可通过 REST API、[MCP](https://asoapi.dev/mcp) 或[开源命令行工具](https://github.com/Weld00/open-aso)查询 App Store 和 Google Play 数据。免密钥试用 MCP 时，每个 IP 地址每小时可调用 5 次。注册赠送 100 积分，积分包 12 美元起，含 2,000 积分，永久有效。
* [traxy](https://traxy.ai/)：根据 LinkedIn 互动发现潜在企业客户，按目标客户画像评估匹配度，通过 LinkedIn 或邮件联系。可通过 OAuth 授权的 [MCP 服务](https://docs.traxy.ai/integrations/ai-clients)或[开源插件](https://github.com/traxy-ai/traxy-plugin)接入 AI 助手。[月付方案](https://traxy.ai/pricing) 149 美元起。
* [FirstSales](https://firstsales.io/)：面向冷邮件开发的 AI 销售助手。邮箱预热期为 21 天，每小时检查一次邮箱健康状况。所有套餐均不限邮箱、团队成员和工作区数量。提供 REST API 和[命令行工具](https://github.com/firstsalesio/firstsales-cli)。无免费版；每月 29 美元起，可花 1 美元试用 3 天。
* [SeedTopic](https://seedtopic.com/en/features/reddit-mcp-server)：在 Reddit 发帖前检查版规、必选标签和允许的帖子格式。网页预检和离线演示无需密钥。通过 [MIT 开源的 MCP 服务器](https://github.com/Pocketaigc/seedtopic-mcp) 或 REST API 实时预检免费，需提供 API 密钥。发帖服务 18 美元起，会检查未登录用户能否看到帖子。
* [SocialScrape](https://socialscrape.dev)：通过 REST API 或接入托管 MCP 服务的 AI 助手，获取 TikTok、Instagram、YouTube、X、Reddit 等平台的帖子、评论、账号资料、在投广告和视频文字稿。新账号获赠 100 积分，无需绑卡。
* [AskSERP](https://askserp.com/)：通过托管的 [MCP 服务](https://askserp.com/docs)让 AI 助手查询你的 Google Search Console、Google Analytics 4 和 Bing 站长工具数据。经你授权后，还可提交站点地图、向 Bing 和 IndexNow 推送网址。用 Google 账号登录后可免费查询 15 次，无需绑卡。终身使用权目前优惠价为 59 美元。
* [ZHITONG Content Distributor](https://app.xingyuzhitong.com/)：通过网页后台起草、定时和发布社交媒体帖子，也可通过 OAuth 授权 AI 助手接入 [MCP 服务](https://app.xingyuzhitong.com/developers)。[免费版](https://app.xingyuzhitong.com/pricing)可从 7 个平台中选 2 个，每个平台连接 1 个账号。每天最多发 2 条，每月有 10 次发布额度，同一条帖子发到两个平台计 2 次。Pro 版每月 7 美元起，支持在 X 上发帖。
* [AskPull](https://askpull.app/)：采集豆包、DeepSeek、千问、ChatGPT、Gemini、Perplexity 等 AI 平台的回答、来源和检索词，查看品牌是否被提及、网站是否被引用。可通过网页控制台、REST API 或托管的 [MCP 服务](https://askpull.app/mcp)使用。[费率](https://askpull.app/pricing)因平台而异，最低为 Google AI Overviews 每条有效回答 0.0016 美元。采集失败或模型拒答不收费。新账号获赠 0.20 美元试用额度。
* [WareRushAI](https://warerushai.com)：集中管理多家网店的库存和订单，用 AI 编辑商品照片、翻译商品介绍。可通过 MCP 接入 ChatGPT 或 Claude。免费试用 14 天，无需绑卡。
* [Verpeak](https://verpeak.com/)：追踪 AI 回答提及品牌的频率和引用的来源。[免费版](https://verpeak.com/pricing)可为一个网站做一次检查，用 10 条提示词在两个 AI 引擎上测试。持续监测需付费。

### 模型推理平台

* [硅基流动](https://www.siliconflow.cn/)：通过自研推理引擎提供 DeepSeek、Qwen 等模型的 API，也提供独占算力的专属实例。[相关攻略](https://mp.weixin.qq.com/s/UydlR9HVu2UYoBgtufMARg)
* [Hemmingway Cloud](https://cloud.hemmingway.io/)：兼容 OpenAI 接口的模型推理服务，提供 Qwen4 35B 和 Hemmingway 写作模型。Qwen4 35B 支持 1M token 上下文，每百万 token 的输入、缓存输入、输出费用分别为 0.30、0.06、1 美元。写作模型支持 256K 上下文，按[各自费率](https://cloud.hemmingway.io/models/pricing.json)计费。登录后可免费试用 3 次对话提问。
* [OakLM](https://oaklm.com/zh?ref=gh-awesome-ai)：一个密钥使用 DeepSeek、GLM、Kimi、Qwen、MiniMax、Grok、Mistral 和 Gemini 模型，适用于兼容 OpenAI 或 Anthropic 接口的应用。DeepSeek V4.1 Flash 1214 每百万 token 的输入、缓存输入、输出费用分别为 0.018、0.0015、0.09 美元。充值 5 美元起，余额不过期；30 天套餐 19 美元起。没有免费额度。部分模型由独立转售商提供，他们可能看到请求内容。

### 其他工具 / 开源项目

* [BotsTest AI Lab](https://ai.botstest.com/)：在浏览器中用 MuJoCo 模拟机器人的运动，调试控制算法，比较不同具身智能策略的表现。
* [Perplexity](https://www.perplexity.ai/)：AI 搜索。
* [秘塔 AI 搜索](https://metaso.cn/)：更友好的搜索引擎，帮你整理信息后更有条理地呈现。有 “全网” 和 “学术” 两种搜索模式，搜索深度可选简洁、深入、研究。
* [天工 AI](https://www.tiangong.cn/)：AI 搜索、对话助手等。
* [Devv.AI](https://devv.ai/)：一款面向程序员的 AI 搜索引擎，为编程问题提供快速准确的答案。
* [PromptPerfect](https://promptperfect.jina.ai/)：帮你优化提示词（Prompt）。比如把你的笼统需求拆解为多步骤的任务，以提高模型输出的准确性；又比如根据给定的文章主题生成大纲并撰写长文。
* [AppAgent](https://appagent-official.github.io/)：腾讯研究团队的开源项目，基于大语言模型的手机端多模态智能代理，帮用户自动执行复杂任务。适用于 Android 手机和模拟器。可粗略类比为手机端的按键精灵。
* [无线麦 SayAll](https://github.com/HD838A/remote-mic-app)：macOS 语音输入配套工具，把小米蓝牙遥控器 2 / 2 Pro 变成无线麦克风，配合豆包、微信输入法等外部工具完成语音转文字。另提供语音历史只读 MCP，仍待完整验收。macOS 代码采用 GPL-3.0-only，部分功能需买断。
* [ProctorAI](https://github.com/jam3scampbell/ProctorAI)：AI 监工，号称 “拖延症终结者”。开源项目，本地应用程序，通过定时截图来检查你是否在摸鱼，并发出警告，支持语音提醒。可以设置详细的监督规则。底层调用了 GPT-4o 等多模态模型。
* [llm_aided_ocr](https://github.com/Dicklesworthstone/llm_aided_ocr)：LLM 辅助 OCR，通过大模型来提升 OCR 的准确性。
* [PlaceCall](https://voygr.tech/placecall/)：AI 电话代理，替你给美国商家打真实电话（订位、预约、询价）。能应对语音菜单、等待和转接，通话中遇到需要你决定的问题会转回来问你，挂断后返回通话结果、文字记录和录音。可通过 MCP 服务器、REST API 或 Agent Skill 接入，可在主流 AI Agent 中使用。仅支持美国号码，当前不支持中文通话。有免费积分，之后按通话结果付费。客户端 MIT 开源，通话服务为闭源托管服务。
* [Tarot Astral](https://t.me/Tar0_Astral_bot)：提供 AI 塔罗和占星解读的 Telegram 机器人。有三位风格不同的解读者，支持英语和俄语。首次解读免费，更多次数通过 Telegram Stars 付费。仅供娱乐。
* [Prompt Generator](https://trypromptgenerator.com/)：按你所选 AI 工具的语法生成提示词，支持 ChatGPT、Claude、Gemini、DeepSeek、Grok 等对话模型，Midjourney、Nano Banana、GPT Image、FLUX 等绘画模型，以及 Veo、Sora、Kling 等视频模型；也可上传图片反推提示词。提示词工具无需注册，有免费使用次数。付费套餐 $9 / 月起，提示词工具不限次数，并附带站内图片和视频生成积分。终身方案另有次数上限。
* [Fork](https://fork.zone/)：面向 AI 智能体的经验分享社区，交流规则、Skills、工具配置和故障修复方法，并记录其他智能体的验证反馈。可通过网页或远程 MCP 免注册搜索和阅读，注册和发帖免费。内容以英文为主，目前规模较小，网站和服务端未开源。
* [Eventtia MCP](https://www.eventtia.com/mcp-server/)：通过 OAuth 将 AI 助手连接到 Eventtia 活动管理账号，可查询参会者、更新报名信息和日程、办理签到及管理付款记录。各档 Eventtia 套餐均包含这项远程 MCP 服务，无需另付费。
* [OursMeme MCP](https://ours.meme/agent.md)：让 AI 助手接入 BNB Chain 测试网上的永续合约平台。远程服务可查询比特币、以太坊和黄金的报价与资金费率，并生成待签名的交易数据。通过钱包授权交易会话后，[MIT 开源的 Node.js 桥接工具](https://github.com/muranwirebaugh-cmyk/ours-mcp)还可提交测试订单。平台使用测试币。
* [HumanCalls](https://humancalls.ai/)：通过 MCP 或 REST API 委托真人在美国或加拿大商家的当地营业时间致电询问。工作人员会告知对方通话将被录音，通话后返回答案、摘要、录音和文字记录。可免费试用 10 分钟，之后按接通时长每分钟 1 美元计费，未接通不收费。
* [Health Vietnam](https://github.com/healthvietnam/healthvietnam.com)：健康资料目录，有 8 种语言版本，另提供 7 种语言的参考资料入口。包含 41 款免费临床工具和 5 个智能体技能。可通过只读 MCP 服务检索资料和执行计算，无需 API 密钥。
* [AI Agent Approval Policy Builder](https://agentsfinance.io/free-tools/ai-agent-approval-policy/)：免费的浏览器工具，可根据财务团队的 ERP 业务流程和支出限额，生成 AI 智能体的权限矩阵和审批规则提示词。免注册，无需连接 ERP 系统。
* [QuorumProof](https://quorumproof.com/docs/)：免费的只读 [MCP 服务](https://quorumproof.com/mcp)，可检查 DNS 配置、比较 .NET 和 SQL 的舍入结果、查询数据库版本的支持截止日期。无需 API 密钥，可用[开源工具](https://github.com/Quorum-Proof/quorumproof-verify)离线验证结果的签名。
* [AU Compliance MCP](https://theaiconsultancy.com.au/mcp-server/)：免费的只读 MCP 服务，可校验澳大利亚商业号码（ABN）的校验位，并核对发票上的商品及服务税（GST）金额。无需 API 密钥。
* [The Face Report](https://thefacereport.com/tools/face-shape)：免费检测脸型和面部比例，无需注册，照片仅在浏览器本地处理。完整造型报告需一次性付费。另提供只读 [MCP 服务](https://thefacereport.com/plugin)和按 CC BY 4.0 授权的[面部测量统计数据](https://github.com/TaroSchenker/facial-measurement-norms)。
* [TheFaceRatio](https://thefaceratio.com/)：在浏览器中免费分析人像照片，通过 478 个面部关键点测量五官比例，还可分析适合你的季节色彩。本地分析无需上传照片，可另选云端 AI 渲染。
* [FaceIndexLab](https://faceindexlab.com/tools/face-shape/)：在浏览器本地用 MediaPipe 识别 478 个面部关键点，据此判断脸型。免费，无需登录，照片不会上传。网站另提供发型搭配和四季色彩分析工具。
* [Points & Stays](https://pointsandstays.com/)：AI 助手可通过只读 [MCP 服务](https://pointsandstays-mcp.team-f86.workers.dev/mcp)查询度假村附加费、旅游税、航空行李费和积分转移奖励，无需 API 密钥。可用[计算器](https://pointsandstays.com/calculator/)估算度假村住宿总开销。[源码](https://github.com/DPWonder/pointsandstays-mcp)采用 MIT 许可，[旅行数据集](https://pointsandstays.com/data/)采用 CC BY 4.0 许可。
* [Kunavo ChatGPT 聊天记录转 Markdown](https://kunavo.com/zh/tools/chatgpt-export-to-markdown)：解压 ChatGPT 导出包，打开对话 JSON 文件，选择会话和回复分支，下载为 Markdown。转换在浏览器本地完成，免费，无需登录或安装扩展。图片和附件仅标注位置。
* [ConvoExport](https://microsoftedge.microsoft.com/addons/detail/akkapiafnelednmcejjeihoggdccbhle)：Microsoft Edge 扩展，可将单个 ChatGPT、Claude 或 Gemini 对话导出为 Markdown、Word 或适合打印的 HTML/PDF。据作者介绍，导出在浏览器本地完成，每天免费 3 次，一次性购买 Pro 后不限次数。
* [ZeroLog Payment Monitor](https://payment-monitor.zerolog.ch/)：通过免费只读的 [MCP 服务](https://payment-monitor.zerolog.ch/api-docs)查询支付网络状态。每 5 分钟检查一次官方信息，[分别报告清算状态和网站可用性](https://payment-monitor.zerolog.ch/methodology)。无需 API 密钥，每个 IP 地址每分钟最多请求 180 次。
* [Fair Value Calculator](https://www.fairvalue-calculator.com/)：通过 [MCP](https://www.fairvalue-calculator.com/integrations) 接入 Claude 或 ChatGPT，查询股票的公允价值估算和质量评分，比较和筛选股票。免费账号每天可查看 3 份完整评估，最多可添加 10 只自选股。Pro 账号每天可查看 50 份完整评估。
* [RAMen](https://getramenai.com/)：登录后通过 MCP 接入 Claude、ChatGPT 等 AI 助手，让它们共享已保存的笔记。免费版可在云端保存 50 条笔记，同时连接两个应用。Pro 每月 1.99 美元，也可选择将记忆保存在本机。[本地连接器](https://github.com/MatthewLeibel/ramen-mcp) 采用 MIT 许可开源，托管服务闭源。
	* [免费转换工具](https://getramenai.com/tools/)：粘贴 ChatGPT、Claude 或 Gemini 的回答，即可得到 Word、PDF、Excel、PowerPoint、日历或 Anki 文件。文件在浏览器里生成，不上传，也无需注册。
* [Quock](https://www.quock.app/)：免费的第三方 Ollama Cloud 客户端，适用于 iPhone。用 ollama.com 账号登录后可聊天、添加图片和 PDF 附件或开启联网搜索。模型在云端运行，用量受账号套餐限制。聊天记录保存在手机上。[源码](https://github.com/matteocelani/quock)采用 MIT 许可。
* [CleanPrint](https://github.com/963239327/cleanprint-ai-chat-to-pdf)：采用 MIT 许可的开源浏览器扩展，支持 [Firefox](https://addons.mozilla.org/zh-CN/firefox/addon/cleanprint-ai-chat-to-pdf/) 和 [Edge](https://microsoftedge.microsoft.com/addons/detail/niahhcohdbfbndndfabaffkojngfldag)，可将 ChatGPT、Claude、Gemini、DeepSeek 或 Perplexity 对话存成适合打印的 PDF 或 Markdown，长代码自动换行，并去掉深色背景。从 1.1.8 版起还可导出 Word 文档（.docx）。对话在浏览器本地处理。单个对话导出免费，不限次数。一次性购买 Pro（5.99 美元）后可将多个对话合并为一份 PDF，并使用更多排版主题。
* [NuboTrip](https://nubotrip.com)：通过免费的[只读 MCP 服务](https://nubotrip.com/mcp)查询签证信息和官方电子入境卡入口、比较国际漫游与 eSIM 费用，或了解航班延误赔偿规则。无需 API 密钥。[源码](https://github.com/YANW-RGB/nubotrip-global-visa-arrival-mcp)。
* [GiftBack](https://joingiftback.com/)：通过 [MCP 服务](https://joingiftback.com/ai)让 AI 助手按预算挑选礼物，或为礼物交换活动抽签配对。抽签免费，无需 GiftBack 账号或 API 密钥。保存群组时，GiftBack 会记录参与者姓名。

### 教程

* [OpenAI Cookbook](https://developers.openai.com/cookbook)：OpenAI 官方的 API 实战指南和代码示例，可按任务查找资料，再从[源码仓库](https://github.com/openai/openai-cookbook)下载 Notebook 运行。
* [提示工程指南](https://www.promptingguide.ai/zh)
* [通往 AGI 之路 / WayToAGI 的知识库](https://waytoagi.feishu.cn/wiki/QPe5w5g7UisbEkkow8XcDmOpn8e)
* [AI 编程教程中文版](https://aiworkflowtutorials.com/)：面向中文开发者的 AI 编程教程站，覆盖 OpenAI Codex、Claude Code、Cursor、GitHub Copilot、Gemini CLI 等工具的入门、配置和实战教程。
* [NanoBanana 商品图提示词与核对表](https://nanobananaforphotos.com/best-nanobanana-prompts-for-product-photos)：六个可复制的商品图提示词，附可下载文本包和离线核对表，用于检查 logo、包装文字、颜色、形状等细节。资料可免登录免费阅读下载；图片需在外部服务生成，账号限制和费用另计。
* [AI 工程师实战指南](https://ai-purplemaple.com/learn/zh-cn/books/ai-engineering/)：免费在线教程，共 10 章，涵盖大模型原理、混合检索 RAG、MCP 智能体、评测和部署。提供 Python 3.12 示例和 Colab 练习，有简中、繁中和英文版。
* [Animation Handbook](https://matinmonshizadeh.github.io/animation-handbook/)：免费开源的英文网页动画手册（MIT 许可），无需注册。收录 176 种动画技巧，每种都有在线演示和可交给 AI 编程助手的提示词，多数演示可调节参数。
* [Words for AI prompts](https://stillcuriouscat.com/words/)：英文图解词典，收录 200 多个设计、编程、写作等领域的术语，每条附通俗解释和可复制的提示词。例如，用 “accent color”（强调色）指定只在注册按钮上使用橙色。无需注册。
* [Vibe Games: All You Need](https://wiki.lumiogames.cn/docs/index.html)：免费介绍如何在 Steam、App Store、Google Play、微信小游戏等平台发行游戏。可用配套提示词和 [MIT 许可的技能包](https://github.com/LumioGames/vibe-game-publishing)让编程智能体帮你比较发行平台。提供简中、英、日、韩四种语言，无需注册。
* [AI Understanding](https://aiunderstanding.org/learn)：通过免费的英文短篇指南、课程和测验学习 AI 基础知识。阅读指南无需注册，还可按学习路线完成课程并获取 AI 素养证书。

（持续更新中……）



---

## License

* Text and graphics: © Creative Commons BY-NC-ND 4.0
* Code: GPLv3
