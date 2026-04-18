---
name: btechsouto-landing-page
description: Cria landing pages de alta conversão para produtos SaaS e serviços de automação da BTechSouto. Use SEMPRE que o usuário mencionar landing page, LP, página de vendas, site de produto, página de captura, ou quiser criar/melhorar a presença online de qualquer produto (ProNutro, BTech AI Attendant, Nexus Bills, etc.). Inclui estrutura de seções, copywriting para PMEs brasileiras, integração com WhatsApp CTA e deploy no Vercel.
---

# BTechSouto Landing Page Builder

## Identidade Visual BTechSouto

```css
/* Paleta padrão */
--primary: #6366f1;      /* Indigo — tech, confiança */
--primary-dark: #4f46e5;
--accent: #22d3ee;       /* Cyan — modernidade */
--dark: #0f172a;         /* Slate 900 */
--dark-card: #1e293b;    /* Slate 800 */
--text: #f1f5f9;         /* Slate 100 */
--text-muted: #94a3b8;   /* Slate 400 */
--success: #10b981;      /* Verde — conversão */

/* Tipografia */
font-family: 'Inter', sans-serif;
```

---

## Estrutura de Seções (ordem comprovada)

```
1. Hero          → Proposta de valor + CTA principal (WhatsApp)
2. Problema      → Dor que o produto resolve
3. Solução       → Como funciona (3 passos simples)
4. Benefícios    → Cards com ícones (3-6 benefícios)
5. Prova Social  → Depoimentos + números
6. Demo/Preview  → Screenshot, vídeo ou GIF do produto
7. Pricing       → Planos simples (setup + MRR)
8. FAQ           → 4-6 perguntas frequentes
9. CTA Final     → Urgência + botão WhatsApp
```

---

## Template Hero — ProNutro

```jsx
<section className="min-h-screen bg-gradient-to-br from-slate-900 via-indigo-950 to-slate-900">
  <div className="max-w-6xl mx-auto px-6 py-24">
    {/* Badge */}
    <div className="inline-flex items-center gap-2 bg-indigo-500/20 border border-indigo-500/30 
                    rounded-full px-4 py-2 text-indigo-300 text-sm mb-8">
      <span>🤖</span> IA que agenda por você no WhatsApp
    </div>
    
    {/* Headline */}
    <h1 className="text-5xl md:text-7xl font-bold text-white leading-tight mb-6">
      Sua clínica atendendo<br/>
      <span className="text-transparent bg-clip-text bg-gradient-to-r from-indigo-400 to-cyan-400">
        24 horas por dia
      </span>
    </h1>
    
    {/* Subheadline */}
    <p className="text-xl text-slate-400 max-w-2xl mb-10">
      A Maria agenda, cancela e confirma consultas pelo WhatsApp automaticamente. 
      Sem perder paciente. Sem ocupar sua equipe.
    </p>
    
    {/* CTAs */}
    <div className="flex flex-col sm:flex-row gap-4">
      <a href="https://wa.me/556193988147?text=Quero%20conhecer%20o%20ProNutro"
         className="bg-green-500 hover:bg-green-400 text-white font-bold 
                    px-8 py-4 rounded-xl flex items-center gap-3 transition-all">
        <WhatsAppIcon /> Falar com especialista
      </a>
      <button className="border border-slate-600 text-slate-300 hover:border-indigo-500 
                         px-8 py-4 rounded-xl transition-all">
        Ver demonstração →
      </button>
    </div>
    
    {/* Social proof imediata */}
    <p className="text-slate-500 text-sm mt-8">
      ✅ +50 clínicas usando • Setup em 48h • Suporte incluído
    </p>
  </div>
</section>
```

---

## Copywriting para PMEs Brasileiras

### Fórmulas que convertem

**Headline:**
```
[Resultado desejado] sem [maior objeção/dor]
Ex: "Agenda cheia sem contratar recepcionista"
```

**Subheadline:**
```
[Produto] [ação principal] para que você possa [benefício real]
Ex: "A Maria responde seus pacientes para que você foque nas consultas"
```

**CTA Principal:**
```
❌ "Saiba mais"  →  ✅ "Quero testar grátis por 7 dias"
❌ "Contate-nos" →  ✅ "Falar com especialista no WhatsApp"
❌ "Assinar"     →  ✅ "Começar agora — setup em 48h"
```

**Gatilhos de urgência (usar com moderação):**
```
"Apenas X vagas disponíveis este mês"
"Implantação gratuita até [data]"
"Preço especial para os primeiros clientes"
```

---

## Seção de Pricing — Padrão BTechSouto

```jsx
const plans = [
  {
    name: "Starter",
    setup: "R$ 497",
    mrr: "R$ 197/mês",
    features: [
      "1 número WhatsApp",
      "Agendamento automático",
      "Integração Google Calendar",
      "Suporte por WhatsApp"
    ]
  },
  {
    name: "Pro",
    setup: "R$ 997", 
    mrr: "R$ 397/mês",
    highlight: true,  // badge "Mais popular"
    features: [
      "Até 3 números WhatsApp",
      "CRM de pacientes",
      "Dashboard em tempo real",
      "Relatórios mensais",
      "Suporte prioritário"
    ]
  }
]
```

---

## Deploy Vercel — Checklist

```bash
# 1. Build local primeiro
npm run build

# 2. Verificar variáveis de ambiente no Vercel
# - VITE_SUPABASE_URL
# - VITE_SUPABASE_ANON_KEY
# - VITE_WHATSAPP_NUMBER

# 3. Push para GitHub (main branch)
git add . && git commit -m "feat: update landing page" && git push

# 4. Vercel faz deploy automático via GitHub integration
```

**Projeto Vercel BTech:** `prj_NbCxsR2C08G1f7lQVBNdrPMBF7ll`  
**Team:** `team_y5WFoc6trnxTlixzTWX0I84t`

---

## Otimizações de Conversão

- **Above the fold:** CTA visível sem scroll
- **WhatsApp float button:** fixo em mobile (bottom-right)
- **Prova social:** depoimento real com foto + cargo
- **Loading speed:** imagens otimizadas (WebP), sem fontes externas desnecessárias
- **Mobile first:** 70%+ dos acessos são mobile no Brasil

---

## Componentes Reutilizáveis

Ver `references/components.md` para:
- WhatsAppFloatButton
- TestimonialCard
- PricingCard
- FeatureCard com ícone
- FAQ accordion
- CounterStats (animado)
