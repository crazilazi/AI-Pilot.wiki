# Architecture Overview

AIPilot follows a **layered clean architecture** pattern with clear separation of concerns.

## 🏗️ High-Level Architecture

```
┌─────────────────────────────────────────────────────────┐
│                    PRESENTATION LAYER                    │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐ │
│  │ ChatInterface│  │ AgentManager │  │  AIProvider  │ │
│  │              │  │              │  │   Settings   │ │
│  └──────────────┘  └──────────────┘  └──────────────┘ │
│  React Components (UI) - User interactions              │
└─────────────────────────────────────────────────────────┘
                           ↕
┌─────────────────────────────────────────────────────────┐
│                 STATE MANAGEMENT LAYER                   │
│  ┌──────────────────────────────────────────────────┐  │
│  │              Redux Store (Central State)          │  │
│  │  • agent (current chat)                           │  │
│  │  • agents (all agents)                            │  │
│  │  • mcpServers (tool servers)                      │  │
│  │  • aiProviders (AI providers)                     │  │
│  └──────────────────────────────────────────────────┘  │
│                           ↕                              │
│  ┌──────────────────────────────────────────────────┐  │
│  │         Redux Observable Epics (RxJS)            │  │
│  │  • Handle async operations                        │  │
│  │  • Side effects (API calls, storage)              │  │
│  │  • Stream processing                              │  │
│  └──────────────────────────────────────────────────┘  │
└─────────────────────────────────────────────────────────┘
                           ↕
┌─────────────────────────────────────────────────────────┐
│                     SERVICE LAYER                        │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐ │
│  │  Azure       │  │  MCP Service │  │  Storage     │ │
│  │  OpenAI      │  │              │  │  Service     │ │
│  │  Service     │  │              │  │              │ │
│  └──────────────┘  └──────────────┘  └──────────────┘ │
│  Business logic and external integrations                │
└─────────────────────────────────────────────────────────┘
                           ↕
┌─────────────────────────────────────────────────────────┐
│                      DATA LAYER                          │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐ │
│  │ localStorage │  │  Azure AI    │  │  MCP Server  │ │
│  │              │  │   Endpoint   │  │              │ │
│  └──────────────┘  └──────────────┘  └──────────────┘ │
│  Data persistence and external APIs                      │
└─────────────────────────────────────────────────────────┘
```

## 📦 Layer Responsibilities

### 1. Presentation Layer (React Components)

**Purpose:** Display UI and handle user interactions

**Components:**
- `ChatInterface.tsx` - Main chat screen
- `AgentManager.tsx` - Agent CRUD operations
- `AgentSelector.tsx` - Agent dropdown selector
- `AIProviderSettings.tsx` - Provider configuration
- `MCPServerManager.tsx` - MCP server management
- `MessageRenderer.tsx` - Markdown message rendering

**Key Pattern:**
```typescript
// Components connect to Redux
const messages = useSelector(state => state.agent.messages);
const dispatch = useDispatch();

// Dispatch actions
dispatch(sendMessage({ text: 'Hello' }));
```

### 2. State Management Layer (Redux + RxJS)

**Purpose:** Centralized state management with reactive side effects

**Architecture:**
```
Action Types (constants)
    ↓
Actions (action creators)
    ↓
Epics (async handlers) ──→ External Services
    ↓
Reducers (state updates)
    ↓
Store (single source of truth)
```

**Directory Structure:**
```
redux/
├── actionTypes/      # Action type constants
├── actions/          # Action creator functions
├── epics/           # Redux Observable epics (async)
├── reducers/        # State update logic
├── slices/          # Combined logic (like Redux Toolkit)
├── dispatchers/     # Typed dispatch helpers
├── thunks/          # Async thunk actions
└── store.ts         # Store configuration
```

**Example Flow:**
```typescript
// 1. Component dispatches action
dispatch(createAgentRequest(newAgent));

// 2. Epic intercepts action
createAgentEpic: ofType(CREATE_AGENT_REQUEST)
  → calls agentsStorage.create(agent)
  → dispatches createAgentSuccess(agent)

// 3. Reducer updates state
case CREATE_AGENT_SUCCESS:
  return { ...state, agents: [...state.agents, action.payload] }

// 4. Component re-renders with new data
```

### 3. Service Layer

**Purpose:** Business logic and external integrations

**Services:**

**`azureOpenAIService.ts`**
- Initializes Azure OpenAI client
- Sends messages with streaming
- Handles tool calling
- Error handling and retries

**`mcpService.ts`**
- Connects to MCP servers
- Lists available tools
- Executes tool calls
- Returns tool results

**`agentManagerService.ts`**
- CRUD operations for agents
- Template management
- Agent validation

**`mcpManagerService.ts`**
- MCP server lifecycle
- Connection management
- Tool discovery

**`storageService.ts`**
- Abstraction over localStorage
- Adapter pattern for future REST API
- Type-safe storage operations

**Key Pattern:**
```typescript
class AzureOpenAIService {
  initialize(config: AzureOpenAIConfig): void { }
  
  async sendMessage(messages: Message[]): Promise<string> { }
  
  async streamMessage(
    messages: Message[], 
    onChunk: (chunk: string) => void
  ): Promise<void> { }
}
```

### 4. Data Layer

**Purpose:** Data persistence and external APIs

**Data Sources:**
- **localStorage** - Agents, MCP servers, AI providers
- **Azure OpenAI API** - LLM completions
- **MCP Servers** - External tools and data
- **OpenAI API** - Alternative LLM provider
- **Anthropic API** - Claude models

**Storage Keys:**
```typescript
const STORAGE_KEYS = {
  AGENTS: 'aipilot-ai-agents',
  MCP_SERVERS: 'aipilot-ai-mcp-servers',
  AI_PROVIDERS: 'aipilot-ai-providers',
};
```

## 🔄 Data Flow Patterns

### Pattern 1: User Sends Message

```
User types message
  ↓
ChatInterface dispatches sendMessage()
  ↓
agentSlice reducer adds user message to state
  ↓
sendMessageEpic intercepts action
  ↓
Calls azureOpenAIService.streamMessage()
  ↓
Streams response chunks
  ↓
Epic dispatches receiveMessageChunk() for each chunk
  ↓
Reducer updates assistant message
  ↓
ChatInterface re-renders with new message
```

### Pattern 2: Create Agent

```
User clicks "Create Agent"
  ↓
AgentManager dispatches createAgentRequest()
  ↓
createAgentEpic intercepts
  ↓
Calls agentsStorage.create(agent)
  ↓
Storage saves to localStorage
  ↓
Epic dispatches createAgentSuccess(agent)
  ↓
agentsReducer adds agent to state
  ↓
AgentManager re-renders with new agent
```

### Pattern 3: MCP Tool Call

```
Agent decides to use tool
  ↓
azureOpenAIService receives tool_calls in response
  ↓
For each tool call:
  ↓
  Calls mcpService.callTool(toolCall)
  ↓
  MCP server executes tool
  ↓
  Returns result
  ↓
Send tool results back to Azure OpenAI
  ↓
Agent incorporates results in final response
```

## 🏛️ Design Patterns Used

### 1. **Singleton Pattern**
Services are instantiated once and exported:
```typescript
class AgentManagerService { }
export default new AgentManagerService();
```

### 2. **Adapter Pattern**
Storage service abstracts localStorage/REST API:
```typescript
interface IStorageAdapter<T> {
  getAll(): Promise<T[]>;
  create(item: T): Promise<T>;
}
```

### 3. **Observer Pattern**
Redux Observable uses RxJS observables for reactive state:
```typescript
const epic: Epic = action$ => 
  action$.pipe(
    ofType(ACTION_TYPE),
    mergeMap(action => /* async work */)
  );
```

### 4. **Factory Pattern**
AgentFactory creates agents from templates:
```typescript
class AgentFactory {
  static createFromTemplate(id: string): Agent;
  static getDefaultAgents(): Agent[];
}
```

### 5. **Repository Pattern**
Storage service provides data access abstraction:
```typescript
export const agentsStorage = new LocalStorageAdapter<Agent>();
```

## 📁 Project Structure

```
AI-Pilot/
├── public/
│   └── index.html
├── src/
│   ├── components/          # React components
│   ├── redux/              # State management
│   │   ├── actions/        # Action creators
│   │   ├── actionTypes/    # Constants
│   │   ├── epics/          # Async handlers
│   │   ├── reducers/       # State updates
│   │   ├── slices/         # Combined logic
│   │   └── store.ts        # Store config
│   ├── services/           # Business logic
│   ├── types/              # TypeScript types
│   ├── utils/              # Helper functions
│   ├── styles/             # CSS
│   ├── constants/          # App constants
│   ├── examples/           # Usage examples
│   ├── App.tsx             # Root component
│   └── index.tsx           # Entry point
├── .env.example            # Environment template
├── package.json            # Dependencies
├── tsconfig.json           # TypeScript config
└── webpack.config.js       # Build config
```

## 🔐 Security Architecture

### API Key Management
- API keys stored in `.env` (not committed)
- Optional per-provider keys in localStorage
- Keys never sent to any server except target AI provider

### CORS Handling
- Uses `dangerouslyAllowBrowser: true` for Azure OpenAI
- Requires AI provider endpoints to allow browser requests
- Production should use proxy server

### Data Privacy
- Chat history NOT persisted (privacy by design)
- Only configurations saved to localStorage
- No telemetry or external tracking

## 🚀 Scalability Considerations

### Current Limitations
- Browser-only (no backend)
- localStorage limits (~5-10MB per domain)
- Single-user only
- No chat history persistence

### Future Migration Path
Storage service uses adapter pattern for easy REST API migration:

```typescript
// Current: localStorage
export const agentsStorage = new LocalStorageAdapter<Agent>();

// Future: REST API
export const agentsStorage = new RestApiAdapter<Agent>('/api/agents');
```

No changes needed in Redux slices or components!

## 📚 Related Documentation

- **[[Architecture/Message-Flow]]** - Detailed message processing
- **[[Architecture/Tool-Calling]]** - MCP tool execution flow
- **[[State-Management]]** - Redux patterns deep dive
- **[[Persistence]]** - Storage and migration strategies
