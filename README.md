# 🐙 GitHub AI — AI-Powered GitHub Assistant Using MCP

<p align="center">
  <img src="https://img.shields.io/badge/Project-Day%2004-6366F1?style=for-the-badge" alt="Day 04">
  <img src="https://img.shields.io/badge/n8n-Workflow%20Automation-FF6D5A?style=for-the-badge&logo=n8n&logoColor=white" alt="n8n">
  <img src="https://img.shields.io/badge/Protocol-MCP-8B5CF6?style=for-the-badge" alt="MCP">
  <img src="https://img.shields.io/badge/Integration-GitHub-181717?style=for-the-badge&logo=github&logoColor=white" alt="GitHub">
  <img src="https://img.shields.io/badge/LLM-DeepSeek-4D6BFE?style=for-the-badge" alt="DeepSeek">
  <img src="https://img.shields.io/badge/Status-Implemented-22C55E?style=for-the-badge" alt="Status">
</p>

<p align="center">
  <b>Connect AI. Access GitHub. Automate Development.</b>
</p>

---

## 📌 Project Introduction

**GitHub Nexus AI** is an AI-powered GitHub assistant built with **n8n**, **DeepSeek**, and the **Model Context Protocol (MCP)**. It connects an AI Agent to GitHub through the GitHub MCP integration, so users can work with available GitHub tools using natural-language instructions.

Instead of manually navigating every GitHub operation, users talk to an assistant that interprets the request and uses the connected GitHub capabilities.

The workflow combines five components:

- 💬 **MCP Chat** as the conversational interface
- 🧠 An **AI Agent** for orchestration and tool use
- ✨ **DeepSeek** as the language model
- 🗂️ **Simple Memory** for conversational context
- 🐙 **GitHub MCP** for access to GitHub tools

### 🔎 Quick Facts

| | |
|---|---|
| 📦 **Project** | GitHub Nexus AI |
| ⚙️ **Platform** | n8n |
| 💬 **Language Model** | DeepSeek Chat Model |
| 🔌 **Protocol** | Model Context Protocol (MCP) |
| 🐙 **Integration** | GitHub MCP (OAuth2) |
| 🧠 **Architecture** | AI Agent with Memory and MCP Tool |
| 📅 **Training Stage** | Four-Day Agentic AI & n8n Training |

---

## 🎯 Problem Definition

GitHub is central to software development, repository management, and collaboration. But repository tasks often involve several steps and navigation across different sections of the interface.

A conversational assistant can simplify this. GitHub Nexus AI explores how AI agents and MCP can turn GitHub interactions into plain-language requests.

> **Core problem:** How can an AI assistant use GitHub's capabilities through a standard protocol, without custom integration code for every operation?
>
> **Proposed approach:** Connect an n8n AI Agent to GitHub through MCP, so the agent can discover and call the tools the integration exposes.

---

## 💡 Project Goals

1. Integrate GitHub with an AI-powered workflow
2. Understand the practical implementation of Model Context Protocol
3. Enable natural-language interaction with GitHub tools
4. Connect an AI Agent to external services
5. Maintain conversational context using memory
6. Explore AI-driven developer workflow automation

---

## 🧩 System Capabilities

| Capability | Implementation |
|---|---|
| 💬 Conversational interaction | MCP Chat (n8n Chat Trigger) |
| ✨ AI response generation | DeepSeek Chat Model |
| 🧠 Task orchestration | n8n AI Agent |
| 🗂️ Context management | Simple Memory |
| 🐙 GitHub tool access | GitHub MCP |

> ⚠️ **Current scope:** The actual GitHub operations depend on the tools exposed by the GitHub MCP integration and the permissions granted to the connected GitHub account.

---

## 📸 Project Showcase

### 🧩 Workflow Overview

<div align="center">

<img width="1641" height="965" alt="image" src="https://github.com/user-attachments/assets/63f58ba2-6c1b-4310-bf4e-7ebdbe6c8735" />

</div>

<br>

### 🎬 Full Execution Demo

A walkthrough of a GitHub request in the chat, from instruction to tool call to response.

https://github.com/user-attachments/assets/8c558296-f2c5-4d16-9bbb-ae92b9e0fa7e


---

## 🏗️ System Architecture

The workflow follows an agent architecture in which the AI Agent sits at the center. The model, memory, and GitHub MCP tools connect to it as AI connections.

```mermaid
flowchart TD
    U["User"]
    C["MCP Chat"]
    A["AI Agent"]
    M["DeepSeek Chat Model"]
    MEM["Simple Memory"]
    G["GitHub MCP"]
    GH["GitHub"]
    R["AI-Processed Response"]

    U --> C
    C --> A
    M -.->|Language Model| A
    MEM -.->|Conversation Context| A
    G -.->|GitHub Tools| A
    A -.->|Tool Invocation| G
    G --> GH
    GH --> G
    A --> R
    R --> U

    classDef user fill:#172554,stroke:#1e3a8a,color:#ffffff
    classDef agent fill:#6D28D9,stroke:#4c1d95,color:#ffffff
    classDef model fill:#2563EB,stroke:#1e40af,color:#ffffff
    classDef memory fill:#047857,stroke:#065f46,color:#ffffff
    classDef tool fill:#B45309,stroke:#78350f,color:#ffffff
    classDef output fill:#0F766E,stroke:#115e59,color:#ffffff

    class U,C user
    class A agent
    class M model
    class MEM memory
    class G,GH tool
    class R output
```

> Dotted lines are AI-specific connections (language model, memory, tools), not ordinary sequential execution.

### Architecture Layers

| Layer | Responsibility |
|---|---|
| 💬 **Interaction** | MCP Chat receives user messages and displays responses |
| 🧠 **Intelligence** | The AI Agent interprets requests and decides when tools are needed |
| ✨ **Language** | DeepSeek provides language understanding and response generation |
| 🗂️ **Context** | Simple Memory keeps a window of recent conversation |
| 🐙 **Integration** | GitHub MCP exposes GitHub tools to the agent |

---

## 🔗 Workflow Connections

This is how the nodes are wired in n8n:

| From | To | Connection Type |
|---|---|---|
| MCP Chat | AI Agent | Main (user message) |
| DeepSeek Chat Model | AI Agent | `ai_languageModel` |
| Simple Memory | AI Agent | `ai_memory` |
| GitHub MCP | AI Agent | `ai_tool` |

Only **MCP Chat** feeds the agent through the normal workflow path. The other three nodes are sub-nodes that give the agent its model, memory, and tools.

---

## ⚙️ Detailed Workflow Implementation

**Workflow name:** `n8n-MCP Github Demo`

### 1️⃣ MCP Chat — Chat Trigger

**Category:** User Interaction

**Purpose:** The entry point of the workflow. It provides the chat interface where users type their GitHub requests.

**Responsibilities:**

- Accept user messages
- Start the workflow execution
- Pass the instruction to the AI Agent
- Display the generated response

**Execution:**

1. The user opens the chat interface.
2. The user submits a request.
3. The Chat Trigger receives the message.
4. The message is passed to the AI Agent.

---

### 2️⃣ AI Agent

**Category:** Intelligence and Orchestration

**Purpose:** The central component. It coordinates the language model, memory, and GitHub MCP tools to handle user requests.

**Responsibilities:**

- Understand user requests
- Interpret natural-language instructions
- Decide when GitHub tools are needed
- Use the connected language model and memory
- Invoke GitHub MCP tools when appropriate
- Generate a response based on the tool results

**Execution:**

1. Receives the user's message from MCP Chat.
2. Sends the request to DeepSeek for language processing.
3. Loads recent context from Simple Memory.
4. Decides whether a GitHub tool is needed.
5. Calls the GitHub MCP tool when required.
6. Reads the tool result.
7. Produces the final response.

> ⚠️ **Current configuration:** The agent uses default options and has no custom system message. Adding one (role, allowed actions, confirmation rules) is a recommended improvement.

---

### 3️⃣ DeepSeek Chat Model

**Category:** Language Model Integration

**Purpose:** Provides the language intelligence used by the AI Agent.

**Configuration:**

| Parameter | Configuration |
|---|---|
| Node Type | DeepSeek Chat Model |
| Provider | DeepSeek |
| Credential | n8n AI Gateway (managed) |
| Connection | AI Agent |
| Connection Type | Language Model |

**Responsibilities:**

- Understand user instructions
- Interpret questions
- Support reasoning and response generation
- Help the agent decide which connected tools to use

**Execution:**

1. The AI Agent sends a language-processing request.
2. DeepSeek interprets the request and the available tools.
3. DeepSeek generates the output, including tool-use decisions.
4. The output is returned to the AI Agent.

---

### 4️⃣ Simple Memory

**Category:** Context Management

**Purpose:** Keeps a window of recent conversation so the assistant understands follow-up questions.

| Message | Example |
|---|---|
| **First** | "Find my weather-app repository." |
| **Follow-up** | "Show its latest commits." |

Memory helps the assistant understand that the second request refers to the repository from the first.

**Responsibilities:**

- Retain recent conversation information
- Support follow-up questions
- Provide context to the AI Agent

**Execution:**

1. Receives conversation information.
2. Maintains a window of recent messages.
3. Makes that context available to the AI Agent.

> ⚠️ **Technical limitation:** Simple Memory is conversational memory, not permanent GitHub data storage.

---

### 5️⃣ GitHub MCP

**Category:** External Tool Integration (MCP)

**Purpose:** Connects the AI Agent to GitHub through the Model Context Protocol.

**Configuration:**

| Parameter | Configuration |
|---|---|
| Node Type | GitHub MCP (n8n MCP registry) |
| Authentication | GitHub OAuth2 |
| Connection | AI Agent |
| Connection Type | Tool |

**Responsibilities:**

- Expose available GitHub tools to the AI Agent
- Enable interaction with supported GitHub functionality
- Let the agent run GitHub operations based on user requests

**Execution:**

1. The AI Agent decides a GitHub tool is needed.
2. The agent calls the tool through GitHub MCP.
3. GitHub processes the operation under the connected account's permissions.
4. The result is returned to the AI Agent.
5. The agent uses the result to prepare its answer.

> ⚠️ The available operations depend on the tools exposed by the integration and the permissions granted to the connected GitHub account.

---

## 🔄 Complete Execution Lifecycle

| Stage | Component | Operation |
|---|---|---|
| 01 | MCP Chat | Receives the user's request |
| 02 | AI Agent | Takes over and starts processing |
| 03 | Simple Memory | Supplies recent conversation context |
| 04 | DeepSeek | Interprets the request and decides on tool use |
| 05 | GitHub MCP | Runs the requested GitHub operation when invoked |
| 06 | GitHub | Processes the operation under the account's permissions |
| 07 | AI Agent | Turns the tool result into a response |
| 08 | MCP Chat | Displays the response to the user |

### 💬 Example Interaction

**User request:**

```text
Find my weather-app repository and show its details.
```

**Expected workflow behaviour:**

1. MCP Chat receives the request.
2. The AI Agent passes it to DeepSeek with the conversation context.
3. The agent decides a GitHub tool is needed.
4. The agent calls GitHub MCP.
5. GitHub returns the repository information.
6. The agent writes a readable answer and returns it in the chat.

> The exact behaviour depends on the model output, the enabled MCP tools, and the account permissions.

### ❓ Example User Instructions

Depending on the GitHub MCP tools enabled, requests like these may be supported:

- Find a GitHub repository
- Retrieve repository information
- Explore issues and pull requests
- Retrieve information about commits
- Perform supported repository operations

---

## 🛠️ Technology Stack

| Technology | Purpose |
|---|---|
| ⚡ **n8n** | Workflow automation and orchestration |
| ✨ **DeepSeek** | AI language model |
| 🔌 **Model Context Protocol** | Standardized AI-to-tool communication |
| 🐙 **GitHub MCP** | GitHub tool integration |
| 🗂️ **Simple Memory** | Conversational context |
| 🧠 **AI Agent** | Tool orchestration and reasoning |
| 📄 **JSON** | Workflow export and configuration |

---

## 🚀 Installation and Setup

### 📋 Prerequisites

- An n8n instance (local or cloud)
- A GitHub account
- GitHub OAuth credentials
- DeepSeek API access, or a supported n8n AI Gateway connection

### Step 1 — Import the Workflow

Import `github-nexus-ai.json` into your n8n instance.

### Step 2 — Configure GitHub MCP

Open the **GitHub MCP** node and connect your GitHub account using OAuth2. Grant only the permissions your intended operations need.

### Step 3 — Configure DeepSeek

Open the **DeepSeek Chat Model** node and connect it using your own API credential or a supported AI Gateway configuration.

### Step 4 — Verify the Agent Connections

Check that these are connected to the AI Agent:

- DeepSeek Chat Model → Language Model
- Simple Memory → Memory
- GitHub MCP → Tool

### Step 5 — Test the Workflow

Open **MCP Chat**, submit a GitHub-related request, and verify that the agent uses a GitHub tool and returns the result.

> 🔐 **Note:** Credentials are not included in the public workflow JSON. Configure your own after importing.

---

## 🔐 Security Considerations

- Never publish GitHub access tokens or API keys
- Do not expose OAuth credentials in workflow exports
- Review GitHub permissions before connecting the account
- Use caution when enabling tools that modify repositories
- Require confirmation for sensitive or destructive operations

---

## ⚠️ Project Limitations

The current implementation is a foundational MCP agent workflow, not a full GitHub automation platform.

| Area | Current Limitation |
|---|---|
| 🧠 Agent instructions | No custom system message configured |
| 🐙 Tool control | Available operations depend on the MCP tools exposed |
| 🔐 Safety | No built-in confirmation step for destructive actions |
| 🗂️ Memory | Limited conversational context only |
| 📊 Evaluation | No automated evaluation pipeline |
| 📈 Monitoring | No tracing or monitoring |

---

## 🔮 Future Enhancements

- [ ] Add a system message with role, rules, and confirmation requirements
- [ ] GitHub issue management automation
- [ ] Automated pull request assistance
- [ ] Repository analysis and reporting
- [ ] Commit activity summaries
- [ ] Automated README generation
- [ ] Code review assistance
- [ ] Multi-agent developer workflow
- [ ] Langfuse integration for monitoring
- [ ] Promptfoo integration for AI evaluation

---

## 🧠 Technical Concepts Demonstrated

| Concept | Description |
|---|---|
| 🔌 **Model Context Protocol** | Standardized communication between an AI agent and external tools |
| 🤖 **AI Agent Orchestration** | Coordinating a language model, memory, and tools |
| 🧰 **Tool Calling** | Letting an agent invoke external capabilities |
| ✨ **LLM Integration** | Connecting DeepSeek to an automation workflow |
| 🗂️ **Conversational Memory** | Maintaining context across related interactions |
| 🔐 **OAuth Integration** | Connecting GitHub with scoped permissions |

---

## 🎓 Training Journey and Acknowledgement

This implementation is part of a **Four-Day Hands-on Agentic AI and n8n Training Journey**, which explored AI-powered workflow automation, agent architecture, integrations, and intelligent applications.

| Contribution | Name |
|---|---|
| 🎓 **Trainer and Technical Guidance** | Santhosh NC |
| 🤖 **AI Learning Assistant** | Sam |

---

## 💭 Project Philosophy

> *Make developer workflows more accessible by connecting intelligent AI agents with the tools developers already use.*

---

## 👨‍💻 Developer

<div align="center">

### ⚡ Lalith Krish

**AI & Data Science Engineer**

*Building intelligent systems • AI applications • Geospatial intelligence • Data-driven solutions*

<br>

<a href="mailto:lalithkrish2006@gmail.com">
  <img src="https://img.shields.io/badge/📧%20Email-lalithkrish2006%40gmail.com-EA4335?style=for-the-badge" alt="Email">
</a>
<a href="https://www.linkedin.com/in/lalithkrish-data/">
  <img src="https://img.shields.io/badge/LinkedIn-Lalith%20Krish-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn">
</a>
<a href="https://github.com/Lalithkrish06">
  <img src="https://img.shields.io/badge/GitHub-Lalithkrish06-181717?style=for-the-badge&logo=github&logoColor=white" alt="GitHub">
</a>
<a href="https://lalithkrish.dev/">
  <img src="https://img.shields.io/badge/🌐%20Portfolio-lalithkrish.dev-000000?style=for-the-badge" alt="Portfolio">
</a>

</div>

---

## ⭐ Support the Project

If you find this project useful or inspiring:

⭐ Star the repository<br>
🍴 Fork the project<br>
🐛 Report issues<br>
💡 Suggest improvements<br>
📢 Share the project

Your support helps the project grow. 🚀

---

<div align="center">

### 🐙 GitHub Nexus AI

**Bringing AI and GitHub Together.**

Built with ❤️ using n8n, DeepSeek & Model Context Protocol.

⭐ **Thanks for visiting!** ⭐

</div>
