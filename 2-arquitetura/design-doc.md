# Design Doc — [NOME DO PROJETO / FUNCIONALIDADE]

> **O artefato central do protocolo.** É onde o projeto é pensado enquanto ainda é
> barato mudar de ideia. Nenhuma linha de aplicação é escrita antes deste documento
> estar preenchido e aprovado.
>
> **Como escrever:** cada seção responde uma pergunta que, se ficar sem resposta,
> vira retrabalho. Se uma seção não se aplica, escreva "não se aplica" e o motivo —
> nunca apague a seção.
>
> **Tamanho:** proporcional ao custo de estar errado. Uma funcionalidade pequena cabe
> em uma página. Um sistema novo, em cinco. Vinte páginas significa que ninguém vai ler.

**Autor:** [ ] · **Data:** [ ] · **Status:** rascunho | em revisão | aprovado | substituído
**Revisado por:** [ ] em [data]

---

## 1. Resumo em três frases

> Se você não consegue explicar em três frases, você ainda não entendeu o problema.

[O quê, para quem, e por quê — em três frases. Escreva esta seção por último.]

---

## 2. Problema

### O que está errado hoje
[Descreva a dor concreta. Com exemplo real, não em abstrato.]

### Quem sente
[Qual ator, com que frequência, e quanto custa a ele.]

### Por que agora
[O que mudou. Se nada mudou, talvez não seja hora.]

### Evidência
[O que sustenta que esse problema existe: relato, número, observação.
Se a evidência for "achei que seria legal", diga isso — é honesto e muda a decisão.]

---

## 3. Objetivos e não objetivos

### Objetivos
> Cada um verificável. "Melhorar a experiência" não é objetivo.

1. [ ]
2. [ ]
3. [ ]

### Não objetivos
> A seção mais importante do documento. É o que impede o escopo de derreter.

1. [ ] — *por quê:* [ ]
2. [ ] — *por quê:* [ ]

### Critérios de sucesso
| Métrica | Hoje | Alvo | Como medir |
|---|---|---|---|
| | | | |

---

## 4. Contexto e restrições

**O que já existe** que este trabalho toca ou depende:
[sistemas, tabelas, integrações, processos manuais]

**Restrições inegociáveis:**
| Restrição | Origem | Impacto no design |
|---|---|---|
| | | |

**Premissas não verificadas:** [copiar de `1-descoberta/requisitos.md` — cada uma é um risco]

---

## 5. Alternativas consideradas

> **Regra do protocolo:** no mínimo duas alternativas reais, com o motivo do descarte.
> Uma única alternativa significa que você não procurou — você aceitou a primeira ideia.

### Alternativa A — [nome]
**Como funcionaria:** [2-3 frases]
**A favor:** [ ]
**Contra:** [ ]
**Custo de reverter depois:** baixo | médio | alto

### Alternativa B — [nome]
**Como funcionaria:** [ ]
**A favor:** [ ]
**Contra:** [ ]
**Custo de reverter depois:** [ ]

### Alternativa C — não fazer nada
> Sempre avalie esta. Às vezes ela ganha.

**O que acontece se não fizermos:** [ ]
**Por que não é suficiente:** [ ]

### Escolha: **[A / B / C]**
**Por quê:** [o argumento decisivo, não uma lista de vantagens]
**O que aceitamos perder:** [todo trade-off tem custo. Nomeie o custo.]
**Quando reconsiderar:** [condição concreta que invalidaria essa escolha]

---

## 6. Solução proposta

### Visão geral
[Como funciona, em prosa, antes de qualquer diagrama. Se não dá para explicar em
palavras, o desenho não vai salvar.]

### Fluxo principal
```
1. [ator] faz [ação] em [lugar]
2. [sistema] valida [o quê] e rejeita se [condição]
3. [sistema] grava [o quê] em [onde], dentro de [transação?]
4. [sistema] dispara [efeito colateral] — síncrono ou assíncrono?
5. [ator] vê [resultado]

Falha no passo 3 → [o que acontece com os passos 1-2 e 4]
Falha no passo 4 → [o dado do passo 3 fica órfão? há retentativa? o usuário sabe?]
```

### Componentes e responsabilidades
| Componente | Responsabilidade | Não é responsável por |
|---|---|---|
| | | |

> A coluna da direita evita o componente que "faz um pouco de tudo".

### Fronteiras de módulo e regra de dependência
```
[interface]  →  [aplicação/casos de uso]  →  [domínio]
                          ↓
                   [infraestrutura: banco, APIs externas]

Regra: as setas nunca se invertem.
O domínio não conhece o banco. A interface não fala direto com a infraestrutura.
```
[Ajuste ao projeto, mas escreva a regra explicitamente. Ver `4-construcao/padroes-codigo.md`.]

### Mudanças de dados
[Resumo. O detalhe vai em `2-arquitetura/dados.md`.]
- Tabelas novas: [ ]
- Tabelas alteradas: [ ] — a alteração é compatível com a versão anterior do app?
- Migração de dados existentes: [ ]
- Índices necessários: [ ]

### Contratos de API
[Resumo. O detalhe vai em `2-arquitetura/api.md`.]

### Impacto nas permissões
[Quais políticas de RLS mudam ou nascem. Referência à matriz do `7-memoria/gemini.md`.]

---

## 7. Modos de falha

> A seção que separa um plano de um plano de engenharia.
> Para cada dependência e cada passo do fluxo: **o que acontece quando falhar?**

| O que falha | Como detectamos | O que o usuário vê | O que o sistema faz | Estado fica consistente? |
|---|---|---|---|---|
| Banco indisponível | | | | |
| [API externa] fora do ar | | | | |
| [API externa] lenta (> Xs) | | | | |
| [API externa] responde errado | | | | |
| Requisição duplicada | | | | |
| Dois usuários simultâneos | | | | |
| Processo morre no meio da operação | | | | |
| Migration falha na metade | | | | |

**Tempos limite definidos:** [toda chamada externa precisa de um número aqui]
**Retentativa:** [onde há, quantas vezes, com que espera, e por que é seguro repetir]
**Idempotência:** [como garantimos que repetir não duplica]

---

## 8. Segurança

- **Dados sensíveis envolvidos:** [ ] → classificação em `3-seguranca/privacidade-lgpd.md`
- **Novas fronteiras de confiança:** [ ] → `3-seguranca/threat-model.md`
- **Novo caminho de acesso a dado existente:** [ ] — quem passa a enxergar o quê
- **Superfície pública nova:** [rota, webhook, upload, link compartilhável]
- **O que um atacante ganharia** se quebrasse isto: [ ]

---

## 9. Desempenho e capacidade

**Orçamento desta funcionalidade:**
| O quê | Alvo | Como será medido |
|---|---|---|
| | | |

**Conta de guardanapo:**
```
[N] usuários × [M] ações/dia = [X] operações/dia
Pico estimado: [X] × [fator] / [janela] = [Y] req/s
Cada operação: [n] consultas × [t]ms = [T]ms
Crescimento da tabela: [linhas]/mês → em 12 meses: [total]
```

**Onde vai doer primeiro quando crescer:** [ ]
**A que volume:** [ ]

---

## 10. Observabilidade

- **Como saberemos que está funcionando:** [métrica ou log]
- **Como saberemos que quebrou, antes do usuário avisar:** [alerta]
- **O que registrar em log:** [eventos-chave, com identificador de correlação]
- **O que nunca pode entrar no log:** [dado sensível específico]

---

## 11. Plano de entrega

### Fatias, em ordem de risco decrescente
| # | Fatia | Entrega o quê | Risco | Depende de |
|---|---|---|---|---|
| 1 | | | alto | — |
| 2 | | | | |

### Spikes necessários antes de começar
| Pergunta a responder | Prazo | Como saberemos a resposta |
|---|---|---|

### Lançamento
- **Estratégia:** bandeira de funcionalidade | fatia de tráfego | direto (justifique)
- **Como reverter:** [passo a passo, ensaiado]
- **Ponto sem volta:** [a partir de que momento não dá mais para reverter, e por quê]
- **Migração de dados existentes:** [plano + como validar que deu certo]

---

## 12. Riscos abertos

| Risco | Probabilidade | Impacto | Mitigação | Dono |
|---|---|---|---|---|
| | | | | |

---

## 13. Perguntas em aberto

| # | Pergunta | Bloqueia | Quem responde |
|---|---|---|---|
| | | | |

> **Regra:** pergunta aberta que bloqueia a Fatia 1 impede a aprovação do documento.

---

## 14. Decisões que viram ADR

> Toda escolha cara de reverter listada aqui precisa do próprio ADR antes de ser implementada.

- [ ] [decisão] → `adr/000X-[nome].md`

---

## Registro de revisões

| Data | O que mudou | Por quê |
|---|---|---|
| | | |
