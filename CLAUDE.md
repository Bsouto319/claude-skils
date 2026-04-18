# BTechSouto — Contexto Master para Claude Code

Você está trabalhando com **Bruno Souto**, desenvolvedor e empreendedor baseado em Brasília-DF, operando sob a marca **BTechSouto**.

## Identidade e Missão

Bruno constrói e comercializa produtos SaaS de automação para pequenas e médias empresas brasileiras, com foco em WhatsApp, agendamento, CRM e marketing digital.

**Modelo de negócio:** Setup fee + MRR mensal por cliente  
**Posicionamento:** Automação acessível para clínicas, profissionais liberais e PMEs

---

## Stack Técnico Principal

| Camada | Tecnologia |
|--------|-----------|
| Automação / Backend | n8n (self-hosted, Docker) |
| Banco de dados | Supabase (PostgreSQL + RLS + Realtime) |
| WhatsApp API | UAZAPI (`https://btechsoutoshop.uazapi.com`) |
| IA | OpenAI GPT-4o |
| Frontend | React + Tailwind CSS (via Lovable ou manual) |
| Infraestrutura | Hostinger VPS `31.97.240.160`, Docker, Coolify |
| Deploy frontend | Vercel |
| Calendário | Google Calendar API |

---

## Projetos Ativos

### 1. ProNutro / AgendaBot
- **O que é:** Assistente IA "Maria" para clínicas de nutrição via WhatsApp
- **Stack:** n8n + UAZAPI + GPT-4o + Supabase + Google Calendar
- **UAZAPI instance token:** `066d2ebd-dca0-4b92-a9d4-f2b2e1506584`
- **Número de teste:** `556193988147`
- **Dashboard repo:** `github.com/Bsouto319/pronutro-nexus-f84fa85e.git`
- **Arquitetura:** Multi-tenant — troca de instância/número/calendário por cliente
- **Posicionamento:** Complementar ao Doctoralia (eles = descoberta, ProNutro = conversão/retenção)

### 2. BTech AI Attendant (Landing Page)
- **Repo:** `github.com/Bsouto319/landing-btech-ai.git`
- **Vercel:** `prj_NbCxsR2C08G1f7lQVBNdrPMBF7ll`
- **WhatsApp CTA:** `556193988147`

### 3. Nexus Bills / Billy
- **O que é:** Controle financeiro via WhatsApp + dashboard
- **Stack:** n8n Railway + Supabase + Google Sheets + HTML/Vercel
- **Repo:** `github.com/Bsouto319/Nexus-AI-Bills`

---

## Infraestrutura VPS

- **IP:** `31.97.240.160`
- **n8n URL:** `https://n8n.btechsouto.shop`
- **Orquestração:** Coolify (containers seguem padrão `servicename-stackid`)
- **n8n encryption key:** `/home/node/.n8n/config`
- **Dados persistentes:** `/data/coolify/` e volumes Docker (seguros em reboots)
- **⚠️ Git push de dentro de containers é bloqueado** — sempre rodar git localmente via PowerShell

---

## Princípios de Arquitetura (aplicar sempre)

1. **Controle de concorrência** por conversa (advisory locks PostgreSQL ou fila por `session_id`) antes de qualquer operação de agendamento
2. **Lógica anti-duplicata** transacional
3. **Timeout de handoff humano** com retorno inteligente da IA
4. **Reserva temporária de slot** antes da confirmação
5. **Cancelamento em cascata** com notificação automática
6. **Monitoramento contínuo** — arquitetura sobre ferramentas

---

## Preferências de Desenvolvimento

- Respostas diretas e passo a passo — sem explorar opções desnecessárias
- Decisões decisivas — Bruno prefere "faça X" ao invés de "você pode fazer X ou Y"
- Código completo e funcional — não cortar atalhos
- Português brasileiro em comentários e variáveis de negócio
- Inglês em variáveis técnicas, funções e código
- Sempre considerar multi-tenancy nos projetos SaaS

---

## GitHub

Handle: `Bsouto319`  
Repos principais: `pronutro-nexus-f84fa85e`, `landing-btech-ai`, `Nexus-AI-Bills`, `claude-cookbooks`
