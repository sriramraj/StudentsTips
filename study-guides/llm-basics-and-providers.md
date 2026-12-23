# LLM Basics: A Beginner's Starting Guide (2026)

When you first start exploring AI, it is easy to mix up company names, apps, and model names. This guide breaks down what an **LLM** is, how the **Company → Model → App** layers fit together, and introduces the top **global and Indian AI providers** and their main models.

---

## 1. What is an LLM?
An **LLM (Large Language Model)** is an AI program trained on massive amounts of text, code, and media to understand questions and generate human-like responses. It works by predicting the most useful next piece of text (*token*) based on your prompt.

### The Golden Rule: Company vs. Model vs. App
Every major AI tool has three distinct layers:
* **Company (Provider):** The organization that builds the AI (e.g., *OpenAI*, *Anthropic*, *Google*).
* **Model (The Brain):** The underlying LLM engine that does the thinking (e.g., *GPT*, *Claude*, *Gemini*).
* **App / Product:** The website or mobile app where you actually chat with the model (e.g., *ChatGPT*, *claude.ai*, *gemini.google.com*).

*(Example: You open the **ChatGPT** app, which uses **GPT** models created by **OpenAI**.)*

---

## 2. Top Global AI Providers, Models & Subcomponents

| Company (Provider) | Official Link | Main App / Product | Model Family & Key Subcomponents | What It Is Famous For |
| :--- | :--- | :--- | :--- | :--- |
| **OpenAI** | [openai.com](https://openai.com) | **ChatGPT** (`chatgpt.com`), OpenAI API | **GPT** series (e.g., *GPT-6.3 Astra*, *GPT-6.2 Sol*, *GPT-6 Luna*), **GPT-Live** (real-time voice/video), **Images** (image gen), **Codex** (coding) | Pioneered mainstream chatbots; strong all-rounder for writing, coding, voice, and interactive UI. |
| **Anthropic** | [anthropic.com](https://www.anthropic.com) | **Claude** (`claude.ai`), Claude API | **Claude** tiers: **Fable / Mythos** (deepest reasoning), **Opus** (complex coding & agents), **Sonnet** (daily speed + intelligence), **Haiku** (fastest/cheapest) | Safety-first design; widely favored for coding, long documents, writing quality, and agentic workflows. |
| **Google** | [aistudio.google.com](https://aistudio.google.com) | **Gemini** (`gemini.google.com`), Google AI Studio | **Gemini** tiers: **Carbon / Neon** (flagship reasoning), **Helium** (fast general-purpose), **Flash-Lite** (high-volume); plus **Nano Banana** (images), **Omni** (video), **Lyria** (music) | Deep multimodal support (text, images, audio, video, PDFs), Google Search grounding, and Workspace/Cloud integration. |
| **Meta** | [ai.meta.com](https://ai.meta.com) | Meta AI | **Llama** family (open-weights models) | Leading open-weight models you can download, customize, and self-host on your own hardware. |
| **xAI** | [x.ai](https://x.ai) | **Grok** | **Grok** model family | Real-time information integration and direct connection with the X platform. |
| **Mistral AI** | [mistral.ai](https://mistral.ai) | **Le Chat** | Open-weight & enterprise models | Lightweight, fast European AI models popular with developers and self-hosters. |
| **DeepSeek** | [deepseek.com](https://www.deepseek.com) | DeepSeek Chat | Open-weight reasoning & coding models | High-efficiency, low-cost reasoning and coding models widely used in the developer community. |

*(Note: AI model version numbers and pricing tiers change frequently—check the provider's official link above for the latest release.)*

---

## 3. Indian LLM Companies, Models & Sovereign AI Providers (2026)

Beyond global providers, India has a fast-growing ecosystem of **Indic (Indian-language) LLMs**, voice-first AI models, and government-backed research initiatives.

| Organization / Provider | Official Link | Main Models & Subcomponents | Status / Access | What It Is Famous For |
| :--- | :--- | :--- | :--- | :--- |
| **Sarvam AI** *(Bengaluru)* | [sarvam.ai](https://www.sarvam.ai) | **Sarvam 2B**, **Sarvam 30B**, **Sarvam 105B**, **Sarvam-M** | Open weights (Apache 2.0) & paid API (with free developer tier) | India's leading sovereign LLM maker; strong focus on Indian-language voice AI, enterprise/government deployments, and open-weight models trained on IndiaAI compute. |
| **BharatGen** *(IIT Bombay, IIT Madras, IISc consortium)* | [bharatgen.com](https://bharatgen.com) | **Param-1 / Param2 17B**, **Patram 1.5** (document model), speech models | Government-funded open research initiative | National multimodal consortium building open models across all 22 scheduled Indian languages for text, speech, and vision (backed by the *Bharat Data Sagar* dataset). |
| **CoRover** *(Bengaluru)* | [corover.ai](https://corover.ai) | **BharatGPT** (Mini & Instruct) | Commercial & public-sector deployments | Multilingual conversational AI platform powering government services, banking, and enterprise chatbots across regional Indian languages. |
| **Gnani.ai** *(Bengaluru)* | [gnani.ai](https://www.gnani.ai) | **Inya VoiceOS 5B**, **Evon v3.3 / v3.5** | Enterprise Voice AI | Specializes in speech-first AI and voice agents for customer support, KYC, collections, and outbound workflows in Indian languages. |
| **Hanooman AI** *(SML India / IITs)* | [hanooman.ai](https://hanooman.ai) | **Hanooman** family (1.5B–40B parameters) | Open-weights / Hugging Face | Multilingual, multimodal platform targeting healthcare, governance, education, and financial services across 22 Indian languages. |
| **Krutrim** *(Ola Group, Bengaluru)* | [olakrutrim.com](https://cloud.olakrutrim.com) | **Krutrim Cloud** *(earlier released Krutrim / Krutrim-2 LLMs)* | AI Cloud & GPU infrastructure | Originally launched India's first homegrown LLM unicorn; pivoted in 2026 to focus on **AI cloud infrastructure** and GPU hosting for developers. |
| **Tech Mahindra** *(Makers Lab)* | [techmahindra.com](https://www.techmahindra.com) | **Project Indus** | Open-source (Hugging Face) | Enterprise R&D initiative building Indic language models focused on customer support, chatbots, and automation. |
| **Yellow.ai** *(Bengaluru-origin / Global)* | [yellow.ai](https://yellow.ai) | **YellowG**, **Orchestrator LLM** | Enterprise SaaS | Agentic conversational AI automating customer and employee support across text, voice, and email. |

*(Note: India's LLM ecosystem is evolving quickly—some providers like Krutrim have shifted focus toward cloud infrastructure, while open-weight models from Sarvam AI and BharatGen continue releasing updates on Hugging Face.)*

---

## 4. Common Terms Every Beginner Should Know
* **Prompt:** The instruction or question you type into the AI.
* **Token:** Roughly a word or part of a word; AI models read and charge API usage by tokens.
* **Context Window:** How much text, code, or files the AI can remember in one conversation (for example, `1M tokens` lets you paste entire books or codebases).
* **Multimodal:** An AI that can understand more than just text—such as images, audio, video, and PDFs.
* **API:** A way for programmers and automation tools (like Python or n8n) to connect directly to an LLM behind the scenes.
* **Hallucination:** When an AI sounds completely confident about an incorrect fact—verify important numbers, links, and dates.

---
We will be adding more LLM and AI tools in coming weeks. Feel free to add any new AI tools that are useful for students
> Explore more free guides, certifications, and resume templates at [StudentsTips](https://github.com/studentstips/StudentsTips) | [studentstips.com](https://studentstips.com)
