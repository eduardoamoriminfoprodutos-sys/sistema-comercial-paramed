# Sistema Comercial PARAmed

Metas e faturamento diário. Dados sincronizados via Supabase: lançou num aparelho,
aparece nos outros.

- **Calendário de faturamento** — lançamento dia a dia, por vendedora
- **Visão geral da loja** — meta, realizado, ritmo e ranking
- **Reunião individual** — apresentação da meta de cada vendedora

## Virar o mês

Tudo fica no `var CFG` do `index.html`: `mes`, `metaGlobal`, `feriados` e a lista `vend`
(id, nome, perfil e meta de cada consultora). Menu, calendário e páginas de reunião
são montados a partir dele.

Banco: Supabase `cpqlmjtafczwxkodylzr`, tabela `public.vendas`.
