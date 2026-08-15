---
name: caf_agricultura_pj-mcp
description: Skill da REST API do CAF Agricultura Familiar PJ na MCP.AI: 1 endpoint em /api/caf_agricultura_pj. Consulta o Cadastro Nacional da Agricultura Familiar (CAF) de uma pessoa jurídica a partir do CNPJ. Hospedado pela plataforma, sem credenciais, pague por consulta com crédito pré-pago. Autentique com workspace API key (sk_live) gerada em app.mcp.ai/settings/api-keys. Use quando o usuário pedir algo coberto pelos endpoints.
---

# CAF Agricultura Familiar PJ — REST API skill

Você tem acesso à **CAF Agricultura Familiar PJ** REST API na MCP.AI.

> Consulta o Cadastro Nacional da Agricultura Familiar (CAF) de uma pessoa jurídica a partir do CNPJ. Hospedado pela plataforma, sem credenciais, pague por consulta com crédito pré-pago.

## Base URL

```
https://api.mcp.ai/api/caf_agricultura_pj
```

Todo endpoint é um **POST** na Base URL + o path abaixo. Os parâmetros vão no corpo JSON.

## Autenticação

Inclua em toda request:

```
Authorization: Bearer sk_live_...
Content-Type: application/json
```

> Gere sua chave em **https://app.mcp.ai/settings/api-keys** (workspace API key `sk_live_…`, não expira, revogável). Uma única chave serve pra todos os seus MCPs.

## Formato de resposta

```json
{ "ok": true, "tool": "<tool_id>", "result": <payload> }
```

## Exemplo cURL

```bash
curl -X POST https://api.mcp.ai/api/caf_agricultura_pj/consultar \
  -H "Authorization: Bearer sk_live_..." \
  -H "Content-Type: application/json" \
  -d '{"CNPJ":"..."}'
```

## Reportar problemas

Se um endpoint retornar erro, vazio ou dado inesperado, reporte (não desista calado): **POST /api/caf_agricultura_pj/report** com `{ "message": "...", "context"?: "...", "conversation"?: [...] }`. Isso notifica o time da MCP.AI.

## Endpoints (1)

#### `caf_agricultura_pj_consultar`

Consulta o Cadastro Nacional da Agricultura Familiar (CAF) de uma pessoa jurídica a partir do CNPJ. _(POST /api/caf_agricultura_pj/consultar)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `CNPJ` | string | Sim | Parâmetro de consulta "CNPJ". |
| `completo` | boolean | Não | Opcional. Por padrão (false) listas longas vêm resumidas aos primeiros itens, com a contagem total preservada. Use true para a resposta COMPLETA na mesma consulta. |

---

Este MCP também funciona via **conexão MCP** (Claude / Cursor) em `https://api.mcp.ai/p_caf_agricultura_pj` — veja o [README](../../README.md). A skill acima é pra consumir a **REST API** direto (agente próprio / código).
