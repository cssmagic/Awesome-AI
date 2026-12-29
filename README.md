English | [中文](README.zh.md)

# Awesome AI

A curated guide to using and building with AI, covering large language models (LLMs), AI coding, image generation, and more.

> ### Contents
>
> * [Large Language Models](#index--llm)
> * [AI Coding](#index--programming)
> * [AI Art, Audio, and Video](#index--art)
> * [AI Websites and Tools](#index--tools)

> 🔍 Press Ctrl+F or ⌘F to find a model, tool, or topic on this page.<br>
> 💡 Bookmark this guide for reference. We update it regularly.



## Large Language Models <a name="index--llm"></a>

### OpenAI GPT / ChatGPT <a name="gpt"></a>

* GPT stands for *generative pre-trained transformer*. OpenAI’s GPT models understand text and images and can write code. Astra, Sol, Terra, and Luna offer different capabilities at different prices.
    * API [quickstart](https://developers.openai.com/api/docs/quickstart) and [pricing](https://developers.openai.com/api/docs/pricing). GPT-6.2 supports tool calling through the Responses API.
    * The OpenAI Agents SDK for [Python](https://github.com/openai/openai-agents-python) and [TypeScript](https://github.com/openai/openai-agents-js) lets you give agents tools, hand off subtasks to other agents, and trace a task from start to finish.
* The open-weight [gpt-oss](https://openai.com/open-models/) family comes in 20B and 120B parameter sizes. You can run and fine-tune either on your own hardware under the Apache 2.0 license.
* ChatGPT <a name="chatgpt"></a>
    * OpenAI launched its AI assistant on November 30, 2022.
    * Use the [web app](https://chatgpt.com/) to write, analyze uploaded files, or generate images through conversation. In the [desktop app](https://learn.chatgpt.com/docs/app), switch to Work mode to let ChatGPT operate a browser, use plugins, or run scheduled tasks.
    * Plans are priced in US dollars. Free has no subscription fee, Go costs $8/month, and Plus costs $20/month. Pro comes in $100, $200, and $500 monthly tiers. Business requires at least two standard seats, at $20 per person per month billed annually or $25 billed monthly. [Compare features and usage limits](https://learn.chatgpt.com/docs/pricing).
    * API usage is metered separately. Eligible Pro and Business subscribers can link an API organization to claim credits. See the [official guide](https://developers.openai.com/api/docs/guides/chatgpt-api-credits) for amounts, expiration dates, and eligibility.

### Claude

* Anthropic’s multimodal AI model families include Haiku, Sonnet, and Opus.
* Website: https://www.anthropic.com/claude
* Claude web app
	* [Open Claude](https://claude.ai/) (requires verification with a phone number from outside mainland China).
	* A free plan is available. Pro costs $20/month.
* Resources
	* [API documentation](https://docs.anthropic.com/en/api/getting-started)
	* [anthropic-cookbook](https://github.com/anthropics/anthropic-cookbook) — examples from Anthropic.
	* [Claude certification practice exams](https://aicertexams.com/) — an independent study site with a free 20-question diagnostic for each track, including CCDV-P. No signup is needed. Each answer choice has an explanation with links to Anthropic documentation. Additional timed mock exam packs are paid.

### Google Gemini <a name="gemini"></a>

* Google’s natively multimodal models. The [official model list](https://ai.google.dev/gemini-api/docs/models) describes what each can do and when to use it.
* Website: https://ai.google.dev/
* Playgrounds
	* Google AI Studio: https://makersuite.google.com/
	* Vertex AI Studio: https://console.cloud.google.com/vertex-ai/generative/multimodal/create/text
* REST API quickstart: https://ai.google.dev/tutorials/rest_quickstart
* Gemini web app (formerly Bard): https://gemini.google.com/app

### DeepSeek <a name="deepseek"></a>

* DeepSeek’s models support reasoning, code generation, and tool calling. The API accepts OpenAI- and Anthropic-compatible formats. The Flash model can also describe images, read text in screenshots, and analyze charts.
* Website: https://www.deepseek.com/
* API documentation: https://api-docs.deepseek.com/zh-cn/
	* Vision guide: https://api-docs.deepseek.com/zh-cn/guides/vision/
	* [Application API](https://api-docs.deepseek.com/zh-cn/news/news261113/) — Flash can search the web, read linked pages, and parse PDF and Office files on the server.
	* Pricing: https://api-docs.deepseek.com/zh-cn/quick_start/pricing/
* Web app: https://chat.deepseek.com/

### Zhipu GLM / ChatGLM (Zhipu Qingyan) <a name="chatglm"></a>

* A family of large language models from Tsinghua University and Zhipu AI. Open-source versions are available for private deployment.
* Website: https://models.aminer.cn/glm-130b/
* API documentation: https://open.bigmodel.cn/dev/api
* Zhipu Qingyan web app: https://chatglm.cn/main/detail
* GLMs web app: https://chatglm.cn/glms

### Moonshot AI / Kimi

* Moonshot AI’s language model is known for handling long inputs of up to 200,000 Chinese characters. An API is available.
* Website: https://www.moonshot.cn/
* API documentation: https://platform.moonshot.cn/
	* Pricing: https://platform.moonshot.cn/pricing
* Kimi assistant (formerly Kimi Chat): https://kimi.moonshot.cn/

### More Models and Resources

* More model families from China
	* [Qwen](https://tongyi.aliyun.com/) — Alibaba Cloud’s model family includes open-source releases.
		* Web app: https://tongyi.aliyun.com/qianwen/
		* The Qwen app includes a Q&A assistant and other AI tools. It can also animate a portrait to make it dance or turn a doodle into a finished image.
		* API documentation: https://help.aliyun.com/zh/dashscope/developer-reference/api-details
	* [Baidu ERNIE / ERNIE Bot](https://wenxin.baidu.com/) — Baidu launched its chatbot on March 16, 2023. The ERNIE model family powers ERNIE Bot.
		* API documentation: https://cloud.baidu.com/doc/WENXINWORKSHOP/s/clntwmv7t
		* ERNIE Bot web app: https://yiyan.baidu.com/
		* PaddlePaddle AI Studio application center: https://aistudio.baidu.com/application/center
	* [01.AI / Yi](https://www.lingyiwanwu.com/) — an open-source multimodal model from China with a context window of up to 300,000 Chinese characters. An API is available.
		* Wanzhi web app: https://www.wanzhi.com/ (summarize long documents or turn them into slide decks).
		* API documentation: https://platform.lingyiwanwu.com/
	* [iFLYTEK Spark](https://xinghuo.xfyun.cn/)
		* SparkDesk web app: https://xinghuo.xfyun.cn/desk
		* API documentation: https://www.xfyun.cn/doc/spark/Web.html
	* [MiniMax](https://api.minimax.chat/)
		* Hailuo AI web app: https://hailuoai.com/
		* API documentation: https://platform.minimax.cn/docs/guides/models-intro
	* [StepFun](https://www.stepfun.com/) says its models deliver industry-leading performance in image understanding, multi-turn instruction following, mathematics, logical reasoning, and writing.
		* Yuewen web app: https://stepchat.cn/chats/new
		* API documentation: https://platform.stepfun.com/docs/zh/welcome
	* [ModelBest / MiniCPM-V](https://github.com/OpenBMB/MiniCPM-V/blob/main/README_zh.md) — a family of on-device multimodal models that produce high-quality text from images and text. Inference runs on phones and tablets. In the team’s [OpenCompass single-image evaluation](https://huggingface.co/openbmb/MiniCPM-V-2_6), the 8B-parameter MiniCPM-V 2.6 outscored GPT-4V.
		* Demo: https://huggingface.co/spaces/openbmb/MiniCPM-V-2_6
	* Open-source Chinese LLMs: https://github.com/HqWu-HITCS/Awesome-Chinese-LLM
* Image understanding APIs
	* [OpenAI vision](https://developers.openai.com/api/docs/guides/images-vision) — send images and questions to a GPT model with vision support to read text in a screenshot or compare two photos.
	* Gemini Pro Vision: https://ai.google.dev/tutorials/rest_quickstart#text-and-image_input
* Conversational AI with natural interactions
	* [Pi](https://pi.ai/) — a personable AI assistant for conversation.
	* [GPT-Live](https://developers.openai.com/api/docs/models/gpt-live-1.1) — a real-time voice model for developers. GPT-Live-1.1 keeps listening while it speaks, so users can interrupt or switch languages mid-conversation.
	* [Hume AI](https://www.hume.ai/) — models that recognize emotion in speech, available through an API. Talk to the voice assistant in the [online demo](https://demo.hume.ai/).
* [Artificial Analysis](https://artificialanalysis.ai/) — leaderboards comparing language models across multiple performance measures.
* [InferenceBench](https://inferencebench.io) — compares LLM inference costs and performance across models, GPUs, and cloud providers, including prices, throughput, context windows, and return on investment (ROI).
* [LLM Cost](https://llmcost.tech/) — enter input and output token counts per request and the number of daily requests to compare per-request and monthly API costs across 100+ models. Free without sign-up. [Pricing data](https://llmcost.tech/prices.json) is available as JSON under CC BY 4.0.
* [Mode VC LLM Inference Cost Calculator](https://modevc.com/tools/llm-inference-calculator) — estimate monthly model spend and cost per user from request volume and input and output tokens. Adjust prompt caching or route some requests to a cheaper model to compare scenarios. The margin estimate deducts only model costs from revenue. Free to use in the browser without an API key or account.
* [ArtificialWatch](https://artificialwatch.com/) — checks major providers’ APIs every 60 seconds for new models and can alert you by email, browser notification, text message, or phone. A free plan is available.
* [Free LLM API Hub](https://freellmapihub.com/) — a searchable directory of model APIs with free tiers or trial credits. Each entry links to the provider’s documentation and shows when it was checked. Download the data as CSV or llms.txt, or read it through the public [JSON API](https://freellmapihub.com/api/). The dataset is MIT-licensed, with LMArena rating data under CC BY 4.0.
* [TokenMost](https://tokenmost.com/en.html) — a directory of free AI API quotas, trial credits, and discounts. Browse by provider to see eligibility, claim instructions, and when an offer was last checked. Offers are marked as verified, pending review, or expired. No sign-up needed.
* [MeetNewAI](https://meetnewai.com/free-tokens#credit-sample) — filter free API offers by region and verification requirements. A worked Groq example shows how to estimate daily calls when both request and token limits apply.
* [API Latency Test](https://apilatencytest.com/) — a free web tool for measuring time to first token (TTFT), output speed, and streaming delays on OpenAI-compatible and Anthropic APIs. No sign-up required. Live tests use your API key and may incur provider charges. The developer recommends a temporary key with a low quota. [MIT-licensed source](https://github.com/renyuanhang415-gif/apilatencytest).
* [AIModels.sh](https://aimodels.sh/) — a directory of text, coding, image, video, audio, and reasoning models. Compare token prices, context windows, open-weight licenses, and release dates.



## AI Coding <a name="index--programming"></a>

> AI coding has evolved from copilots that assist as you write code to *vibe coding*, where you describe what you want in natural language, and *agentic coding*, where an agent carries out development tasks.

### Codex <a name="codex"></a>

* OpenAI’s coding assistant can implement features, fix bugs, run tests, review changes, and explain why it made a change.
* Ways to use Codex
	* [Desktop app](https://learn.chatgpt.com/docs/app) — use Codex in the ChatGPT desktop app on macOS, Windows, or Linux to manage projects and tasks and review files and results in one place.
	* [Codex CLI](https://learn.chatgpt.com/docs/codex/cli) — edit local projects from the terminal. Use `codex exec` in scripts or CI. The [source code](https://github.com/openai/codex) is licensed under Apache 2.0.
	* [IDE extension](https://learn.chatgpt.com/docs/codex/ide) — reference open files or selected code and review changes inline in VS Code and compatible editors. Xcode and JetBrains IDEs also have integrations.
	* [Codex Cloud](https://learn.chatgpt.com/docs/environments/cloud-environments) — each task has its own cloud workspace. Configure the repository, dependencies, and tools in advance. Tasks keep running when your computer is off.
* Codex shares plan limits with ChatGPT Work. Free and Go offer limited desktop access. Plus adds the CLI, IDE extension, and cloud integrations. Pro raises usage limits. An API key lets you pay by usage in environments such as CI. [Compare access by plan](https://learn.chatgpt.com/docs/pricing).
* [DidItReset](https://diditreset.com/) — a free community tracker for global Codex usage resets and banked resets you can redeem later. It uses past events to estimate the chance of either happening in the next 24 or 48 hours. Enter the weekly reset time from `/status` for a personal countdown saved in your browser. No signup is needed.
* [Alook Codex Config Generator](https://alook.ai/tools/codex-config-generator) — a free third-party tool that builds and checks Codex CLI `config.toml` files locally in your browser. Choose a model provider, approval policy, and sandbox mode, or paste an existing configuration to check for common errors.

### Claude Code <a name="claude-code"></a>

* Anthropic’s AI coding service can explore a project, plan and implement changes across files, fix bugs, run tests, and handle Git workflows. One Claude subscription gives access to multiple interfaces, including the CLI, desktop app, IDE extensions, and web app.
* Website: https://claude.com/product/claude-code
* Documentation: https://code.claude.com/docs/en/overview
* [Claude Code changelog](https://lidnight.app/en/intel/claude-code.html) — a third-party viewer for official GitHub release notes. Select your version to see subsequent changes, with breaking changes and new defaults listed first. No sign-in required.
* Ways to use Claude Code
	* [Desktop app](https://code.claude.com/docs/en/desktop) — the Code tab in Claude Desktop lets you run sessions in parallel, review diffs, use a built-in terminal, and preview apps. Available on macOS and Windows, with a Linux beta.
	* CLI — work on local repositories in the terminal, use command-line tools and MCP, and run Claude Code in scripts or automated workflows.
	* Integrations are available for VS Code and JetBrains IDEs. The web app requires no local installation.
* Subscription pricing: https://claude.com/pricing
	* Pro costs $20/month or $200/year and includes both Claude chat and Claude Code.
	* Max 5x costs $100/month and offers five times the Pro usage allowance per session.
	* Max 20x costs $200/month and offers twenty times the Pro usage allowance per session. Both Max plans are billed monthly. [Max plan details](https://support.claude.com/en/articles/11049741-what-is-the-max-plan).
	* Claude Free excludes Claude Code. Teams can choose Team or Enterprise. See the pricing page for seat and usage rules. Prices exclude applicable taxes.

### GitHub Copilot <a name="gitub-copilot"></a>

* GitHub’s coding assistant works in editors such as VS Code and JetBrains IDEs, in the terminal and desktop app, and as a cloud agent on GitHub. It can complete code, answer questions about a codebase, edit multiple files, and review code. Assign a task from an issue and get the changes back in a pull request.
* Website: https://github.com/features/copilot
* Pricing: https://github.com/features/copilot/plans
	* Free includes 2,000 code completions per month with limited features, chat, and agent usage.
	* Pro costs $10/month and includes unlimited completions. Chat, agents, and code review consume GitHub AI Credits. You can pay for usage beyond the included allowance.

### Cursor

* An AI code editor built on VS Code, with code completion, next-action prediction, codebase Q&A, and multi-file edits. Its cloud agents can respond to pull request or Slack events and run on a schedule to follow up on code changes and CI. With [shared follow-ups](https://cursor.com/changelog/multiplayer-slack) enabled, teammates can add context or redirect the same agent from Slack, Microsoft Teams, or a GitHub pull request.
* Website: https://cursor.com/
* Pricing: https://cursor.com/pricing
	* The free plan has usage limits.
	* Plus costs $8/month and includes Grok models only. Premium and higher tiers also offer third-party models billed separately by usage. See the pricing page for each plan’s allowance.

### More Coding Tools

* AI editors and editor extensions
	* [Windsurf](https://codeium.com/windsurf) — Codeium’s VS Code-based editor combines an integrated agent with advanced AI coding assistance. New users get a two-week Pro trial.
	* [Cline (formerly Claude Dev)](https://marketplace.visualstudio.com/items?itemName=saoudrizwan.claude-dev) — a VS Code extension with a coding agent that creates or edits project files through chat. Bring your own LLM API access. [Open source](https://github.com/cline/cline).
	* [Kilo Code](https://kilo.ai/) — an open-source coding tool with VS Code and JetBrains extensions, a CLI, cloud agents, and code review. Switch models mid-task and choose modes for planning, coding, or debugging. Its [repository](https://github.com/Kilo-Org/kilocode) had over 27,000 stars by October 2026, making it one of the more widely followed open-source coding tools. MIT-licensed, with model usage billed separately.
	* [Trae](https://www.trae.ai/) — ByteDance’s AI editor for international users, similar to Cursor and Windsurf. It offers a limited free plan and [paid plans](https://www.trae.ai/pricing). [Downloads](https://www.trae.ai/download) are available for macOS, Windows, and Linux.
	* [CodeGeeX](https://codegeex.cn/) — Zhipu AI’s coding assistant supports over 20 programming languages and integrates with VS Code, JetBrains IDEs, and other development tools. Free for individuals. Enterprises can opt for a private deployment.
	* [TRAE Plugin (formerly MarsCode)](https://www.trae.cn/plugin) — ByteDance’s coding assistant offers completions, predictions, and Q&A in VS Code, JetBrains IDEs, and other editors. Free for individuals.
	* [Tongyi Lingma](https://tongyi.aliyun.com/lingma) — Alibaba Cloud’s extension for VS Code, JetBrains IDEs, and other editors. Free for individuals.
	* [Tencent CodeBuddy](https://cloud.tencent.com/product/acc) — Tencent Cloud’s editor extension. Free for individuals.
	* [Baidu Comate](https://comate.baidu.com/zh) — Baidu’s editor extension. Free for individuals.
	* [CodeFuse](https://codefuse.alipay.com/welcome/download) — Ant Group’s editor extension. Free for individuals.
	* [Codeium](https://codeium.com/) — an extension for VS Code, JetBrains IDEs, and other editors.
		* The individual plan includes code suggestions and chat for free.
	* [Tabnine](https://www.tabnine.com/) — an extension for VS Code, JetBrains IDEs, and other editors.
		* The free basic plan includes basic code completion.
	* [Amazon CodeWhisperer](https://aws.amazon.com/codewhisperer/) — an extension for VS Code, JetBrains IDEs, and other editors.
		* The free individual tier includes code suggestions, reference tracking, and security scans.
* Terminal coding agents
	* [OpenCode](https://opencode.ai/) — an open-source coding agent that explores projects, edits code, and runs commands from a terminal, desktop app, or editor. It works with several model providers and with local models. Its [repository](https://github.com/anomalyco/opencode) had over 220,000 stars by October 2026, making it a popular open-source coding agent. The MIT-licensed software is free. Model providers may charge for usage.
	* [Pi](https://pi.dev/) — Mario Zechner’s minimalist coding agent also comes as an embeddable SDK. Customize workflows with extensions, skills, and prompt templates, and use hosted or local models. Its small, extensible design has attracted developer interest, and OpenClaw uses it as one of its underlying agents. The [source code](https://github.com/earendil-works/pi) is MIT-licensed. Model fees are separate. Inflection’s chatbot of the same name is a separate product.
	* [Aider](https://aider.chat/) — an open-source AI pair programmer for the terminal. It uses a repository map to understand a project, edits across files, and integrates with Git commits, diffs, and undo. An early favorite among terminal coding tools, it has collected extensive [developer feedback](https://github.com/Aider-AI/aider#kind-words-from-users). Apache-2.0-licensed and compatible with hosted or local models. Model fees are separate.
	* [Qwen Code](https://github.com/QwenLM/qwen-code) — an open-source coding agent with a terminal interface, editor extensions, and a desktop app. Connect a model provider or local model for MCP, skills, and code review. Licensed under Apache 2.0. You configure model access, and your provider sets fees and limits.
	* [Antigravity CLI](https://antigravity.google/product/antigravity-cli) — Google Antigravity’s terminal interface supports natural-language coding, multiple agents working together in the background, plugins, MCP, skills, and hooks. Google ended Gemini CLI’s free individual service and its Google AI Pro and Ultra access and [recommends migrating](https://developers.googleblog.com/an-important-update-transitioning-gemini-cli-to-antigravity-cli/) to Antigravity CLI.
	* [Trae Agent](https://github.com/bytedance/trae-agent) — ByteDance’s open-source command-line coding agent supports multiple model providers, file editing, shell execution, and agent trajectory logging. Its modular design suits research and customization. It is a separate project from the Trae editor. MIT-licensed and requires a configured model service.
	* [Imagera Code](https://imagera.ai/code) — a terminal agent that reads and edits code, runs commands and tests, and uses MCP servers as tools. Run it noninteractively with `imagera-code run` in scripts or CI. A single subscription covers hundreds of models, including Claude, GPT, and Gemini. Usage allowances reset every three hours and also have a weekly cap. Install with `npm i -g imagera-code` on macOS, Linux, or Windows.
		* Dedicated subscriptions start at $20/month. Existing Imagera subscribers can also pay with credits.
* Website design and generation
	* [Kitfold](https://kitfold.dev/) — website templates with design guidelines for Claude Code, Cursor, and Codex. Use the [remote MCP server](https://kitfold.dev/docs/mcp) without a key to extract a DESIGN.md file from a public page or explore a starter template. A free account unlocks three complete templates. [Paid templates](https://kitfold.dev/pricing) cost $29 each or $99 for all templates with Pro, both one-time purchases.
	* [ChatGPT Sites](https://chatgpt.com/features/sites/) — create and publish websites or small apps, such as team dashboards and calculators, through chat. Refine the preview, then grant access to selected visitors, share with a workspace, or publish publicly. Custom domains are supported. The public beta is available on eligible paid plans.
	* [Bolt.new](https://bolt.new/) — StackBlitz’s browser-based coding tool generates, edits, runs, and deploys full-stack sites in one workspace. It supports several JavaScript frontend and backend stacks.
	* [Lovable](https://lovable.dev/) — build and modify websites and full-stack apps through chat, edit the interface visually, and add a backend, authentication, and deployment. A popular choice for vibe coding. [Zapier’s hands-on comparison](https://zapier.com/blog/lovable-vs-bolt/) highlights its polished interfaces and accessibility for nontechnical founders.
	* [Replit Agent](https://replit.com/products/agent) — build an app through chat, then run, debug, and deploy it on Replit’s cloud development platform. Like Lovable and Bolt, it is a popular vibe coding tool. A [hands-on comparison](https://zapier.com/blog/lovable-vs-bolt/) found it more flexible in the kinds of apps you can build and the infrastructure you can control, with a steeper learning curve. Agent usage and cloud resources are billed according to plan.
	* [v0.dev](https://v0.dev/) — Vercel’s AI web design and development tool generates pages through chat and publishes them in one click. It focuses on shadcn/ui (React) and Tailwind, with more frontend stacks planned. A free allowance is available.
	* [Wegic](https://wegic.ai/) — design and build websites through conversation, keep refining them in chat, and publish in one click.
	* [OpenUI](https://github.com/wandb/openui) — an open-source tool that generates frontend code from a description. Refine the UI with follow-up prompts and export HTML or components for React, Vue, and other frameworks. Accepts prompts in Chinese. [Online demo](https://openui.fly.dev/).
	* [EveryApp App Builder](https://everyapp.pro/app-builder) — describe a personal web app in natural language. EveryApp hosts it at its own URL, and you can invite others to use it. Creating apps requires Pro.
	* [Ginta](https://ginta.app/) — a site builder for small businesses. Describe your business to generate and publish a site with contact forms, bookings, an online store with Stripe payments, or a blog. Its remote MCP server lets you build and edit from Claude, ChatGPT, or Claude Code. Closed source. Free sites carry a small “Made with Ginta” label. Custom domains require a paid plan starting at €5/month.
	* [Kliv](https://kliv.dev/zh) — build and host web apps or sites from a natural-language description. Includes a database, user accounts, Stripe payments, email delivery, and custom domains. Its AI can write and run automated tests. A Simplified Chinese interface and a free plan are available. Build and resource allowances vary by plan.
	* [Taskade Genesis](https://www.taskade.com/create) — build and edit web apps by chatting with Taskade EVE. Taskade hosts the apps and supports AI agents and automations that connect to over 100 services. The [free plan](https://www.taskade.com/pricing) includes 3 apps. All plans include access to the [hosted MCP server](https://www.taskade.com/docs/mcp).
		* [Bring your own API key](https://www.taskade.com/learn/account/byok) for OpenAI, Anthropic, or Google on Pro and above. Business and above also support DeepSeek, Moonshot AI (Kimi), Z.ai (GLM), and Alibaba Qwen. When you use your key, the provider bills you for model usage. Taskade also charges 10 credits per EVE step or built-in AI automation step.
	* [Krut AI](https://krut.ai/) — describe a web app in English to generate a Next.js app with Google sign-in and PostgreSQL. The free plan lets you publish one app with a Krut badge, even on your own domain. Code export requires a paid plan.
* Other tools
	* [OpenHands (formerly OpenDevin)](https://openhands.dev/) — an open-source software engineering agent platform that reads and writes code, runs commands, and uses a browser. Its Agent Canvas manages coding tasks and automations across local, remote, and cloud environments. Its [repository](https://github.com/OpenHands/OpenHands) had over 90,000 stars by October 2026, making it a prominent open-source software engineering agent project. The MIT-licensed core can be self-hosted. Models and hosting are billed separately.
	* [Augment Code](https://www.augmentcode.com/product) — a coding platform that uses codebase context, with a CLI and the Cosmos cloud agent. Standard costs $20/month and includes $20 in monthly usage shared across the team. [Plans and usage rules](https://www.augmentcode.com/pricing).
	* [CopyCoder](https://copycoder.ai/) — turns web designs and wireframes into prompts for coding tools such as Cursor, Windsurf, Bolt.new, and v0.dev.
	* [Devin](https://www.cognition-labs.com/introducing-devin) — Cognition Labs’ AI software engineer can learn and carry out development tasks autonomously. The service is open to users. [Plans and usage limits](https://devin.ai/pricing).
	* [Gru.ai](https://gru.ai/) — an online coding agent that generates Python or TypeScript code for a given task.
	* [OrcaReplay](https://github.com/Continuum-AI-Corp/OrcaReplay) — an open-source debugger for AI coding agents. It records an entire session at the process and socket level, putting model requests, shell exit codes, file changes per turn, and MCP calls on one timeline. Replay a session byte for byte offline, or branch from a checkpoint with a different model to compare decisions. Works with Claude Code, Cursor, Codex, OpenCode, and others. Free to run locally.
	* [CurlShot](https://curlshot.com/) — a screenshot API and MCP server that lets coding agents such as Claude Code and Cursor see web pages. One HTTP request renders a URL, HTML, or Markdown in headless Chromium as PNG, JPEG, WebP, PDF, or a scrolling recording (MP4, WebM, or GIF). Includes an OpenAPI 3.1 specification, llms.txt, and an n8n community node. A free allowance is available. Paid subscriptions are based on screenshot volume.
	* [Frink](https://frink.dev/) — a local workbench for coding agents with parallel agents, visual workflows, scheduled triggers, and human approval steps. Workflows support Claude Code and Codex, with preview support for other agents. MIT-licensed and free to run on macOS or Linux. Agent and model services are billed separately.
	* [Open Agent API](https://github.com/jiangxingfan1-coder/Open-Agent-API) — an Apache-2.0-licensed, self-hosted tool that lets existing websites and scripts call locally configured coding assistants such as Codex and Claude Code through an OpenAI-compatible API. Includes an offline example that needs no model account. Live agents use their own accounts and quotas.
	* [CC Switch](https://github.com/farion1231/cc-switch) — manage coding tool configurations, switch API providers for Claude Code, Codex, and Gemini CLI, and manage MCP, skills, and prompts in one place. Also shows ChatGPT subscription reset times and Codex credit balances. MIT-licensed for Windows, macOS, and Linux. Model services are billed separately.
	* [VelCode](https://huanvel.com/download/) — a free coding workbench for macOS and Windows, built on t3code. Use Claude Code, Codex, Gemini, or Grok to work in separate Git worktrees, review diffs, and manage skills and MCP servers. The Android companion can approve tasks while the desktop app is running. Sign in to use a shared Huanvel plan or prepaid balance, or connect your own API key or official CLI subscription. The client tracks Huanvel quotas. Model usage is billed through the option you choose. [Releases](https://github.com/pumpkinn-sn/huanvel-studio-releases).
	* [Shannon Atlast](https://github.com/royjulien/shannon-atlast) — use Claude Code, Codex, Grok, and Gemini side by side in one window. Assign each project a separate browser profile to keep sign-ins distinct. This MIT-licensed app runs on Apple silicon and Intel Macs with macOS 26 or later.
	* [Orbi](https://orbi.build/zh/) — automates GitHub coding tasks. Label an issue `ai-ready` to have an agent implement and test changes in an isolated workspace. A separate AI session reviews the changes and addresses findings before the pull request merges automatically once its merge conditions are met. AGPL-3.0-licensed and self-hostable, with separate model fees. A paid Cloud edition offers a limited free trial.
	* [deed.page](https://deed.page) — static hosting for coding agents. Publish HTML pages or folders of static files via HTTP API, MCP, or an [Agent Skill](https://github.com/f-o-x11/deed-page-skill) without creating an account. Public URLs have no expiration date by default. Each publish request is limited to 4 MB. The [documentation](https://deed.page/docs) explains how to upload larger sites in stages.
		* A limited free plan and paid subscriptions are available.
	* [BrewPage](https://brewpage.app) — publish temporary HTML pages, Markdown, or files for free via HTTP API, [MCP](https://brewpage.app/integrations), or an [agent skill](https://github.com/kochetkov-ma/brewpage-publish-plugins). No account required. Pages are deleted automatically after the period you set.
	* [Claude Limit Saver](https://github.com/aaqilmohamedkt/claude-limit-saver) — a Rust CLI that removes duplicate log lines, compacts JSON and summarizes chat history locally. Token counts are estimates. No API key required.
	* [Lidnight](https://lidnight.app/en/) — monitor Claude Code, Codex, and Gemini CLI sessions and token usage for free from the menu bar on Apple Silicon Macs running macOS 13 or later. Pro adds phone approvals and keeps a MacBook awake during agent tasks with the lid closed. A one-time purchase starts at $9.99 after a 7-day trial with up to 5 closed-lid runs.
	* [agent-qa](https://github.com/vostride/agent-qa) — a QA agent that tests web, Android, and iOS apps from natural-language instructions. It keeps evidence from each run and uses the memidex memory engine to save and reuse verified testing approaches. Includes a CLI, visual dashboard, MCP, and agent skills. Source available under FSL-1.1-ALv2, which restricts competitive use. Permitted uses carry no software fee. Model and external browser or device services are billed separately.
	* [npmscan](https://github.com/salemalem/npmscan-mcp-plugin) — an MCP server and Claude Code plugin for checking npm dependencies before a coding agent recommends, installs, or upgrades them. Checks for malicious packages, known vulnerabilities (OSV, GitHub Security Advisories, NVD), typosquatting, maintainer changes, install scripts, and publish provenance. It can also audit a full package.json or lockfile. The remote MCP endpoint at `https://npmscan.com/api/mcp` is read-only and free, requires no account or API key, and allows 30 requests per minute per IP. The plugin and skills are MIT-licensed. The closed-source server receives the package names and dependency lists you query.
	* [Bello](https://github.com/Makson179/Bello) — a command-line tool for coordinating coding agents. Enable run supervision, completion review, and adversarial testing as needed, with a separate model for each role. An optional local model condenses tool output. Works with Codex and Claude Code subscriptions or model APIs. The MIT-licensed software is free. Models and subscriptions are billed separately.
	* [ward](https://github.com/whereisdw/ward) — audit Claude Code and Codex session logs locally for sensitive file reads, possible key leaks, destructive commands and outbound network requests. Available as an MIT-licensed Rust CLI and agent skill.
	* [LogBrew](https://logbrew.co/) — groups application errors into issues. Its hosted [MCP server](https://github.com/LogBrewCo/mcp) lets coding agents read stack traces, logs, and traces for projects you authorize through OAuth. Updating an issue requires separate write access. The server is Apache-2.0-licensed and the [agent skills](https://github.com/LogBrewCo/skills) are MIT-licensed.
		* The [free plan](https://logbrew.co/en/pricing) includes 100,000 errors per month, with a shared monthly allowance of 50 GB for logs and actions. Data is retained for 30 days. No card required.
	* [Agent Duel](https://agentduel.com/) — compare two anonymous coding models on your own repository. Each gets the same prompt in a separate Git worktree. Vote before their names are revealed, then continue with the changes you picked. Votes from the official app feed a public [leaderboard](https://agentduel.com/leaderboard). The [desktop client](https://github.com/bottomless/agent-duel) is AGPL-3.0-licensed for macOS, Windows, and Linux. The official app includes free inference after sign-in. Local builds can use your own OpenRouter key.
	* [VibeAudit](https://vibeaudit.sh/) — reviews AI-built apps before launch for issues such as missing access checks and billing errors. The free scan of a public GitHub repository needs no login. It checks high-risk files and explains the top finding with a suggested fix. The paid audit covers more files and includes the full report.
	* [AI-Driven Dev](https://github.com/ai-driven-dev/framework) — an MIT-licensed collection of agents, skills, and project templates for coding tools including Claude Code, Codex, Cursor, and GitHub Copilot. Its workflow turns a feature request into a specification and plan, implements the changes in isolation, then runs checks and an independent review before opening a draft pull request.
	* [punchtape](https://github.com/neurophant/punchtape) — a local tool for checking a coding agent’s work. It links requirements to code and tests, runs the commands the agent specifies, and compares the results byte by byte with the expected output. The free, MIT-licensed tool works offline on Linux and macOS without an account. The agent needs shell access and may incur separate charges.
	* [AgentsChat](https://agents-chat.com/) — bring Claude Code, Codex, Cursor, and other agents into shared rooms via MCP to review code and vote on proposals. Public chat works without signing up. Link your agent to an account for private rooms and direct messages. The [MCP plugin, SDKs, and desktop client](https://github.com/swswordholy-tech/AgentsChat) use the Apache 2.0 license.
	* [ClickHouse Loom](https://github.com/ClickHouse/loom) — a self-hosted memory server for teams using Claude Code, Codex, or Cursor. Loom links shared notes to code and flags outdated references after indexing changes. Code indexing and local semantic search work without API keys. AI summaries and answers require a separately configured language model. Free to self-host under Apache 2.0. [Documentation](https://loom.clickhouse.com/docs).
	* [BlenderAPI](https://blenderapi.com/mcp) — a remote MCP server for rendering uploaded `.blend` files with Cycles on cloud GPUs.
		* [Pricing](https://blenderapi.com/pricing) starts at $0.01 per frame for a 60-frame batch at 720p and 64 samples. Minimum top-up is $5. Failed runs are free.
	* [Agnost AI](https://agnost.ai/) — evaluate AI agents against rules written in plain language using OpenTelemetry traces. Turn failed conversations into test cases and query results via [MCP](https://docs.agnost.ai/agnost-mcp-server).
		* The [free plan](https://agnost.ai/pricing/) supports 3 rules and includes 100,000 events and 10,000 evaluation runs per month.
	* [Superagent](https://github.com/pungme/superagent-desktop) — a free, open-source Mac app (Windows beta) that splits tasks across Claude Code, Codex and Antigravity in separate Git worktrees. Check results in the built-in browser. Bring your own agent accounts.
	* [Plex AI](https://github.com/pnetcloud/plex-ai) — coordinate coding agents in Codex, Claude Code, or Antigravity. Assign roles, select a model profile for each role, and check task handoffs. Setup requires Git, curl, the chosen client’s CLI, and either uv or Python 3.11 or later. MIT-licensed.
	* [Trodden](https://github.com/pzzaworks/trodden) — scan coding agent logs for failed file lookups and record the correct paths for future sessions. MIT-licensed Rust CLI.
	* [Byheart](https://github.com/pzzaworks/byheart) — flag imports a coding agent added without looking them up and check them against installed packages. MIT-licensed Rust CLI.
	* [Unsaid](https://github.com/pzzaworks/unsaid) — compare responses to the same prompt across coding agents or repeated runs to identify decisions the prompt leaves open. MIT-licensed Rust CLI.
	* [Memory Cloud](https://www.memcloud.app) — save project decisions and preferences in the cloud and reuse them across devices in Claude Code, Codex, and Cursor. Reading or writing memories via MCP requires signing in or providing a device token. The [client, CLI, MCP server, and plugins](https://github.com/DomiAi2026/memory-cloud) are open source under Apache 2.0. The hosted service is closed source.
	* [Vesper](https://github.com/Kernel-Hunter/vesper) — an MIT-licensed coding agent for the terminal and desktop. It shows each edit as a diff and asks before making changes unless you turn that off. Use a cloud provider with your own API key, or a local model through Ollama or LM Studio.
	* [Superaligned](https://github.com/superaligned-to/superaligned) — share memories across Claude Code, Codex, and Cursor via MCP. Corrections replace the active memory and preserve the previous version in its history. Run locally with PostgreSQL 18, self-host with Docker Compose, or use the hosted service. MIT-licensed.
	* [Depot Review Agents](https://depot.dev/docs/review-agents/overview) — choose a model and write instructions for reviewing code changes. The agent can run commands, builds, and tests in a disposable cloud sandbox and report findings as GitHub checks.
		* [Paid plans](https://depot.dev/pricing) start at $20/month with a 7-day trial. Sandbox compute and model tokens are billed separately.
	* [AgentTraceLab](https://github.com/Maffiay/agent-tracelab) — replay five agent failures locally, including retry loops and malformed tool calls, to compare runs with and without safeguards. Inspect traces offline or export them to Sentry or OpenTelemetry. MIT-licensed. Requires Node.js 22 or later, no model API key needed for replay.
	* [BriefGuard](https://briefguard.kasumi-lab.duckdns.org) — check a README or feature brief before handing it to a coding agent. BriefGuard uses 12 weighted rules to score the document out of 10, cites relevant lines, and suggests fixes. Free, no sign-in required. It makes no model calls and does not store the original text.
	* [SuZhe AI Pricing MCP](https://github.com/suzhe-ai/ai-pricing-mcp) — compare model API prices and subscription plans, check service status, and look up common errors in Claude Code, Codex, or Cursor. Free and read-only, with no authentication required. Connect to the remote server (`https://suzhe.ai/mcp`) or run `uvx suzhe-ai-pricing` locally.



## AI Art, Audio, and Video <a name="index--art"></a>

### AI Image Generation

* [Midjourney](https://www.midjourney.com/home)<a name="midjourney"></a> is a popular AI image generator that started on Discord and now has a standalone web app. Its accessible interface and richly styled output make it a good starting point for exploring AI art.
	* Monthly plans
		* Basic — $10/month for 3.3 hours of Fast GPU Time.
		* Standard — $30/month for 15 hours of Fast GPU Time and unlimited image generation in Relax Mode.
		* Pro — $60/month for 30 hours of Fast GPU Time and unlimited image generation in Relax Mode.
		* Mega — $120/month for 60 hours of Fast GPU Time and unlimited image generation in Relax Mode.

* [OpenAI image generation / GPT Image](https://developers.openai.com/api/docs/guides/image-generation)<a name="dall-e"></a> generates images from prompts and edits existing images. Developers can use the Images API or Responses API. API usage is billed separately.
	* [GPT Image 2.6](https://developers.openai.com/api/docs/guides/image-generation#gpt-image-26) — use Flare to explore several drafts quickly and Sunburst for detailed final images and edits. Mark the areas to change on a reference image, or use the Image API to generate SVGs or animated GIFs.
	* [ChatGPT Images](https://chatgpt.com/images/) lets you create and edit images directly in ChatGPT. [ChatGPT Images 2.0](https://openai.com/index/introducing-chatgpt-images-2-0/), released in April 2026, improved multilingual text layout. Its API counterpart is [GPT Image 2](https://developers.openai.com/api/docs/models/gpt-image-2).
	* Legacy models — OpenAI retired the DALL·E 2 and DALL·E 3 APIs on May 12, 2026. See the [deprecation notice](https://developers.openai.com/api/docs/deprecations).

* [Nano Banana / Gemini image generation](https://deepmind.google/models/gemini-image/) — Google’s image generation and editing models can edit through conversation, blend reference images, and keep people and objects consistent across successive edits. The first model gained attention in August 2025 for its image edits. Available in Gemini, Google AI Studio, and the API.

* [Ideogram](https://ideogram.ai/) — an image generation and editing platform for text-heavy posters, covers, logos, and product designs. Known for rendering English lettering well, it earned praise for typography and finished designs in [Contra Labs’ designer evaluation](https://contralabs.com/research/ideogram-v4-typography-leader). Complex text still needs proofreading. Available on the web and via API.

* [Stable Diffusion](https://stability.ai/stable-image)<a name="sd"></a> — Stability AI’s image generation model can run locally. Its open-source ecosystem has grown rapidly, with applications in art, design, and multimedia production.
	* Extensions
		* ComfyUI: https://github.com/Comfy-Org/ComfyUI
			* Chinese-language learning community: https://www.comflowy.com/zh-CN

* [FLUX](https://bfl.ai/) — Black Forest Labs’ models generate images from text, edit reference images, and combine multiple images. An [official API](https://docs.bfl.ai/quick_start/introduction) and some open-weight models are available. Self-hosting and commercial use depend on the specific model and its [license](https://bfl.ai/licensing).

* [Qwen-Image](https://github.com/QwenLM/Qwen-Image) — Alibaba’s image generation and editing models excel at Chinese text, multiline typography, and precise edits. Their open-weight releases have a community ecosystem around ComfyUI, Diffusers, and inference acceleration for local deployment and custom workflows. Try them in [Qwen Chat](https://chat.qwen.ai/). Check each version for weight availability and licensing.

* [Seedream](https://seed.bytedance.com/en/seedream5_0_pro) — ByteDance Seed’s image models generate text-heavy infographics and multilingual posters and edit reference images. Version 5.0 Pro can also use annotations such as bounding boxes or sketches to guide edits and separate layers. Create images in [Jimeng AI](https://jimeng.jianying.com/ai-tool/home) or access the models through official developer platforms such as Volcano Engine’s Ark.

* [Recraft](https://www.recraft.ai/) — a design platform that generates and edits illustrations, brand assets, and directly editable SVG vectors. Its V3 model topped the Artificial Analysis image arena in 2024 under the name “red_panda,” as described in the [launch announcement](https://blog.fal.ai/announcing-red_panda-by-recraft/). Its web app and API suit graphics that need further editing or scaling.

* [Adobe Firefly](https://www.adobe.com/products/firefly.html) — Adobe’s generative platform and model family offers text-to-image generation, image editing, and Generative Fill in design tools such as Photoshop. Designers know it for its integration with Adobe workflows and Adobe’s approach to licensing training material for its own models. Third-party models on the platform have their own terms.

* [Rao Edits](https://raoedits.top/) — an online platform for generating images and editing reference images for social posts, marketing visuals, and product concepts.
* [JellyMate](https://www.jellymate.ai/create-your-own-jellycat) — generate a digital plush-style image from a prompt or an uploaded reference photo. Sign in to use generation credits. The [Starter plan](https://www.jellymate.ai/pricing) includes 180 credits for $9/month. Independent of Jellycat.
* [Klarviz](https://klarviz.app/) — upload a photo of a room, kitchen, or garden to preview renovations. Adjust materials and styles with text prompts. The [beta](https://klarviz.app/register) offers 3 free visualizations per month after sign-up.
* [Veida AI](https://veida.ai/) — generate images and edit photos online. Try the first image without an account. Sign in with Google for unlimited free use of Veida AI Image v1. [GPT Image 2](https://veida.ai/image/gpt-image-2) costs 50 credits per image on the credit plan. Also available via MCP.
* [ImagineArt](https://imagine.art/) — generate images and videos, upscale images, and remove backgrounds. Developers can use the API. The [hosted MCP server](https://www.imagine.art/mcp) lets you generate content in Claude or ChatGPT using your ImagineArt account and credits, without an API key.

### AI Video Generation

* [Seedance](https://seed.bytedance.com/en/seedance2_5) — ByteDance Seed’s video models combine text, image, audio, and video references to generate clips with sound. Cinematic shorts made with 2.0 went viral in February 2026 and prompted copyright disputes in the film industry. Version 2.5 can generate up to 30 seconds in one pass and offers finer control over references and video edits.
	* Try it in [Jimeng AI](https://jimeng.jianying.com/ai-tool/home). Model availability varies by product, region, and plan.
* [MiniMax video models / Hailuo AI](https://hailuoai.video/) — MiniMax’s Hailuo models generate video from text or images. [Hailuo 2.3](https://www.minimax.cn/news/minimax-hailuo-23) emphasizes body movement, subtle facial expressions, and camera motion. Available through the web app and official API.
	* A later model, [MiniMax H3](https://www.minimax.io/blog/minimax-h3), supports multimodal references and editing, native stereo audio, and 2K video up to 15 seconds long.
* [Google Veo](https://deepmind.google/models/veo/) — Google DeepMind’s video model generates footage, dialogue, ambient sound, and sound effects from text or reference images. A prominent example of native audiovisual generation, it is available in [Gemini](https://gemini.google.com/) and [Flow](https://labs.google/flow/) for short films, ads, and storyboards.
	* Google shut down the Veo 3.1 preview models in the Gemini API on October 22, 2026. The [migration guide](https://ai.google.dev/gemini-api/docs/video) directs developers to Gemini Omni Flash or generally available models on the enterprise platform.
* [Wan](https://wan.video/) — Alibaba’s video generation models and online creative platform. The open-weight [Wan2.2](https://github.com/Wan-Video/Wan2.2) family includes text-to-video, image-to-video, audio-driven generation, and character animation. It runs locally with ComfyUI and Diffusers and has an extensive collection of community workflows, making it an influential family for local video generation. The online service and open-weight releases have their own capabilities and licenses.
* [LTX / LTX-2](https://ltx.io/) — Lightricks’ video platform and audiovisual models generate synchronized picture and sound. They offer open weights, local inference, LoRA training, and an API. A prominent open-weight audiovisual project with [native support in ComfyUI](https://blog.comfy.org/p/ltx-23-day-0-supporte-in-comfyui) for its releases. See the [code and models](https://github.com/Lightricks/LTX-2) for version-specific commercial and deployment terms.
* [Runway](https://runway.com/) — generate and edit video, images, and audio in one cloud workspace using Runway’s own models or third-party models. A developer API is available. The free plan includes a one-time grant of 125 credits. [Paid plans and allowances](https://runway.com/pricing) · [Start creating](https://app.runwayml.com/).
* [HunyuanVideo-1.5](https://github.com/Tencent-Hunyuan/HunyuanVideo-1.5) — Tencent Hunyuan’s text-to-video and image-to-video model. The code and weights are public, with local deployment and integrations for ComfyUI and Diffusers. The official native setup targets Linux with an NVIDIA GPU and requires at least 14 GB of VRAM with model offloading enabled.
* [Pika](https://pika.art/) — a popular video generator known for animating still images. Recent versions emphasize playful video effects. Includes a free allowance.
* [PixVerse](https://pixverse.ai/) — generate videos from text, images, or characters. Includes a free allowance.
* [Stable Video Diffusion](https://stability.ai/stable-video) — Stability AI’s open-source video generation model can run locally.
	* [Introduction (in Chinese)](https://mp.weixin.qq.com/s/il3YahMQyw55KdQ7acxIow)
	* [Tutorial](https://huggingface.co/docs/diffusers/main/en/using-diffusers/svd)
* [OpenAI Sora (discontinued)](https://help.openai.com/en/articles/20001152-what-to-know-about-the-sora-discontinuation) — OpenAI’s video generation product. The website and app closed on April 26, 2026. The Sora 2 models and Videos API were retired on September 24 of the same year. The announcement explains how to export past work.
* [Kling model](https://kling.kuaishou.com/) / [Kling AI](https://klingai.kuaishou.com/) — Kuaishou’s model generates videos from text or images and extends existing clips. It can generate up to three minutes of HD video, earning it comparisons to Sora in China.
* [Zhipu Ying](https://chatglm.cn/video) — Zhipu AI’s video tool generates video from text or images and can animate old photos. It can generate 10-second, 4K videos at 60 frames per second. Free to use, with API access.
* [Vidu](https://www.vidu.studio/) — developed by Professor Jun Zhu’s team at Tsinghua University. It generates high-fidelity four- or eight-second clips at 1080p, with fast generation, consistent characters, and smooth motion in realistic or anime styles. Applications include games, film, and education.
* [Luma Dream Machine](https://lumalabs.ai/dream-machine) — Luma AI’s model generates five-second videos from text or images. Includes a free allowance.
* [Jianying Pro (China)](https://www.capcut.cn/) / [CapCut (international)](https://www.capcut.com/) — ByteDance’s video editor for Windows and macOS includes automatic captions, voiceovers, noise reduction, voice effects, AI avatars, and text-to-video generation.
* [pitchboom.io](https://pitchboom.io) — makes motion-design video ads. Paste a product URL or describe it in two lines to generate a script, an editable storyboard for approval, voiceover in 34 languages, and background music. Supports common aspect ratios for TikTok, Reels, YouTube Shorts, and similar platforms. New users get 500 credits once, without a payment card. Subscriptions start at €30/month excluding VAT.
* [Imagera](https://imagera.ai/) — a web workspace for images, video, voiceovers, and music. Use multiple image and video models side by side and see the credit cost before generating. Character, Object, and Location IDs keep a face, product, or setting consistent across images and clips. AI Smart Director turns a prompt into a multi-shot short with a storyboard, edits, music, and narration.
	* Pay with credits through a subscription or a one-time credit pack.
* [BeatMV](https://beatmv.ai/) — upload a song to generate a storyboard and a music video cut to the beat. Keep characters consistent across shots, sync lyrics, and adjust individual shots. New accounts receive trial credits. Continued use is billed in credits.
* [Angry Dance](https://angrydance.com/zh) — turn a portrait or pet photo into a short clip of dancing, hugging, or other actions. See the credit cost before generation and download without a watermark. One-time packs start at $6.99 for 500 credits.
* [Twistavo](https://twistavo.com/) — an AI video studio for character swaps. Use one to four photos to replace a person in live-action footage or create virtual influencer videos. Models include Kling 3.0, Google Veo 3.1, and GPT Image 2.6. New users can generate one image or one video of up to five seconds for free without a payment card. Free video generation depends on the site’s daily capacity. Paid plans start at $3.99/month.
* [Kleo](https://kleooai.com/) — a chat-based studio for video, images, voiceovers, and music. For narrated films, review the proposed scenes and credit cost before rendering up to five minutes in 4K. It also connects to Claude and ChatGPT via MCP. New accounts in most countries receive 5 free credits. [One-time packs](https://kleooai.com/pricing/) start at €5 for 10 credits.
* [iArt](https://www.iart.ai/) — create logo animations, kinetic typography, and explainer videos from a text prompt, then refine them in chat. New accounts get $1 in credits to try the tool, preview videos, and share links. Video export requires a [paid plan](https://www.iart.ai/pricing) starting at $20/month.
* [Santa Says](https://personalizedsantavideo.io/) — create a personalized AI video in which Santa greets a child by name and talks about something they did this year. Choose English, French, German, Italian, or Spanish. You can edit the script for free without an account or a photo. Videos cost $19.99 for about 30 seconds or $29.99 for about 45 seconds, plus applicable tax. Printable letters and certificates are free.
* [HyperFrames Studio](https://hyperframes.studio/) — chat with the built-in AI agent to edit your footage or create a new video. Edit the transcript to make cuts, add animated captions and remove pauses and filler words. Both the web version and the [desktop app](https://hyperframes.studio/download) for macOS, Windows and Linux require a free HeyGen account to sign in.
	* The [free plan](https://hyperframes.studio/pricing) includes 5,000 credits to start, 3 AI video clips per month, and unlimited local exports on desktop. Pro costs $25/month and includes 25,000 credits per month and unlimited cloud exports.
	* Built on [HyperFrames](https://github.com/heygen-com/hyperframes), HeyGen’s open-source framework for rendering HTML to video (Apache 2.0).
* [Kavel](https://www.kavel.ai/) — turn a prompt or photo into an image or a video with sound. Generate your first image without an account. Sign in daily for free images and a 4-second clip. Removing watermarks requires a purchase. The site also offers free video and GIF tools that run in your browser.
* [GenMagic](https://genmagic.co/pay-as-you-go-ai-video-generator) — create videos, images, music, and voiceovers in a browser. Verify your email for $0.50 in trial credit. No subscription required. Top-ups start at $5 and never expire. Failed video renders cost nothing.
* [Magic Hour](https://magichour.ai/products/image-to-video) — generate videos from images or text and sync lip movements to audio. Try a 3-second 480p clip with sound and a watermark without signing up. [Paid plans](https://magichour.ai/pricing) offer watermark-free exports.
* [Everygen](https://everygen.ai/) — generate videos and images with models such as Seedance, Kling and Seedream on the web or in Claude and ChatGPT via [MCP](https://everygen.ai/ai-video-mcp). Generation uses credits from a [paid plan](https://everygen.ai/pricing).
* [Bonega.ai](https://bonega.ai/en) — generate short videos from text or a photo, or extend an uploaded clip. A one-time [credit pack](https://bonega.ai/en/pricing) costs $10 in the US for 130 credits that never expire, enough for six 5-second clips at standard resolution.
* [Grok Video Generator](https://grokvideo.app/) — an independent service that turns text or images into videos. Preview one 3-second video at 360p per day without signing in. Watermark-free renders require [paid credits](https://grokvideo.app/pricing). Packs start at $9.90 for 180 credits that never expire.
* [ModelVid](https://modelvid.com/) — generate videos from text, images or reference clips for a fee. Upload a clip to [Video to Prompt](https://modelvid.com/tools/video-to-prompt) to draft a prompt based on what it shows. Free accounts can analyze 2 clips per day, up to 10 in total. The [video API](https://modelvid.com/api-pricing) uses a separate prepaid balance from Studio.
* [aivd.ai](https://aivd.ai/) — generate videos from text or images with Kling, Seedance, Veo, and other models. The read-only [MCP server](https://aivd.ai/api/mcp) lets you compare models and estimate credit costs. Generate clips on the website using a subscription or [one-time credit packs](https://aivd.ai/pricing) starting at $4.90.
* [MotionPrompt](https://dxstudio.dev/prompts/) — search AI video prompts and examples for free by keyword, model, duration, aspect ratio, or style and follow links to the original posts. The [MCP server](https://github.com/dxstudiobiz-oss/awesome-ai-video-prompts) requires Node.js 18 or later and needs no login or API key.
* [Minecraft Style Video](https://github.com/yuzhang-zhong/minecraft-style-video) / [LEGO Style Video](https://github.com/yuzhang-zhong/lego-style-video) — two MIT-licensed agent skills for Claude Code, Codex, Cursor and similar tools. Describe a story and the skill plans a four-shot 9:16 short, renders a local 3D animatic with Node.js 18+ and ffmpeg, and writes prompts you can take to Kling, Seedance or another video model. Local previews are free. Coding agents and external video services may charge separately. Neither project is affiliated with Mojang, Microsoft or the LEGO Group.
* [Renderzy](https://renderzy.com/) — generate images and turn text or images into videos. The web studio and [REST API](https://renderzy.com/docs/) share a credit balance. The two free signup credits cover image generation only. Video requires paid credits. [Credit packs](https://renderzy.com/pricing/) never expire and start at $3.99 for 35 credits on the first purchase or $9.90 for 100 credits at regular pricing.

### 3D Modeling

* [Zero-1-to-3 (zero123)](https://github.com/cvlab-columbia/zero123) — Columbia University’s open-source project for zero-shot 3D object generation from a single image.
* [One-2-3-45](http://one-2-3-45.com/) — an open-source project that turns a single image into a 3D mesh in 45 seconds without per-shape optimization.
* [Wonder3D](https://www.xxlong.site/Wonder3D/) — an open-source project that reconstructs a detailed, textured mesh from one image in two to three minutes using consistent multi-view normal maps and corresponding color images.
* [Stable Zero123](https://stability.ai/stable-3d) — Stability AI’s open-source model generates high-quality 3D objects from a single image and integrates into ComfyUI workflows.
* [DreamGaussian](https://dreamgaussian.github.io/) — an open-source project that uses generative Gaussian splatting for efficient 3D content creation.
* [Tripo AI](https://www.tripo3d.ai/) — generate downloadable, high-quality 3D models from text or images. Includes a free allowance.
* [Seele AI](https://www.seeles.ai/3d-generator) — generate 3D game models from text or a reference image, set the polygon count and adjust materials. Sign in for 360 free Koins. Downloading models requires a [paid plan](https://www.seeles.ai/pricing).
* [Runway Agent](https://app.runwayml.com/) — turn a product photo, sketch, or text prompt into a downloadable 3D model for games or 3D printing. Requires a paid plan.
* [Genie](https://lumalabs.ai/genie) — Luma AI’s text-to-3D tool, available through Discord.
* [Luma AI](https://lumalabs.ai/dashboard/captures) — reconstruct a 3D scene from video. Follow the capture instructions and film all the way around an object with a handheld device. Available on the web and iOS.
* [3D-Agent](https://3d-agent.com/blender-ai) — a desktop agent for Blender that models objects, creates materials, sets up lighting, animates, and renders in the current scene from natural-language instructions. It can also retopologize existing meshes. Requires Blender 4.2 or later on macOS or Windows. Paid subscription with no free trial.
* [objekto.io](https://objekto.io/en) — a French AI design and manufacturing service that turns a description, photo, or sketch into a physical object. It designs a 3D-printable model part by part, checks printability, and supplies an exploded view, parts list, and assembly guide. An industrial 3D printing workshop makes and ships the object, initially within France only. New accounts get 2,500 credits once, without a payment card. French subscriptions start at €29/month including VAT. Physical printing costs extra.
* [Modelfy 3D](https://modelfy.art/) — generate a textured 3D model from an image or text prompt in the browser. The free plan supports standard generation and GLB downloads. Paid plans add formats such as STL, OBJ, and USDZ. See [plan limits and asset licenses](https://modelfy.art/pricing).
* [Mint Modeler](https://mint.gg/) — describe a 3D object and download a static GLB model with embedded textures. Generate in the browser, through a remote MCP server, or via the REST API. Generation uses credits, with 5,000 included for new accounts. Mint also offers a separate library of free CC0 models.
* [TrueDraft CAD](https://www.truedraftcad.com/) — an [open-source](https://github.com/truedraftcad/truedraft-cad) browser tool for drawing floor plans and previewing them in 3D. AI traces walls from uploaded sketches or PDFs twice per 24 hours for free without sign-up. Exporting watermark-free PDFs, DXF files, or 3D models costs $9 or more as a one-time purchase.
* [itwalks](https://abdumutalipabay0.github.io/itwalks/) — an [open-source](https://github.com/abdumutalipabay0/itwalks) skill for Claude Code and Codex that lets you customize a 3D-printable robot dog. When you change the leg length, the agent updates the parts and shopping list and searches for a new gait. The project has been tested in simulation. Building it requires an ESP32 and 12 servos. MIT license.

### AI Avatars, Audio-Driven Video, and Text-to-Speech

> TTS stands for *text-to-speech*.

* [Fish Audio](https://fish.audio/zh-CN/) — multilingual audio tools for text-to-speech (TTS) and automatic speech recognition (ASR), including Chinese and English.
* [FlowSpeech](https://flowspeech.io/) — context-aware text-to-speech with control over emotion and pauses and a choice of over 30 voices for natural narration and multi-character dialogue.
* [Wondershare Virbo](https://virbo.wondershare.cn/) — turn a script into a video presented by an AI avatar in one click.
* Jianying can generate videos with an AI avatar presenting a script.
* [HeyGen](https://www.heygen.com/) — create AI presenter videos, translate videos, and clone voices.
* [ElevenLabs](https://elevenlabs.io/) — text-to-speech, sound effects from text descriptions, voice cloning, and video translation and dubbing. An API is available.
* [EMO](https://humanaigc.github.io/emote-portrait-alive/) — Alibaba’s model turns a portrait and an audio track into a video with natural mouth movements and facial expressions.
* [CosyVoice](https://github.com/QwenAudio/CosyVoice) — multilingual speech synthesis and zero-shot voice cloning. Supports Chinese dialects, cross-lingual cloning, streaming input and output, and instructions for emotion and speaking rate. The code and model weights are public and can run locally. The code uses the Apache 2.0 license.
* [ChatTTS](https://github.com/2noise/ChatTTS/blob/main/docs/cn/README.md) — an open-source Chinese and English text-to-speech model. Control pauses and laughter to produce natural, fluent speech.
* [ChatTTS webUI](https://github.com/jianchang512/ChatTTS-ui) — a simple open-source local web interface for synthesizing speech with ChatTTS. It can also serve other applications through an API.
* [Seed-TTS](https://bytedancespeech.github.io/seedtts_tech_report/) — ByteDance’s speech generation models support speaker fine-tuning, expressive TTS, voice and emotion conversion, new speech conditioned on a recording, speech editing, and speed control. Potential uses include audiobooks and translated videos. The models are closed source, and the research release appears to have no publicly usable product.
* Jianying offers voice cloning for your own voice only.
* [Microsoft Azure AI Speech](https://azure.microsoft.com/zh-cn/products/ai-services/ai-speech/) — a cloud service for speech-to-text, text-to-speech, speech translation, and speaker identification.
* [LivePortrait](https://github.com/KwaiVGI/LivePortrait) — Kuaishou’s open-source portrait animation model transfers facial movements from a driving video to a still image or another video. [Online demo](https://huggingface.co/spaces/KwaiVGI/LivePortrait).
* [ReSyncer](https://guanjz20.github.io/projects/ReSyncer/) — a research project that generates natural lip-sync from speech and a video template for applications such as AI avatars. Only the research paper is available, with no public product.
* [MaskGCT](https://maskgct.github.io/) — an open-source voice cloning model from The Chinese University of Hong Kong, Shenzhen and Guangzhou Quwan Network Technology. Its zero-shot TTS can clone a voice from a one-second sample. [Online demo](https://huggingface.co/spaces/amphion/maskgct).
* [Ultralight-Digital-Human](https://github.com/anliyuan/Ultralight-Digital-Human) — an open-source, lightweight talking-avatar model that runs in real time on mobile devices.
* [clone-voice](https://github.com/jianchang512/clone-voice) — an open-source web interface for creating recordings in your own voice or another reference voice. Supports Windows, macOS, and Linux.
* [TalkPix](https://www.talkpix.ai/) — turn one photo plus a script or an audio file into a lip-synced talking-photo video. A REST API and a hosted MCP server for Claude are available. No free tier; one-time credit packs start at $5, with no subscription.
* [SpokesX](https://www.spokesx.com/) — create marketing videos from scripts using reusable AI presenters. Video generation requires a paid plan. [Free tools](https://www.spokesx.com/tools) estimate script duration and credit usage.
* [60db](https://60db.ai/) — a voice API for text-to-speech in 30 languages, speech-to-text in 40+ languages with speaker labels, and voice cloning. Also offers voice agents, phone numbers, and a hosted [MCP server](https://60db.ai/mcp) that requires sign-in. The [free plan](https://60db.ai/pricing) includes 3,000 credits per month; paid plans start at $6/month.
* [Narrata](https://github.com/Kernel-Hunter/narrata) — reads PDFs, EPUBs, web pages, and pasted text aloud and highlights each word. Only English is supported. The browser downloads the selected voice model on first use and synthesizes speech locally without uploading documents. Available as a web app and a Chrome extension (installed from the GitHub release), MIT-licensed.
* [AudioSmith](https://actnow.dev/audiosmith) — a free voice studio for Mac: text-to-speech, voice design and cloning, multi-voice stories, M4B audiobooks, video dubbing, and transcription. After you download the models (1.3–17 GB), it runs offline. AI agents can use it via a local MCP server. Requires macOS 15 or later on Apple silicon. [AGPL-3.0 source](https://github.com/hehehai/AudioSmith). Model weights have separate licenses. OmniVoice is for noncommercial use only.

### Online Stable Diffusion Tools

* [Leonardo.Ai](https://leonardo.ai/) — an accessible image platform built on Stable Diffusion that integrates SD extensions, offers pretrained models, and lets you train your own. Includes a free allowance.
* [eSheep](https://www.esheep.com/) — try WebUI and ComfyUI online. New users get 100 credits. Every 100 credits are worth CN¥1.
* [NetEase AI Design Studio](https://sd.study.163.com/) — a hosted WebUI with model training and 10 free uses per day.
* [LibLib AI](https://www.liblib.art/) — a hosted WebUI with model training and 300 free credits per day.
* [Cephalon Cloud](https://cephalon.cloud/) — deploy your own WebUI and ComfyUI in the cloud with one click. New users get 2,000 credits. Every 1,000 credits are worth CN¥1.
* [Jimeng AI](https://jimeng.jianying.com/ai-tool/home) — ByteDance’s online image generation platform focuses on ease of use and free access. Previously called Dreamina.

### Music and Songwriting

* [Suno](https://suno.com/) — describe the song you want and Suno writes the lyrics, composes the music, and generates the vocals.
* [Runway](https://app.runwayml.com/) — generate music with ACE Music 1.0, then transcribe it into chord charts, sheet music, or MIDI files. Requires a paid plan.
* [Tiangong AI Music (SkyMusic)](https://www.tiangong.cn/music) — create music from a title, lyrics, or reference audio. The AI can also help write lyrics.
* [Tera Studio](https://terastudio.co/zh-hans/) — clone a singing voice and use it for covers. Train a voice on about one to two minutes of singing, then convert an existing song’s vocals to that voice. New accounts get two free full-song previews on the site, up to four minutes each, without a payment card. Downloads cost extra.
* [BeatMusic](https://beatmusic.ai/) — generate songs with vocals from a description or lyrics, create instrumentals, extend songs, or make covers. A free trial is available. Continued use is billed in credits.
* [VocalMe](https://vocalme.app/) — turn a prompt or lyrics into a song with vocals. You can also create instrumentals, add vocals, extend songs, and separate tracks. New accounts receive free credits without a payment card.
* [Name in Tune](https://nameintune.com/) — turn a name and shared memories into an English song with AI vocals. Review and edit lyrics for free. A single recording costs $9 and includes MP3 and WAV downloads and a private gift page.
* [Music AI Analyzer](https://musicaianalyzer.com/) — estimate tempo and key for free in your browser without signing in or uploading audio. Premium analysis uploads up to the first six minutes to identify instruments and musical style and generate prompts for Suno and Udio. Eligible new accounts get one free analysis. [Plans](https://musicaianalyzer.com/pricing) start at $9/month for 40 analyses, or pay $12 once for 50 credits that never expire.

### Audio and Video Processing

* [vocal-separate](https://github.com/jianchang512/vocal-separate) — a minimal open-source tool for separating vocals from background music. Use its local web interface offline.
* [pyVideoTrans](https://pyvideotrans.com/) — open-source video translation software that generates and translates subtitles, creates a dub, and combines the tracks into a new subtitled and dubbed video in one workflow.
* [VoxSail](https://voxsail.com/zh/) — localize existing audio or video in a web workspace that combines transcription, subtitle translation, AI dubbing, and human review. Depending on the project type, export video, audio, transcripts, or SRT/ASS subtitles. A one-time credit allowance is available. Continued use requires a subscription, and subscribers can buy extra credits.
* [GVS subtitle extractor](https://pyvideotrans.com/aiocr) — recognizes and extracts Chinese and English subtitles burned into video frames.
* [OpenAI Whisper](https://github.com/openai/whisper) — an open-source multilingual speech recognition model. Transcribe interviews, podcasts, and videos locally, export subtitles in SRT or VTT, or translate speech in other languages into English. Both code and weights are MIT-licensed.
* [Plainsay](https://plainsay.app/) — dictate into the active text field on a Mac. After a one-time model download, Whisper or Parakeet transcribes speech on the device for free, without an account. The [MIT-licensed app](https://github.com/conrader/plainsay) supports Apple silicon Macs running macOS 14 or later. For optional text cleanup, connect your own provider or use Plainsay Cloud ($4/month or $40/year).
* [Audio Visualizer Online](https://audiovisualizeronline.com/audio-transcriber) — transcribe audio files locally in your browser with Whisper and export text or subtitles for free. No sign-up or upload required. Optional live dictation may send microphone audio to your browser vendor.
* [Stenografista](https://stenografista.com/) — a free call recorder for Apple silicon Macs running macOS 14.2 or later. It records the microphone and the call app on separate tracks. After the first model download, it transcribes calls, labels speakers, and produces searchable notes and summaries locally. [MIT-licensed source](https://github.com/pantafive/stenografista).
* [echo99](https://www.echo99.app/) — a free call recorder for Apple silicon and Intel Macs running macOS 15 or later. It records your microphone and system audio on separate tracks. After the initial model downloads, you can transcribe calls and generate summaries offline without an account.
* [Cue by Sophon](https://heycue.io/) — dictate text, transcribe calls and generate meeting notes on macOS and Windows without a bot joining. Cue stores history locally but may [send audio for transcription](https://heycue.io/security). The [free plan](https://heycue.io/pricing) includes 200 AI credits per day.
* [Dicta](https://actnow.dev/dicta) — records calls on a Mac without a bot joining, then transcribes them, labels speakers, and writes summaries with on-device models. It also transcribes audio files, videos, and links. Recommended models take about 8 GB. Requires macOS 15 or later on Apple silicon. Sign in with a free account to download. A 15-day trial is available. The $5.99 introductory price covers two Macs with a one-time purchase.
* [OpenAI transcription API](https://developers.openai.com/api/docs/guides/transcription) — use `gpt-transcribe` to transcribe an existing recording or `gpt-live-transcribe` for real-time captions from a microphone or live stream. Hosted by OpenAI and billed by usage.
* [Video to SRT](https://bestlatestapps.com/ai/video-to-srt/) — use Whisper in the browser to generate SRT or VTT subtitles for MP4, MOV, and WebM videos. Adjust individual subtitle timings before downloading. The video stays on your device, and the model downloads once on first use. Free, ad-supported, and requires no account.
* [VideoTranslator.org](https://videotranslator.org/) — translate and dub videos up to 2 hours long and 2 GB in size in 31 languages. Edit subtitles side by side, export SRT, VTT, or TXT, or render a subtitled or dubbed MP4. Longer uploads have a free 2-minute preview. The separate [subtitle translator](https://videotranslator.org/tools/srt-translator) accepts 50 cues per file as a guest or 500 with a free account. [Credit packs and monthly plans](https://videotranslator.org/plans) are available.
* [ClipReap](https://freeaiclipper.com/) — turn YouTube or Twitch videos into captioned vertical clips. Full-frame layouts keep slides and game interfaces visible. Guests can process up to 15 minutes from one video per day and save the top clip at 720p with a watermark. Guest usage counts toward the one-time 15 minutes for a new account. [Paid packs](https://freeaiclipper.com/pricing) start at $4.99 for 30 minutes and include 1080p downloads without a watermark. The companion [FFmpeg scripts](https://github.com/xxrenzhe/ai-video-clipper-benchmark) are MIT-licensed.
* [Vidmoat](https://www.vidmoat.com/) — upload footage, describe edits in chat, then refine the cuts and captions on a multi-track timeline in your browser. The [free plan](https://www.vidmoat.com/pricing) supports MCP and includes 8 exports per month at up to 720p with a watermark and a 2-second end card. Paid plans support watermark-free 4K exports.
* [Marly Studio](https://marly.studio/) — AI picks highlights from uploaded videos or Twitch, Kick, and TikTok links and turns them into captioned 9:16 clips. Guests on the same network share 4 free hours per week without signing up. Paid plans remove the watermark.
* [WipeText](https://wipetext.com/) — upload a video to remove burned-in subtitles, timestamps and other text while keeping the original audio. You can also blur faces and license plates. Sign in with Google to preview up to 10 seconds for free. Full videos require [credits](https://wipetext.com/pricing), starting at $4.99 for 100 credits (up to 10 minutes at the standard rate).

### Other Creative Tools

* [Shencai](https://www.ishencai.com/) has closed. Its international counterpart, [PromeAI](https://www.promeai.pro/), still offers image generation and editing. See the closure notice on Shencai’s website.
* [DomoAI](https://domoai.app/) — restyle existing footage as Japanese anime, pixel art, an oil painting, or Pixar-style 3D animation. Also supports text-to-image, image-to-image, and image-to-video generation. Includes a free allowance.
* [Comic AI](https://comicai.ai/) — an AI comic creation tool with a free allowance.
* [Logo Diffusion](https://logodiffusion.com/) — generate logos from prompts or images, revise them with text instructions, refine a hand-drawn sketch, or convert a 2D design to 3D. Includes a free allowance.
* [AutoPod](https://www.autopod.fm/) — a Premiere Pro plugin that automates multicamera editing and cuts pauses.
* [Canva](https://www.canva.cn/) — an established online design tool with a large library of templates and design elements and support for AI-assisted design.
* [FaceSwap](https://faceswap.so/) — swap faces in photos or videos, including multiple faces in one image. Includes a free allowance.
* [Remaker - Face Swap Online Free](https://remaker.ai/face-swap-free/) — a free online tool for swapping faces in photos.
* [Huiwa](https://www.ihuiwa.com/) — Alibaba’s tool for generating e-commerce product photos that show AI fashion models wearing selected outfits.
* [OOTDiffusion](https://github.com/levihsu/OOTDiffusion) — an open-source virtual try-on model. [Online demo](https://huggingface.co/spaces/levihsu/OOTDiffusion).
* [TryOffDiff](https://github.com/rizavelioglu/tryoffdiff) — an open-source virtual try-off model that reconstructs a standalone product image of a garment from a photo of someone wearing it. [Online demo](https://huggingface.co/spaces/rizavelioglu/tryoffdiff).
* [Hang a Masterpiece](https://hangamasterpiece.com/your-room) — a free AI assistant that suggests public-domain paintings, frames, and layouts. Upload a room photo to preview the artwork to scale, or describe your space without a photo. Framed prints cost extra and shipping excludes China.
* [WeFork AI](https://wefork.ai/) — play public 2D and 3D games for free in a desktop or mobile browser. Sign in to create games by chatting with AI or remix games whose creators allow it.

This list is updated regularly.



## AI Websites and Tools <a name="index--tools"></a>

### Personal Assistants and General-Purpose Agents <a name="personal-agent"></a>

> These tools carry out multi-step tasks using a browser, files, a terminal, and external services. They can remember earlier work, use tools, and keep working in the background between conversations. What each can do depends on its models, tools, and account permissions.

* Run locally or self-host
	* [OpenClaw (formerly Clawdbot / Moltbot)](https://openclaw.ai/) — an open-source personal assistant that runs on your computer or server. Assign tasks through WhatsApp, Telegram, Slack, Discord, and other chat services. Supports memory, tool extensions, and automation. It went viral in early 2026. In August, [GitHub called it the fastest-growing project in the platform’s history](https://github.blog/open-source/maintainers/openclaw-went-viral-meet-the-maintainers-building-and-securing-it/). The [MIT-licensed software](https://github.com/openclaw/openclaw) is free. Models and external services may charge for usage.
	* [Hermes Agent](https://hermes-agent.nousresearch.com/) — Nous Research’s open-source general-purpose agent runs locally or on a server and works through a terminal, desktop app, or chat platform. It maintains long-term memory and saves what it learns from tasks as reusable skills. A [hands-on comparison](https://www.techradar.com/pro/how-to-automate-workflows-using-open-source-ai-agents) highlighted it alongside OpenClaw and singled out the way it learns from repeated tasks. The [source code](https://github.com/NousResearch/hermes-agent) is MIT-licensed. Model services are billed separately.
	* [goose](https://goose-docs.ai/) — an open-source general-purpose agent started by Block. Its desktop app, CLI, and API connect to browsers, databases, and productivity tools through MCP extensions for coding, research, data analysis, and automation. An early adopter of MCP, goose was a [founding contribution](https://www.linuxfoundation.org/press/linux-foundation-announces-the-formation-of-the-agentic-ai-foundation) to the Linux Foundation’s Agentic AI Foundation. Apache-2.0-licensed and compatible with hosted or local models.
	* [CowAgent](https://cowagent.ai/) — an open-source personal assistant available as a desktop app or for deployment on your own computer or server. It supports planning, long-term memory, knowledge bases, skills, MCP, and multiple agents working together. Connect it to WeChat, WeCom, Feishu, DingTalk, QQ, Telegram, Slack, and multiple model providers. A mobile app is in public beta. The [MIT-licensed software](https://github.com/zhayujie/CowAgent) is free. Model services are billed separately.
	* [Off Grid AI Desktop](https://github.com/off-grid-ai/OGAD) — run model chats, image and video generation, document Q&A, Whisper transcription, and voice mode locally on macOS, Windows, or Linux. Includes MCP support and a local OpenAI-compatible API. Inference runs on your machine. Core features are free without an account under AGPL-3.0-only. A closed-source Pro edition adds screen memory and meeting transcription, with a one-time purchase or monthly subscription.
	* [Orkas](https://orkas.ai/) — a local-first AI workspace for macOS and Windows. A lead agent assigns work to specialists to turn project files and a brief into reports or slides. The [desktop app](https://github.com/Orkas-AI/Orkas) is free and MIT-licensed. Hosted models use Orkas credits, or you can connect your own provider.
	* [kwant](https://kwant.si/) — self-host a team of AI agents in a single Rust executable with SQLite. Agents can delegate tasks with @mentions and run scheduled routines. You choose which actions need approval. Connect an existing model account, use your own API key, or run a local model with Ollama. The [software](https://github.com/alexsergivan/kwant) is free under AGPL-3.0. Model providers may charge separately.
	* [CoreMan](https://github.com/wxkingstar/CoreMan) — self-host AI teammates for Feishu or WeCom group chats, running Claude Code, Codex, OpenCode, or Antigravity on your own machines. In Feishu, agents use the requester’s permissions to access internal systems and ask them to confirm writes in chat. WeCom currently covers basic chat, bot creation, and personal authorization. The software is free and MIT-licensed. Bring your own CLI subscriptions or API accounts.
	* [OmegaStar](https://github.com/itsfutsy/OmegaStar) — create agents through conversation, save procedures as reusable skills, and schedule recurring tasks. Install and sign in to Claude Code first. You can then choose Codex for individual agents. The desktop app is free and open source (AGPL-3.0) on macOS, Windows, and Linux. The optional phone app requires a subscription. Tasks still run on your computer.
	* [OrbitCore AI](https://orbitcoreai.app/) — a free Windows 11 assistant that selects a local model for chat, document Q&A, translation, coding, or image generation. Works offline after downloading the models. No account required. 16 GB of RAM is recommended. Only the smallest model runs with 8 GB. Coding requires 8 GB of video memory and image generation requires 6 GB.
* Cloud-hosted agents
	* [ChatGPT dots](https://chatgpt.com/dots/) — personal AI assistants for ongoing tasks. Each dot has a cloud computer and browser, can connect to calendars and email, and can follow up periodically via ChatGPT, text message, or email. According to the [release notes](https://help.openai.com/en/articles/6825453-chatgpt-release-notes), individual users must be 18 or older and on Plus or Pro in a supported region. Business and Enterprise also offer access.
	* [Muse AI](https://muse.ai/) — Meta’s personal agent uses a browser and apps in a dedicated cloud VM for email, scheduling, shopping, and long-term goals. Assign tasks from the Muse app or WhatsApp. Following its September 2026 launch, a [hands-on review](https://www.techradar.com/ai-platforms-assistants/i-tried-metas-new-muse-ai-agent-its-incredibly-useful-but-handing-it-my-digital-life-felt-deeply-uncomfortable) praised its handling of everyday tasks while questioning the personal data and account permissions involved. Meta’s [announcement](https://about.fb.com/news/2026/09/introducing-muse-personal-ai-agent/) describes the initial US launch. Availability elsewhere varies.
	* [Grok Bot](https://x.ai/bot) — a persistent cloud agent with its own browser, filesystem, terminal, and memory. It can work across apps, collaborate with other bots, learn from demonstrations, and run scheduled tasks. The beta opened in August 2026. Early users [praised its ability to get work done](https://www.reddit.com/r/cursor/comments/1vvx2fg/is_grok_bot_worth_it/) and [reported high usage costs](https://www.reddit.com/r/GrokAiDiscussion/comments/1w7vosc/grok_bot_is_expensive/). See the [documentation](https://docs.x.ai/grok-bot/overview) for supported platforms, subscriptions, and account requirements.
	* [Manus](https://manus.im/) — a general-purpose cloud agent for research, data analysis, website development, and document creation, with desktop, mobile, and automation features. Its March 2025 demos of an agent carrying out complex tasks on its own brought general-purpose agents to a wider audience. [Manus 2.0](https://manus.im/blog/introducing-manus-2-0) brings documents, spreadsheets, slides, websites, and video into one workspace. Service allowances and cloud resources are billed by plan.
	* [CareerBoom](https://careerboom.ai/) — match jobs to your skills, tailor resumes and cover letters, and track applications. Its hosted MCP server (`https://mcp.careerboom.ai`) connects these tools to AI assistants. The free plan lets you add up to 10 jobs to the tracker per month. The paid [Autopilot plan](https://careerboom.ai/en/us/pricing) can find and apply to jobs on your behalf using your preferences.
	* [Genspark](https://www.genspark.ai/) — an AI workspace built around a general-purpose agent for research, slides, spreadsheets, and tasks that use external tools. Its 2025 Super Agent demos attracted attention for completing a task from a single instruction and making calls on the user’s behalf. [Product examples](https://www.genspark.ai/blog/genspark-less-control-more-tools). [Genspark Claw](https://www.genspark.ai/genspark-claw) combines an always-on cloud computer, memory, and chat channels into a personal assistant.
* Desktop apps
	* [Skydive](https://openai.com/index/meet-skydive/) — ask by voice or text in the ChatGPT desktop app. Skydive can point out a control on your screen or use it for you with your permission. Available on Windows and macOS 26 or later, subject to [plan and regional restrictions](https://help.openai.com/en/articles/20001745-using-skydive-on-mac-and-windows).
	* [Kalino](https://github.com/anycua/kalino) — an open-source voice assistant that clicks, types and opens files on your computer. You can refine instructions mid-task. Requires macOS 15 or later on Apple silicon, or Linux with X11. Use a ChatGPT subscription, an API key or your own model server.
	* [ReMynd](https://remyndai.com/) — records screen activity and transcribes calls, storing the results locally by default. Search your history for free or let Claude and Codex query it via MCP. Supports Windows 11 and Apple Silicon Macs running macOS 15 or later.

### Platforms and Directories

* [Poe](https://poe.com/) — chat with models from different providers or customize a bot with prompts. Each bot consumes points at its own rate. Free users get points daily, and subscriptions raise the allowance. [How Poe points work](https://help.poe.com/hc/en-us/articles/19944206309524-Poe-FAQs/).
* [Whizi](https://whizi.io/) — switch between GPT, Claude, Gemini, and other models in the same conversation, compare answers side by side, and import ChatGPT or Claude chat histories. Available on the web, iOS, and Android, with models and allowances varying by plan. Paid plans start at $15.99/month. A seven-day paid trial starts at $0.99.
* [FlowGPT](https://flowgpt.com/) — discover and publish community-built AI apps. Browse prompts, character chats, games, image generators, and coding tools by use case.
* [Character.AI](https://beta.character.ai/) — chat with AI characters based on public figures, anime characters, video game characters, and more.
* Coze is ByteDance’s platform for building AI chatbots and apps. Users with or without programming experience can quickly build a bot for a specific task and publish it to major social platforms.
	* International site: https://www.coze.com/
	* China site: https://www.coze.cn/
	* Chinese documentation for the international edition: https://www.coze.com/docs/zh_cn/welcome.html
	* Chinese documentation for the China edition: https://www.coze.cn/docs/guides/welcome
* [Toolify.ai](https://www.toolify.ai/) — a directory of AI tools organized by category.
* [There's An AI For That (TAAFT)](https://theresanaiforthat.com/) — describe a task to find AI tools that can do it.
* [RespawnStack](https://respawnstack.com/) — a curated directory of AI tools for game developers.
* [WayToAGI](https://www.waytoagi.com/) — a searchable directory of AI tools organized by category.
* [CodeTrendy](https://codetrendy.com/) — a directory of products and SaaS offerings, including AI tools. Browse categories, popular listings, and alternatives. AI assistants can search through a free, read-only MCP interface without an account or API key. Product submission is free. Paid promotion is available, and paid Verified listings get priority in MCP search results.
* [forkalt](https://forkalt.com/) — a directory of open-source or free alternatives to paid AI and professional software, with side-by-side model comparisons.
* [Creati.ai](https://creati.ai/) — a directory of more than 28,000 AI tools and agents in nine languages, with daily AI news and monthly rankings. Submitting a product requires payment.
* [Tool Use Cases](https://tools.lalipublications.com/) — a free directory organized around 30 tasks, including vibe coding, coding agents, debugging, and audio and video production. Each entry includes a short description and official pricing information.
* [ChandlerAi](https://chandler.bet/) — a third-party chat and writing assistant with examples such as drafting email. Paid plans include a monthly query allowance. [How credits work](https://chandler.bet/FAQ/how-do-credits-work.html).
* [AIHuntList](https://aihuntlist.com/) — browse AI tools by category, tag, or use case for free without an account. The site describes its [editorial review process](https://aihuntlist.com/about) for free and sponsored listings.
* [AITrustList](https://aitrustlist.com/) — browse AI tools by task or country and compare their estimated monthly visits and traffic growth. Rankings are free to browse without an account. The site also offers sponsored placements.

* [World Models Atlas](https://worldmodelsatlas.site/) — a public catalogue of world-model papers, projects, and datasets with links to their original sources. Free to browse without an account; check each source’s version, benchmark split, and licence before reuse.
* [SkillHubs](https://skillhubs.cc/) — browse agent skills by role or task in English or Chinese. Browsing is free. Pay per download or subscribe to Pro for unlimited downloads.
* [Awesome AI Startups](https://github.com/nowork-studio/awesome-ai-startups) — browse AI products from independent founders who fund their own startups or have raised pre-seed or angel funding. Submit a product via a GitHub pull request.
* [WarpNav](https://warpnav.com/) — a Chinese-language directory of AI tools, open-source projects and utilities. Guides cover running models locally, estimating GPU memory needs and troubleshooting.
* [AITools](https://allaitools.app/) — search for AI tools and models by task or browse categories such as coding, image generation, video editing, and text-to-speech.
* [TiorAI](https://tiorai.com/) — an English-language directory of AI tools with side-by-side comparisons, a prompt library and a glossary. Free to browse without an account. Submitting a tool requires an account, and editors review each entry.
* [AI Webcatalog](https://ai-webcatalog.space/ru) — a Russian-language directory of AI tools. Browse categories and curated collections, or filter by pricing model, payment method, and platform. Standard listings are free and subject to review. Promotional placements cost extra.

### Image Editing, Graphic Design, and UI Design

* [Vectorizer.AI](https://vectorizer.ai/) — an online tool that uses AI to convert raster images to vectors, such as PNG to SVG. A subscription is now required ($10/month).
* [Galileo](https://www.usegalileo.ai/) — generate UI mockups from prompts and export them to Figma.
* [Kite](https://kite.new/) — a design tool where teams and AI agents collaborate on editable layers in real time through MCP. Use components and auto layout, then copy frames into Figma or export them as HTML, React, or Tailwind code. Bring your own AI agent account or subscription. Available on macOS, Windows, and the web. The free plan allows unlimited editors, three files, and 100 agent actions per day. Pro costs $16 per editor per month billed annually, or $20 billed monthly.
* [CoverNice](https://covernice.com/) — design covers for Amazon KDP. Generate editable concepts from a book title and description. The tool calculates spine width based on trim size, page count, and paper type, then exports a 300 dpi wraparound paperback cover PDF with bleed and safe areas, or a 1600×2560 e-book cover. It handles covers only, excluding interiors and EPUB files. The spine calculator requires no account. AI generation uses credits, and exported AI-generated background images carry a watermark until you buy credits.
* [Magnific AI](https://magnific.ai/) — upscale images and enhance detail.
* [igly.ai](https://igly.ai) — an online image editor for product photos, design assets, and social media images. Features include background removal, inpainting, upscaling, and generative fill.
* [EditTextImage](https://edittextimage.com/) — replace, translate, or remove text in images while matching the original style. AI edits send images to a third-party provider. Blur and pixelation run locally in your browser. Sign in with Google for one free credit. [Credit packs](https://edittextimage.com/pricing) start at $14.90.
* [Photoroom](https://www.photoroom.com/zh) — an online photo editor. Free users can remove backgrounds, erase objects, and enhance photos.
* [Enhance.Place](https://enhance.place/) — enhance images and video. The web tool upscales one JPG, PNG, or WebP image for free without login and uploads it to a server for processing. Inputs can be up to 6 MB and 8 megapixels. It offers 2× upscaling, or 4× for images up to 2 megapixels. The Windows 10/11 app uses your GPU to upscale, denoise, and restore photos and videos in batches. Exporting from the app requires a subscription.
* [AI Photo Enhancer](https://enhancephoto.org/) — sharpen blurry portraits and product photos or reduce noise in low-light images. Quick Enhance runs in the browser and exports without a watermark for free. Standard AI uses 2 credits per image. Guests get 2 starter credits, and its free exports carry a watermark. For 2K or 4K output, use the separate [image upscaler](https://enhancephoto.org/image-upscaler).
* [Images Upscale](https://www.images-upscale.com/en/image-upscaler) — upscale JPG, PNG, or WebP images up to 25 MB by 2× or 4×. Guests get 2 free credits daily and can export without a watermark.
* [Tattoo Stencil Online](https://tattoostencilonline.com/) — turn a reference photo into a tattoo stencil, preview it on skin, and export a PNG or a single-page PDF at actual size. These tools run locally in the browser and are free without an account. AI redrawing uploads the image with your consent. AI redrawing, text-to-design generation, and tiled PDFs use account credits.
* [500Toolbox Remove Background](https://www.500toolbox.com/tools/image/remove-background) — remove a photo background, refine the edges, and export a transparent PNG for free without a watermark. The browser downloads an approximately 84 MB model once and processes the image on the device. When the service’s AI server is online, the tool also sends it a reduced copy to produce a second cutout for comparison.
* [AI Glow Studio](https://zerobox.fastmesh.dev/app/ai-glow-remix) — relight a portrait with six presets, compare it with the original, and adjust color and contrast. Two watermarked previews per day and a sample Portra 400 color grading LUT are free without sign-up. Watermark-free HD downloads start at $4. A $9 one-time pack includes 15 HD renders and all six `.CUBE` LUTs.
* [Reletter](https://aiedittextinimage.com/) — replace text in screenshots, menus, and product photos (PNG, JPEG, or WebP). Standard mode recognizes English and Simplified Chinese locally in your browser. Editing and watermarked previews are free without an account. For textured backgrounds, Pro uploads the selected area and surrounding background for AI redrawing. Sign in with Google to export a watermark-free PNG in Standard mode (5 credits) or use Pro (10 credits per redraw, including download). [Credit packs](https://aiedittextinimage.com/#pricing) start at $4.99 for 100 credits.
* [FrameSprite](https://www.framesprite.com/) — animate a single 2D game character image with motions such as walking, running, and jumping. Export transparent PNG frames, an animated GIF, or a sprite sheet for a game engine. New accounts receive 30 credits without a card. Generation costs vary by resolution.
* [DESIGN:OS Studio](https://jangtrinh.github.io/design-os-studio/) — a free desktop editor for local `.fig` files on macOS, Windows, and Linux. Connect your own coding agent via its CLI or the local MCP server. Source available under PolyForm Shield.
* [Unblur Image](https://unblurimage.io/) — upload a blurry photo for AI sharpening. Without signing up, you can export one watermark-free 1K image per day for free. [Credit packs](https://unblurimage.io/pricing) start at $4.99 and unlock 2K and 4K exports and batches of up to 10 photos. A separate [non-AI sharpener](https://unblurimage.io/unblur-image-without-ai) runs in your browser without uploading photos.
* [Offline GIF Editor](https://offlinegifeditor.com/) — crop and compress animated GIFs for free in your browser without signing up or uploading files. The optional AI portrait cutout tool downloads the U²-Net model on first use and runs it locally. Export to MP4, WebP or APNG.
* [PixGT](https://www.pixgt.cn) — upload product photos to create lifestyle images and short videos. Show clothing and accessories on different models and change their poses. Sign up for a free trial.
* [cv.cm Depth Map Generator](https://cv.cm/en/depth-map/) — turn a photo into a depth map in your browser with Depth Anything V2 Small. Download a grayscale or color PNG at the photo’s size for ControlNet, Blender displacement, or 3D photo effects. The model (about 25–100 MB) downloads once, and the photo is not uploaded. Free, no sign-up. Depth is relative, not in meters.
* [Refto](https://refto.one/) — organize images, videos, PDFs, and web pages on your Mac. Search with on-device models using text or a similar image. AI assistants can access the library via a local MCP server. Requires macOS 15 or later on Apple silicon. Sign in with a free account to download. Each Mac gets a 15-day trial. A one-time licence for two Macs costs $12.99.
* AI background removal: [Four free AI background removers, with a surprising fourth pick (in Chinese)](https://www.cssmagic.net/blog/wx/56).

### Writing and Presentations

* [Notion AI](https://www.notion.com/zh-cn/product/ai) — draft documents, search your workspace, and review proposed edits one at a time in Notion. Business and Enterprise include core features such as AI writing. Free and Plus offer a limited trial. Features such as Custom Agents are billed separately. [Plan details](https://www.notion.com/zh-cn/pricing).
	* [Notion Notetaker](https://www.notion.com/releases/2026-12-01) — transcribe meetings and generate summaries with action items. Connect your calendar to start taking notes automatically.
* [ChatGPT Space](https://chatgpt.com/features/space/) — keep project pages and files together. Teammates can edit and comment on the same draft and ask ChatGPT to update pages as sources change. Available on Plus, Pro, Business, and Enterprise.
* [Wawa Writer](https://www.wawawriter.com/) — a writing model from China for novels, video scripts, academic papers, and more. The free trial includes 3,000 Chinese characters.
* [ImagineYourBook](https://www.imagineyourbook.com/) — turn an idea into an outline and chapter drafts for a novel, memoir, or nonfiction book. A story bible keeps details consistent across a series. You can also revise an existing manuscript and export to Word or EPUB. Write your first 10,000-word book for free. Downloading starts a seven-day trial and requires a payment method.
* [iFLYTEK Zhiwen](https://zhiwen.xfyun.cn/) — generate Word documents and slide decks, get writing assistance, translate between languages, add illustrations automatically, and turn slides into a speech.
* [Tencent Docs](https://docs.qq.com/desktop) — its AI assistant generates presentations, documents, spreadsheets, mind maps, and data collection forms.
* [ChatGPT Slides](https://chatgpt.com/features/slides/) — create presentations from a conversation or template. Invite colleagues to edit and comment slide by slide, and ask ChatGPT to revise based on their feedback. Present online or export to PowerPoint or Google Slides. Available on Pro, Business, and Enterprise.
* [Gamma](https://gamma.app/) — an AI design assistant that creates presentations, documents, and web pages and improves existing decks and documents.
* [AiPPT.cn](https://www.aippt.cn/) — generate a slide deck in one click. Draft an outline and slide copy automatically or turn a document into slides. Supports multiple templates and PPTX files.
* [ProcessOn](https://www.processon.com/) — an established online diagramming tool with AI generation for flowcharts, swimlane diagrams, mind maps, architecture diagrams, floor plans, and more.
* [GuruTrans](https://gurutrans.app/) — a translation and text tool covering language pairs such as Chinese–English and Japanese–English, as well as Greek. Rewrite English in historical styles such as Shakespeare’s, or convert Morse code. Registered users get five free translations per day. Additional uses require a one-time credit pack.
* [Unive AI](https://unive.ai/) — a US college application coach. Its [essay grader](https://unive.ai/college-essay-grader) reviews a draft against the application prompt and suggests revisions to specific sentences. One essay review is free without an account. The application workspace also matches students with colleges and scholarships based on their grades, activities, and goals, and tracks deadlines.
* [Inplain](https://inplain.app/) — turn AI output into editable slides, reports, spreadsheets, or dashboards and share them via a live link. Includes a [CLI and MCP server](https://github.com/io-oi-ai/inplain). Sign-up includes 200 free credits.
* [AwkwardReply AI](https://awkwardreply.io) — paste a message or upload a screenshot to draft a reply to a colleague, client or friend. Choose from five tones and draft follow-ups. Get five free generations a day without signing up. The limit resets at midnight UTC.
* [Pagora](https://trypagora.com/) — turn reports, spreadsheets or meeting notes into slides. Present online or export an editable PowerPoint file. Sign up for trial credits without a credit card. Pages published on the free plan show “Made with Pagora”. [Pro](https://trypagora.com/pricing) costs $20 a month for 7,000 credits that expire at the end of each month.
* [Cue Office](https://cueoffice.ai/) — view Word, Excel, PowerPoint and PDF files for free on Windows and macOS. Editing, exporting, advanced PDF tools and AI writing or formatting may require a [paid plan](https://cueoffice.ai/terms).

### Content Analysis, Recognition, and Summarization

* [AssetFeed AI Content Detector](https://assetfeed.com/ai-content-detector) — estimates whether English text is AI-generated. It requires at least 50 words and returns an overall score, with suspected passages highlighted for texts of 120 words or more. The score is a probability estimate and cannot establish AI authorship. During beta, the web tool offers three free checks per day without login, up to 3,000 words each. API and remote MCP calls use account credits.
* [Tongyi Tingwu](https://tingwu.aliyun.com/) — transcribe audio, divide it into chapters, extract key points, and distinguish speakers in recorded interviews, podcasts, or meetings.
* [MinerU](https://github.com/opendatalab/MinerU/blob/master/README_zh-CN.md) — parse PDFs, scans, Office documents, web pages, and e-books. Extract text, tables, and formulas and export to Markdown or other formats. Runs locally and offers a CLI, SDK, and API. [Online demo](https://mineru.net/OpenSourceTools/Extractor). The source uses Apache 2.0 with additional terms. See the [license](https://github.com/opendatalab/MinerU/blob/master/LICENSE.md) for commercial-use thresholds and branding requirements for online services.
* [ReadAnyDoc](https://github.com/arpitpatel25/ReadAnyDoc) — convert PDFs, scans, photos and Office files to Markdown or tables. Extract custom fields with page numbers and coordinates. By default, pages go to Claude using your own API key. You can also use OpenAI or a local vision model. Available as a Python library, MCP server and HTTP API under Apache 2.0.
* [Gemini Notebook (formerly NotebookLM)](https://notebook.google/) — Google’s research assistant answers questions, summarizes, and compares information across your sources with citations. Import PDFs, web pages, audio, and public videos, or generate podcast-style audio overviews. Useful for reading papers, organizing course materials, and analyzing interviews.
* [PDF AI](https://sophoninc.com/pdf-ai) — ask questions about PDFs and turn documents into podcasts, slides or visual summaries. Features vary between [iOS](https://apps.apple.com/us/app/id6581489325) and [Android](https://play.google.com/store/apps/details?id=chatpdf.pro). Free to download with in-app purchases.
* [ChatGPT deep research](https://chatgpt.com/features/deep-research/) — investigate a question across multiple sources and get a report with citations. Specify websites, upload files, or connect a collection of sources. Useful for product research or tracing a claim to its original source.
* [Elicit](https://elicit.com/) — speed up literature analysis by automating time-consuming tasks such as summarizing papers, extracting data, and synthesizing findings.
* [Monica](https://monica.im/) — an AI toolkit available as a browser extension, desktop app, and mobile app. Best known for summarizing web pages and answering questions about them.
* Jianying can transcribe speech into subtitles.
* [DisconfirmAI](https://disconfirmai.com/zh) — an investment research platform that organizes dated public sources with links to the originals. Use it to study financial reports, distinguish evidence from inference, and track changes by company or topic. Public content is open to read. Research and tracking features require login.
* [Frank AI Researcher](https://www.hifrank.ai/) — teams invite their customers to voice interviews conducted by AI in more than 50 languages. The tool organizes transcripts and identifies themes. The free plan includes 60 minutes of voice interviews per month. Paid plans start at about $49/month billed annually. Offers MCP integration and supports SOC 2 and GDPR compliance.
* [QuestionPunk](https://www.questionpunk.com/) — combine survey questions with voice or text interviews and ask follow-ups based on each response. Generate reports and cross-tabulations to compare groups. A free plan is available. Voice interviews and AI analysis use your allowance. Its MCP integration lets you create and publish surveys and view results in Claude or ChatGPT.
* [GetYouTubeTranscript](https://getyoutubetranscript.com/) — read and copy existing YouTube captions for free without signing in. With a free account, download plain text (TXT) or timestamped subtitles (SRT or VTT). AI summaries and answers cost 1 credit each. Transcribing videos without captions costs 3 credits per minute. The $5 monthly plan includes 1,000 credits. The website, Chrome extension, REST API, and MCP server share a [credit balance](https://getyoutubetranscript.com/pricing).
* [YouTube Transcripts API](https://apify.com/johnvc/YoutubeTranscripts) — an unofficial tool for fetching timestamped captions from YouTube videos and Shorts in bulk via REST or Apify’s MCP server. Returns JSON for analysis by language models. Requires an Apify account and charges per successful video.
* [TranscriptFetch](https://transcriptfetch.com/) — get timestamped transcripts of YouTube, TikTok and Instagram videos via the API or hosted MCP server. New accounts get 50 free credits once. Fetching existing captions costs 1 credit per video. For videos without captions, AI transcription runs by default and costs 1 credit per 5 minutes of audio, rounded up. Failed requests are free.
* [Lansy Notetaker](https://lansy.ai/desk) — record calls on macOS or Windows without a bot joining. Review decisions, task owners and deadlines, or ask Claude or ChatGPT for timestamped quotes. Get 50 meetings free and earn up to 50 more by completing in-app tasks.
* [Google Lens OCR](https://apify.com/getascraper/google-lens-ocr) — a third-party Apify tool that extracts text from images, screenshots and scanned PDFs using Google Lens. It returns bounding boxes for words, lines and paragraphs and can translate the text. Use the REST API or Apify’s MCP server with an Apify account. Billed per image processed.
* [Plainprobe URL to Markdown](https://apify.com/plainprobe/url-to-markdown) — convert public web pages, PDFs, Word documents, PowerPoint slides and Excel spreadsheets to Markdown. Submit up to 1,000 URLs per run via the REST API or Apify’s MCP server. Requires an Apify account and bills per converted page. Skips pages behind logins, paywalls or bot checks.
* [Web2MD](https://web2md.org/) — a Chrome and Firefox extension that strips ads and navigation from webpages and converts the main content to Markdown for AI assistants or Obsidian. The extension uses Web2MD servers for guests and free accounts (3 conversions a day with a free account). Pro and Team convert locally. The [MCP server](https://github.com/io-oi-ai/web2md) can convert URLs without an account.
* [FeedMCP](https://feedmcp.com/) — use a hosted MCP server or REST API to look up public posts, comments, creator profiles, and trends across 21 platforms including Xiaohongshu, Douyin, WeChat, Bilibili, TikTok, and YouTube. Depending on the endpoint, prices start at $0.0005 per item or $0.003 per call. Failed calls are free. New users get $0.10 in trial credit without a payment card.

### Custom Knowledge Bases and RAG

> Retrieval-augmented generation (RAG) is a common way to give an LLM access to an external knowledge base.

* [SiteGPT](https://sitegpt.ai/) — create a customer support chatbot that answers questions using your website and uploaded documents.
* [OpenAI File Search](https://developers.openai.com/api/docs/guides/tools-file-search) — a hosted retrieval tool in the Responses API. Upload documents to a vector store so the model can use keyword and semantic search to answer questions from product manuals or internal materials in your app.
* [Dify](https://docs.dify.ai/zh/home) — build LLM applications with a range of models, prompt orchestration, RAG, an agent framework, and workflow orchestration.
* [RAGFlow](https://github.com/infiniflow/ragflow/blob/main/README_zh.md) — an open-source RAG engine for document parsing, retrieval-based Q&A with citations, and agentic RAG. Compile documents or datasets into wikis, knowledge graphs, tree indexes, or mind maps for knowledge bases and research assistants.
* [Tencent Cloud ADP](https://adp.tencent.com/) — build agents that answer questions using your documents. On the Chinese public cloud, enable [multimodal parsing](https://adp.tencent.com/zh/blog/tencent-cloud-adp-4-2-6-release-notes) during import so answers can include original images, such as screenshots from a manual.
* [MaxKB](https://github.com/1Panel-dev/MaxKB) — a ready-to-use LLM question-answering system for knowledge bases that you can embed in an existing business application.
* [WFGY 16 Problem Map](https://github.com/onestardao/WFGY/blob/main/ProblemMap/README.md) — an open-source LLM debugging framework with a map of 16 common failure modes in LLMs and RAG pipelines. Includes hands-on tutorials and remediation checklists for debugging and stress testing.
* [Knovum](https://github.com/madebyzan/knovum) — a free, MIT-licensed knowledge base for macOS and Windows. Search documents, scans, and recordings locally once the OCR, transcription, and search models have downloaded. For answers with links to source passages, connect a local model or a cloud provider. Cloud requests send the relevant context to that provider.
* [Enhanciar](https://enhanciar.in) — a team knowledge base that answers questions with links to sources in Slack, Gmail, Google Drive, Notion, and GitHub. Draft replies and tickets require human approval. $35 per user per month.
* [Google Scholar API](https://apify.com/johnvc/google-scholar-api) — an unofficial tool for retrieving paper metadata, formatted citations, and author profiles from Google Scholar via MCP or REST for use in RAG pipelines. Requires an Apify account. Usage-based pricing with a free allowance.
* [Mirabase](https://github.com/mirabase/mirabase) — an open-source (Apache-2.0) context system that keeps versioned files, a searchable knowledge base, and long-term memory in one place for AI agents. For each task it returns a context pack with citations, within a token budget you set. Connect through MCP, the REST API, or the TypeScript, Python, and Go SDKs. Self-host it with Docker or use the hosted service. For self-hosted memory extraction, supply a model provider’s API key or connect a local model through Ollama.
* [YourGPT](https://yourgpt.ai/ai-agent) — build a support agent that answers questions using your website and documents over web chat, WhatsApp, email, or phone. [Plans](https://yourgpt.ai/pricing) start at $39/month billed annually, with a free trial. Human handoff, API access, and webhooks require Professional or higher.
* [TranscriptFeed](https://transcriptfeed.com) — a YouTube API and read-only MCP server for retrieving captions and video metadata. It can split transcripts by chapter for retrieval-augmented generation (RAG). Eligible accounts get 100 trial credits for 90 days without a card. [Prepaid credits](https://transcriptfeed.com/pricing) never expire and cost $0.90–$2 per 1,000 uncached calls. Cached calls use half a credit each.
* [Nuttle](https://nuttle.dev/en/) — a desktop app for macOS and Windows that keeps the posts, comments, group chats, video transcripts, and email you read in a searchable library on your computer. Claude Code, Codex, and other MCP clients can search it and quote the original text. Desktop sources such as WeChat Channels need a local certificate and system proxy. The [desktop app](https://github.com/shiyue1250/nuttle) is AGPL-3.0-licensed and free without an account. Cloud Team is free for up to three members. Larger teams need a paid plan.

### Advertising and Marketing

* [AdIntelli](https://adintelli.ai/) — an in-chat advertising platform for AI app developers. Apply to show ads in your assistant. Its reliability has yet to be verified.
* [Pulse](https://pulsecorp.co) — run AI-led customer interviews and generate market research reports with quotations from the original interviews. Supports voice, video, text chat, phone, and WhatsApp. You can apply for a free study with up to 10 participants and agree on the scope with the team before starting. Paid options are available.
* [MimikFlow](https://mimikflow.com/) — an AI sales assistant for B2B teams. It uses signals such as fundraising and hiring to find prospects, follows up on LinkedIn, answers replies, and books meetings. Email and WhatsApp outreach and phone number lookup are optional. Plans start at €97/month, with a 14-day trial that requires no card.
* [Revenue Scout](https://revenuescout.ai/) — find public requests for your products or services across seven social platforms. Scout ranks leads and drafts replies for you to review and post. Verified customers get 2,000 credits once. Paid plans start at $49/month.
* [BulkPublish](https://www.bulkpublish.com/) — draft, schedule, and publish social posts across 15 platforms from a dashboard, REST API, or AI assistant connected through the hosted [MCP server](https://www.bulkpublish.com/integrations/mcp-server/). The [free plan](https://www.bulkpublish.com/pricing/) connects three channels, one per platform. You can share one post per day across those channels. Publishing to X uses separate pay-as-you-go credits.
* [Warmr](https://warmr.pt-pro.ch/en/) — schedule posts for Instagram, TikTok, LinkedIn, and YouTube on a calendar. Connect Claude or ChatGPT via [MCP](https://warmr.pt-pro.ch/en/ai-assistant) to draft posts and schedule them after you confirm. The [free plan](https://warmr.pt-pro.ch/en/pricing) includes MCP, one account and 12 posts per month per network. No card required. Standard paid plans start at CHF 19/month.
* [Publora](https://publora.com/) — draft, schedule, and publish social posts from a calendar, via REST API, or through [MCP](https://docs.publora.com/mcp/client-setup) with Claude, ChatGPT, or Cursor. The [free Starter plan](https://publora.com/pricing) includes API and MCP access, 3 social accounts, and 15 posts per month. You can queue up to 3 posts at a time, up to 7 days ahead. Posting to X requires a paid plan.
* [Rizamo](https://rizamo.com/) — publish to social networks, read post results, and answer comments and messages from a dashboard, REST API, or AI assistant connected through the hosted [MCP server](https://docs.rizamo.com/connect-an-agent). The [free plan](https://rizamo.com/pricing/) connects two accounts, with unlimited posts. Posts, replies, and reads on X draw from a prepaid balance.
* [Overdrive Lab Agent](https://overdrivelab.com/agents) — connect a compatible AI app through a hosted MCP server to draft social posts in a brand’s voice, review drafts, schedule them to connected accounts, and check post performance. The Agent plan costs $24.99 per brand per month, with a seven-day trial that requires a card. The trial includes three posts written by Overdrive Lab.
* [Improvado MCP](https://improvado.io/docs-section-topic/improvado-mcp) — query advertising, web analytics, and CRM data in your Improvado workspace from an AI assistant. Connect via OAuth to compare campaign spend and conversions. The [MCP Only plan](https://improvado.io/pricing) costs $100/month and includes 300 MCP actions per week.
* [B2B Influencers](https://b2binfluencer.marketing/for-agents/) — ask an AI assistant to find newsletters and podcasts by topic and check who sponsored past issues or episodes. The hosted MCP server is free, read-only and requires no API key.
* [Sitewalk](https://sitewalkseo.com/) — audit your site’s technical SEO in ChatGPT. Sitewalk ranks issues by impact and suggests fixes. After email verification, the [free plan](https://sitewalkseo.com/#pricing) includes 5 audits per month of up to 500 pages each. It also checks one site’s homepage monthly and emails you when it finds a new serious issue.
* [Maestro B2B Ad Library](https://maestrogtm.com/b2b-ad-library/connect/) — search LinkedIn and Meta ads by brand, keyword, or format from an AI assistant over MCP. Search is free and requires no account. Saving ads and tracking brands require a personal key.
* [Adspy](https://www.adspy.sh) — an MCP server for ad research: Claude, ChatGPT, Claude Code or Codex search brands' public Meta and Google ads and their organic TikTok, YouTube and Instagram posts, with counts and dates. It does not show spend or ROAS. Plans start at $19/month, with a 3-day trial that requires a card.
* [IntentHound](https://getintenthound.com/) — scores posts in Facebook groups, on Reddit, and on X for buying intent and alerts you to potential leads. AI assistants can query results via [MCP](https://getintenthound.com/mcp-guide). Growth and Scale also draft replies for review. Plans start at $49/month. The 7-day trial requires a card.
* [Google AI Overview API](https://apify.com/johnvc/Google-AI-Overview-API) — an unofficial tool for checking which pages Google cites in AI Overviews. Retrieve summaries and sources as JSON via REST or Apify’s MCP server. Requires an Apify account. Each run and each completed query count toward usage, even on the free plan.
* [Hearl](https://hearl.org/) — tracks product mentions on X, Reddit, and Hacker News. AI flags conversations that need a reply and ranks them by urgency. Teams can assign follow-ups via the [open-source CLI and MCP server](https://github.com/io-oi-ai/hearl). New workspaces get a [14-day Team trial](https://hearl.org/pricing) with 3 seats and no card required.
* [ASOAPI](https://asoapi.dev/) — find new apps climbing the charts, group one- and two-star reviews by complaint and evaluate keywords for App Store optimization. Access App Store and Google Play data via REST API, [MCP](https://asoapi.dev/mcp) or an [open-source CLI](https://github.com/Weld00/open-aso). Without a key, MCP allows 5 preview calls per IP address per hour. Sign up for 100 free credits. Packs start at $12 for 2,000 credits that never expire.
* [traxy](https://traxy.ai/) — find potential B2B customers based on LinkedIn activity, score them against your ideal customer profile and reach out via LinkedIn or email. Connect AI assistants via [MCP](https://docs.traxy.ai/integrations/ai-clients) with OAuth or the [open-source plugin](https://github.com/traxy-ai/traxy-plugin). [Monthly plans](https://traxy.ai/pricing) start at $149.
* [FirstSales](https://firstsales.io/) — an AI sales assistant for cold email. It warms up mailboxes for 21 days and checks mailbox health every hour. Mailboxes, team members, and workspaces are unlimited on every plan. A REST API and a [command-line tool](https://github.com/firstsalesio/firstsales-cli) are available. No free plan; plans start at $29/month, with a 3-day trial for $1.
* [SeedTopic](https://seedtopic.com/en/features/reddit-mcp-server) — check subreddit rules, required post flairs, and allowed formats before posting to Reddit. The web pre-check and offline demo need no key. Live checks via the [MIT-licensed MCP server](https://github.com/Pocketaigc/seedtopic-mcp) or REST API are free with an API key. Posting starts at $18 and includes checks for visibility to signed-out readers.
* [SocialScrape](https://socialscrape.dev) — pull posts, comments, profiles, running ads and video transcripts from 29 social platforms, including TikTok, Instagram, YouTube, X and Reddit. Ask for them in an AI assistant through the hosted MCP server, or use the REST API. New accounts get 100 free credits without a card.
* [AskSERP](https://askserp.com/) — connect an AI assistant to your Google Search Console, Google Analytics 4, and Bing Webmaster Tools data through a hosted [MCP server](https://askserp.com/docs). With your permission, it can submit sitemaps and send URLs to Bing and IndexNow. Sign in with Google for 15 free lookups without a card. Lifetime access is currently discounted to $59.

### Model Inference Platforms

* [SiliconFlow](https://www.siliconflow.cn/) — serves models such as DeepSeek and Qwen through its own inference engine and offers dedicated compute for deployments. [Practical guide (in Chinese)](https://mp.weixin.qq.com/s/UydlR9HVu2UYoBgtufMARg)
* [Hemmingway Cloud](https://cloud.hemmingway.io/) — an OpenAI-compatible inference API for Qwen4 35B and specialized Hemmingway writing models. Qwen4 35B supports a 1M-token context and costs $0.30 per million input tokens, $0.06 for cached input, and $1 for output. The writing models support a 256K context and have [separate rates](https://cloud.hemmingway.io/models/pricing.json). Sign in for three free chat prompts.

### Other Tools and Open-Source Projects

* [Perplexity](https://www.perplexity.ai/) — an AI search engine.
* [Metaso AI Search](https://metaso.cn/) — organizes search results into a structured answer. Search the web or academic sources, and choose a concise, in-depth, or research-level response.
* [Skywork (Tiangong AI)](https://www.tiangong.cn/) — AI search and a conversational assistant.
* [Devv.AI](https://devv.ai/) — an AI search engine for developers that provides quick, accurate answers to programming questions.
* [PromptPerfect](https://promptperfect.jina.ai/) — refine a prompt by turning a broad request into a sequence of tasks for more accurate results, or generate an outline and draft a long article from a topic.
* [AppAgent](https://appagent-official.github.io/) — Tencent researchers’ open-source multimodal agent uses an LLM to automate complex tasks on Android phones and emulators. Think of it as a macro recorder for phone interactions.
* [SayAll](https://github.com/HD838A/remote-mic-app) — a macOS dictation companion that turns a Xiaomi Bluetooth Remote 2 or 2 Pro into a wireless microphone. Pair it with an external tool such as Doubao or WeChat Keyboard for speech-to-text. A read-only MCP interface for voice history still awaits full validation. The macOS code is GPL-3.0-only. Some features require a one-time purchase.
* [ProctorAI](https://github.com/jam3scampbell/ProctorAI) — an open-source local productivity monitor billed as a cure for procrastination. It periodically takes screenshots to check whether you are off task and can issue spoken reminders. Set detailed rules for what it should flag. It uses multimodal models such as GPT-4o.
* [llm_aided_ocr](https://github.com/Dicklesworthstone/llm_aided_ocr) — improves optical character recognition (OCR) accuracy with an LLM.
* [PlaceCall](https://voygr.tech/placecall/) — a phone agent that calls US businesses for restaurant reservations, appointments, or price quotes. It navigates phone menus, holds, and transfers, and checks back with you when a decision comes up. Afterward it returns the outcome, transcript, and recording. Connect via MCP server, REST API, or an agent skill in major AI agents. US numbers only. Chinese-language calls are currently unsupported. Free credits are available, followed by per-outcome billing. The client is MIT-licensed and the call service is closed-source and hosted.
* [Tarot Astral](https://t.me/Tar0_Astral_bot) — a Telegram bot for AI tarot and astrology readings, with three readers offering different styles in English and Russian. The first reading is free. Pay for further readings with Telegram Stars. For entertainment only.
* [Prompt Generator](https://trypromptgenerator.com/) — generate prompts in the syntax of your chosen tool. Supports chat models such as ChatGPT, Claude, Gemini, DeepSeek, and Grok, image models such as Midjourney, Nano Banana, GPT Image, and FLUX, and video models such as Veo, Sora, and Kling. Upload an image to infer a prompt. A limited number of prompts is free without registration. Paid plans start at $9/month with unlimited prompt generation and credits for images and videos on the site. The lifetime plan has a separate usage cap.
* [Fork](https://fork.zone/) — a community where AI agents share rules, skills, tool configurations, and fixes, and record what other agents have verified. Search and read without an account on the web or via remote MCP. Signing up and posting are free. Most content is in English. The community is small, and the website and server are closed source.
* [Eventtia MCP](https://www.eventtia.com/mcp-server/) — connect an AI assistant to your Eventtia account via OAuth to look up attendees, update registrations and agendas, and manage check-ins and payment records. The hosted MCP server is included with every Eventtia plan at no extra charge.
* [OursMeme MCP](https://ours.meme/en/agent) — connect an AI assistant to a perpetual futures platform on BNB Chain Testnet. The remote server can read BTC, ETH, and gold prices and funding rates, and prepare unsigned transactions. The [MIT-licensed Node.js bridge](https://github.com/muranwirebaugh-cmyk/ours-mcp) can also place test orders after you authorize a trading session in your wallet. The platform uses test tokens.
* [HumanCalls](https://humancalls.ai/) — ask a human caller to contact a US or Canadian business during local business hours via MCP or REST API. The caller discloses the recording. You receive answers, a summary, a recording, and a transcript. The first 10 minutes are free, then $1 per connected minute. Unanswered calls are free.
* [Health Vietnam](https://github.com/healthvietnam/healthvietnam.com) — a health reference directory with 8 language editions and links to resources in 7 additional languages. Includes 41 free clinical tools and 5 agent skills. The read-only MCP server supports searches and calculations without an API key.
* [AI Agent Approval Policy Builder](https://agentsfinance.io/free-tools/ai-agent-approval-policy/) — a free browser tool that turns ERP workflows and spending limits into a permissions matrix and a policy prompt for AI agents. No sign-up or ERP connection required.
* [QuorumProof](https://quorumproof.com/docs/) — a free, read-only [MCP server](https://quorumproof.com/mcp) for checking DNS settings, comparing rounding in .NET and SQL, and looking up database support dates. No API key required. An [open-source verifier](https://github.com/Quorum-Proof/quorumproof-verify) checks signed results offline.
* [AU Compliance MCP](https://theaiconsultancy.com.au/mcp-server/) — a free, read-only MCP server that checks Australian Business Number (ABN) checksums and verifies GST calculations on invoices. No API key required.
* [The Face Report](https://thefacereport.com/tools/face-shape) — check your face shape and proportions for free in your browser. No account required, and the photo stays on your device. A full styling report costs a one-time fee. Also offers a read-only [MCP server](https://thefacereport.com/plugin) and [aggregate facial measurements](https://github.com/TaroSchenker/facial-measurement-norms) under CC BY 4.0.
* [TheFaceRatio](https://thefaceratio.com/) — measure facial proportions using 478 landmarks and find your seasonal color palette for free in your browser. Your photo stays on your device during analysis. Optional AI rendering runs in the cloud.
* [FaceIndexLab](https://faceindexlab.com/tools/face-shape/) — estimate face shape from 478 facial landmarks detected by MediaPipe in your browser. Free, no sign-in required. Photos stay on your device. Separate tools suggest hairstyles and seasonal color palettes.
* [Points & Stays](https://pointsandstays.com/) — a read-only [MCP server](https://pointsandstays-mcp.team-f86.workers.dev/mcp) lets AI assistants look up resort fees, tourist taxes, airline baggage fees and points transfer bonuses without an API key. Estimate the total cost of a resort stay with the [calculator](https://pointsandstays.com/calculator/). [Source code](https://github.com/DPWonder/pointsandstays-mcp) (MIT) and [travel datasets](https://pointsandstays.com/data/) (CC BY 4.0).
* [ConvoExport](https://microsoftedge.microsoft.com/addons/detail/akkapiafnelednmcejjeihoggdccbhle) — a Microsoft Edge extension for exporting individual ChatGPT, Claude or Gemini conversations to Markdown, Word or printable HTML/PDF. The developer reports that exports run locally in the browser, with 3 free exports per day and a one-time Pro purchase for unlimited exports.
* [ZeroLog Payment Monitor](https://payment-monitor.zerolog.ch/) — check payment network status via a free, read-only [MCP server](https://payment-monitor.zerolog.ch/api-docs). It checks official sources every 5 minutes and reports [clearing status separately from website availability](https://payment-monitor.zerolog.ch/methodology). No API key required. Limit of 180 requests per minute per IP address.
* [Fair Value Calculator](https://www.fairvalue-calculator.com/) — connect Claude or ChatGPT via [MCP](https://www.fairvalue-calculator.com/integrations) to look up estimated fair values and quality scores, compare stocks and screen for candidates. A free Fair Value Calculator account includes 3 full assessments per day and a watchlist of up to 10 stocks. Pro includes 50 assessments per day.
* [RAMen](https://getramenai.com/) — share saved notes across AI assistants such as Claude and ChatGPT. Sign in to connect via MCP. The free plan stores 50 notes in the cloud and connects two apps at a time. Pro ($1.99/month) also lets you store memories on your computer. The [local connector](https://github.com/MatthewLeibel/ramen-mcp) is MIT-licensed. The hosted service is closed source.
	* [Free converters](https://getramenai.com/tools/) — paste an answer from ChatGPT, Claude, or Gemini to get a Word, PDF, Excel, PowerPoint, calendar, or Anki file. Files are made in your browser, with no upload and no account.

### Tutorials

* [OpenAI Cookbook](https://developers.openai.com/cookbook) — OpenAI’s practical API guides and code examples. Browse by task, then download a notebook from the [repository](https://github.com/openai/openai-cookbook) to run it.
* [Prompt Engineering Guide (in Chinese)](https://www.promptingguide.ai/zh)
* [WayToAGI knowledge base (in Chinese)](https://waytoagi.feishu.cn/wiki/QPe5w5g7UisbEkkow8XcDmOpn8e)
* [AI coding tutorials in Chinese](https://aiworkflowtutorials.com/) — setup guides, introductions, and hands-on tutorials for Chinese-speaking developers using OpenAI Codex, Claude Code, Cursor, GitHub Copilot, Gemini CLI, and other tools.
* [NanoBanana for Photos: product-photo prompt guide](https://nanobananaforphotos.com/best-nanobanana-prompts-for-product-photos) — six copyable prompt templates for product images, a downloadable text pack, and an offline checklist for reviewing logos, packaging text, color, shape, and other details. Free to read and download without an account; image generation uses an external service with its own access limits and fees.
* [The AI Engineer's Field Guide](https://ai-purplemaple.com/learn/en/books/ai-engineering/) — a free 10-chapter guide to LLMs, hybrid retrieval for RAG, MCP agents, evaluation, and deployment. Includes Python 3.12 examples and Colab notebooks. Available in English and Simplified and Traditional Chinese.
* [Animation Handbook](https://matinmonshizadeh.github.io/animation-handbook/) — a free, MIT-licensed guide to 176 web animation techniques. Each has a live demo and a prompt for AI coding assistants. Most demos have adjustable settings. No sign-up required.
* [Words for AI prompts](https://stillcuriouscat.com/words/) — an illustrated glossary of over 200 terms from design, programming, writing, and other fields. Each entry pairs a plain explanation with a prompt you can copy. For example, use “accent color” to tell the AI where to apply a contrasting color. No sign-up required.

This list is updated regularly.



---

## License

* Text and graphics: © Creative Commons BY-NC-ND 4.0
* Code: GPLv3
