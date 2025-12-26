# 🚁 AIPilot Wiki

Welcome to the AIPilot documentation! This wiki provides comprehensive technical documentation for developers and system architects.

## 📖 What is AIPilot?

AIPilot is a **browser-based multi-agent AI platform** built with React, TypeScript, and Redux Observable. It enables orchestration of multiple AI agents with different personalities, each powered by configurable AI providers (Azure OpenAI, OpenAI, Anthropic) and equipped with external tools via Model Context Protocol (MCP).

**Key Features:**
- 🤖 **Multi-Agent System** - Create and manage multiple AI agents with custom personalities
- 🔌 **Provider Agnostic** - Switch between Azure OpenAI, OpenAI, and Anthropic
- 🛠️ **MCP Integration** - Connect external tools and data sources via Model Context Protocol
- 💾 **Persistent Storage** - All configurations saved to browser localStorage
- 🌊 **Streaming Responses** - Real-time response streaming with RxJS
- 🏗️ **Clean Architecture** - Enterprise Redux pattern with epics, actions, reducers

## 👥 Who This Is For

- **Full-Stack Developers** - Building AI-powered web applications
- **Platform Engineers** - Creating internal AI tooling and copilots
- **AI System Architects** - Designing multi-agent AI systems
- **React Developers** - Learning enterprise Redux patterns with RxJS

## 🚀 Quick Navigation

### Getting Started
- **[[Quick-Start]]** - Installation and basic setup
- **[[Core-Concepts]]** - Understanding agents, providers, and MCP

### Architecture
- **[[Architecture/Overview]]** - High-level architecture
- **[[Architecture/Message-Flow]]** - How messages flow through the system
- **[[Architecture/Tool-Calling]]** - MCP tool execution flow
- **[[State-Management/State-Management]]** - Redux Observable patterns

### Features
- **[[Agents/Agents]]** - Creating and managing AI agents
- **[[Providers/AI-Providers]]** - Configuring AI provider endpoints
- **[[MCP/MCP]]** - Model Context Protocol integration
- **[[Persistence/Storage]]** - Data storage and migration

### Advanced
- **[[Deployment/Deployment]]** - Production deployment guide
- **[[Security/Security]]** - Security considerations
- **[[Troubleshooting/Troubleshooting]]** - Common issues and solutions

## 🎯 Quick Start

```bash
# Clone and install
git clone <repo-url>
cd AI-Pilot
npm install

# Configure API key
copy .env.example .env
# Edit .env with your API key

# Start development server
npm start
```

Open http://localhost:8080 and configure your first AI provider and agent!

## 📚 Core Concepts

| Concept | Description |
|---------|-------------|
| **Agent** | An AI persona with custom system prompt, model config, and MCP tools |
| **Provider** | AI service endpoint (Azure OpenAI, OpenAI, Anthropic) |
| **MCP Server** | External tool/data source accessible via Model Context Protocol |
| **Model Config** | Temperature, max tokens, and other LLM parameters |
| **Session** | Conversation history stored in Redux state |

## 🏗️ Technology Stack

- **React 19** - UI framework
- **TypeScript** - Type safety
- **Redux + Redux Observable** - State management with RxJS epics
- **Azure OpenAI SDK** - AI integration
- **MCP SDK** - Tool protocol
- **Webpack** - Build tooling
- **LocalStorage** - Data persistence

## 📄 License

This project is for educational and internal use. See repository for license details.

---

**Need Help?** Check [[Troubleshooting]] or review [[Core-Concepts]]
