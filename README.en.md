# CAF Agricultura Familiar PJ

### CAF Agricultura Familiar PJ for Claude, ChatGPT and AI agents

Looks up the National Family Farming Registry (CAF) of a company from the CNPJ. Platform-hosted, no credentials, pay per query with prepaid credit.

- 📊 **1 tool**
- 🔒 **Read-only**
- 💬 **Works with any MCP client**: Claude Desktop, Cursor, VS Code, Cline, Continue
- 🔑 **Magic-link login (no password)**

[Portuguese version](README.md) · [Full docs (PT-BR)](docs/)

---

## One-click install

### Claude (Web and Desktop)

[➕ Open in Claude and connect](https://claude.ai/new?modal=add-custom-connector#settings/customize-connectors)

Manual: [claude.ai/customize/connectors](https://claude.ai/customize/connectors?surface=cowork) → **+** → **Add custom connector** → name `CAF Agricultura Familiar PJ`, URL `https://api.mcp.ai/p_caf_agricultura_pj`.

### Cursor

[➕ Install in Cursor](cursor://anysphere.cursor-deeplink/mcp/install?name=caf_agricultura_pj&config=eyJ1cmwiOiJodHRwczovL2FwaS5tY3AuYWkvcF9jYWZfYWdyaWN1bHR1cmFfcGoifQ==)

### VS Code (Copilot Chat)

[➕ Install in VS Code](vscode:mcp/install?name=caf_agricultura_pj&config=%7B%22type%22%3A%22http%22%2C%22url%22%3A%22https%3A%2F%2Fapi.mcp.ai%2Fp_caf_agricultura_pj%22%7D)

### Any other MCP-over-HTTP client

```
https://api.mcp.ai/p_caf_agricultura_pj
```

---

## 1 tool

| Tool | Description |
|---|---|
| `caf_agricultura_pj_consultar` | Consulta o Cadastro Nacional da Agricultura Familiar (CAF) de uma pessoa jurídica a partir do CNPJ. |

---

## Pricing

See [docs/precos.md](docs/precos.md) (PT-BR).

---

## License

MIT — see [LICENSE](LICENSE). The MCP server at `api.mcp.ai/p_caf_agricultura_pj` is proprietary (hosted); this repo (manifests, docs, skills) is MIT.
