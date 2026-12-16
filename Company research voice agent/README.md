# Company Research Voice Agent (n8n)

An n8n workflow that lets you send a company name to a Telegram bot. An AI agent researches the company on the web, writes a short 100-word summary, converts it to speech, and sends the audio file back to you in Telegram.

![Workflow overview](images/workflow.png)

## How it works

The workflow has two parts:

```
Telegram Trigger → AI Agent → Generate audio (OpenAI TTS) → Send an audio file (Telegram)
                     ├─ Chat Model (OpenRouter)
                     ├─ Simple Memory
                     └─ Tool: Tavily web search
```

### Part 1: Company Research Agent
1. The user sends a company name to the Telegram bot.
2. The Telegram Trigger receives the message and passes its text to the AI Agent.
3. The agent uses the Tavily web search tool to find information about the company, its work area, and the content of its website.
4. The agent writes a helpful, functional summary of about 100 words. This behavior is defined by the agent's system prompt:

```
You are a helpful assistant. You get the name of a company and should search for information about the company, its work area, and content of its webpage. Then make an abstract of 100 words, helpful and functional.
```

### Part 2: Voice Delivery
1. The summary text is converted to speech using OpenAI text-to-speech.
2. The audio file is sent back to the same Telegram chat that sent the message. The chat ID is read automatically from the incoming message, so nothing has to be hard-coded.

## Tech stack

| Component | Used for |
|---|---|
| n8n | Workflow automation and AI agent orchestration |
| Telegram Bot | Receiving the company name and delivering the audio |
| OpenRouter | Chat model for the agent |
| Tavily | Web search tool for the agent |
| OpenAI (TTS) | Converting the summary to audio |

## Getting started

### 1. Import the workflow
In n8n: **Workflows → Import from File** and select `workflow.json`.

### 2. Install the Tavily node
The Tavily node is a community node. Install it from the node panel (**More from the community → Tavily → Install**) before using it. On self-hosted n8n, use **Settings → Community Nodes**.

### 3. Create a Telegram bot
1. Open [@BotFather](https://t.me/BotFather) in Telegram and create a bot with `/newbot`.
2. Copy the bot token.
3. Open your new bot and send `/start`.

### 4. Connect your credentials
The exported file does not include any credentials. Create and attach your own:

- **Telegram** (the bot token) for the Telegram Trigger and the Send an audio file node
- **OpenRouter** (chat model)
- **Tavily API** (web search)
- **OpenAI** (text-to-speech)

### 5. Check the key settings
- **AI Agent:** *Source for Prompt* is set to *Define below*, and the prompt is `{{ $json.message.text }}` (the text of the Telegram message).
- **Send an audio file:** the *Chat ID* is set to `{{ $('Telegram Trigger').item.json.message.chat.id }}`, *Binary File* is turned on, and *Input Binary Field* is `data`.
- **Simple Memory:** *Session ID* is set to *Define below*, with the same chat ID expression as the key, so each Telegram chat has its own memory.

### 6. Run it
Click **Execute workflow**, then send a company name to your bot in Telegram. For the workflow to run all the time, publish it.

## Limitations

- **One bot, one workflow:** A Telegram bot can only send updates to one active webhook, so do not run two workflows with the same bot at the same time.
- **Cost:** Text-to-speech and web search use credits from OpenAI and Tavily.
- **Rate limits:** Free models on OpenRouter have request limits.
- **Languages:** The text-to-speech voice works best with English. Other languages, such as Persian, may have less natural pronunciation.
- **Search quality:** The summary depends on what the web search returns, so results for small or unknown companies may be less accurate.

## What I learned

- Building an AI Agent in n8n with memory and a web search tool.
- Using Telegram as both the input and the output of a workflow.
- Passing data between nodes with expressions (for example, reusing the incoming chat ID).
- Writing a system prompt to control the agent's output.
- Working with binary data (audio files) between nodes.
- Installing community nodes and handling credentials safely when sharing workflows.

## Possible improvements

- Send the text summary together with the audio
- Add a fallback message when no information is found
- Let the user choose the voice or the summary length
- Support other languages for the summary and the audio

## Folder structure

```
company-research-voice-agent/
├── README.md
├── workflow.json
└── images/
    └── workflow.png
```