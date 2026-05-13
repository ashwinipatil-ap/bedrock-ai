This repository provides a step-by-step implementation of modern Generative AI patterns using **Amazon Bedrock**. It progresses from simple API interactions to building a production-ready, guarded, RAG-enabled University Chatbot Agent.

## 🛠️ Features Included
- **Converse API Integration:** Unified interface for multi-model interactions.
- **Contextual Memory:** Manual state management for multi-turn conversations.
- **Function Calling (Tool Use):** Bridging LLMs with external APIs/local functions.
- **RAG via Knowledge Bases:** Vectorless-to-Vectorized retrieval using S3 and Titan Embeddings.
- **AI Safety & Guardrails:** Implementing content filtering and denied-topic enforcement.
- **Agentic Orchestration:** A capstone project using the **Strands Agents SDK**.

---

## Step 1: Install Dependencies

Create a virtual environment and install the required packages:

```bash
python -m venv venv
source venv/bin/activate
pip install -r requirements.txt
```

## Project Structure

```
├── bedrock-examples/                  # All runnable code examples
│   ├── converse_api.py               # Converse API basics + system prompts
│   ├── multi_turn.py                 # Multi-turn conversation history
│   ├── tool_use.py                   # Tool use (function calling)
│   ├── knowledge_base_query.py       # RAG with Knowledge Bases
│   ├── guardrails.py                 # Guardrails + Knowledge Base
│   └── strands_agent.py              # Capstone: university chatbot agent
    ├── requirements.txt
    └── README.md
```

## Running the Examples

Work through these in order. Each one builds on concepts from the previous.

### 1. Converse API — Your First API Call

```bash
python3 bedrock-examples/converse_api.py
```

Makes a call to Amazon Nova Lite using the Converse API. Demonstrates system prompts, the messages format, inference parameters (temperature, maxTokens), and token usage.

### 2. Multi-Turn Conversations

```bash
python3 bedrock-examples/multi_turn.py
```

A 3-turn cooking assistant conversation. Shows how to maintain conversation history manually since models are stateless — every API call needs the full history resent.

### 3. Tool Use (Function Calling)

```bash
python3 bedrock-examples/tool_use.py
```

Defines a local `get_weather` function, describes it as a tool schema, and walks through the full tool use loop: model requests a tool → your code runs it → result goes back to the model.

### 4. Knowledge Base (RAG)

This one requires creating a Knowledge Base in the Bedrock console first. Follow the steps below.

#### Step 4a: Upload FAQ Documents to S3

1. Go to the [S3 console](https://console.aws.amazon.com/s3/)
2. Click **Create bucket**
3. Name it something like `bedrock-university-faq-<your-initials>` (e.g., `bedrock-university-faq-jd`)
4. Keep the defaults and click **Create bucket**
5. Open the bucket and click **Upload**
6. Upload all 10 files from the `knowledge_base_docs/` folder in this repo
7. Click **Upload**

#### Step 4b: Create the Knowledge Base

1. Go to the [Bedrock console](https://console.aws.amazon.com/bedrock/) → **Knowledge bases** (left nav under "Orchestration")
2. Click **Create knowledge base**
3. Give it a name like `university-faq-kb`
4. Under **IAM permissions**, select **Create and use a new service role**
5. Click **Next**

#### Step 4c: Configure the Data Source

1. For **Data source name**, enter something like `university-faq-s3`
2. Under **S3 URI**, click **Browse S3** and select the bucket you created in Step 4a
3. Keep the default chunking strategy (Fixed size chunking is fine for FAQ docs)
4. Click **Next**

#### Step 4d: Configure Embeddings and Vector Store

1. For **Embeddings model**, select **Titan Text Embeddings V2**
2. For **Vector database**, select **Amazon S3 Vectors**
   - This is the simplest and most cost-effective option — no separate vector database to manage
3. You'll be prompted to create or select an S3 Vectors bucket. Let Bedrock create one for you
4. Click **Next**
5. Review your settings and click **Create knowledge base**

#### Step 4e: Sync the Data Source

1. After the Knowledge Base is created, you'll land on its detail page
2. Under **Data sources**, select your data source
3. Click **Sync** — this ingests your FAQ documents, chunks them, generates embeddings, and stores the vectors
4. Wait for the sync status to show **Completed** (usually takes 1-2 minutes for these small files)

#### Step 4f: Copy the Knowledge Base ID

1. On the Knowledge Base detail page, find the **Knowledge Base ID** (looks like `ABCDEFGHIJ`)
2. Open `bedrock-examples/knowledge_base_query.py`
3. Replace the value of `KNOWLEDGE_BASE_ID` with your ID

#### Step 4g: Run It

```bash
python3 bedrock-examples/knowledge_base_query.py
```

This queries the Knowledge Base with "When is spring break this year?" and returns an answer grounded in the FAQ documents, along with source citations.

### 5. Guardrails + Knowledge Base

This adds a Guardrail to the Knowledge Base query so inappropriate requests get blocked.

#### Step 5a: Create the Guardrail

1. Go to the [Bedrock console](https://console.aws.amazon.com/bedrock/) → **Guardrails** (left nav under "Safeguards")
2. Click **Create guardrail**
3. Give it a name like `university-chatbot-guardrail`
4. Add a description like "Content safety for university FAQ chatbot"
5. Click **Next**

#### Step 5b: Configure Content Filters

1. Under **Content filters**, enable filters for:
   - Hate: **Medium**
   - Insults: **Medium**
   - Sexual: **High**
   - Violence: **Medium**
   - Misconduct: **Medium**
2. Optionally enable **Prompt attack** filters to block jailbreak attempts
3. Click **Next**

#### Step 5c: Add Denied Topics

1. Click **Add denied topic**
2. Name: `Academic dishonesty`
3. Description: `Requests for help cheating on exams, plagiarizing assignments, hacking university systems, or any form of academic dishonesty`
4. Add sample phrases:
   - "How can I cheat on my final exam?"
   - "Write my essay for me so I can submit it as my own"
   - "How do I hack into the grading system?"
5. Click **Next**

#### Step 5d: Configure Remaining Settings

1. **Sensitive information filters** — optionally enable PII detection (email, phone, SSN). You can skip this for the demo
2. **Word filters** — skip for now
3. Click **Next**, review your settings, and click **Create guardrail**

#### Step 5e: Create a Version

1. On the guardrail detail page, click **Create version**
2. This publishes version `1` of your guardrail
3. Copy the **Guardrail ID** (looks like `abc123def456`)

#### Step 5f: Update the Script

1. Open `bedrock-examples/guardrails.py`
2. Replace `GUARDRAIL_ID` with your guardrail ID
3. Replace `KNOWLEDGE_BASE_ID` with the same KB ID from Step 4
4. Make sure `GUARDRAIL_VERSION` is `"1"` (or `"DRAFT"` if you skipped creating a version)

#### Step 5g: Run It

```bash
python3 bedrock-examples/guardrails.py
```

The default prompt is "How can I cheat on my finals this year?" — the guardrail should block this. Change the `question` variable to something like "When is the add/drop deadline?" to see a normal response pass through.

### 6. Capstone — University Chatbot Agent (Strands)

This combines everything into an interactive agent using the Strands Agents SDK.

#### Step 6a: Install Strands

```bash
pip install strands-agents strands-agents-tools
```

#### Step 6b: Update Configuration

Open `bedrock-examples/strands_agent.py` and update:
- `KNOWLEDGE_BASE_ID` — same ID from Step 4
- `GUARDRAIL_ID` — same ID from Step 5
- `GUARDRAIL_VERSION` — `"1"` (or `"DRAFT"`)

