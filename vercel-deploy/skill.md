# Vercel Deploy — BTechSouto

Deploy direto no Vercel via CLI sem depender do Lovable ou push no GitHub.
Use esta skill sempre que precisar deployar um projeto React/Vite na conta `bsouto319`.

---

## Credenciais e Projetos

| Projeto | ID Vercel | URL Produção | Repo GitHub |
|---------|-----------|-------------|-------------|
| GastoZap | `prj_fMynU5tQLfYntzI2Xq9ICuXmLyoM` | gastozap-app.vercel.app | gastozap (público) / gastozap-7ab76886 (privado Lovable) |
| BTech AI Landing | `prj_NbCxsR2C08G1f7lQVBNdrPMBF7ll` | landing-btech-ai.vercel.app | landing-btech-ai |
| ProNutro Dashboard | `prj_h301OAe6XXapFXTGL7wGYu02epn0` | — | pronutro-nexus-f84fa85e |

**Team:** `bruno-soutos-projects` / `team_y5WFoc6trnxTlixzTWX0I84t`

---

## Fluxo Padrão de Deploy

```bash
# 1. Clonar o repo (se não tiver local)
git clone https://github.com/Bsouto319/REPO.git /c/Users/bruno/Downloads/REPO

# 2. Fazer as alterações nos arquivos

# 3. Linkar ao projeto Vercel
npx vercel link --project NOME_PROJETO --scope bruno-soutos-projects --yes

# 4. Baixar variáveis de ambiente de produção
npx vercel pull --yes --environment production

# 5. Build local para validar
npm run build

# 6. Deploy em produção
npx vercel deploy --prod
```

---

## Problemas Comuns

### Build falha com "disallowed-content-in-noscript-in-head"
`<noscript>` do Meta Pixel não pode ficar no `<head>` no Vite.
**Fix:** mover o `<noscript>` para o `<body>`.

### Google OAuth retorna 404 "/~oauth/initiate"
O `flowType: 'pkce'` (padrão Supabase v2) precisa de rota server-side.
**Fix:** adicionar `flowType: 'implicit'` em `src/integrations/supabase/client.ts`.

### Deploy rejeitado "fetch first"
Repo local não é clone do GitHub — históricos divergem.
**Fix:** clonar o repo oficial e aplicar mudanças lá.

### Variáveis de ambiente faltando no build
**Fix:** rodar `npx vercel pull --yes --environment production` antes do build.

---

## Projetos com Lovable

O Lovable usa repos **privados** (`gastozap-7ab76886`, etc.) conectados ao Vercel.
Push no repo público **não** dispara deploy automático.

Para deployar sem Lovable:
1. Clonar o repo público correspondente
2. Fazer as mudanças
3. Usar `npx vercel deploy --prod` (bypassa GitHub)

**Limitação:** o deploy via CLI não tem as features mais recentes do Lovable
se o repo público estiver desatualizado em relação ao privado.

---

## Comandos Úteis

```bash
# Ver todos os projetos
npx vercel list

# Ver deployments de um projeto
npx vercel list --scope bruno-soutos-projects NOME_PROJETO

# Rollback para deployment anterior
npx vercel rollback URL_DEPLOYMENT --scope bruno-soutos-projects

# Ver logs de runtime
npx vercel logs URL_DEPLOYMENT

# Checar usuário autenticado
npx vercel whoami
```
