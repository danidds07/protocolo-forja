# dominio.md — Modelo de Domínio

> Antes de tabelas e código: **o que existe no mundo do problema, e o que é sempre
> verdade sobre isso.** Um modelo de domínio bem feito faz o schema, as permissões
> e metade dos testes caírem por gravidade.

---

## 1. Linguagem ubíqua

> Um nome por conceito, do banco à interface. A tradução entre o vocabulário do negócio
> e o do código é fonte silenciosa e permanente de bug.

| Termo do negócio | Significa exatamente | No código | Não confundir com |
|---|---|---|---|
| | | | |

**Termos proibidos:** [palavras ambíguas que o time usava e foram aposentadas]
*Ex: "cadastro" — significa Cliente, Conta ou Inscrição? Escolha um e elimine o resto.*

---

## 2. Entidades

> Uma entidade tem identidade própria e vida ao longo do tempo.
> Se dois objetos com os mesmos valores são a mesma coisa, não é entidade — é valor.

### [Entidade]

**O que é:** [uma frase que a pessoa do negócio aprovaria]

**Identidade:** [o que a torna única — geralmente `id`, às vezes uma chave natural]

| Campo | Tipo | Obrigatório | Restrição | Observação |
|---|---|---|---|---|
| | | | | |

**Relações:**
- pertence a [ ] — o que acontece se o pai for apagado?
- tem muitos [ ] — quantos, no máximo, na prática?

**Dono do dado:** [quem, na matriz de permissões, é "o dono desta linha"]

**Ciclo de vida:** [nasce quando? morre quando? pode ser arquivada?]

---

## 3. Invariantes

> **A parte mais importante do arquivo.** Invariante é o que é verdade sempre,
> aconteça o que acontecer, não importa por qual caminho o sistema chegou lá.
>
> Cada invariante vira: (a) restrição no banco quando possível, (b) verificação no
> servidor, (c) teste automatizado. As três, não uma escolha entre elas.

| # | Invariante | Onde é garantida | Teste |
|---|---|---|---|
| I1 | Um pedido pago sempre tem `pago_em` preenchido | `check` no banco + regra de transição | `[caminho]` |
| I2 | O total do pedido é sempre a soma dos itens | recalculado no servidor a cada escrita | |
| I3 | Nunca existem dois agendamentos **sobrepostos** para o mesmo profissional | restrição de exclusão `gist` (índice único só pega início idêntico) | |
| I4 | | | |

**Regra:** se uma invariante só é garantida por "a gente lembra de fazer certo",
ela não está garantida. Coloque no banco ou num teste.

---

## 4. Máquinas de estado

> Todo campo `status` é uma máquina de estado disfarçada. Torne-a explícita —
> é a origem de uma quantidade desproporcional de bugs.

### [Entidade].status

**Estados:** `rascunho` · `pago` · `enviado` · `cancelado`

**Transições permitidas:**

| De | Para | Quem pode | Condição | Efeito colateral |
|---|---|---|---|---|
| rascunho | pago | cliente | pagamento confirmado | envia e-mail, reserva estoque |
| rascunho | cancelado | cliente, admin | — | libera reserva |
| pago | enviado | admin | tem código de rastreio | envia e-mail |
| pago | cancelado | admin | — | **dispara estorno** |
| enviado | — | — | estado final | — |

**Transições proibidas e o que acontece se tentarem:**
- `enviado → rascunho`: rejeitado com erro `transicao_invalida`
- `cancelado → qualquer`: rejeitado

**Onde a máquina é aplicada:** [uma função única que valida a transição —
nunca espalhada por vários lugares]

```
Diagrama:

rascunho ──pagar──▶ pago ──enviar──▶ enviado ●
    │                 │
    └──cancelar──▶ cancelado ●  ◀──cancelar──┘
                              (com estorno)
```

---

## 5. Regras de negócio

> Numeradas, para poder ser referenciadas por histórias, código e testes.

| # | Regra | Onde vive | Teste |
|---|---|---|---|
| RN-01 | [ ] | [função / política / restrição] | |
| RN-02 | | | |

**Exceções conhecidas:** [toda regra de negócio tem uma exceção que aparece depois.
Pergunte agora e registre aqui.]

---

## 6. Operações do domínio

> O que se pode **fazer** — os verbos. Cada um vira um caso de uso.

| Operação | Ator | Pré-condição | Pós-condição | Invariantes que precisa preservar |
|---|---|---|---|---|
| | | | | |

---

## 7. Eventos

> O que o domínio anuncia quando algo relevante acontece. Útil mesmo sem arquitetura
> orientada a eventos — nomear os eventos revela os efeitos colaterais escondidos.

| Evento | Quando dispara | Quem reage | Síncrono? | Se a reação falhar |
|---|---|---|---|---|
| `pedido.pago` | | | | |

---

## 8. Conceitos deliberadamente fora do modelo

> O que decidimos **não** modelar, e por quê. Protege contra generalização desnecessária.

| Conceito | Por que está fora | Quando entraria |
|---|---|---|
| | | |
