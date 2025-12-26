# Quick Start Guide

Get AIPilot running in under 5 minutes!

## 📋 Prerequisites

- **Node.js 18+** and **npm 9+**
- **AI Provider API Key** (one of):
  - Azure OpenAI API key + endpoint
  - OpenAI API key
  - Anthropic API key
- Modern web browser (Chrome, Firefox, Edge)

## 🚀 Installation

### 1. Clone and Install Dependencies

```bash
git clone <your-repo-url>
cd AI-Pilot
npm install
```

### 2. Configure Environment

```bash
# Copy example environment file
copy .env.example .env

# Edit .env and add your API key
AI_PROVIDER_API_KEY=your_api_key_here
```

**Note:** The API key in `.env` is used as default, but you can configure multiple providers with different keys in the UI.

### 3. Start Development Server

```bash
npm start
# or
npm run dev
```

The app will open at **http://localhost:8080**

## ⚙️ Initial Configuration

### Step 1: Configure AI Provider

1. Click the **🔧 AI Providers** button in the top-right
2. Click **+ Add Provider**
3. Fill in the form:
   - **Name:** My Azure OpenAI (or any name)
   - **Endpoint:** Your Azure OpenAI endpoint URL
   - **API Key:** Leave empty to use .env key, or paste specific key
   - **Models:** Add model deployments (e.g., gpt-4, gpt-35-turbo)
4. Toggle **Active** and **Default**
5. Click **Save**

**Example for Azure OpenAI:**
```
Name: Azure Production
Endpoint: https://your-resource.openai.azure.com
Models: 
  - ID: gpt-4, Display: GPT-4
  - ID: gpt-35-turbo, Display: GPT-3.5 Turbo
```

**Example for OpenAI:**
```
Name: OpenAI
Endpoint: https://api.openai.com/v1
Models:
  - ID: gpt-4, Display: GPT-4
  - ID: gpt-3.5-turbo, Display: GPT-3.5 Turbo
```

### Step 2: Create or Configure Agent

**Option A: Use Pre-built Agent**
The app comes with default agents:
- 💻 Development Helper
- 🔍 Code Reviewer
- 🐛 Debugger
- 📅 Booking Operations Agent
- 🤖 General Assistant

Just select one from the dropdown!

**Option B: Create Custom Agent**

1. Click **🤖 Manage Agents**
2. Click **+ Create Agent** or choose a template
3. Configure:
   - **Name & Icon:** Give it a personality
   - **Description:** What it does
   - **System Prompt:** Instructions for the AI
   - **Model Settings:** Choose provider, model, temperature, etc.
   - **MCP Servers:** Assign tools (optional)
4. Click **Save**

### Step 3: Start Chatting!

1. Select an agent from the dropdown
2. Type your message in the input box
3. Press Enter or click **Send**
4. Watch the AI respond in real-time! 🎉

## 🔌 Optional: Configure MCP Servers

MCP servers provide external tools to your agents (database access, file operations, APIs, etc.)

1. Click **🔌 MCP Servers**
2. Click **+ Add Server**
3. Configure:
   - **Name:** Database Server
   - **Endpoint:** Your MCP server URL
   - **Auth Token:** Bearer token if required
4. Click **Connect**
5. Assign server to agents in Agent Manager

## 📝 Usage Examples

### Example 1: Code Review
```
User: Can you review this React component for potential issues?
      [paste code]

Agent: I'll analyze this component...
       [provides detailed feedback]
```

### Example 2: Booking Operations (with MCP)
```
User: Show me bookings for today

Agent: [Uses GetTableData tool]
       Here are today's bookings:
       - 9:00 AM - Resource: John Doe
       - 2:00 PM - Resource: Jane Smith
```

## 🛠️ Common Commands

```bash
# Development server (hot reload)
npm run dev

# Production build
npm run build

# Start server only
npm start
```

## 🎯 Next Steps

- **[[Core-Concepts]]** - Understand agents, providers, and MCP
- **[[Agents]]** - Learn about agent configuration
- **[[MCP]]** - Integrate external tools
- **[[Architecture/Overview]]** - Dive into the architecture

## ⚠️ Troubleshooting

**Provider connection fails:**
- Verify endpoint URL is correct
- Check API key is valid
- Ensure CORS is enabled on your endpoint

**Agent doesn't respond:**
- Check provider is set as default
- Verify model deployment name matches exactly
- Open browser console for error messages

**MCP tools don't work:**
- Confirm MCP server is running
- Check server endpoint and auth token
- Verify server is assigned to the agent

See **[[Troubleshooting]]** for more solutions.
