# A Simple FAQ Answer Assistant(n8n+RAG)

A simple AI-powered FAQ assistant built with [n8n](https://n8n.io). It answers user questions by finding the most **semantically similar** entry in an FAQ file, even when the user's wording is different from the original question.

For example, a user can ask *"Do you give a certificate at the end?"* and the assistant will match it to the FAQ entry *"Will I receive a certificate after completing the course?"* and reply with the right answer.

![Workflow overview](images/workflow.png)

## How it works

The workflow has two independent parts:

### Part 1: Knowledge Base Setup
Runs automatically when the FAQ file in Google Drive is updated (checked every 15 minutes).

```
Google Drive Trigger (file updated) → Download file → Extract From File → Simple Vector Store (insert)
                                                                            ├─ Embeddings (OpenAI)
                                                                            └─ Default Data Loader
```

1. Detects changes to the FAQ file using a Google Drive Trigger.
2. Downloads the FAQ CSV from Google Drive.
3. Extracts each row (`question`, `answer`).
4. Converts each entry into an embedding (a numeric vector that captures its meaning).
5. Clears the old data and stores the new vectors in an in-memory vector store.

### Part 2: Question Answering
Runs every time a user sends a message.

```
Chat Trigger → AI Agent (with system prompt)
                 ├─ Chat Model (OpenRouter)
                 ├─ Simple Memory (conversation history)
                 └─ Tool: Answer questions with a vector store
                          ├─ Simple Vector Store (retrieve)
                          │    └─ Embeddings (OpenAI)
                          └─ Chat Model (OpenRouter)
```

1. The chat message is passed to the AI Agent.
2. The agent calls the vector store tool, which embeds the question and retrieves the closest FAQ entries.
3. The chat model writes a natural-language answer based only on the retrieved entries.
4. If no relevant entry is found, the agent replies with a fallback message instead of making something up.

The agent's behavior is controlled by a **system prompt** (set in the AI Agent node under *Options → System Message*):

```
You are a helpful FAQ assistant for an online course platform.

Rules:
- Always use the FAQ knowledge base tool to answer the user's question.
- Answer ONLY based on the information returned by the tool. Do not make up details.
- If the tool does not return a relevant answer, say: "I'm sorry, I couldn't find an answer to that question. Please contact our support team."
- Reply in the same language as the user's question.
- Keep answers short, clear, and friendly.
```

The two parts are connected through the **Memory Key** of the vector store (both vector store nodes use the same key).

## Example

![Example chat](images/chat-example.png)

## Tech stack

| Component | Used for |
|---|---|
| n8n | Workflow automation and AI agent orchestration |
| OpenAI Embeddings | Converting text to vectors (multilingual, works with Persian) |
| OpenRouter | Chat model for the agent |
| Simple Vector Store | In-memory vector storage |
| Google Drive (+ Trigger) | Hosting the FAQ file and detecting changes |

## Getting started

### 1. Import the workflow
In n8n: **Workflows → Import from File** and select `workflow.json`.

### 2. Connect your credentials
The exported file does not include any credentials. After importing, create and attach your own:

- **OpenAI** (for the two embeddings nodes)
- **OpenRouter** (for the two chat model nodes)
- **Google Drive OAuth2** (for the Download file node and the Google Drive Trigger)

### 3. Prepare the FAQ file
Create a CSV file (UTF-8 encoded) with two columns:

```csv
question,answer
How can I purchase the course?,You can purchase the course directly through the website by following the enrollment and payment instructions.
How can I pay for the course?,You can pay using the payment methods supported by our platform.
```

A sample file is included: [`faq.csv`](faq.csv). Upload your own to Google Drive, then paste its link into both the **Google Drive Trigger** and the **Download file** nodes (replace the placeholder links).

> If an answer contains a comma, wrap it in double quotes.

### 4. Load the knowledge base
Publish the workflow. The Google Drive Trigger will load the FAQ the next time the file is updated. To load it right away, open the Google Drive Trigger node, click **Fetch Test Event**, and then run the workflow.

### 5. Chat
Open the chat panel and ask a question. Try different wordings, for example:

- *Can I get my money back?* (matches the refund question)
- *Is it possible to use it on my phone?* (matches the mobile question)
- *What is the capital of France?* (not in the FAQ, so the agent should reply with the fallback message)

## Limitations

- **In-memory storage:** The Simple Vector Store lives in n8n's memory. If n8n restarts, the data is lost and has to be reloaded (the Google Drive Trigger only fires when the file changes). For production, use a persistent store such as Pinecone, Qdrant, or Supabase.
- **Rate limits:** Free models on OpenRouter have request limits, and each question can use more than one model call (agent + tool).
- **Embedding model consistency:** The same embedding model must be used for both inserting and retrieving, otherwise results will be meaningless.
- **Polling delay:** The Google Drive Trigger checks for changes every 15 minutes, so updates are not instant.

## What I learned

- How semantic search works with embeddings and vector stores (RAG).
- Building an AI Agent in n8n with memory and tools.
- Writing a system prompt to keep the agent grounded in the FAQ and avoid made-up answers.
- Separating a workflow into an indexing pipeline and a query pipeline.
- Triggering a workflow automatically when a file changes.
- Handling credentials safely when sharing workflows.

## Possible improvements

- Connect the chat to Telegram or a website widget
- Use a persistent vector store
- Add a manual trigger to reload the FAQ after a restart

## Repository structure

```
├── README.md
├── workflow.json
├── faq.csv
└── images/
    ├── workflow.png
    └── chat-example.png
```
