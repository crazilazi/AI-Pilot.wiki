# Message Flow

Detailed flow of how messages are processed through the system.

## 🔄 Complete Message Flow

```
┌─────────────────────────────────────────────────────────┐
│ 1. USER INTERACTION                                      │
│    User types message → Clicks Send                      │
└─────────────────────────────────────────────────────────┘
                           ↓
┌─────────────────────────────────────────────────────────┐
│ 2. COMPONENT LAYER (ChatInterface.tsx)                   │
│    - handleSendMessage() called                          │
│    - Validates input                                     │
│    - Creates message object with role="user"             │
└─────────────────────────────────────────────────────────┘
                           ↓
┌─────────────────────────────────────────────────────────┐
│ 3. REDUX ACTION DISPATCH                                 │
│    dispatch(sendMessage({ content, agentId }))          │
│    Action Type: 'agent/sendMessage'                      │
└─────────────────────────────────────────────────────────┘
                           ↓
┌─────────────────────────────────────────────────────────┐
│ 4. REDUCER (agentSlice.ts)                              │
│    - Adds user message to state.messages[]               │
│    - Sets isLoading = true                               │
│    - Clears previous errors                              │
└─────────────────────────────────────────────────────────┘
                           ↓
┌─────────────────────────────────────────────────────────┐
│ 5. UI UPDATE (First Render)                             │
│    - User message appears in chat                        │
│    - Loading spinner shows                               │
└─────────────────────────────────────────────────────────┘
                           ↓
┌─────────────────────────────────────────────────────────┐
│ 6. EPIC INTERCEPTS (agentEpics.ts)                      │
│    sendMessageEpic triggered by action                   │
│    - Reads state.agents.activeAgentId                    │
│    - Gets agent configuration                            │
│    - Gets agent's provider and model config              │
└─────────────────────────────────────────────────────────┘
                           ↓
┌─────────────────────────────────────────────────────────┐
│ 7. SERVICE LAYER PREPARATION                            │
│    - Formats messages for API                            │
│    - Includes system prompt from agent                   │
│    - Builds request payload                              │
│    - Gets MCP tools if agent has servers assigned        │
└─────────────────────────────────────────────────────────┘
                           ↓
┌─────────────────────────────────────────────────────────┐
│ 8. AZURE OPENAI SERVICE CALL                            │
│    azureOpenAIService.streamMessage()                    │
│    - Initializes Azure OpenAI client                     │
│    - Sends chat completion request                       │
│    - Includes tools if available                         │
└─────────────────────────────────────────────────────────┘
                           ↓
┌─────────────────────────────────────────────────────────┐
│ 9. STREAMING RESPONSE BEGINS                            │
│    Azure OpenAI returns stream                           │
│    - Response comes in chunks                            │
│    - Each chunk contains delta content                   │
└─────────────────────────────────────────────────────────┘
                           ↓
┌─────────────────────────────────────────────────────────┐
│ 10. CHUNK PROCESSING                                     │
│     For each chunk received:                             │
│     - Extract text content                               │
│     - Dispatch receiveMessageChunk(chunk)                │
│     - Reducer appends to assistant message               │
│     - UI updates in real-time                            │
└─────────────────────────────────────────────────────────┘
                           ↓
┌─────────────────────────────────────────────────────────┐
│ 11. TOOL CALLS (If Applicable)                          │
│     If response includes tool_calls:                     │
│     - Extract tool name and arguments                    │
│     - Call mcpService.callTool()                         │
│     - MCP server executes tool                           │
│     - Result returned                                    │
│     - Send tool result back to Azure OpenAI              │
│     - Get final response with tool results               │
└─────────────────────────────────────────────────────────┘
                           ↓
┌─────────────────────────────────────────────────────────┐
│ 12. STREAM COMPLETION                                   │
│     - All chunks received                               │
│     - Dispatch messageComplete()                        │
│     - Reducer sets isLoading = false                    │
└─────────────────────────────────────────────────────────┘
                           ↓
┌─────────────────────────────────────────────────────────┐
│ 13. FINAL UI UPDATE                                     │
│     - Complete message displayed                        │
│     - Loading spinner removed                           │
│     - Auto-scroll to bottom                             │
│     - Input field re-enabled                            │
└─────────────────────────────────────────────────────────┘
```

## 📊 State Changes Timeline

| Step | State Change | UI Effect |
|------|-------------|-----------|
| User submits | `messages: [...prev, userMsg]` | User message appears |
| Epic triggers | `isLoading: true` | Loading spinner shows |
| Chunks arrive | `messages[-1].content += chunk` | Text appears gradually |
| Tool called | `messages: [..., toolMsg]` | Tool execution visible |
| Complete | `isLoading: false` | Spinner removed |

## 🔌 With MCP Tools Flow

When agent uses tools:

```
User: "Show me today's bookings"
  ↓
Azure OpenAI: "I'll use GetTableData tool"
  ↓
Tool Call: GetTableData(table: "booking", filter: today)
  ↓
MCP Server: Execute database query
  ↓
Return: [booking1, booking2, ...]
  ↓
Azure OpenAI: Incorporate results
  ↓
Response: "Here are today's bookings: ..."
```

## ⚡ Performance Optimizations

### Streaming
- Responses appear immediately
- User doesn't wait for complete response
- Better perceived performance

### State Updates
- Chunks batched in reducer
- Minimal re-renders
- Efficient DOM updates

### Message Formatting
- Markdown processed once
- Syntax highlighting cached
- Auto-scroll debounced

## 🚨 Error Handling

### Connection Errors
```typescript
catchError(error => {
  dispatch(messageError(error.message));
  return EMPTY;
})
```

### Tool Errors
```typescript
if (toolResult.error) {
  // Send error back to AI
  // AI explains error to user
}
```

### API Errors
- Timeout handling
- Retry logic (optional)
- User-friendly error messages

## 🔗 Related Documentation

- [[Overview]] - Architecture overview
- [[Tool-Calling]] - MCP tool execution
- [[../State-Management/Redux]] - Redux patterns
- [[../Agents/Agents]] - Agent configuration
