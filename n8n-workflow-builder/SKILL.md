---
name: n8n-workflow-builder
description: Constrói, debugga e otimiza workflows n8n completos para automação de negócios. Use esta skill SEMPRE que o usuário mencionar n8n, workflow, automação, nós (nodes), triggers, webhooks, HTTP Request, credenciais, execuções, ou quiser construir qualquer fluxo de automação — mesmo que não diga explicitamente "n8n". Inclui padrões para integração com Supabase, UAZAPI, Google Calendar, OpenAI e APIs REST genéricas. Use também para debugar erros de execução, migrar workflows entre versões e estruturar sistemas multi-agente.
---

# n8n Workflow Builder

## Contexto do Stack BTechSouto

- **n8n URL:** `https://n8n.btechsouto.shop` (self-hosted, Docker + Coolify)
- **Versão base:** compatível com n8n 2.10.4+ (Railway) e latest (VPS)
- **⚠️ Sem `Switch` com `renameOutput`** no Railway (n8n 2.10.4) — usar IF nodes encadeados
- **Integrações principais:** Supabase HTTP, UAZAPI, OpenAI, Google Calendar, Webhook

---

## Estrutura Padrão de Workflow

### 1. Entrada (Trigger)
```
Webhook → Validação → Router principal
```

### 2. Padrão de Roteamento (compatível 2.10.4)
```
IF (condição A)
  → true: ação A
  → false: IF (condição B)
              → true: ação B
              → false: ação padrão
```

### 3. Saída
```
Ação → Formatar resposta → Respond to Webhook / HTTP Request
```

---

## Padrões por Integração

### Supabase (via HTTP Request — preferido sobre node nativo)
```json
{
  "method": "POST",
  "url": "https://SEU_PROJECT.supabase.co/rest/v1/tabela",
  "headers": {
    "apikey": "{{ $env.SUPABASE_ANON_KEY }}",
    "Authorization": "Bearer {{ $env.SUPABASE_ANON_KEY }}",
    "Content-Type": "application/json",
    "Prefer": "return=representation"
  }
}
```
**Consulta com filtro:**
```
url: /rest/v1/tabela?coluna=eq.VALOR&select=*
```

### UAZAPI — Enviar mensagem
```json
{
  "method": "POST",
  "url": "https://btechsoutoshop.uazapi.com/message/sendText",
  "headers": {
    "token": "{{ $env.UAZAPI_TOKEN }}"
  },
  "body": {
    "number": "{{ $json.phone }}",
    "text": "{{ $json.message }}"
  }
}
```

### UAZAPI — Typing indicator
```json
{
  "url": "/chat/presence",
  "body": {
    "number": "{{ $json.phone }}",
    "presence": "composing",
    "duration": 3000
  }
}
```

### OpenAI GPT-4o (HTTP Request)
```json
{
  "method": "POST",
  "url": "https://api.openai.com/v1/chat/completions",
  "headers": {
    "Authorization": "Bearer {{ $env.OPENAI_API_KEY }}"
  },
  "body": {
    "model": "gpt-4o",
    "messages": [
      { "role": "system", "content": "{{ $json.systemPrompt }}" },
      { "role": "user", "content": "{{ $json.userMessage }}" }
    ],
    "temperature": 0.3
  }
}
```

### Google Calendar — Criar evento
```json
{
  "method": "POST",
  "url": "https://www.googleapis.com/calendar/v3/calendars/CALENDAR_ID/events",
  "body": {
    "summary": "{{ $json.title }}",
    "start": { "dateTime": "{{ $json.start }}", "timeZone": "America/Sao_Paulo" },
    "end": { "dateTime": "{{ $json.end }}", "timeZone": "America/Sao_Paulo" }
  }
}
```

---

## Controle de Concorrência (obrigatório para agendamento)

Sempre implementar antes de qualquer operação de slot:

```sql
-- Advisory lock por session_id
SELECT pg_try_advisory_lock(hashtext('{{ $json.session_id }}'))
```

Se retornar `false` → responder "Aguarde, processando sua solicitação anterior"

---

## Checklist ao Construir Workflows

- [ ] Variáveis de ambiente via `$env.NOME` — nunca hardcoded
- [ ] Tratamento de erro em cada HTTP Request (continuar em erro + branch de fallback)
- [ ] Log de execução em Supabase (tabela `execution_logs`)
- [ ] Controle de concorrência se houver agendamento
- [ ] Webhook com autenticação (header secret)
- [ ] Timeout configurado em chamadas externas

---

## Estrutura JSON de Workflow Exportável

Sempre gerar workflows no formato exportável do n8n:
```json
{
  "name": "Nome do Workflow",
  "nodes": [...],
  "connections": {...},
  "settings": {
    "executionOrder": "v1"
  }
}
```

---

## Referências
- Documentação n8n: https://docs.n8n.io
- Supabase REST API: https://supabase.com/docs/guides/api
- UAZAPI docs: https://btechsoutoshop.uazapi.com/docs
