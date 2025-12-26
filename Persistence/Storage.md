# Persistence and Storage

How AIPilot stores data and migration strategies.

## 💾 Storage Architecture

AIPilot uses **localStorage** for data persistence with an adapter pattern for easy REST API migration.

## 🗄️ What is Stored

### Persistent Data (localStorage)

| Data | Storage Key | Purpose |
|------|------------|---------|
| **Agents** | \ipilot-ai-agents\ | Agent configurations |
| **AI Providers** | \ipilot-ai-providers\ | Provider endpoints & models |
| **MCP Servers** | \ipilot-ai-mcp-servers\ | MCP server configs |

### Transient Data (Memory Only)

| Data | Storage | Purpose |
|------|---------|---------|
| **Chat Messages** | Redux state | Current conversation |
| **Loading State** | Redux state | UI status |
| **Errors** | Redux state | Error messages |

**Why Chat Not Persisted?**  
Privacy by design - conversations are not saved.

## 🏗️ Storage Service Architecture

### Adapter Pattern

```typescript
interface IStorageAdapter<T> {
  getAll(): Promise<T[]>;
  getById(id: string): Promise<T | null>;
  create(item: T): Promise<T>;
  update(id: string, updates: Partial<T>): Promise<T>;
  delete(id: string): Promise<void>;
}
```

### Current Implementation (localStorage)

```typescript
class LocalStorageAdapter<T> implements IStorageAdapter<T> {
  async getAll(): Promise<T[]> {
    const stored = localStorage.getItem(this.storageKey);
    return stored ? JSON.parse(stored) : [];
  }
  
  async create(item: T): Promise<T> {
    const items = await this.getAll();
    items.push(item);
    localStorage.setItem(this.storageKey, JSON.stringify(items));
    return item;
  }
  // ... other methods
}
```

### Future Implementation (REST API)

```typescript
class RestApiAdapter<T> implements IStorageAdapter<T> {
  constructor(private baseUrl: string) {}
  
  async getAll(): Promise<T[]> {
    const response = await fetch(\\\);
    return response.json();
  }
  
  async create(item: T): Promise<T> {
    const response = await fetch(\\\, {
      method: 'POST',
      headers: { 'Content-Type': 'application/json' },
      body: JSON.stringify(item)
    });
    return response.json();
  }
  // ... other methods
}
```

## 🔄 Migration Path

### Current (localStorage)

```typescript
export const agentsStorage = new LocalStorageAdapter<Agent>(
  STORAGE_KEYS.AGENTS
);
```

### Future (REST API)

```typescript
// Just swap the adapter!
export const agentsStorage = new RestApiAdapter<Agent>(
  '/api/agents'
);
```

**No changes needed in:**
- Redux slices
- Epics
- Components
- Business logic

## 📦 Storage Keys

```typescript
const STORAGE_KEYS = {
  AGENTS: 'aipilot-ai-agents',
  MCP_SERVERS: 'aipilot-ai-mcp-servers',
  AI_PROVIDERS: 'aipilot-ai-providers',
};
```

## 🔧 Manual Storage Operations

### Export All Data

```javascript
// In browser console
const backup = {
  agents: localStorage.getItem('aipilot-ai-agents'),
  providers: localStorage.getItem('aipilot-ai-providers'),
  mcpServers: localStorage.getItem('aipilot-ai-mcp-servers'),
};
console.log(JSON.stringify(backup, null, 2));
// Copy and save
```

### Import Data

```javascript
// Restore from backup
localStorage.setItem('aipilot-ai-agents', backup.agents);
localStorage.setItem('aipilot-ai-providers', backup.providers);
localStorage.setItem('aipilot-ai-mcp-servers', backup.mcpServers);
location.reload();
```

### Clear All Data

```javascript
// Reset everything
localStorage.removeItem('aipilot-ai-agents');
localStorage.removeItem('aipilot-ai-providers');
localStorage.removeItem('aipilot-ai-mcp-servers');
location.reload();
```

## ⚠️ localStorage Limitations

### Capacity
- ~5-10MB per domain
- Varies by browser
- Can be exceeded with many agents/providers

### Security
- Visible in browser DevTools
- Accessible by any script on domain
- Not encrypted
- Cleared in private browsing

### Reliability
- Can be cleared by user
- May be cleared by browser
- No backup mechanism
- No sync across devices

## 🚀 Recommended Production Setup

### Backend API + Database

```
Browser → Backend API → Database
         ↓
       JWT Auth
       Rate Limiting
       Data Validation
```

### Benefits

✅ **Secure** - API keys never in browser  
✅ **Scalable** - No storage limits  
✅ **Multi-device** - Sync across devices  
✅ **Backup** - Database backups  
✅ **Audit** - Track all changes  
✅ **Multi-user** - User accounts  

### Implementation

1. **Create REST API**
   - Express/FastAPI/Django
   - Endpoints: GET, POST, PATCH, DELETE

2. **Add Database**
   - PostgreSQL/MongoDB/MySQL
   - Tables: agents, providers, mcpServers, users

3. **Update Storage Service**
   ```typescript
   export const agentsStorage = new RestApiAdapter<Agent>(
     '/api/agents'
   );
   ```

4. **Add Authentication**
   - JWT tokens
   - User accounts
   - Session management

## 🔐 Data Privacy

### Current Approach
- All data stored locally
- No telemetry
- No external tracking
- Chat history not persisted

### Future Considerations
- User consent for cloud storage
- Encryption at rest
- GDPR compliance
- Data export/deletion

## 🔗 Related Documentation

- [[../Architecture/Overview]] - System architecture
- [[../Security/Security]] - Security best practices
- [[../Deployment/Deployment]] - Production deployment
