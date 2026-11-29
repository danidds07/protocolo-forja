# Stack Padrão — Next.js + Supabase

> Assumida quando nada mais é especificado.
> **Confirme a versão atual de cada pacote na documentação antes de instalar** e
> registre em `7-memoria/findings.md`. Versões mudam; os princípios daqui não.

---

## Composição

| Camada | Escolha | Observação |
|---|---|---|
| Framework | Next.js (App Router) | Server Components por padrão |
| Linguagem | TypeScript `strict` | `any` é dívida registrada |
| Banco | Supabase (Postgres) | RLS é a espinha dorsal da segurança |
| Auth | Supabase Auth via `@supabase/ssr` | |
| Validação | Zod | schema na borda, tipo derivado dele |
| Estilo | Tailwind CSS | tokens na config, não valores soltos |
| Componentes | shadcn/ui | copiados para o projeto, então são seus |
| Formulário | React Hook Form + resolver Zod | um schema serve cliente e servidor |
| Ícones | Lucide | um só conjunto |
| Testes | Vitest + Playwright | banco real nos testes de integração |
| Hospedagem | Vercel + Supabase | |

---

## Estrutura de pastas

> Por funcionalidade, não por tipo de arquivo. E respeitando a regra de dependência
> de `4-construcao/padroes-codigo.md`.

```
app/
  (public)/                rotas sem autenticação
  (app)/                   rotas autenticadas — o layout verifica sessão
  api/                     só quando server action não serve (webhook, terceiro)
lib/
  supabase/
    client.ts              cliente do navegador
    server.ts              cliente do servidor (por requisição)
    middleware.ts          atualização de sessão
  seguranca/
    autorizar.ts           helpers de verificação — um lugar só
features/
  [dominio]/
    schema.ts              Zod — a fonte da verdade dos tipos
    dominio.ts             regras puras, sem banco, sem HTTP
    consultas.ts           leitura tipada
    acoes.ts               server actions — escrita
    componentes/
    __tests__/
supabase/
  migrations/              SQL versionado — a ÚNICA forma de mudar o schema
  seed.sql
types/
  database.ts              tipos gerados do banco (versionados)
```

---

# PARTE 1 — SUPABASE

## As regras que não se negocia

1. **Nunca crie ou altere tabela pelo painel.** Só migration versionada. O painel é
   para inspecionar.
2. **`enable row level security` na mesma migration que cria a tabela.** Duas linhas
   juntas, sempre.
3. **A chave `service_role` só existe no servidor**, em variável sem prefixo público.
   Se ela vazar, todo o RLS do projeto vira decoração.
4. **Gere os tipos do banco após cada migration** e versione o arquivo.
5. **Políticas escritas a partir da Matriz de Permissões** do `7-memoria/gemini.md`, não improvisadas.

## Migration modelo — completa

```sql
-- 1. tabela
create table public.pedido (
  id             uuid primary key default gen_random_uuid(),
  cliente_id     uuid not null references auth.users(id) on delete cascade,
  status         text not null default 'rascunho'
                 check (status in ('rascunho','pago','enviado','cancelado')),
  total_centavos integer not null check (total_centavos >= 0),
  pago_em        timestamptz,
  versao         integer not null default 1,
  chave_idempotencia uuid,
  arquivado_em   timestamptz,
  criado_em      timestamptz not null default now(),
  atualizado_em  timestamptz not null default now(),

  -- a invariante vira restrição
  constraint pago_tem_data check ((status <> 'pago') or (pago_em is not null))
);

-- 2. RLS — na MESMA migration, sem exceção
alter table public.pedido enable row level security;

-- 3. políticas: sempre com TO, sempre com (select auth.uid())
create policy "cliente lê os próprios pedidos"
  on public.pedido for select
  to authenticated
  using ( (select auth.uid()) = cliente_id );

create policy "cliente cria pedido para si"
  on public.pedido for insert
  to authenticated
  with check ( (select auth.uid()) = cliente_id );

create policy "cliente edita os próprios pedidos"
  on public.pedido for update
  to authenticated
  using      ( (select auth.uid()) = cliente_id )
  with check ( (select auth.uid()) = cliente_id );

-- 4. índices: chave estrangeira + coluna usada na política de RLS
create index pedido_cliente_id_idx on public.pedido (cliente_id);

-- idempotência: garantida pelo banco, não por verificação prévia
create unique index pedido_chave_idem_idx on public.pedido (chave_idempotencia)
  where chave_idempotencia is not null;

-- atualizado_em NÃO se atualiza sozinho: precisa de trigger
create function public.tocar_atualizado_em()
returns trigger language plpgsql as $$
begin new.atualizado_em = now(); return new; end;
$$;

create trigger pedido_atualizado_em
  before update on public.pedido
  for each row execute function public.tocar_atualizado_em();
create index pedido_status_idx     on public.pedido (status)
  where arquivado_em is null;
```

## As cinco armadilhas de RLS

Cada uma já derrubou projeto. Todas confirmadas na documentação oficial.

**1. `insert` sem `with check`.**
O `using` filtra o que a pessoa **vê**; o `with check` valida o que ela **grava**.
Sem ele, o usuário não lê pedido alheio mas cria pedido em nome de outro.

**2. `update` sem política de `select`.**
Para o `update` funcionar como esperado, precisa existir política de `select`
na mesma tabela. Sem ela, o comportamento não é o que você espera.

**3. `auth.uid()` sem o `select` em volta — o erro de performance.**
`using ( auth.uid() = cliente_id )` executa a função **uma vez por linha**.
`using ( (select auth.uid()) = cliente_id )` executa **uma vez por consulta**.
Em tabela de 100 mil linhas isso é a diferença entre 179ms e 9ms; com função
`security definer`, entre 178 segundos e 12 milissegundos. Vale para
`auth.uid()`, `auth.jwt()` e qualquer função cujo resultado não dependa da linha.

**4. Política sem `to authenticated`.**
Sem o `TO`, a política é avaliada até para visitante anônimo, gastando banco à toa.
Com ele, a execução para antes. Também deixa a intenção explícita.

**5. Confiar em `user_metadata` para autorização.**
`raw_user_meta_data` **pode ser alterado pelo próprio usuário** — usar isso numa
política é escalada de privilégio servida de bandeja. Dado de autorização vai em
`raw_app_meta_data`, que o usuário não altera. E lembre que o JWT não é atualizado
na hora: remover alguém de um time só reflete depois que o token é renovado.

## Padrões de RLS que escalam

**Papel via função `security definer`** — evita o custo de consultar a tabela de papéis
com RLS a cada linha:
```sql
create function private.tem_papel(papel text)
returns boolean
language sql
security definer
set search_path = ''
as $$
  select exists (
    select 1 from public.usuario_papel
    where usuario_id = (select auth.uid()) and nome = papel
  );
$$;

create policy "admin lê tudo"
  on public.pedido for select
  to authenticated
  using ( (select private.tem_papel('admin')) );
```
⚠️ Função `security definer` **nunca** em schema exposto na API. Use `private`.

**Evite junção na política.** Reescreva para comparar a coluna contra um conjunto:
```sql
-- ❌ QUEBRADO — e não é só lentidão: isto VAZA TUDO.
--    Dentro da subconsulta, `time_id = time_id` resolve os dois lados para a coluna
--    de time_usuario (o escopo interno vence), virando `true` para toda linha.
--    Resultado: qualquer usuário de qualquer time lê os documentos de todos os times.
using ( (select auth.uid()) in (
          select usuario_id from time_usuario where time_id = time_id) )

-- ✅ correto e rápido: busca o conjunto e compara com a coluna da tabela alvo
using ( time_id in (
          select tu.time_id from time_usuario tu
           where tu.usuario_id = (select auth.uid())) )
```

> **Regra que evita esta classe inteira de bug:** dentro de subconsulta em política,
> **qualifique sempre as duas colunas** (`tu.time_id = documento.time_id`).
> Nome não qualificado numa subconsulta correlacionada é ambiguidade silenciosa —
> o Postgres resolve pelo escopo mais interno e não avisa.

**Sempre filtre também no cliente.** A política é um `where` implícito, mas repetir
o filtro explicitamente permite um plano de consulta muito melhor:
```ts
// ❌ .from('pedido').select()
// ✅ .from('pedido').select().eq('cliente_id', usuarioId)
```

**Views burlam RLS por padrão.** No Postgres 15+, crie com
`with (security_invoker = true)`. Em versões anteriores, revogue acesso de `anon`
e `authenticated`, ou coloque a view num schema não exposto.

**`auth.uid()` é nulo para não autenticado.** `null = coluna` avalia para NULL, que o
RLS trata como falso — a política nega em silêncio, sem erro. Com `to authenticated`
isso deixa de importar. Quando quiser deixar a intenção explícita, mantenha o `select`
**nas duas chamadas**, senão você desfaz a otimização da armadilha 3:

```sql
using ( (select auth.uid()) is not null and (select auth.uid()) = cliente_id )
```

## Verificação obrigatória

Rode os **advisors** de segurança e performance do Supabase antes de cada deploy.
Eles detectam tabela sem RLS, política ineficiente e função exposta.
Trate o resultado como portão, não como sugestão.

---

# PARTE 2 — NEXT.JS

## Regras

1. **Server Component é o padrão.** `"use client"` só onde há estado, evento ou API de
   navegador — e o mais fundo possível na árvore.
2. **Escrita passa por server action.** Toda action começa com: sessão → validação →
   autorização. Nesta ordem, sempre.
3. **O dono do recurso vem da sessão**, nunca do formulário.
4. **`NEXT_PUBLIC_*` significa "qualquer pessoa na internet pode ler".** Literalmente.
5. **O middleware atualiza a sessão, mas não é a camada de autorização.**
   A autorização de verdade está no RLS e na verificação dentro da action.
6. **Toda chamada externa com tempo limite** (`AbortSignal.timeout`).

## Server action — o esqueleto completo

```ts
"use server";

const schema = z.object({
  itens: z.array(z.object({
    produtoId: z.string().uuid(),
    quantidade: z.number().int().min(1).max(99),
  })).min(1).max(50),
  chaveIdempotencia: z.string().uuid(),
});

export async function criarPedido(entrada: unknown) {
  const supabase = await criarClienteServidor();

  // 1. SESSÃO — getUser() valida no servidor; getSession() lê o cookie e pode ser forjado
  const { data: { user } } = await supabase.auth.getUser();
  if (!user) return { erro: "nao_autenticado" as const };

  // 2. VALIDAÇÃO — antes de qualquer lógica
  const parsed = schema.safeParse(entrada);
  if (!parsed.success) {
    return { erro: "entrada_invalida" as const, campos: parsed.error.flatten() };
  }

  // 3. RECALCULAR NO SERVIDOR — o cliente nunca manda preço
  const precos = await buscarPrecos(parsed.data.itens.map(i => i.produtoId));
  const totalCentavos = calcularTotal(parsed.data.itens, precos);

  // 4. ESCREVER — o dono vem da SESSÃO.
  //    Idempotência pelo índice único, NUNCA por "select antes do insert":
  //    entre a verificação e a escrita existe uma janela; o índice não tem janela.
  const { data, error } = await supabase
    .from("pedido")
    .insert({
      cliente_id: user.id,
      total_centavos: totalCentavos,
      chave_idempotencia: parsed.data.chaveIdempotencia,
    })
    .select()
    .single();

  if (error) {
    // 23505 = violação de unicidade → esta chave já foi processada.
    // Devolvemos o resultado original com o status de sucesso, não 409.
    if (error.code === "23505") {
      const original = await buscarPorChave(parsed.data.chaveIdempotencia);
      if (original) return { dados: original };
    }
    log.error("pedido.criar.falhou", { usuarioId: user.id, codigo: error.code });
    return { erro: "falha_ao_criar" as const };
  }

  // 6. EFEITO COLATERAL — DEPOIS do commit, nunca dentro
  await enfileirarEmailConfirmacao(data.id);

  revalidatePath("/pedidos");
  return { dados: data };
}
```

**Por que `getUser()` e não `getSession()`:** `getSession()` lê o cookie sem validar
com o servidor de autenticação. Em código de servidor, use sempre `getUser()`.

---

# PARTE 3 — DADOS E CONCORRÊNCIA

- Dinheiro em `integer` de centavos. Nunca `float`.
- Data em `timestamptz`, UTC no banco, fuso do usuário na exibição.
- Índice em toda chave estrangeira e em toda coluna de política de RLS.
- Exclusão lógica (`arquivado_em`) antes de física, quando o dado tem valor histórico.
- Bloqueio otimista com coluna `versao` em edição de formulário.
- "Não pode ter dois" resolvido com índice único parcial, nunca com `select` antes do `insert`:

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

---

# PARTE 4 — TESTE DE NEGAÇÃO

Obrigatório na Fase O, para **cada** tabela com dado de usuário.

```ts
describe("RLS — pedido", () => {
  test("usuário A não LÊ pedido de B", async () => {
    const pedidoB = await criarPedidoComo(usuarioB);
    const { data } = await clienteComo(usuarioA)
      .from("pedido").select().eq("id", pedidoB.id);
    expect(data).toEqual([]);   // RLS filtra: retorna vazio, não erro
  });

  test("usuário A não EDITA pedido de B", async () => {
    const pedidoB = await criarPedidoComo(usuarioB);
    const { data } = await clienteComo(usuarioA)
      .from("pedido").update({ status: "cancelado" }).eq("id", pedidoB.id).select();
    expect(data).toEqual([]);
  });

  test("usuário A não CRIA pedido EM NOME de B", async () => {   // o mais esquecido
    const { error } = await clienteComo(usuarioA)
      .from("pedido").insert({ cliente_id: usuarioB.id, total_centavos: 100 });
    expect(error).not.toBeNull();
  });

  test("visitante não lê nada", async () => {
    const { data } = await clienteAnonimo().from("pedido").select();
    expect(data).toEqual([]);
  });
});
```

Use o **banco de verdade** (Supabase local ou ambiente de teste).
Teste de RLS contra banco simulado prova exatamente nada.

---

# PARTE 5 — ARMADILHAS CONHECIDAS

| Armadilha | Consequência |
|---|---|
| `select` sem `insert`/`update` correspondente | usuário cria dado em nome de outro |
| `with check` esquecido | idem |
| `auth.uid()` sem `select` em volta | consulta ~20× mais lenta; com função `security definer`, até 10.000× |
| Política sem `to authenticated` | banco processa política para visitante à toa |
| Autorização por `user_metadata` | escalada de privilégio — o usuário edita esse campo |
| `service_role` "só pra resolver rápido" | RLS desligado naquele caminho |
| View sem `security_invoker` | a view expõe o que a tabela protegia |
| Consulta em laço em Server Component | N+1 |
| `revalidatePath` esquecido | a ação funciona e a tela não muda |
| Confiar no middleware para rota de admin | contornável em rotas de API |
| `getSession()` no servidor | o cookie pode ser forjado; use `getUser()` |
| `fetch` sem tempo limite | uma API lenta trava a aplicação inteira |
| Migration destrutiva em um passo | a versão anterior do app quebra durante o deploy |

---

## Fontes

- [Row Level Security — Supabase](https://supabase.com/docs/guides/database/postgres/row-level-security)
- [RLS Performance and Best Practices — Supabase](https://supabase.com/docs/guides/troubleshooting/rls-performance-and-best-practices-Z5Jjwv)
- [Database Advisor 0003 — auth_rls_initplan](https://supabase.com/docs/guides/database/database-advisors?lint=0003_auth_rls_initplan)
