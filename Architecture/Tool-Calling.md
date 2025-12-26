# Tool Calling Flow

Detailed flow of MCP tool execution during conversations.

## 🛠️ Complete Tool Calling Flow

```
┌─────────────────────────────────────────────────────────┐
│ 1. AGENT INITIALIZATION                                  │
│    Agent has MCP servers assigned                        │
│    - Load agent configuration                            │
│    - Check mcpServers: ["server-id-1", ...]             │
│    - Fetch tools from MCP servers                        │
└─────────────────────────────────────────────────────────┘
                           ↓
┌─────────────────────────────────────────────────────────┐
│ 2. USER QUERY                                            │
│    User: "Show me today's bookings"                      │
│    - Message requires database access                    │
│    - Agent has GetTableData tool available               │
└─────────────────────────────────────────────────────────┘
                           ↓
┌─────────────────────────────────────────────────────────┐
│ 3. AZURE OPENAI REQUEST WITH TOOLS                      │
│    Request payload includes:                             │
│    {                                                     │
│      messages: [...],                                    │
│      tools: [                                            │
│        {                                                 │
│          type: "function",                               │
│          function: {                                     │
│            name: "GetTableData",                         │
│            description: "...",                           │
│            parameters: { /* JSON schema */ }             │
│          }                                               │
│        }                                                 │
│      ]                                                   │
│    }                                                     │
└─────────────────────────────────────────────────────────┘
                           ↓
┌─────────────────────────────────────────────────────────┐
│ 4. AI DECIDES TO USE TOOL                               │
│    Azure OpenAI analyzes query and determines:           │
│    - Query needs database data                           │
│    - GetTableData tool can fulfill request               │
│    - Generates tool call                                 │
└─────────────────────────────────────────────────────────┘
                           ↓
┌─────────────────────────────────────────────────────────┐
│ 5. TOOL CALL IN RESPONSE                                │
│    Response contains:                                    │
│    {                                                     │
│      role: "assistant",                                  │
│      tool_calls: [                                       │
│        {                                                 │
│          id: "call_abc123",                              │
│          type: "function",                               │
│          function: {                                     │
│            name: "GetTableData",                         │
│            arguments: JSON.stringify({                   │
│              tableName: "booking",                       │
│              filterJson: "[{...}]",                      │
│              pageSize: 50                                │
│            })                                            │
│          }                                               │
│        }                                                 │
│      ]                                                   │
│    }                                                     │
└─────────────────────────────────────────────────────────┘
                           ↓
┌─────────────────────────────────────────────────────────┐
│ 6. AIPILOT INTERCEPTS TOOL CALL                         │
│    azureOpenAIService detects tool_calls                 │
│    - Extracts tool name and arguments                    │
│    - Validates tool is available                         │
│    - Prepares MCP request                                │
└─────────────────────────────────────────────────────────┘
                           ↓
┌─────────────────────────────────────────────────────────┐
│ 7. MCP SERVICE CALL                                     │
│    mcpService.callTool()                                 │
│    - Finds MCP server with tool                          │
│    - Builds request payload                              │
│    - Includes bearer token for auth                      │
└─────────────────────────────────────────────────────────┘
                           ↓
┌─────────────────────────────────────────────────────────┐
│ 8. HTTP REQUEST TO MCP SERVER                           │
│    POST https://mcp-server.com/execute                   │
│    Headers:                                              │
│      Authorization: Bearer {token}                       │
│      Content-Type: application/json                      │
│    Body:                                                 │
│    {                                                     │
│      name: "GetTableData",                               │
│      arguments: {                                        │
│        tableName: "booking",                             │
│        filterJson: "[...]",                              │
│        pageSize: 50                                      │
│      }                                                   │
│    }                                                     │
└─────────────────────────────────────────────────────────┘
                           ↓
┌─────────────────────────────────────────────────────────┐
│ 9. MCP SERVER EXECUTION                                 │
│    Server receives request:                              │
│    - Validates authentication                            │
│    - Parses tool name and arguments                      │
│    - Executes tool logic:                                │
│      * Connects to database                              │
│      * Applies filters                                   │
│      * Queries booking table                             │
│      * Returns results                                   │
└─────────────────────────────────────────────────────────┘
                           ↓
┌─────────────────────────────────────────────────────────┐
│ 10. MCP SERVER RESPONSE                                 │
│     Response:                                            │
│     {                                                    │
│       content: [                                         │
│         {                                                │
│           type: "text",                                  │
│           text: JSON.stringify([                         │
│             {                                            │
│               booking_time: "2025-12-26T09:00:00Z",     │
│               booking_resource_guid: "...",              │
│               booking_notes: "Team meeting"              │
│             },                                           │
│             ...                                          │
│           ])                                             │
│         }                                                │
│       ],                                                 │
│       isError: false                                     │
│     }                                                    │
└─────────────────────────────────────────────────────────┘
                           ↓
┌─────────────────────────────────────────────────────────┐
│ 11. TOOL RESULT BACK TO AZURE OPENAI                    │
│     Second request with tool results:                    │
│     {                                                    │
│       messages: [                                        │
│         ...previous messages,                            │
│         {                                                │
│           role: "assistant",                             │
│           tool_calls: [...]  // Original tool call       │
│         },                                               │
│         {                                                │
│           role: "tool",                                  │
│           tool_call_id: "call_abc123",                   │
│           content: "[{booking_time: ..., ...}]"          │
│         }                                                │
│       ],                                                 │
│       tools: [...]  // Same tools                        │
│     }                                                    │
└─────────────────────────────────────────────────────────┘
                           ↓
┌─────────────────────────────────────────────────────────┐
│ 12. AI INCORPORATES TOOL RESULTS                        │
│     Azure OpenAI receives tool results:                  │
│     - Analyzes data                                      │
│     - Formats response for user                          │
│     - Generates natural language                         │
└─────────────────────────────────────────────────────────┘
                           ↓
┌─────────────────────────────────────────────────────────┐
│ 13. FINAL RESPONSE TO USER                              │
│     Response:                                            │
│     {                                                    │
│       role: "assistant",                                 │
│       content: "Here are today's bookings:\n\n           │
│                 1. 9:00 AM - Team meeting\n              │
│                 2. 2:00 PM - Client call\n               │
│                 ..."                                     │
│     }                                                    │
└─────────────────────────────────────────────────────────┘
                           ↓
┌─────────────────────────────────────────────────────────┐
│ 14. UI DISPLAY                                           │
│     User sees formatted response with data               │
│     - Natural language explanation                       │
│     - Data incorporated seamlessly                       │
│     - No indication of tool usage (transparent)          │
└─────────────────────────────────────────────────────────┘
```

## 🔄 Multi-Tool Execution

When multiple tools are needed:

```
User: "Find John Doe and show his bookings"

Step 1: GetTableData(table: "resource", filter: name="John Doe")
  → Returns: { resource_guid: "abc-123" }

Step 2: GetTableData(table: "booking", filter: resource_guid="abc-123")
  → Returns: [booking1, booking2, ...]

Final: AI combines results and responds
```

## ⚡ Tool Call Patterns

### Pattern 1: Single Tool
```
Query → Tool Call → Result → Response
```

### Pattern 2: Sequential Tools
```
Query → Tool1 → Result1 → Tool2 → Result2 → Response
```

### Pattern 3: Parallel Tools (Not Yet Implemented)
```
Query → Tool1 + Tool2 → Results → Response
```

## 🛡️ Error Handling

### Tool Not Found
```typescript
if (!server.tools.find(t => t.name === toolName)) {
  return {
    toolCallId: id,
    result: null,
    error: "Tool not found"
  };
}
```

### Execution Error
```typescript
catch (error) {
  return {
    toolCallId: id,
    result: null,
    error: error.message
  };
}
```

### Network Error
- Timeout handling
- Retry logic
- User-friendly error messages

## 🔐 Security Flow

```
1. MCP Server requires bearer token
   ↓
2. AIPilot includes token in request
   ↓
3. Server validates token
   ↓
4. If invalid: 401 Unauthorized
   ↓
5. If valid: Execute tool
```

## 📊 Performance Considerations

### Tool Call Overhead
- Additional API round trip
- MCP server latency
- Data serialization/deserialization

### Optimization Strategies
- Cache tool results when appropriate
- Batch tool calls if possible
- Use appropriate timeouts
- Stream tool results if large

## 🧪 Testing Tool Calls

### Manual Test
```javascript
// In browser console
const toolCall = {
  name: "GetTableData",
  arguments: {
    tableName: "booking",
    pageSize: 10
  }
};

mcpService.callTool(toolCall).then(result => {
  console.log('Tool result:', result);
});
```

### Expected Result
```javascript
{
  toolCallId: "tool_1234567890",
  result: [
    { booking_time: "...", ... },
    ...
  ]
}
```

## 🔗 Related Documentation

- [[Overview]] - Architecture overview
- [[Message-Flow]] - Complete message flow
- [[../MCP/MCP]] - MCP integration guide
- [[../Agents/Agents]] - Assigning tools to agents
