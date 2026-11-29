# gemini.md — Constituição do Projeto: [NOME DO APP]

> Este arquivo é **a lei** do projeto. O código obedece a ele, não o contrário.
> Só edite quando um schema mudar, uma regra for adicionada ou a arquitetura mudar.
> Última atualização: [data] — [o que mudou]

---

## 1. Estrela Guia

**O que o usuário consegue fazer aqui que não conseguia antes:**
> [uma frase. sem "e".]

**Fora de escopo (v1):**
- [coisa que alguém vai pedir e que a resposta é "não agora"]
- [outra]

---

## 2. Atores

| Ator | Quem é | O que pode fazer |
|---|---|---|
| Visitante | não autenticado | [ ] |
| [Cliente] | [ ] | [ ] |
| Admin | operação interna | [ ] |
| Sistema | cron, webhook | [ ] |

---

## 3. Modelo de Domínio

> Uma entidade por bloco. Tipo, restrição e relação explícitos.
> Dinheiro em inteiro (centavos). Data em `timestamptz`. Id em `uuid`.

```
[Entidade]
  id             uuid           pk, default gen_random_uuid()
  [campo]        [tipo]         [obrigatório? default? restrição?]
  ...
  criado_em      timestamptz    default now()
  atualizado_em  timestamptz    default now()

  relações: [ ] pertence a [ ] / tem muitos [ ]
  índices:  [colunas usadas em filtro ou junção]
```

**Enums:**
```
status_pedido = rascunho | pago | enviado | cancelado
```

**Transições de estado permitidas** (o que o banco/lógica precisa impedir):
```
rascunho → pago → enviado
rascunho → cancelado
pago     → cancelado (com estorno)
enviado  → (final, não volta)
```

---

## 4. Matriz de Permissões

> Esta tabela vira RLS literalmente. Se estiver vaga aqui, o banco fica furado.
> Preencha com: `—` (nada), `ler próprio`, `ler todos`, `criar`, `editar próprio`, `editar todos`, `apagar`.

| Entidade | Visitante | [Cliente] | Admin | Sistema |
|---|---|---|---|---|
| [ ] | — | | | |
| [ ] | — | | | |

**"Próprio" significa:** [defina a coluna que amarra o dono — ex: `pedido.cliente_id = auth.uid()`]

---

## 5. Regras Duras

> Coisas que o sistema **nunca** pode fazer. Cada uma vira um teste automatizado.

1. [ ] nunca vê [ ] de outro [ ].
2. Não é possível [ ] depois de [ ].
3. [ ] é sempre calculado no servidor, nunca aceito do cliente.
4. ...

---

## 6. Contratos de Fronteira

### Entrada: `POST /api/[rota]`
```json
// requisição — validada por schema antes de qualquer lógica
{ "campo": "tipo — restrição" }

// 200
{ "campo": "tipo" }

// 4xx / 5xx
{ "erro": "codigo_legivel", "mensagem": "texto para humano" }
```
**Quando falha:** [o que o usuário vê, o que é registrado, se tem retentativa]

### Integração: [Serviço externo]
- Autenticação: [ ]
- Limite de requisições: [ ]
- Falha esperada: [ ] → comportamento: [ ]
- Documentação lida em: [data] — ver `findings.md`

---

## 7. Stack e Decisões

| Camada | Escolha | Por quê | ADR |
|---|---|---|---|
| Framework | | | |
| Banco | | | |
| Auth | | | |
| Estilo | | | |
| Hospedagem | | | |

**Decisões arquiteturais registradas:** `2-arquitetura/adr/`
**Design Doc:** `2-arquitetura/design-doc.md`

---

## 7b. Invariantes do sistema

> O que é sempre verdade. Cada uma tem restrição no banco (quando possível),
> verificação no servidor e teste. Detalhe em `2-arquitetura/dominio.md`.

| # | Invariante | Garantida onde | Teste |
|---|---|---|---|
| I1 | | | |

---

## 7c. Requisitos não funcionais em vigor

| Indicador | Alvo | Medido como |
|---|---|---|
| | | |

---

## 8. Variáveis de Ambiente

> Nomes e para que servem. **Nunca os valores.**

| Variável | Onde vive | Para quê | Pode ir ao cliente? |
|---|---|---|---|
| `NEXT_PUBLIC_[ ]` | cliente | | sim (público por definição) |
| `[ ]_SECRET_KEY` | só servidor | | **NÃO** |

---

## 9. Manutenção

> O detalhe operacional completo vive em `6-entrega/runbook.md`.
> Aqui fica só o essencial para orientar quem chega.

**Rodar localmente:** `[comandos]`
**Aplicar migration:** `[comando]`
**Restaurar backup:** `[passos]` — testado em [data]
**Onde ficam as chaves:** `[cofre/provedor]`
**Quando cai:** ver `6-entrega/runbook.md`

---

## 10. Log de Alterações desta Constituição

| Data | O que mudou | Por quê |
|---|---|---|
| | | |
