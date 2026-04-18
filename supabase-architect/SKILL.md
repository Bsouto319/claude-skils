---
name: supabase-architect
description: Projeta schemas, queries, RLS policies, Edge Functions e arquitetura Supabase para projetos SaaS. Use SEMPRE que o usuário mencionar Supabase, PostgreSQL, tabelas, RLS, policies, migrations, realtime, Edge Functions, anon key, service role, ou qualquer operação de banco de dados nos projetos BTechSouto. Inclui padrões para multi-tenant, autenticação, dashboard realtime e integração com n8n via HTTP.
---

# Supabase Architect

## Stack de Referência BTechSouto

- **Projetos:** ProNutro, Nexus Bills, BTechNexus
- **Acesso via n8n:** HTTP Request (preferido sobre Supabase node nativo)
- **Padrão de auth:** anon key para leitura pública + service role para operações admin

---

## Padrão de Schema Multi-Tenant

```sql
-- Toda tabela SaaS deve ter clinic_id / tenant_id
-- RLS baseado em tenant

ALTER TABLE tabela ENABLE ROW LEVEL SECURITY;

-- Policy de leitura por tenant
CREATE POLICY "tenant_select" ON tabela
  FOR SELECT USING (clinic_id = auth.jwt()->>'clinic_id');

-- Policy de escrita por tenant
CREATE POLICY "tenant_insert" ON tabela
  FOR INSERT WITH CHECK (clinic_id = auth.jwt()->>'clinic_id');
```

---

## Padrão de Conexão via n8n (HTTP Request)

### Headers obrigatórios
```
apikey: SUPABASE_ANON_KEY
Authorization: Bearer SUPABASE_ANON_KEY
Content-Type: application/json
```

### Para INSERT retornar o registro criado
```
Prefer: return=representation
```

### Para UPSERT
```
Prefer: resolution=merge-duplicates,return=representation
```

---

## Query Patterns Mais Usados

### SELECT com filtro
```
GET /rest/v1/tabela?coluna=eq.VALOR&select=*
GET /rest/v1/tabela?coluna=gte.VALOR&coluna2=lt.VALOR2&select=id,nome,email
```

### SELECT com JOIN
```
GET /rest/v1/appointments?select=*,clinics(name,phone)&clinic_id=eq.UUID
```

### INSERT
```
POST /rest/v1/tabela
Body: { "campo1": "valor1", "campo2": "valor2" }
```

### UPDATE
```
PATCH /rest/v1/tabela?id=eq.UUID
Body: { "status": "cancelled" }
```

### DELETE (soft delete preferido)
```
PATCH /rest/v1/tabela?id=eq.UUID
Body: { "deleted_at": "NOW()" }
```

### UPSERT
```
POST /rest/v1/tabela
Headers: Prefer: resolution=merge-duplicates
Body: { "id": "UUID", "campo": "valor" }
```

---

## Realtime — Dashboard Kanban

```javascript
// Supabase Realtime para dashboard ao vivo
const channel = supabase
  .channel('appointments-changes')
  .on('postgres_changes', {
    event: '*',
    schema: 'public',
    table: 'appointments',
    filter: `clinic_id=eq.${clinicId}`
  }, (payload) => {
    handleChange(payload);
  })
  .subscribe();
```

---

## Funções SQL Úteis

### Advisory Lock para concorrência
```sql
-- Tentar lock (retorna true/false)
SELECT pg_try_advisory_lock(hashtext('session_id_aqui'));

-- Liberar lock
SELECT pg_advisory_unlock(hashtext('session_id_aqui'));
```

### Verificar conflito de horário
```sql
SELECT COUNT(*) FROM appointments
WHERE clinic_id = $1
  AND status = 'confirmed'
  AND tstzrange(slot_start, slot_end) && tstzrange($2::timestamptz, $3::timestamptz);
```

### Slots disponíveis (geração dinâmica)
```sql
WITH slots AS (
  SELECT generate_series(
    '2024-01-15 08:00'::timestamptz,
    '2024-01-15 17:00'::timestamptz,
    '1 hour'::interval
  ) AS slot_start
),
occupied AS (
  SELECT slot_start FROM appointments
  WHERE clinic_id = $1
    AND status = 'confirmed'
    AND slot_start::date = $2::date
)
SELECT slot_start FROM slots
WHERE slot_start NOT IN (SELECT slot_start FROM occupied)
ORDER BY slot_start;
```

---

## Migrations — Padrão de Versionamento

```sql
-- Sempre comentar o propósito
-- Migration: adicionar google_event_id em appointments
-- Data: 2024-01-15
-- Autor: Bruno Souto

ALTER TABLE appointments 
ADD COLUMN IF NOT EXISTS google_event_id TEXT;

COMMENT ON COLUMN appointments.google_event_id IS 
'ID do evento no Google Calendar — obrigatório para cancelamentos';
```

---

## Checklist de Segurança

- [ ] RLS habilitado em todas as tabelas com dados de usuário
- [ ] Service role key NUNCA exposta no frontend
- [ ] anon key só com permissões mínimas necessárias
- [ ] Soft delete em vez de DELETE físico para dados críticos
- [ ] Indexes em colunas usadas em filtros frequentes (`clinic_id`, `phone`, `status`)
- [ ] `updated_at` com trigger automático em tabelas críticas

---

## Trigger de updated_at

```sql
CREATE OR REPLACE FUNCTION update_updated_at()
RETURNS TRIGGER AS $$
BEGIN
  NEW.updated_at = NOW();
  RETURN NEW;
END;
$$ LANGUAGE plpgsql;

CREATE TRIGGER set_updated_at
  BEFORE UPDATE ON sua_tabela
  FOR EACH ROW EXECUTE FUNCTION update_updated_at();
```
