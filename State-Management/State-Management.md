# State Management

AIPilot uses **Pure Redux + Redux Observable** for enterprise-grade state management with reactive side effects.

## 🏪 Why Not Redux Toolkit?

AIPilot intentionally uses **pure Redux** to demonstrate enterprise patterns:

✅ **Explicit action types** - Clear action flow  
✅ **Separated concerns** - Actions, reducers, epics in separate files  
✅ **RxJS integration** - Redux Observable for complex async flows  
✅ **No magic** - Everything explicit and traceable  
✅ **Educational** - Learn Redux fundamentals before abstractions

## 📦 Store Structure

```typescript
interface RootState {
  agent: AgentState;            // Current chat session
  agents: AgentsState;          // All agents
  mcpServers: MCPServersState;  // MCP servers
  aiProviders: AIProvidersState; // AI providers
}
```

### agent (Current Session)

```typescript
interface AgentState {
  messages: Message[];         // Chat history
  isLoading: boolean;         // Waiting for response?
  error: string | null;       // Error message
  sessionId: string | null;   // Current session ID
  mcpConnected: boolean;      // MCP available?
}
```

**Persistence:** ❌ Transient (cleared on refresh)  
**Purpose:** Current conversation state

### agents (Agent Configurations)

```typescript
interface AgentsState {
  agents: Record<string, Agent>;  // All agents by ID
  activeAgentId: string | null;   // Currently selected
  isLoading: boolean;
  error: string | null;
}
```

**Persistence:** ✅ localStorage  
**Purpose:** Agent configurations and management

### mcpServers (Tool Servers)

```typescript
interface MCPServersState {
  servers: Record<string, MCPServer>;  // All servers by ID
  isLoading: boolean;
  error: string | null;
}
```

**Persistence:** ✅ localStorage  
**Purpose:** MCP server configurations

### aiProviders (AI Providers)

```typescript
interface AIProvidersState {
  providers: Record<string, AIProvider>;  // All providers by ID
  activeProviderId: string | null;        // Default provider
  isLoading: boolean;
  error: string | null;
}
```

**Persistence:** ✅ localStorage  
**Purpose:** AI provider endpoint configurations

## 🌊 Redux Observable Pattern

### Epic Architecture

```typescript
// Epic = (action$, state$) => action$
const myEpic: Epic = (action$, state$) =>
  action$.pipe(
    ofType(ACTION_TYPE),
    mergeMap(action => 
      // Async work here
      from(service.doSomething()).pipe(
        map(result => successAction(result)),
        catchError(error => of(failureAction(error)))
      )
    )
  );
```

### Common Epic Patterns

#### Pattern 1: Simple Async (Fetch Data)

```typescript
export const fetchAgentsEpic: Epic = action$ =>
  action$.pipe(
    ofType(FETCH_AGENTS_REQUEST),
    mergeMap(() =>
      from(agentsStorage.getAll()).pipe(
        map(agents => fetchAgentsSuccess(agents)),
        catchError(error => of(fetchAgentsFailure(error.message)))
      )
    )
  );
```

#### Pattern 2: Create with Side Effects

```typescript
export const createAgentEpic: Epic = action$ =>
  action$.pipe(
    ofType(CREATE_AGENT_REQUEST),
    mergeMap(action =>
      from(agentsStorage.create(action.payload)).pipe(
        map(agent => createAgentSuccess(agent)),
        catchError(error => of(createAgentFailure(error.message)))
      )
    )
  );
```

#### Pattern 3: Streaming with Callbacks

```typescript
export const sendMessageEpic: Epic = (action$, state$) =>
  action$.pipe(
    ofType(SEND_MESSAGE),
    mergeMap(action => {
      const state = state$.value;
      const messages = [...state.agent.messages];
      
      return from(
        azureOpenAIService.streamMessage(
          messages,
          chunk => store.dispatch(receiveMessageChunk(chunk))
        )
      ).pipe(
        map(() => messageComplete()),
        catchError(error => of(messageError(error.message)))
      );
    })
  );
```

## 🎯 Action Pattern

### 1. Define Action Types (Constants)

```typescript
// actionTypes/agentsActionTypes.ts
export const FETCH_AGENTS_REQUEST = 'agents/FETCH_AGENTS_REQUEST';
export const FETCH_AGENTS_SUCCESS = 'agents/FETCH_AGENTS_SUCCESS';
export const FETCH_AGENTS_FAILURE = 'agents/FETCH_AGENTS_FAILURE';
```

### 2. Create Action Creators

```typescript
// actions/agentsActions.ts
export const fetchAgentsRequest = () => ({
  type: FETCH_AGENTS_REQUEST,
});

export const fetchAgentsSuccess = (agents: Agent[]) => ({
  type: FETCH_AGENTS_SUCCESS,
  payload: agents,
});

export const fetchAgentsFailure = (error: string) => ({
  type: FETCH_AGENTS_FAILURE,
  payload: error,
});
```

### 3. Handle in Reducer

```typescript
// reducers/agentsReducer.ts
export const agentsReducer = (
  state = initialState,
  action: AgentsAction
): AgentsState => {
  switch (action.type) {
    case FETCH_AGENTS_REQUEST:
      return { ...state, isLoading: true };
      
    case FETCH_AGENTS_SUCCESS:
      return {
        ...state,
        isLoading: false,
        agents: arrayToRecord(action.payload),
      };
      
    case FETCH_AGENTS_FAILURE:
      return {
        ...state,
        isLoading: false,
        error: action.payload,
      };
      
    default:
      return state;
  }
};
```

### 4. Create Epic for Async

```typescript
// epics/agentsEpics.ts
export const fetchAgentsEpic: Epic = action$ =>
  action$.pipe(
    ofType(FETCH_AGENTS_REQUEST),
    mergeMap(() =>
      from(agentsStorage.getAll()).pipe(
        map(agents => fetchAgentsSuccess(agents)),
        catchError(error => of(fetchAgentsFailure(error.message)))
      )
    )
  );
```

### 5. Use in Component

```typescript
// components/AgentManager.tsx
const dispatch = useDispatch();
const { agents, isLoading } = useSelector(state => state.agents);

useEffect(() => {
  dispatch(fetchAgentsRequest());
}, [dispatch]);
```

## 🔄 Complete Flow Example

### Example: Creating an Agent

**1. User clicks "Create Agent" button**

```tsx
<button onClick={() => dispatch(createAgentRequest(newAgent))}>
  Create
</button>
```

**2. Action dispatched to Redux**

```typescript
{
  type: 'agents/CREATE_AGENT_REQUEST',
  payload: {
    id: 'agent_123',
    name: 'My Agent',
    // ... other properties
  }
}
```

**3. Epic intercepts action**

```typescript
export const createAgentEpic: Epic = action$ =>
  action$.pipe(
    ofType(CREATE_AGENT_REQUEST),
    mergeMap(action =>
      // Call storage service (async)
      from(agentsStorage.create(action.payload)).pipe(
        map(agent => createAgentSuccess(agent)),
        catchError(error => of(createAgentFailure(error.message)))
      )
    )
  );
```

**4. Storage service saves to localStorage**

```typescript
async create(agent: Agent): Promise<Agent> {
  const agents = await this.getAll();
  agents.push(agent);
  localStorage.setItem('aipilot-ai-agents', JSON.stringify(agents));
  return agent;
}
```

**5. Success action dispatched**

```typescript
{
  type: 'agents/CREATE_AGENT_SUCCESS',
  payload: { /* saved agent */ }
}
```

**6. Reducer updates state**

```typescript
case CREATE_AGENT_SUCCESS:
  return {
    ...state,
    agents: {
      ...state.agents,
      [action.payload.id]: action.payload,
    },
  };
```

**7. Component re-renders**

```tsx
const { agents } = useSelector(state => state.agents);
// agents now includes the new agent
```

## 🎨 Slice Pattern (Redux Toolkit-like)

Some slices combine actions and reducers for simpler state:

```typescript
// slices/agentSlice.ts
import { createSlice, PayloadAction } from 'redux';

const agentSlice = createSlice({
  name: 'agent',
  initialState,
  reducers: {
    addMessage(state, action: PayloadAction<Message>) {
      state.messages.push(action.payload);
    },
    clearMessages(state) {
      state.messages = [];
    },
  },
});

export const { addMessage, clearMessages } = agentSlice.actions;
export default agentSlice.reducer;
```

**When to use slices vs traditional pattern:**
- **Slices:** Simple synchronous state updates
- **Traditional:** Complex async flows with epics

## 🔌 Connecting Components

### useSelector (Read State)

```typescript
const messages = useSelector((state: RootState) => state.agent.messages);
const agents = useSelector((state: RootState) => state.agents.agents);
const activeAgent = useSelector((state: RootState) => {
  const id = state.agents.activeAgentId;
  return id ? state.agents.agents[id] : null;
});
```

### useDispatch (Update State)

```typescript
const dispatch = useDispatch();

// Simple action
dispatch(clearMessages());

// Action with payload
dispatch(addMessage({
  id: '123',
  role: 'user',
  content: 'Hello',
  timestamp: Date.now(),
}));

// Async action (handled by epic)
dispatch(createAgentRequest(newAgent));
```

### Custom Hooks

```typescript
// hooks/useActiveAgent.ts
export const useActiveAgent = () => {
  return useSelector((state: RootState) => {
    const id = state.agents.activeAgentId;
    return id ? state.agents.agents[id] : null;
  });
};

// Usage
const activeAgent = useActiveAgent();
```

## 🛠️ Debugging

### Redux DevTools

```typescript
const composeEnhancers =
  (typeof window !== 'undefined' &&
    (window as any).__REDUX_DEVTOOLS_EXTENSION_COMPOSE__) ||
  compose;

export const store = createStore(
  rootReducer,
  composeEnhancers(applyMiddleware(epicMiddleware))
);
```

**Available in browser:**
- Install Redux DevTools extension
- Open browser DevTools
- Navigate to Redux tab
- View action history, state diffs, time travel

### Console Logging

Add logging to epics:

```typescript
export const debugEpic: Epic = action$ =>
  action$.pipe(
    tap(action => console.log('Action:', action)),
    ofType(MY_ACTION),
    // ... rest of epic
  );
```

## 📊 Performance Optimization

### 1. Selector Memoization

```typescript
import { createSelector } from 'reselect';

const selectAgents = (state: RootState) => state.agents.agents;
const selectActiveAgentId = (state: RootState) => state.agents.activeAgentId;

export const selectActiveAgent = createSelector(
  [selectAgents, selectActiveAgentId],
  (agents, activeId) => activeId ? agents[activeId] : null
);
```

### 2. Normalize State

Use objects keyed by ID instead of arrays:

```typescript
// ❌ Bad (array)
agents: Agent[]

// ✅ Good (normalized)
agents: Record<string, Agent>
```

Access is O(1) instead of O(n).

### 3. Split Reducers

Keep reducers focused and split complex state:

```typescript
const rootReducer = combineReducers({
  agent: agentReducer,
  agents: agentsReducer,
  mcpServers: mcpServersReducer,
  aiProviders: aiProvidersReducer,
});
```

## 🔍 Testing

### Testing Actions

```typescript
it('creates fetch agents request action', () => {
  const action = fetchAgentsRequest();
  expect(action).toEqual({ type: FETCH_AGENTS_REQUEST });
});
```

### Testing Reducers

```typescript
it('handles fetch agents success', () => {
  const agents = [/* mock agents */];
  const action = fetchAgentsSuccess(agents);
  const newState = agentsReducer(initialState, action);
  
  expect(newState.isLoading).toBe(false);
  expect(Object.keys(newState.agents)).toHaveLength(agents.length);
});
```

### Testing Epics

```typescript
import { TestScheduler } from 'rxjs/testing';

it('fetches agents successfully', () => {
  const scheduler = new TestScheduler((actual, expected) => {
    expect(actual).toEqual(expected);
  });
  
  scheduler.run(({ hot, cold, expectObservable }) => {
    const action$ = hot('-a', {
      a: fetchAgentsRequest(),
    });
    
    const output$ = fetchAgentsEpic(action$);
    
    expectObservable(output$).toBe('-b', {
      b: fetchAgentsSuccess(mockAgents),
    });
  });
});
```

## 📚 Related Documentation

- **[[Architecture/Overview]]** - Overall architecture
- **[[Architecture/Message-Flow]]** - Message processing flow
- **[[Core-Concepts]]** - Understanding state structure
- **[[Extending]]** - Adding new features
