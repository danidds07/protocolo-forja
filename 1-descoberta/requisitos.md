# requisitos.md — [NOME DO PROJETO]

> Requisito sem critério verificável é desejo. Requisito não funcional sem número é adjetivo.

---

## 1. Visão

**Estrela Guia:** [uma frase, sem "e"]

**Problema hoje:** [como é resolvido atualmente e por que dói]

**Como saberemos que deu certo:** [métrica ou observação concreta em 3 meses]

**Pior resultado possível:** [o que define onde gastamos rigor]

---

## 2. Fora de escopo

> Escreva com a mesma seriedade do que está dentro. É isto que protege a entrega.

- [ ] [coisa que vão pedir e a resposta é "não agora"]
- [ ] [outra]
- [ ] [outra]

**Adiado para depois da v1:** [lista curta com o motivo]

---

## 3. Atores

| Ator | Quem é | Objetivo principal | Nunca pode |
|---|---|---|---|
| Visitante | não autenticado | | |
| [Cliente] | | | |
| [Operador] | | | |
| Admin | | | |
| Sistema | cron, webhook | | |

---

## 4. Histórias com critérios de aceite

> Uma por fatia vertical. Critério de aceite é o que o teste vai verificar.

### H-01 — [título curto]

**Como** [ator], **eu** [ação], **para** [resultado].

**Prioridade:** essencial | importante | desejável
**Risco:** alto | médio | baixo

**Critérios de aceite**

```
Dado que [estado inicial]
Quando  [ação]
Então   [resultado observável]

Dado que [estado de borda — vazio / limite / duplicado]
Quando  [ação]
Então   [resultado esperado]

Dado que [ator sem permissão]
Quando  [tenta a ação]
Então   [é negado, e a negação é visível/registrada]
```

**Regras de negócio envolvidas:** [referência ao `2-arquitetura/dominio.md`]

**Fora desta história:** [o que parece incluído mas não está]

---

### H-02 — [título]
...

---

## 5. Requisitos não funcionais

> **Regra: cada linha tem um número e uma condição.** Sem número, não é requisito.

### Desempenho
| O quê | Alvo | Condição de medição |
|---|---|---|
| Carregamento da tela principal | LCP < 2,5s | 4G, celular mediano |
| Resposta da ação principal | p95 < 400ms | com [N] registros na base |
| Listagem paginada | p95 < 300ms | página de 50, base de [N] |
| Interação (INP) | < 200ms | |

### Escala
| O quê | v1 | Ano 1 | Ponto de dor esperado |
|---|---|---|---|
| Usuários ativos | | | |
| [Entidade principal] / mês | | | |
| Pico simultâneo | | | |

### Disponibilidade
- Alvo de disponibilidade: [ex: 99,5% no horário comercial]
- Janela de manutenção aceitável: [ ]
- Perda de dado tolerável (RPO): [ex: 1 hora]
- Tempo de recuperação aceitável (RTO): [ex: 4 horas]

### Segurança e privacidade
- Dados sensíveis tratados: [ ] → ver `3-seguranca/privacidade-lgpd.md`
- Exigência de retenção / exclusão: [ ]
- Exigência de auditoria (quem fez o quê): [sim/não — quais entidades]

### Acessibilidade
- WCAG 2.1 nível AA nos fluxos principais
- Operável 100% por teclado
- Contraste mínimo 4.5:1

### Compatibilidade
- Navegadores: [ ]
- Menor largura suportada: 375px
- Idiomas: [ ]

---

## 6. Restrições

| Restrição | Detalhe | Impacto no design |
|---|---|---|
| Prazo | | |
| Orçamento de infra | | |
| Tecnologia obrigatória | | |
| Legal / contratual | | |
| Time / manutenção | | |

---

## 7. Premissas

> Coisas que estamos assumindo sem ter verificado. **Cada premissa é um risco.**

| # | Premissa | Se estiver errada | Como verificar | Verificada? |
|---|---|---|---|---|
| P1 | | | | ☐ |
| P2 | | | | ☐ |

---

## 8. Perguntas em aberto

| # | Pergunta | Bloqueia o quê | Quem responde | Prazo |
|---|---|---|---|---|
| Q1 | | | | |

> Pergunta em aberto que bloqueia uma fatia impede aquela fatia de entrar em execução
> (ver Definição de Preparado).
