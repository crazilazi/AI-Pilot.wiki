# AI Providers

Complete guide to configuring and managing AI provider endpoints.

## 🔌 What is an AI Provider?

An **AI Provider** represents a connection to an AI service (Azure OpenAI, OpenAI, Anthropic, etc.).

## 📋 Provider Structure

```typescript
interface AIProvider {
  id: string;
  name: string;
  endpoint: string;
  apiKey?: string;
  models: AIProviderModel[];
  isActive: boolean;
  isDefault: boolean;
}
```

## 🏢 Supported Providers

### 1. Azure OpenAI
**Best For:** Enterprise deployments, GDPR compliance

**Configuration:**
```
Endpoint: https://your-resource.openai.azure.com
Models: gpt-4, gpt-35-turbo, gpt-4-32k
```

### 2. OpenAI
**Best For:** Latest models, fastest updates

**Configuration:**
```
Endpoint: https://api.openai.com/v1
Models: gpt-4, gpt-3.5-turbo
```

### 3. Anthropic (Claude)
**Best For:** Long context windows

**Configuration:**
```
Endpoint: https://api.anthropic.com
Models: claude-3-opus, claude-3-sonnet
```

## ⚙️ Adding a Provider

1. Click **🔧 AI Providers** button
2. Click **+ Add Provider**
3. Configure:
   - **Name:** Descriptive name
   - **Endpoint:** Full API URL
   - **API Key:** Leave empty to use .env
   - **Models:** Add all available models
4. Toggle **Active** and **Default**
5. Click **Save**

## 🔑 API Key Management

### Option 1: Environment Variable
```bash
# .env file
AI_PROVIDER_API_KEY=your_key_here
```

**Advantages:** ✅ Not in localStorage, ✅ Single key for all  
**Disadvantages:** ❌ Requires app restart

### Option 2: Per-Provider Key
Set directly in provider configuration

**Advantages:** ✅ Runtime changeable, ✅ Different keys  
**Disadvantages:** ❌ Stored in localStorage, ❌ Visible in DevTools

### Security Best Practices

⚠️ **Current Limitations:**
- Keys stored in browser (visible in DevTools)
- Sent directly from browser

✅ **Production Recommendations:**
- Use backend proxy: `Browser → Your Server → AI Provider`
- Keep keys server-side only
- Implement rate limiting
- Rotate keys regularly

## 🎛️ Managing Providers

### Viewing All Providers
Click **🔧 AI Providers** to see all configured providers

### Editing a Provider
1. Click **✏️ Edit** on provider card
2. Modify settings
3. Save changes

### Deleting a Provider
1. Click **🗑️ Delete**
2. Confirm deletion
3. **Warning:** Agents using this provider will fail

### Setting Default Provider
- Toggle **Default** switch ON
- New agents automatically use this
- Only one provider can be default

### Activating/Deactivating
- **Active:** Available for selection
- **Inactive:** Hidden but config preserved

## 🔄 Model Configuration

### Model vs Deployment

| Provider | Model ID Field | Example |
|----------|---------------|---------|
| **Azure OpenAI** | Your deployment name | `gpt-4-production` |
| **OpenAI** | Official model name | `gpt-4` |
| **Anthropic** | Model version | `claude-3-opus-20240229` |

### Adding Models

For each available model/deployment:
1. Click **+ Add Model**
2. **ID:** Exact model/deployment name
3. **Display Name:** User-friendly name
4. Save

**Azure Example:**
```
ID: gpt-4-prod
Display: GPT-4 Production
```

**OpenAI Example:**
```
ID: gpt-4
Display: GPT-4
```

## 🌐 Multiple Provider Setup

### Use Cases

**Development + Production:**
```
Provider 1: Azure Dev (testing)
Provider 2: Azure Prod (production)
```

**Cost Optimization:**
```
Provider 1: GPT-3.5 (fast, cheap)
Provider 2: GPT-4 (capable, expensive)
```

**Redundancy:**
```
Provider 1: Azure OpenAI (primary)
Provider 2: OpenAI (fallback)
```

**Model Variety:**
```
Provider 1: OpenAI (GPT models)
Provider 2: Anthropic (Claude models)
```

## 🚨 Troubleshooting

### "Failed to connect to provider"

**Solutions:**
1. Verify endpoint URL (no typos, correct protocol)
2. Check API key is valid
3. Test with curl:
   ```bash
   curl https://your-endpoint.com/... \
     -H "api-key: YOUR_KEY"
   ```
4. Check CORS configuration
5. Verify provider service status

### "Model not found"

**Solutions:**
1. **Azure:** Verify deployment name in portal
2. **OpenAI:** Check official model names
3. Ensure model is deployed and active
4. Check for case sensitivity

### "Invalid API key"

**Solutions:**
1. Generate new key from provider console
2. Update in `.env` or provider settings
3. Restart app if using `.env`
4. Verify key format (Azure vs OpenAI different)

### CORS Errors

**Solutions:**
1. **Short-term:** `dangerouslyAllowBrowser: true` (already enabled)
2. **Long-term:** Implement backend proxy
3. Configure CORS in Azure portal (if using Azure)

## 📊 Provider Comparison

| Feature | Azure OpenAI | OpenAI | Anthropic |
|---------|-------------|--------|-----------|
| **Latest Models** | Delayed | ✅ | ✅ Claude |
| **Enterprise Ready** | ✅ | Partial | Partial |
| **Data Residency** | ✅ Regional | US only | US only |
| **GDPR Compliant** | ✅ | Limited | Limited |
| **Context Length** | 32K | 128K | 200K |
| **Function Calling** | ✅ | ✅ | ✅ |

## 🔗 Related Documentation

- [[../Quick-Start]] - Initial provider setup
- [[../Core-Concepts]] - Understanding providers
- [[../Agents/Agents]] - Assigning providers to agents
- [[../Security/Security]] - API key security
- [[../Troubleshooting/Troubleshooting]] - Common issues
