<div align="center">

# Telegram AI Research Assistant

**A two-agent Telegram bot built in n8n: Gemini refines the question, GPT-4o mini answers it from live SerpAPI web search.**

![n8n](https://img.shields.io/badge/n8n-EA4B71?style=flat&logo=n8n&logoColor=white)
![Telegram](https://img.shields.io/badge/Telegram%20Bot%20API-26A5E4?style=flat&logo=telegram&logoColor=white)
![Google Gemini](https://img.shields.io/badge/Google%20Gemini-8E75B2?style=flat&logo=googlegemini&logoColor=white)
![OpenAI](https://img.shields.io/badge/OpenAI%20GPT--4o%20mini-412991?style=flat&logo=openai&logoColor=white)
![SerpAPI](https://img.shields.io/badge/SerpAPI-web%20search-2E7D32?style=flat)
![LangChain](https://img.shields.io/badge/LangChain%20agents-1C3C3C?style=flat&logo=langchain&logoColor=white)

</div>

## Overview

This project is a multi-agent AI research assistant that you talk to through Telegram. Each incoming message passes through two chained n8n AI agents: a first-layer analyst (Google Gemini, with per-chat conversational memory) that clarifies and reformulates the question, and a research agent (OpenAI GPT-4o mini) that answers it using real-time SerpAPI search results. The final answer is sent back to the same Telegram chat.

## Features

- **Telegram integration**: a Telegram Trigger receives messages and the reply is sent back to the originating chat.
- **Two-stage agent pipeline**:
  - *Query analyst* ("DeepSeek R1 AI Agent" node, powered by Google Gemini) understands, clarifies and refines the user's request.
  - *Research AI Agent* (OpenAI GPT-4o mini) performs the research and writes the answer.
- **Real-time web search** through the SerpAPI tool attached to the research agent.
- **Per-chat memory**: a window-buffer memory keyed on the Telegram chat ID keeps multi-turn context for the analyst agent.
- **Grounded answers**: the research prompt restricts the agent to information returned by SerpAPI and asks it to say so when nothing useful is found.
- **Readable replies**: top 2-3 results summarised with names, short descriptions, prices, links and image URLs when available.

## Architecture

```mermaid
flowchart LR
    U[Telegram user] --> TT[Telegram Trigger]
    TT --> A1["Query analyst agent (DeepSeek R1 AI Agent node)"]
    GM[Google Gemini Chat Model] -. model .-> A1
    MEM["Simple Memory (key: chat.id)"] -. memory .-> A1
    A1 -->|refined query| A2[Research AI Agent]
    OA["OpenAI Chat Model (gpt-4o-mini)"] -. model .-> A2
    SERP[SerpAPI tool] -. tool .-> A2
    SERP --> WEB[(Google search results)]
    A2 --> SEND[Send a text message]
    SEND --> U
```

## Tech Stack

| Component | Technology |
| --- | --- |
| Orchestration | n8n (LangChain AI Agent nodes) |
| Messaging | Telegram Bot API (Telegram Trigger and Telegram nodes) |
| Analyst LLM | Google Gemini (Google Gemini Chat Model node) |
| Research LLM | OpenAI `gpt-4o-mini` (OpenAI Chat Model node) |
| Web search | SerpAPI (SerpAPI tool node) |
| Memory | n8n Simple Memory (window buffer) |

## Project Structure

```
telegram-research-agent-n8n/
├── n8n_workflow.json      # Exported n8n workflow (8 nodes)
├── workflow_diagram.png   # Visual of the n8n workflow
└── README.md
```

## Getting Started

### Prerequisites

- An n8n instance (self-hosted or n8n Cloud) reachable over HTTPS, so Telegram can deliver webhook updates
- A Telegram bot token from [@BotFather](https://t.me/BotFather)
- API keys for Google Gemini, OpenAI and SerpAPI

### Setup

1. In n8n, choose **Import from File** and select `n8n_workflow.json`.
2. Create and attach these credentials (the IDs in the export belong to the original instance and will not resolve):
   - **Telegram API** on both *Telegram Trigger* and *Send a text message*
   - **Google Gemini (PaLM) API** on *Google Gemini Chat Model*
   - **OpenAI API** on *OpenAI Chat Model*
   - **SerpAPI** on *SerpAPI*
3. Optionally pick a specific Gemini model in the *Google Gemini Chat Model* node (the export uses the node default).
4. Activate the workflow. n8n registers the Telegram webhook automatically.

No environment variables or local code are needed; all configuration lives in n8n credentials and node parameters.

### Usage

Open a chat with your bot in Telegram and send a question, for example a product or topic you want researched. The bot replies in the same chat with a summary of the most relevant search results.

## How it works

**Agent routing.** The workflow is a fixed two-agent chain rather than a dynamic router:

1. *Telegram Trigger* emits the message; its text (`message.text`) becomes the prompt of the first agent.
2. The **query analyst** agent (node named "DeepSeek R1 AI Agent", but wired to the Google Gemini Chat Model) acts as a first-layer analyst. Its system prompt tells it to clarify, reformulate or expand the question and pass a refined, focused query forward, and explicitly not to do live research itself.
3. The analyst's `output` becomes the input of the **Research AI Agent**, which runs on `gpt-4o-mini` and has SerpAPI as its only tool. The agent decides when to call it.
4. *Send a text message* posts the research agent's `output` to the chat ID taken from the original Telegram Trigger item.

**Memory.** Simple Memory is a window buffer whose session key is `{{ $json.message.chat.id }}`, so every Telegram chat gets its own conversation history and users do not see each other's context. Memory is attached to the analyst only; the research agent is stateless and works from the refined query it receives.

**Prompt design.** The two system prompts split responsibilities cleanly. The analyst is told to understand what the user really needs and to sound natural rather than robotic. The research agent is told to base answers exclusively on SerpAPI results, never speculate, summarise or compare the top 2-3 options (name, description, price, link, image URL when present), format with bullets for readability, and state transparently when no useful results are found.

## Roadmap

- Rename the analyst node to match the model it actually uses, or switch it to a DeepSeek R1 model.
- Add memory to the research agent so follow-up questions can reference earlier answers.
- Add error handling for empty or non-text Telegram messages (stickers, photos, voice).
- Split long replies to stay within Telegram's message length limit and enable Markdown formatting.

## Author

**Devin Shiv** — M.Sc. Computer Science (AI/ML)
GitHub: [@DevinSH436](https://github.com/DevinSH436)
