# Camada de Dados

> O schema é a decisão mais cara de reverter no projeto inteiro.
> Dez minutos pensando aqui valem semanas depois que existe dado real em produção.

---

## 1. Princípios

1. **Normalize primeiro.** Desnormalize depois, com medição e justificativa escrita.
2. **O banco é a última linha de defesa.** Restrição no banco (`not null`, `check`,
   `unique`, chave estrangeira) vale mais que validação na aplicação: o banco não
   esquece, não tem caminho alternativo e sobrevive a outra versão do código.
3. **Torne o estado ilegal impossível.** Antes de escrever a validação, veja se o
   modelo pode simplesmente não permitir aquele estado.
4. **Toda migration é versionada em arquivo.** Alteração manual em produção não existe.
5. **Toda migration precisa ser segura com a versão anterior do app ainda rodando.**

---

## 2. Convenções

| Assunto | Regra | Por quê |
|---|---|---|
| Chave primária | `uuid` com padrão gerado | id sequencial convida à enumeração |
| Nome de tabela | singular, minúsculo (`pedido`) | consistência com o domínio |
| Nome de coluna | `snake_case`, sem prefixo de tabela | `pedido.id`, não `pedido.pedido_id` |
| Booleano | pergunta afirmativa (`esta_ativo`) | evita dupla negativa |
| Dinheiro | `integer` de centavos | float perde centavo |
| Data e hora | `timestamptz`, UTC | fuso implícito é bug garantido |
| Data sem hora | `date` | aniversário não tem fuso |
| Enum | `text` + `check`, ou tipo enum | `check` é mais fácil de evoluir |
| Auditoria | `criado_em`, `atualizado_em` em toda tabela | custo baixo, valor alto — **`atualizado_em` exige trigger** |
| Exclusão | `arquivado_em timestamptz null` | dado com valor histórico não some |

---

## 3. Restrições — use todas

```sql
-- obrigatoriedade
coluna text not null

-- domínio de valores
status text not null check (status in ('rascunho','pago','enviado','cancelado'))

-- faixa numérica
total_centavos integer not null check (total_centavos >= 0)

-- unicidade condicional (o clássico "não pode duplicar entre os ativos")
create unique index pedido_numero_ativo_idx
  on pedido (numero) where arquivado_em is null;

-- coerência entre colunas (a invariante vira restrição)
alter table pedido add constraint pago_tem_data
  check ((status <> 'pago') or (pago_em is not null));

-- integridade referencial, com comportamento explícito na exclusão
cliente_id uuid not null references cliente(id) on delete restrict
pedido_id  uuid not null references pedido(id)  on delete cascade
```

> **`atualizado_em` não se atualiza sozinho.** O `default now()` só vale na inserção.
> Sem trigger, a coluna fica congelada na data de criação e mente para sempre:
> ```sql
> create function public.tocar_atualizado_em()
> returns trigger language plpgsql as $$
> begin new.atualizado_em = now(); return new; end;
> $$;
>
> create trigger t_atualizado_em before update on public.[tabela]
>   for each row execute function public.tocar_atualizado_em();
> ```

**Escolha o `on delete` conscientemente** — e escreva sempre, explicitamente.
Quando você omite, o padrão do Postgres é `no action`, não `restrict`
(a diferença aparece em restrição adiável: `no action` verifica no fim da transação).
- `restrict` — a escolha segura na maioria dos casos: impede apagar o pai que tem filhos.
- `cascade` — só quando o filho não faz sentido sozinho (item de pedido).
- `set null` — quando a relação é opcional e a perda do pai é aceitável.

---

## 4. Índices

**Crie índice em:**
- toda coluna de chave estrangeira (o Postgres **não** cria automaticamente),
- toda coluna usada em `where`, `order by` ou `join`,
- **toda coluna usada em política de RLS** (o ganho medido chega a 100x),
- combinações usadas juntas — índice composto **na ordem do uso**, não da seletividade:
  colunas de igualdade primeiro, faixa e ordenação depois. Um índice composto só serve
  a consultas que restringem o **prefixo** dele: `(a, b)` ajuda quem filtra por `a`
  ou por `a and b`, e não ajuda quem filtra só por `b`.

**Não crie índice em:**
- tabela pequena e estável (menos de algumas centenas de linhas),
- coluna com pouquíssimos valores distintos, sozinha (`booleano`),
- coluna que você acha que talvez um dia... — índice tem custo em toda escrita.

**Verifique de verdade:**
```sql
explain analyze select ... ;
-- "Seq Scan" em tabela grande = índice faltando
-- compare Execution Time antes e depois
```

---

## 5. Migrations — expansão e contração

> **A regra que evita o incidente clássico:** durante um deploy, a versão antiga e a
> nova do app rodam ao mesmo tempo por alguns segundos ou minutos. Uma migration que
> quebra a versão antiga derruba usuários reais.

### Seguro em um passo
- Criar tabela nova.
- Adicionar coluna **anulável** ou com valor padrão.
- Criar índice — em tabela grande, `create index concurrently`.
- Adicionar restrição como `not valid` e validar depois.

> ⚠️ **`create index concurrently` não roda dentro de transação**, e a maioria dos
> executores de migration (o CLI do Supabase incluído) envolve cada arquivo numa.
> Coloque o índice concorrente numa migration própria, marcada para rodar fora de
> transação, ou aceite o bloqueio de um `create index` comum em tabela pequena.

### Precisa de expansão/contração — nunca em um passo
Renomear coluna, mudar tipo, remover coluna, tornar coluna obrigatória, dividir tabela.

**O procedimento, com renomear `nome` → `nome_completo`:**

```
Passo 1 — EXPANDIR (deploy A)
  adiciona nome_completo (anulável)
  o app passa a ESCREVER nos dois campos, e a LER de nome

Passo 2 — MIGRAR (script)
  update ... set nome_completo = nome where nome_completo is null
  em lotes, se a tabela for grande

Passo 3 — TROCAR A LEITURA (deploy B)
  o app passa a LER de nome_completo, continua escrevendo nos dois

Passo 4 — PARAR DE ESCREVER (deploy C)
  o app só usa nome_completo

Passo 5 — CONTRAIR (deploy D, dias depois)
  torna nome_completo not null   ← ver abaixo: em 3 etapas, não direto
  remove a coluna nome
```

> ⚠️ **`alter table ... set not null` direto pega `ACCESS EXCLUSIVE` e varre a tabela
> inteira** — em tabela grande, isso é indisponibilidade. Faça em três etapas:
> ```sql
> alter table t add constraint t_col_nn check (col is not null) not valid;  -- instantâneo
> alter table t validate constraint t_col_nn;   -- varre sem bloquear escrita
> alter table t alter column col set not null;  -- barato: o Postgres usa a check já validada
> alter table t drop constraint t_col_nn;       -- opcional
> ```

Parece exagero. É o que permite reverter em qualquer ponto sem perder dado.

### Regras de migration
- **Uma preocupação por migration.** Facilita reverter e entender.
- **Escreva como desfazer**, mesmo que nunca use.
- **Backup imediatamente antes** de qualquer migration destrutiva.
- **Teste numa cópia dos dados de produção**, não num banco vazio. Migration que roda
  em 3 registros pode travar a tabela por minutos em 3 milhões.
- **Nunca `update` sem `where`** numa migration. Nunca.

---

## 6. Transações

**Use transação quando** mais de uma escrita precisa acontecer junto ou nenhuma.

```
BEGIN
  cria pedido
  cria itens
  reserva estoque
COMMIT
-- e-mail e webhook vão DEPOIS do commit, nunca dentro
```

**Nunca dentro de transação:**
- chamada de rede a serviço externo (segura conexão e pode travar),
- espera longa,
- envio de e-mail ou webhook.

**Mantenha a transação curta.** Transação longa segura bloqueios e derruba o
desempenho de todo mundo.

---

## 7. Concorrência

> A pergunta obrigatória em toda escrita: **"e se duas acontecerem no mesmo milissegundo?"**

### Bloqueio otimista — o padrão para edição de formulário
```sql
alter table pedido add column versao integer not null default 1;

update pedido
   set status = 'pago', versao = versao + 1
 where id = $1 and versao = $2;
-- 0 linhas afetadas = alguém editou antes. Recarregue e avise o usuário.
```
Evita o "última escrita ganha", que silenciosamente apaga o trabalho de alguém.

### Bloqueio pessimista — para disputa por recurso escasso
```sql
select id, quantidade from estoque where produto_id = $1 for update;
-- as outras transações esperam aqui
```
Use com parcimônia e sempre com tempo limite.

### Restrição de unicidade — a defesa mais confiável
Para "não pode ter dois", o índice único vence qualquer verificação na aplicação:
entre o `select` que verifica e o `insert` que grava, existe uma janela.
O índice único não tem janela.

```sql
-- ⚠️ `unique (profissional_id, inicio_em)` NÃO resolve conflito de agenda:
--    só impede início idêntico. 10:00-11:00 e 10:30-11:30 passam pelos dois.
--    Para sobreposição de intervalo, use restrição de exclusão:

create extension if not exists btree_gist;

alter table agendamento add constraint agenda_sem_sobreposicao
  exclude using gist (
    profissional_id with =,
    tstzrange(inicio_em, fim_em) with &&
  ) where (cancelado_em is null);
```

### Contador
Nunca `ler → somar 1 → escrever`. Use `update t set n = n + 1 where id = $1`,
que é atômico.

---

## 8. Consultas

**O N+1 é o bug de performance mais comum que existe.**
```
❌ for (const p of pedidos) { await buscaCliente(p.cliente_id) }
✅ uma consulta com join, ou uma busca em lote com `in`
```

**Nunca `select *` em código de produção.** Traga as colunas que você usa: o contrato
fica explícito e você não quebra ao adicionar uma coluna grande.

**Sempre filtre, mesmo com RLS ativo.** A política é um `where` implícito, mas repetir
o filtro explicitamente permite ao planejador montar um plano muito melhor.

**Sempre limite.** Toda listagem tem `limit`. Sem exceção.

---

## 9. Ciclo de vida do dado

| Dado | Retenção | Ao expirar | Motivo |
|---|---|---|---|
| [ ] | | apagar / anonimizar / arquivar | legal / custo / privacidade |

**Exclusão lógica** (`arquivado_em`) quando o dado tem valor histórico ou é referenciado.
**Exclusão física** quando é exigência legal ou o dado não tem valor nenhum.
Se você usa exclusão lógica, **toda consulta precisa filtrar** — considere uma view
ou uma política que já filtre por padrão.

---

## 10. Checklist antes de aplicar uma migration

- [ ] Está em arquivo versionado no repositório
- [ ] Faz uma coisa só
- [ ] É segura com a versão anterior do app ainda rodando
- [ ] Se é destrutiva, está dividida em expansão/contração
- [ ] Backup feito imediatamente antes
- [ ] Testada numa cópia dos dados de produção
- [ ] Tabela nova já vem com RLS ativo e políticas na mesma migration
- [ ] Índices necessários incluídos (chaves estrangeiras, filtros, colunas de RLS)
- [ ] Restrições incluídas (`not null`, `check`, `unique`)
- [ ] Nenhum `update` sem `where`
- [ ] Como desfazer está escrito
