# pre-mortem.md — [NOME DO PROJETO]

> **Exercício:** estamos seis meses no futuro. O projeto fracassou de forma clara.
> Escreva a história de como isso aconteceu — antes de escrever a primeira linha.
>
> Custa meia hora. Costuma economizar semanas.
> Funciona porque muda a pergunta de "o que pode dar errado?" (que gera respostas
> genéricas) para "o que **deu** errado?" (que gera respostas específicas).

---

## A história do fracasso

> Escreva em passado, como um relato. Seja concreto e desconfortável.

*"O projeto fracassou porque…"*

[Escreva 2 ou 3 parágrafos. Sem diplomacia.]

---

## Causas identificadas

Extraia cada causa da história acima e classifique.

| # | Causa | Probabilidade | Impacto | Sinal precoce | Mitigação | Onde entra |
|---|---|---|---|---|---|---|
| R1 | | alta/média/baixa | alto/médio/baixo | [o que eu veria antes] | | [fatia / ADR / NFR] |
| R2 | | | | | | |
| R3 | | | | | | |

**Regra:** toda causa de probabilidade alta **ou** impacto alto precisa virar
uma das três coisas — item no plano de execução, decisão registrada em ADR,
ou risco aceito explicitamente com assinatura.

---

## As categorias que quase sempre aparecem

Use como estímulo se a história não fluir:

**Técnicas**
- A integração com [X] não funcionava como a documentação dizia.
- O volume de dados real era muito maior do que o testado.
- A modelagem de [entidade] não suportava um caso que apareceu depois.
- Migrar os dados do sistema antigo era muito mais difícil do que parecia.
- A performance despencou quando passou de [N] registros.

**De produto**
- Construímos o que foi pedido, mas não era o que resolvia o problema.
- O escopo cresceu e nada ficou pronto.
- A pessoa que usa de verdade nunca foi ouvida.
- A funcionalidade central era usada uma vez por mês; o que importava era outra coisa.

**De processo**
- Perdemos o contexto entre sessões e refizemos a mesma coisa três vezes.
- A regra de negócio foi entendida errada e só descobrimos no fim.
- Nunca subimos para produção até o último dia.
- Cada correção quebrava outra coisa porque não havia teste.

**De segurança e operação**
- Um usuário viu o dado de outro.
- Uma chave vazou no repositório.
- Caiu num sábado e ninguém percebeu até segunda.
- O backup existia mas nunca tinha sido restaurado.

**Humanas**
- Só uma pessoa entendia como aquilo funcionava.
- Ninguém documentou por que a decisão estranha foi tomada, e alguém desfez.

---

## Sinais de alerta a monitorar

> Para cada risco alto, o indicador precoce que dispara reavaliação.

| Sinal | O que ele indica | Ação quando aparecer |
|---|---|---|
| | | |

---

## Riscos aceitos conscientemente

> Coisas que sabemos que podem dar errado e decidimos conviver com elas.
> Registrar isso é o que separa risco assumido de descuido.

| Risco | Por que aceitamos | O que faríamos se acontecesse |
|---|---|---|
| | | |
