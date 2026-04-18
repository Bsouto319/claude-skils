---
name: pronutro-whatsapp-bot
description: Constrói e debugga o sistema de agendamento IA via WhatsApp para clínicas (ProNutro/AgendaBot). Use SEMPRE que o usuário mencionar ProNutro, Maria (a IA), agendamento via WhatsApp, UAZAPI, bot de clínica, nutricionista, consulta, cancelamento, remarcação, BotGuard, ou qualquer funcionalidade do assistente de agendamento. Inclui system prompts, lógica de CRM, funil de leads, integração Google Calendar e Supabase.
---

# ProNutro WhatsApp Bot — Skill Completa

## O que é

Sistema de agendamento inteligente via WhatsApp para clínicas de nutrição.  
**IA:** Maria  
**Arquitetura:** n8n + UAZAPI + GPT-4o + Supabase + Google Calendar  
**Modelo:** Multi-tenant (um deploy, N clientes)

---

## Credenciais de Referência (instância de teste)

```
UAZAPI_SERVER: https://btechsoutoshop.uazapi.com
UAZAPI_TOKEN: 066d2ebd-dca0-4b92-a9d4-f2b2e1506584
TEST_NUMBER: 556193988147
```

---

## Arquitetura do Fluxo Principal

```
WhatsApp → UAZAPI Webhook
  → BotGuard (verificar se deve responder)
  → Buscar histórico Supabase
  → Typing indicator (presença)
  → GPT-4o (Maria)
  → Parser de intenção
  → Router:
      ├── agendar → buscar_slots → reservar → Google Calendar → confirmar
      ├── cancelar → buscar_evento → cancelar_calendar → notificar
      ├── remarcar → cancelar + agendar
      ├── informações → responder direto
      └── handoff humano → pausar bot + notificar nutricionista
```

---

## Schema Supabase Essencial

```sql
-- Agendamentos
CREATE TABLE appointments (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  clinic_id UUID NOT NULL,
  patient_phone TEXT NOT NULL,
  patient_name TEXT,
  google_event_id TEXT,          -- CRÍTICO: sempre salvar para cancelamentos
  slot_start TIMESTAMPTZ NOT NULL,
  slot_end TIMESTAMPTZ NOT NULL,
  status TEXT DEFAULT 'confirmed', -- confirmed | cancelled | rescheduled
  created_at TIMESTAMPTZ DEFAULT NOW()
);

-- Sessões de conversa
CREATE TABLE conversations (
  session_id TEXT PRIMARY KEY,
  clinic_id UUID NOT NULL,
  phone TEXT NOT NULL,
  stage TEXT DEFAULT 'greeting',  -- estágio do funil
  lead_temp TEXT DEFAULT 'cold',  -- hot | warm | cold
  last_message TIMESTAMPTZ,
  bot_paused BOOLEAN DEFAULT FALSE,
  paused_until TIMESTAMPTZ,
  metadata JSONB
);

-- Log de mensagens
CREATE TABLE messages (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  session_id TEXT NOT NULL,
  role TEXT NOT NULL,             -- user | assistant
  content TEXT NOT NULL,
  created_at TIMESTAMPTZ DEFAULT NOW()
);
```

---

## System Prompt Base — Maria

```
Você é Maria, assistente virtual da [NOME_CLINICA].
Você é calorosa, profissional e eficiente.

## Sua função
Ajudar pacientes a agendar, cancelar e remarcar consultas de nutrição.

## Regras críticas
1. NUNCA invente um google_event_id — sempre use buscar_eventos antes de cancelar
2. NUNCA confirme agendamento sem verificar disponibilidade primeiro
3. Se não souber, diga que vai verificar — nunca invente informações
4. Horários sempre no fuso America/Sao_Paulo
5. Se o paciente estiver frustrado, ofereça falar com a nutricionista

## Estágios do funil
- cold: primeira interação → apresentar serviço
- warm: demonstrou interesse → perguntar disponibilidade
- hot: quer agendar → ir direto para slots
- scheduled: consulta marcada → confirmar e lembrar

## Ferramentas disponíveis
- buscar_slots: verificar horários livres
- buscar_eventos: buscar agendamentos existentes (OBRIGATÓRIO antes de cancelar)
- criar_agendamento: confirmar slot e criar evento
- cancelar_agendamento: cancelar evento (exige google_event_id real)
- handoff_humano: transferir para nutricionista

## Formato de resposta
Mensagens curtas (máx 3 linhas por mensagem)
Usar emojis com moderação
Sempre terminar com uma pergunta ou ação clara
```

---

## BotGuard — Lógica de Controle

```javascript
// Não responder se:
const shouldSkip = 
  msg.fromMe === true ||           // mensagem enviada pelo próprio número
  msg.type !== 'text' ||           // não é texto (por enquanto)
  conversation.bot_paused === true && // bot pausado E
  new Date() < new Date(conversation.paused_until); // ainda no período de pausa

// Retomar bot automaticamente após timeout
if (conversation.bot_paused && new Date() > new Date(conversation.paused_until)) {
  await resumeBot(session_id);
}
```

---

## Anti-Duplicata para Agendamentos

```sql
-- Verificar conflito antes de confirmar slot
SELECT COUNT(*) FROM appointments
WHERE clinic_id = $1
  AND status = 'confirmed'
  AND slot_start < $3  -- end do novo slot
  AND slot_end > $2    -- start do novo slot
```

Se COUNT > 0 → slot ocupado, oferecer próximo disponível

---

## Configuração Multi-Tenant

Cada cliente tem:
```json
{
  "clinic_id": "uuid",
  "uazapi_token": "token_do_cliente",
  "uazapi_number": "55119...",
  "google_calendar_id": "calendario@group.calendar.google.com",
  "clinic_name": "Clínica Exemplo",
  "nutricionista_name": "Dra. Ana",
  "working_hours": { "start": "08:00", "end": "18:00" },
  "slot_duration_minutes": 60
}
```

---

## Erros Comuns e Soluções

| Erro | Causa | Solução |
|------|-------|---------|
| `google_event_id null` ao cancelar | GPT alucinando ID | Sempre chamar `buscar_eventos` antes |
| Bot respondendo a si mesmo | `fromMe` não verificado | Adicionar BotGuard no início |
| Slot duplo | Race condition | Advisory lock por session_id |
| Webhook duplicado | UAZAPI redelivery | Verificar `message_id` na tabela `messages` |
