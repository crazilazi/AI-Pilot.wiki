# Glossary

Comprehensive glossary of terms used throughout AIPilot.

## 🤖 AI & Agents

**Agent**  
An AI persona with custom system prompt, model configuration, and memory. Each agent has a unique personality and can be assigned specific MCP tools.

**System Prompt**  
Instructions that define an agent's personality, knowledge, and behavior. Sent with every conversation but invisible to the user.

**Model Configuration**  
Parameters that control how the AI model behaves (temperature, max tokens, top-p, penalties).

**Temperature**  
Controls randomness in responses. 0.0 = deterministic, 2.0 = very creative. Typical: 0.1 for code, 0.7 for chat, 1.2 for creative writing.

**Max Tokens**  
Maximum length of AI response. Limits both cost and response length.

**Token**  
Unit of text (roughly 4 characters or 0.75 words). Used for billing and length limits.

## 🔌 Providers

**AI Provider**  
Configuration for an AI service endpoint (Azure OpenAI, OpenAI, Anthropic). Contains endpoint URL, API key, and available models.

**Endpoint**  
The URL where AI API requests are sent.

**Deployment**  
Azure-specific: A named instance of a model in your Azure OpenAI resource.

**Model**  
The specific AI model (GPT-4, GPT-3.5 Turbo, Claude 3, etc.).

**API Key**  
Secret credential used to authenticate with AI provider.

## 🛠️ MCP (Model Context Protocol)

**MCP**  
Model Context Protocol - A standard for connecting AI models to external tools and data sources.

**MCP Server**  
A service that exposes tools that AI agents can use (database queries, file operations, API calls, etc.).

**Tool**  
A function that an AI agent can call to perform actions or retrieve data.

**Tool Call**  
When an AI agent invokes a tool during a conversation.

**Bearer Token**  
Authentication token used to secure MCP server requests.

## 🏗️ Architecture

**Redux**  
State management library that holds all application state in a single store.

**Redux Observable**  
Middleware for handling async operations in Redux using RxJS observables.

**Epic**  
A function that listens for specific Redux actions and performs async operations (API calls, storage, etc.).

**Action**  
An object that describes a state change. Has a `type` and optional `payload`.

**Reducer**  
A pure function that updates state based on actions.

**Slice**  
A portion of Redux state with its own reducer (agent, agents, mcpServers, aiProviders).

**Store**  
The single source of truth for application state. Created by combining reducers.

**Dispatcher**  
Helper functions for dispatching actions with proper types.

**Thunk**  
An alternative async pattern (less used in AIPilot, epics preferred).

## 📦 State & Storage

**localStorage**  
Browser storage mechanism where agents, providers, and MCP servers are persisted.

**Persistent State**  
State that survives page refreshes (agents, providers, MCP servers).

**Transient State**  
State that is lost on refresh (current chat messages, loading status).

**Session**  
Current conversation context. Cleared on page refresh.

**Storage Adapter**  
Abstraction layer over localStorage that allows easy migration to REST API.

## 🔄 Patterns & Concepts

**Streaming**  
Receiving AI responses incrementally (word by word) instead of waiting for complete response.

**Chunk**  
A small piece of streaming response.

**Observable**  
RxJS construct for handling async data streams.

**Epic Middleware**  
Redux middleware that runs epics and handles their observables.

**Action Type**  
String constant that identifies an action (e.g., "agents/CREATE_AGENT_REQUEST").

**Payload**  
Data carried by an action.

## 🎨 UI Components

**ChatInterface**  
Main conversation screen where users interact with agents.

**AgentManager**  
UI for creating, editing, and deleting agents.

**AgentSelector**  
Dropdown for switching between agents.

**AIProviderSettings**  
UI for configuring AI provider endpoints.

**MCPServerManager**  
UI for managing MCP server connections.

**MessageRenderer**  
Component that renders markdown-formatted AI responses with syntax highlighting.

## 📝 Message Types

**User Message**  
Message sent by the human user. Role: "user".

**Assistant Message**  
Response from the AI agent. Role: "assistant".

**System Message**  
Internal instructions to the AI. Role: "system".

**Tool Message**  
Results from tool execution. Role: "tool".

## 🔐 Security

**CORS**  
Cross-Origin Resource Sharing - Browser security feature that can block API requests.

**dangerouslyAllowBrowser**  
Azure OpenAI SDK flag that allows browser-based API calls (bypasses warning).

**API Key Exposure**  
Security risk where API keys are visible in browser (localStorage or DevTools).

**Proxy Server**  
Backend server that forwards requests to AI provider, keeping API keys server-side.

## 🧪 Development

**Hot Reload**  
Development feature where code changes are reflected immediately without full page refresh.

**Webpack**  
Build tool that bundles TypeScript/React code for browser.

**TypeScript**  
Typed superset of JavaScript used throughout AIPilot.

**TSConfig**  
TypeScript configuration file.

**DevTools**  
Browser developer tools for debugging (console, network, Redux extension).

## 📊 Monitoring & Debugging

**Redux DevTools**  
Browser extension for inspecting Redux state and actions.

**Console Logging**  
Debug output in browser console.

**Network Tab**  
Browser DevTools tab showing HTTP requests/responses.

**State Inspection**  
Viewing current Redux state for debugging.

## 🚀 Deployment

**Production Build**  
Optimized bundle for deployment (`npm run build`).

**Development Server**  
Local server for development with hot reload (`npm run dev`).

**Environment Variables**  
Configuration values in `.env` file (API keys, endpoints).

**Dist Folder**  
Output directory containing built/bundled files.

## 🔗 Abbreviations

**AI** - Artificial Intelligence  
**API** - Application Programming Interface  
**CRUD** - Create, Read, Update, Delete  
**CORS** - Cross-Origin Resource Sharing  
**HTTP** - Hypertext Transfer Protocol  
**HTTPS** - HTTP Secure  
**JSON** - JavaScript Object Notation  
**JWT** - JSON Web Token  
**LLM** - Large Language Model  
**MCP** - Model Context Protocol  
**REST** - Representational State Transfer  
**SDK** - Software Development Kit  
**UI** - User Interface  
**URL** - Uniform Resource Locator  
**UUID** - Universally Unique Identifier  

## 📚 Related Documentation

- [[Home]] - Wiki home
- [[Core-Concepts]] - Understanding core concepts
- [[Quick-Start]] - Getting started guide
- [[Architecture/Overview]] - Architecture overview
