## OpenCode

<details>
<summary>Select to view...</summary>

### Installation
- Arch Linux
```bash
sudo pacman -S opencode
```

### Setup Z.ai (GLM)

---

- Set z.ai API key environment variable
```
Z_AI_API_KEY="YOUR_API_KEY"
```

- Authenticate
```bash
opencode auth login zai-coding-plan
```

```bash
cd "$HOME/.config/opencode"
```

---

- Vision MCP server (local)
```bash
opencode mcp add zai-vision \
  --env Z_AI_API_KEY="$Z_AI_API_KEY" \
  --env Z_AI_MODE=ZAI \
  -- npx -y @z_ai/mcp-server
```
- Web Search MCP server (remote)
```bash
opencode mcp add web-search-prime \
  --url https://api.z.ai/api/mcp/web_search_prime/mcp \
  --header "Authorization=Bearer $Z_AI_API_KEY"
```
- Web Reader MCP server (remote)
```bash
opencode mcp add web-reader \
  --url https://api.z.ai/api/mcp/web_reader/mcp \
  --header "Authorization=Bearer $Z_AI_API_KEY"
```

---

- IDA Assist (MCP)
```bash
opencode mcp add ida -- \
  "$HOME/.idapro/plugins/assist/bin/assist" \
  --mcp
```

---

- Ponytail (plugin)
```bash
opencode plugin add @dietrichgebert/ponytail
```

---

</details>
