# Model Context Protocol (MCP)

Complete guide to integrating external tools and data sources with AI agents.

## 🛠️ What is MCP?

**Model Context Protocol (MCP)** enables AI agents to access external tools and data sources during conversations.

Think of MCP as a "plugin system" for AI - agents can query databases, read files, call APIs, and more.

## 🎯 Purpose

Enable tool execution beyond model context:
- Database queries
- File operations  
- API calls
- Custom tools

## 📋 MCP Server Structure

```typescript
interface MCPServer {
  id: string;
  name: string;
  endpoint: string;
  bearerToken?: string;
  status: 'connected' | 'disconnected' | 'error';
  tools: MCPTool[];
}
```

## 🔌 How MCP Works

```
User Message
  ↓
Agent decides to use tool
  ↓
Azure OpenAI returns tool_call
  ↓
AIPilot calls MCP server
  ↓
MCP server executes tool
  ↓
Result returned to agent
  ↓
Agent incorporates result in response
```

## 🔧 Lifecycle

### 1. Connect Server
- Add MCP server configuration
- Provide endpoint and bearer token
- Click Connect

### 2. Discover Tools
- Server returns available tools
- Tools listed with descriptions
- Input schemas validated

### 3. Execute on Demand
- Agent decides when to use tools
- Tools called during conversation
- Results incorporated in response

## 🔧 Configuring MCP Servers

### Adding an MCP Server

1. Click **🔌 MCP Servers**
2. Click **+ Add Server**
3. Configure:
   - **Name:** Server name
   - **Endpoint:** MCP server URL
   - **Bearer Token:** Auth token (optional)
4. Click **Connect**

### Server Status

- **🟢 Connected** - Server reachable, tools loaded
- **🔴 Disconnected** - Not connected
- **⚠️ Error** - Connection failed

## 🛠️ MCP Tool Examples

### Database Query Tool

**GetTableData** - Fetch database records

```json
{
  \"name\": \"GetTableData\",
  \"arguments\": {
    \"tableName\": \"booking\",
    \"filterJson\": \"[{...}]\",
    \"pageSize\": 50
  }
}
```

### Create Record Tool

**CreateRecord** - Insert new record

```json
{
  \"name\": \"CreateRecord\",
  \"arguments\": {
    \"tableName\": \"booking\",
    \"recordData\": {
      \"booking_time\": \"2025-12-26T14:00:00Z\"
    }
  }
}
```

## 🤖 Assigning Tools to Agents

1. Open **🤖 Manage Agents**
2. Edit agent
3. Scroll to **MCP Servers** section
4. Select servers (multi-select)
5. Save agent

**Effect:** Agent can now use all tools from selected servers

## 📝 Writing Tool-Aware System Prompts

```
You are a [role] assistant with access to:

1. ToolName1 - Description
2. ToolName2 - Description

Guidelines:
- Use tools when appropriate
- Confirm destructive operations
- Handle errors gracefully
```

## 🔐 Authentication & Security

### Bearer Token Authentication

```typescript
headers: {
  'Authorization': \Bearer \\,
  'Content-Type': 'application/json'
}
```

### Security Best Practices

✅ **Use HTTPS** - Encrypted connections  
✅ **Rotate Tokens** - Regular updates  
✅ **Least Privilege** - Minimal permissions  
✅ **Audit Logs** - Track tool usage  

❌ **Don't** store sensitive tokens in localStorage  
❌ **Don't** expose admin tools to all agents  

## 🚨 Troubleshooting

### "Failed to connect to MCP server"
1. Verify server is running
2. Check endpoint URL
3. Validate bearer token
4. Check CORS configuration

### "Tool not found"
1. Reconnect to server
2. Verify tool name
3. Check server implementation

### Tools not being used
1. Update system prompt to mention tools
2. Provide usage examples
3. Verify server assigned to agent

## 📊 Building Your Own MCP Server

### Required Endpoints

**1. Tool Listing**
```http
GET /tools
Authorization: Bearer {token}

Response: { \"tools\": [...] }
```

**2. Tool Execution**
```http
POST /execute
Authorization: Bearer {token}

Body: { \"name\": \"...\", \"arguments\": {...} }
Response: { \"content\": [...] }
```

## 🔗 Related Documentation

- [[../Core-Concepts]] - Understanding MCP
- [[../Agents/Agents]] - Assigning tools
- [[../Architecture/Tool-Calling]] - Technical flow
- [[../Extending/Extending]] - Building MCP servers
