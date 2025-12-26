# Troubleshooting

Common issues and solutions for AIPilot.

## 🔧 Installation Issues

### npm install fails

**Symptoms:**
- Package installation errors
- Dependency conflicts
- Build failures

**Solutions:**

1. **Clear npm cache**
   ```bash
   npm cache clean --force
   rm -rf node_modules package-lock.json
   npm install
   ```

2. **Check Node.js version**
   ```bash
   node --version  # Should be 18+
   npm --version   # Should be 9+
   ```

3. **Update npm**
   ```bash
   npm install -g npm@latest
   ```

4. **Use specific Node version (nvm)**
   ```bash
   nvm install 18
   nvm use 18
   npm install
   ```

### Webpack build fails

**Symptoms:**
- Build errors
- TypeScript compilation errors
- Module not found errors

**Solutions:**

1. **Check TypeScript errors**
   ```bash
   npx tsc --noEmit
   ```

2. **Verify webpack config**
   - Check `webpack.config.js` exists
   - Verify entry point path
   - Check loader configurations

3. **Reinstall dependencies**
   ```bash
   rm -rf node_modules dist
   npm install
   npm run build
   ```

## 🌐 Connection Issues

### Cannot connect to AI provider

**Symptoms:**
- "Failed to connect" errors
- No response from agent
- Timeout errors

**Solutions:**

1. **Verify endpoint URL**
   - Azure: `https://<resource>.openai.azure.com`
   - OpenAI: `https://api.openai.com/v1`
   - No trailing slashes
   - HTTPS (not HTTP)

2. **Check API key**
   - Key is valid and not expired
   - Copied correctly (no extra spaces)
   - Has necessary permissions
   - Azure: Check key type (Key 1 or Key 2)

3. **Test endpoint manually**
   ```bash
   curl https://your-resource.openai.azure.com/openai/deployments/gpt-4/chat/completions?api-version=2024-02-15-preview \
     -H "api-key: YOUR_KEY" \
     -H "Content-Type: application/json" \
     -d '{"messages":[{"role":"user","content":"test"}]}'
   ```

4. **Check firewall/proxy**
   - Corporate proxy blocking requests?
   - VPN required?
   - Firewall rules?

5. **CORS issues (Azure OpenAI)**
   - Verify CORS enabled in Azure portal
   - Check allowed origins
   - `dangerouslyAllowBrowser: true` is set (already in code)

### MCP server connection fails

**Symptoms:**
- "Failed to connect to MCP server"
- Tools not available
- Connection timeout

**Solutions:**

1. **Verify server is running**
   ```bash
   curl https://your-mcp-server.com/tools
   ```

2. **Check bearer token**
   - Token is valid
   - Correct format
   - Not expired

3. **Test server endpoints**
   ```bash
   curl https://your-mcp-server.com/tools \
     -H "Authorization: Bearer YOUR_TOKEN"
   ```

4. **Check CORS**
   - Server allows browser requests
   - Correct headers configured

5. **Review browser console**
   - Look for error messages
   - Check network tab for failed requests

## 🤖 Agent Issues

### Agent doesn't respond

**Symptoms:**
- Loading spinner never stops
- No response after sending message
- Silent failure

**Solutions:**

1. **Check browser console**
   - Open DevTools (F12)
   - Look for errors
   - Check network tab

2. **Verify agent configuration**
   - Provider is active
   - Model name is correct
   - API key is set

3. **Test with simple message**
   - Send "Hello"
   - Check if it's a specific query issue

4. **Check provider status**
   - Azure portal: Service health
   - OpenAI: Status page
   - Network connectivity

5. **Clear and retry**
   ```javascript
   // In browser console
   localStorage.clear();
   location.reload();
   ```

### Wrong model being used

**Symptoms:**
- Responses don't match expected model capability
- Using wrong deployment

**Solutions:**

1. **Check agent configuration**
   - Open Agent Manager
   - Verify model name
   - Check provider selection

2. **Verify deployment name (Azure)**
   - Deployment name in Azure portal
   - Must match exactly in agent config
   - Case-sensitive

3. **Check default provider**
   - Is correct provider set as default?
   - Agent using intended provider?

### Tools not working

**Symptoms:**
- Agent doesn't use MCP tools
- "Tool not found" errors
- Tool calls fail

**Solutions:**

1. **Verify MCP server assigned**
   - Open Agent Manager
   - Check MCP Servers section
   - Server should be selected

2. **Check server connection**
   - Open MCP Server Manager
   - Verify status is "Connected"
   - Tools are listed

3. **Update system prompt**
   - Mention tools explicitly
   - Provide usage examples
   - Include tool names and descriptions

4. **Test tool manually**
   - Use browser console
   - Call `mcpService.callTool()` directly

## 💾 Storage Issues

### Configuration lost after refresh

**Symptoms:**
- Agents disappear
- Providers reset
- Settings don't persist

**Solutions:**

1. **Check localStorage**
   ```javascript
   // In browser console
   console.log(localStorage.getItem('aipilot-ai-agents'));
   console.log(localStorage.getItem('aipilot-ai-providers'));
   ```

2. **Verify browser storage settings**
   - Not in incognito/private mode
   - Cookies enabled
   - Sufficient storage space

3. **Check for storage errors**
   - Browser console for errors
   - Storage quota exceeded?
   - Privacy extensions blocking?

4. **Export and reimport**
   ```javascript
   // Export
   const backup = {
     agents: localStorage.getItem('aipilot-ai-agents'),
     providers: localStorage.getItem('aipilot-ai-providers'),
     mcpServers: localStorage.getItem('aipilot-ai-mcp-servers'),
   };
   console.log(JSON.stringify(backup));
   
   // Import (after clearing)
   localStorage.setItem('aipilot-ai-agents', backup.agents);
   localStorage.setItem('aipilot-ai-providers', backup.providers);
   localStorage.setItem('aipilot-ai-mcp-servers', backup.mcpServers);
   location.reload();
   ```

### Chat history not saving

**Expected Behavior:** Chat history is intentionally NOT persisted for privacy.

**Workaround:** Copy important conversations before refreshing.

## 🎨 UI Issues

### Interface not loading

**Symptoms:**
- Blank white screen
- Components missing
- Styling broken

**Solutions:**

1. **Check browser console**
   - JavaScript errors?
   - Failed to load resources?

2. **Clear cache**
   - Hard refresh: Ctrl+Shift+R (Windows) or Cmd+Shift+R (Mac)
   - Clear browser cache
   - Restart browser

3. **Verify build**
   ```bash
   npm run build
   npm start
   ```

4. **Check browser compatibility**
   - Use modern browser (Chrome, Firefox, Edge)
   - Update to latest version

### Markdown not rendering

**Symptoms:**
- Code blocks show as plain text
- Bold/italic not formatted
- Links not clickable

**Solutions:**

1. **Check dependencies**
   - Verify `react-markdown` installed
   - Check `rehype-highlight` and `remark-gfm`

2. **Rebuild app**
   ```bash
   npm install
   npm run build
   ```

### Messages not scrolling

**Symptoms:**
- New messages appear off-screen
- Can't scroll to latest message

**Solutions:**

1. **Force scroll**
   - Click in message area
   - Scroll manually

2. **Check auto-scroll logic**
   - Should scroll automatically
   - Check `messagesEndRef.current?.scrollIntoView()`

3. **Browser issue**
   - Try different browser
   - Clear cache

## 📊 Performance Issues

### Slow responses

**Causes:**
- Model complexity (GPT-4 slower than GPT-3.5)
- Large token counts
- Network latency
- Provider throttling

**Solutions:**

1. **Switch to faster model**
   - GPT-3.5 Turbo faster than GPT-4
   - Adjust in agent config

2. **Reduce max tokens**
   - Lower `maxTokens` in model config
   - Shorter responses = faster

3. **Check network**
   - Slow internet connection?
   - VPN overhead?

4. **Verify provider status**
   - Check provider service health
   - May be experiencing delays

### High token usage

**Symptoms:**
- Quota exceeded
- Unexpected costs
- Rate limiting

**Solutions:**

1. **Reduce max tokens**
   - Set lower `maxTokens` (e.g., 500-1000)

2. **Shorter system prompts**
   - Be concise
   - Remove unnecessary instructions

3. **Clear chat history**
   - Long conversations consume tokens
   - Click "Clear Chat" to reset

4. **Monitor usage**
   - Check provider dashboard
   - Set budget alerts

## 🔐 Security Issues

### API key exposed

**If API key is compromised:**

1. **Immediately revoke key**
   - Azure: Regenerate keys in portal
   - OpenAI: Revoke in API keys page

2. **Generate new key**
   - Create new key
   - Update `.env` file
   - Restart app

3. **Update provider config**
   - Remove old key from localStorage
   - Add new key

4. **Monitor usage**
   - Check for unauthorized usage
   - Review logs

### CORS errors

**Symptoms:**
- "CORS policy blocked" in console
- Request fails with CORS error

**Solutions:**

1. **Enable CORS on provider**
   - Azure: Configure CORS in portal
   - Add your domain to allowed origins

2. **Use backend proxy (recommended for production)**
   ```
   Browser → Your Server → AI Provider
   ```

3. **Accept browser limitation**
   - `dangerouslyAllowBrowser: true` is workaround
   - Only for development/testing

## 🛠️ Development Issues

### Hot reload not working

**Symptoms:**
- Changes don't reflect
- Need manual refresh

**Solutions:**

1. **Restart dev server**
   ```bash
   # Stop with Ctrl+C
   npm run dev
   ```

2. **Check webpack config**
   - Verify `webpack-dev-server` configured
   - Check `watch` option

3. **Clear cache**
   ```bash
   rm -rf dist
   npm run dev
   ```

### TypeScript errors

**Symptoms:**
- Type errors in IDE
- Build fails with type issues

**Solutions:**

1. **Check TypeScript version**
   ```bash
   npx tsc --version  # Should be 5.9+
   ```

2. **Verify types installed**
   ```bash
   npm install --save-dev @types/react @types/react-dom @types/node
   ```

3. **Run type check**
   ```bash
   npx tsc --noEmit
   ```

4. **Check tsconfig.json**
   - Verify settings
   - Check include/exclude paths

## 📝 Error Messages

### "Agent not found"

**Cause:** Active agent was deleted or ID is invalid

**Solution:**
1. Open Agent Manager
2. Select different agent
3. If none available, create new agent

### "Model not found"

**Cause:** Model/deployment name doesn't exist or is misspelled

**Solution:**
1. Check provider configuration
2. Verify deployment name in Azure portal
3. Update agent's model config
4. Match exact case and spelling

### "Unauthorized"

**Cause:** Invalid API key or expired token

**Solution:**
1. Verify API key in `.env` or provider config
2. Check key hasn't expired
3. Regenerate key if needed
4. Restart app after updating `.env`

### "Rate limit exceeded"

**Cause:** Too many requests to provider

**Solution:**
1. Wait before retrying (usually 1 minute)
2. Check provider quota limits
3. Upgrade provider tier if needed
4. Implement request throttling

### "Invalid JSON"

**Cause:** Malformed JSON in storage or configuration

**Solution:**
```javascript
// Check and fix in browser console
let agents = localStorage.getItem('aipilot-ai-agents');
try {
  JSON.parse(agents);
} catch (e) {
  console.error('Invalid JSON:', e);
  // Backup and reset
  localStorage.setItem('aipilot-ai-agents-backup', agents);
  localStorage.setItem('aipilot-ai-agents', '[]');
  location.reload();
}
```

## 🔍 Debugging Tips

### Enable verbose logging

```javascript
// Add to browser console
localStorage.setItem('debug', 'aipilot:*');
location.reload();
```

### Inspect Redux state

```javascript
// In browser console
store.getState();
```

### Check network requests

1. Open DevTools (F12)
2. Navigate to Network tab
3. Filter by Fetch/XHR
4. Inspect failed requests
5. Check request/response headers and body

### Export configuration

```javascript
// Backup all settings
const config = {
  agents: JSON.parse(localStorage.getItem('aipilot-ai-agents') || '[]'),
  providers: JSON.parse(localStorage.getItem('aipilot-ai-providers') || '[]'),
  mcpServers: JSON.parse(localStorage.getItem('aipilot-ai-mcp-servers') || '[]'),
};
console.log(JSON.stringify(config, null, 2));
// Copy and save
```

## 📚 Getting Help

If issues persist:

1. **Check browser console** - Most errors logged there
2. **Review documentation** - [[Quick-Start]], [[Core-Concepts]], etc.
3. **Check provider status** - Azure/OpenAI service health pages
4. **Try minimal config** - Single provider, single agent, no MCP
5. **Reset and reconfigure** - `localStorage.clear()` and start fresh

## 🔗 Related Documentation

- **[[Quick-Start]]** - Initial setup
- **[[Providers]]** - Provider configuration
- **[[Agents]]** - Agent configuration
- **[[MCP]]** - MCP integration
- **[[Security]]** - Security best practices
