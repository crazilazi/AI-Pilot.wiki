# Core Concepts

Understanding the fundamental building blocks of AIPilot.

## 🤖 Agent

An **Agent** is an AI assistant with a unique personality, knowledge, and capabilities.

### Anatomy of an Agent

```typescript
interface Agent {
  id: string;                    // Unique identifier
  name: string;                  // Display name (e.g., "Code Reviewer")
  description: string;           // What the agent does
  systemPrompt: string;          // AI instructions/personality
  icon: string;                  // Emoji or icon
  color: string;                 // UI theme color
  modelConfig: ModelConfig;      // LLM settings
  mcpServers: string[];         // Connected tool servers
  isActive: boolean;             // Can be used?
  isBuiltIn: boolean;           // Protected from deletion?
}
```

### Key Properties

| Property | Purpose | Example |
|----------|---------|---------|
| `systemPrompt` | Defines agent's personality and instructions | "You are a code reviewer..." |
| `modelConfig` | LLM parameters (temperature, max tokens) | `{ temperature: 0.7, model: 'gpt-4' }` |
| `mcpServers` | Array of MCP server IDs for tool access | `['db-server', 'file-server']` |
| `isBuiltIn` | If true, cannot be deleted (e.g., Booking Ops) | `true` or `false` |

### Agent Types (Templates)

AIPilot includes pre-built agent templates:

1. **💻 Development Helper** - Code writing, debugging, tech questions
2. **🔍 Code Reviewer** - Quality, security, best practices review
3. **🐛 Debugger** - Bug identification and fixing guidance
4. **📅 Booking Operations** - Specialized database operations agent
5. **🤖 General Assistant** - Versatile general-purpose helper

### Creating Custom Agents

You can create agents from scratch or templates:
- Define custom system prompts
- Configure model parameters
- Assign specific MCP tools
- Set visual appearance (icon, color)

---

## 🔌 AI Provider

An **AI Provider** abstracts the connection to an AI service (Azure OpenAI, OpenAI, Anthropic).

### Provider Structure

```typescript
interface AIProvider {
  id: string;                    // Unique identifier
  name: string;                  // Display name
  endpoint: string;              // API endpoint URL
  apiKey?: string;               // Optional (can use .env)
  models: AIProviderModel[];     // Available models
  isActive: boolean;             // Currently usable?
  isDefault: boolean;           // Default for new agents?
}
```

### Supported Providers

| Provider | Endpoint Format | Example |
|----------|----------------|---------|
| **Azure OpenAI** | `https://<resource>.openai.azure.com` | `https://my-ai.openai.azure.com` |
| **OpenAI** | `https://api.openai.com/v1` | Standard OpenAI API |
| **Anthropic** | `https://api.anthropic.com` | Claude API |

### Model vs Deployment

- **Model**: Logical name of the AI model (e.g., "gpt-4")
- **Deployment**: Provider-specific deployment identifier
  - Azure: Your deployment name (can differ from model name)
  - OpenAI: Same as model name
  - Anthropic: Model version string

### Provider Configuration Flow

```
User clicks 🔧 AI Providers
  → Add Provider Form
  → Fills endpoint, models, keys
  → Saves to localStorage
  → Provider available in agent configs
```

---

## 🛠️ Model Context Protocol (MCP)

**MCP** enables AI agents to use external tools and data sources during conversations.

### What is MCP?

Model Context Protocol is a standard for connecting AI models to external capabilities:
- **Database queries** (read, write, update, delete)
- **File operations** (read, write, search)
- **API calls** (REST APIs, webhooks)
- **Custom tools** (calculators, validators, etc.)

### MCP Server Structure

```typescript
interface MCPServer {
  id: string;                    // Unique identifier
  name: string;                  // Display name
  endpoint: string;              // MCP server URL
  bearerToken?: string;          // Auth token
  status: 'connected' | 'disconnected' | 'error';
  tools: MCPTool[];             // Available tools
}
```

### How MCP Works

```
User sends message to agent
  ↓
Agent decides to use a tool
  ↓
AIPilot calls MCP server
  ↓
MCP server executes tool (DB query, file read, etc.)
  ↓
Result returned to agent
  ↓
Agent incorporates result in response
```

### Example MCP Tools

**GetTableData** - Fetch database records
```json
{
  "name": "GetTableData",
  "arguments": {
    "tableName": "booking",
    "filterJson": "[{\"Field\":\"booking_time\",\"Operator\":\"GreaterThanOrEqual\",\"Value\":\"2025-12-26\"}]",
    "pageSize": 10
  }
}
```

**CreateRecord** - Insert new database record
```json
{
  "name": "CreateRecord",
  "arguments": {
    "tableName": "booking",
    "recordData": {
      "booking_time": "2025-12-26T14:00:00Z",
      "booking_resource_guid": "abc-123"
    }
  }
}
```

---

## 💾 Model Configuration

Fine-tune how the AI model behaves:

```typescript
interface ModelConfig {
  providerId: string;           // Which provider to use
  provider: string;             // Provider display name
  model: string;                // Model name/deployment
  temperature: number;          // 0.0 (precise) to 2.0 (creative)
  maxTokens: number;           // Max response length
  topP: number;                // Nucleus sampling (0-1)
  frequencyPenalty: number;    // Reduce repetition (-2 to 2)
  presencePenalty: number;     // Encourage new topics (-2 to 2)
}
```

### Parameter Guide

| Parameter | Range | Effect | Use Case |
|-----------|-------|--------|----------|
| `temperature` | 0.0 - 2.0 | Higher = more creative | 0.1 for code, 0.7 for chat, 1.2 for creative writing |
| `maxTokens` | 1 - 4096+ | Response length limit | 500 for short, 2000 for detailed, 4000 for long-form |
| `topP` | 0.0 - 1.0 | Alternative to temperature | Usually 1.0, or 0.9 for focused |
| `frequencyPenalty` | -2.0 - 2.0 | Reduces word repetition | 0.5 to avoid repetition |
| `presencePenalty` | -2.0 - 2.0 | Encourages new topics | 0.6 for diverse responses |

### Recommended Presets

**Precise (Code, Technical)**
```json
{
  "temperature": 0.1,
  "maxTokens": 2000,
  "topP": 1.0,
  "frequencyPenalty": 0,
  "presencePenalty": 0
}
```

**Balanced (General Chat)**
```json
{
  "temperature": 0.7,
  "maxTokens": 2000,
  "topP": 1.0,
  "frequencyPenalty": 0.5,
  "presencePenalty": 0.5
}
```

**Creative (Brainstorming)**
```json
{
  "temperature": 1.2,
  "maxTokens": 2000,
  "topP": 0.9,
  "frequencyPenalty": 1.0,
  "presencePenalty": 1.0
}
```

---

## 📬 Messages

Messages are the conversation units between user and agent.

```typescript
interface Message {
  id: string;                    // Unique message ID
  role: 'user' | 'assistant' | 'system';
  content: string;               // Message text
  timestamp: number;             // Unix timestamp
}
```

### Message Roles

- **user**: Messages from the human user
- **assistant**: Responses from the AI agent
- **system**: Internal system messages (hidden from UI)

### Message Flow

```
User types message
  → Redux action dispatched
  → Epic calls Azure OpenAI service
  → Streaming response begins
  → Chunks added to message state
  → UI updates in real-time
  → Final message saved to history
```

---

## 🗄️ State Management

AIPilot uses **Redux + Redux Observable** for state management.

### State Structure

```typescript
interface RootState {
  agent: AgentState;            // Current conversation
  agents: AgentsState;          // All agents
  mcpServers: MCPServersState;  // MCP servers
  aiProviders: AIProvidersState; // AI providers
}
```

### Key Slices

| Slice | Purpose | Storage |
|-------|---------|---------|
| `agent` | Current chat session, messages | In-memory (cleared on refresh) |
| `agents` | All agents configuration | localStorage |
| `mcpServers` | MCP server configs | localStorage |
| `aiProviders` | AI provider configs | localStorage |

### Data Persistence

- **Persistent**: Agents, MCP servers, AI providers (localStorage)
- **Transient**: Current chat messages (lost on page refresh)

**Note:** Chat history is intentionally not persisted for privacy. Each session starts fresh.

---

## 🔄 Next Steps

- **[[Architecture/Overview]]** - System architecture deep dive
- **[[Agents]]** - Agent management guide
- **[[Providers]]** - Provider configuration
- **[[MCP]]** - MCP integration details
- **[[State-Management]]** - Redux patterns and epics
