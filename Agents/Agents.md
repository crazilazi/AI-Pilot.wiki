# Agents

Comprehensive guide to creating, configuring, and managing AI agents.

## 🤖 What is an Agent?

An **Agent** is an AI assistant with:
- **Unique personality** - Defined by system prompt
- **Specialized knowledge** - Focused on specific domains
- **Custom configuration** - Model parameters, tools, appearance
- **Persistent identity** - Saved and reusable

## 📋 Agent Structure

```typescript
interface Agent {
  id: string;                    // Unique identifier
  name: string;                  // Display name
  description: string;           // What the agent does
  systemPrompt: string;          // AI personality and instructions
  icon: string;                  // Emoji or icon
  color: string;                 // UI theme color
  modelConfig: ModelConfig;      // LLM configuration
  mcpServers: string[];         // Connected MCP server IDs
  createdAt: number;            // Unix timestamp
  updatedAt: number;            // Unix timestamp
  isActive: boolean;             // Can be used?
  isBuiltIn: boolean;           // Protected from deletion?
}
```

## 🎨 Built-in Agent Templates

### 💻 Development Helper
**Purpose:** General software development assistance  
**Best For:** Writing code, explaining concepts, best practices  
**Recommended Model:** GPT-4

### 🔍 Code Reviewer
**Purpose:** Code quality and security review  
**Best For:** Pull request reviews, code audits  
**Recommended Model:** GPT-4

### 🐛 Debugger
**Purpose:** Bug identification and resolution  
**Best For:** Troubleshooting errors, stack trace analysis  
**Recommended Model:** GPT-4

### 📅 Booking Operations Agent
**Purpose:** Database operations for booking system  
**Best For:** Managing bookings, resources, jobs via database  
**Recommended Model:** GPT-4  
**Built-in:** Yes (cannot be deleted)

### 🤖 General Assistant
**Purpose:** Versatile general-purpose helper  
**Best For:** General questions, conversations, diverse tasks  
**Recommended Model:** GPT-4

## ✨ Creating an Agent

### Method 1: From Template (Recommended)

1. Click **🤖 Manage Agents**
2. Click **Create from Template**
3. Select a template
4. Customize (optional)
5. Click **Save**

### Method 2: From Scratch

1. Click **🤖 Manage Agents**
2. Click **+ Create Agent**
3. Fill in the form with all details
4. Click **Save**

## 🛠️ Model Configuration

Fine-tune agent behavior with model parameters:

| Parameter | Range | Use Case |
|-----------|-------|----------|
| **temperature** | 0.0 - 2.0 | 0.1 for code, 0.7 for chat, 1.2 for creative |
| **maxTokens** | 1 - 4096+ | 500 short, 2000 detailed, 4000 long-form |
| **topP** | 0.0 - 1.0 | Usually 1.0, or 0.9 for focused |
| **frequencyPenalty** | -2.0 - 2.0 | 0.5 to avoid repetition |
| **presencePenalty** | -2.0 - 2.0 | 0.6 for diverse responses |

## 📝 Writing System Prompts

### Basic Structure

```
You are a [role] assistant.

Your primary responsibilities:
- Responsibility 1
- Responsibility 2
- Responsibility 3

Guidelines:
- Guideline 1
- Guideline 2

Communication style:
- Style point 1
- Style point 2
```

### Tips for Effective Prompts

✅ **Be Specific** - Clear responsibilities and constraints  
✅ **Include Examples** - Show expected output format  
✅ **Define Tone** - Professional, casual, technical  
✅ **Set Boundaries** - What NOT to do  

❌ **Avoid Vague** - "Be helpful" is too generic  
❌ **No Contradictions** - Conflicting instructions confuse  

## 🔌 Assigning MCP Servers

1. Open **Agent Manager**
2. Edit agent
3. Scroll to **MCP Servers** section
4. Select servers from dropdown
5. Save

## 🔄 Managing Agents

### Viewing All Agents
- Click **🤖 Manage Agents**
- View list of all agents

### Editing an Agent
- Click **✏️ Edit** on agent card
- Modify settings
- Click **Save**

### Deleting an Agent
- Click **🗑️ Delete** on agent card
- Confirm deletion
- Built-in agents cannot be deleted

### Switching Agents
- Use dropdown in chat header
- Select agent
- New agent context applies immediately

## 💡 Best Practices

1. **One Agent Per Purpose** - Create specialized agents
2. **Test System Prompts** - Iterate and refine
3. **Use Descriptive Names** - "Python Code Reviewer" not "Agent 1"
4. **Match Model to Task** - GPT-4 for complex, GPT-3.5 for speed
5. **Document in Description** - Clarify purpose and capabilities

## 🔐 Security Considerations

- Avoid user-provided content in system prompts
- Be cautious with write/delete tools
- Use read-only tools for general agents
- Keep API keys secure

## 🔗 Related Documentation

- [[../Core-Concepts]] - Understanding agents fundamentals
- [[../Providers/AI-Providers]] - Configuring AI providers
- [[../MCP/MCP]] - Adding tools to agents
- [[../Architecture/Overview]] - How agents fit in architecture
