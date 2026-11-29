# POP — Procedimento Operacional Padrão

> Descreve **como um procedimento funciona**, independente do código que o implementa.
> Um por processo relevante, salvo em `2-arquitetura/pop/`.
>
> **Regra de ouro: se a lógica muda, o POP é atualizado ANTES do código.**
>
> Use quando o processo é complexo, tem muitos casos de borda, ou envolve mais de um
> sistema. Um `insert` simples não precisa de POP; um fluxo de pagamento com estorno,
> retentativa e webhook precisa.

---

# POP: [Nome do Procedimento]

**Status:** rascunho | ativo | obsoleto
**Atualizado em:** [data]
**Implementado em:** `[caminho/do/arquivo]`
**Regras de negócio relacionadas:** RN-XX (ver `2-arquitetura/dominio.md`)

---

## Objetivo
[Uma frase: o que este procedimento garante que aconteça.]

## Gatilho
[O que dispara: ação do usuário, cron, webhook, evento de domínio.]

## Pré-condições
> O que precisa ser verdade antes de começar. Se não for, o procedimento não roda.
- [ ]

## Entradas
| Nome | Tipo | Origem | Validação | Confiável? |
|---|---|---|---|---|
| | | | | |

## Saídas
| Nome | Tipo | Destino | Quando |
|---|---|---|---|
| | | | |

## Passos
1.
2.
3.

> Marque explicitamente onde a transação começa e termina, e onde acontecem
> os efeitos colaterais externos.

## Pós-condições
> O que é verdade depois que rodou com sucesso. É isto que o teste verifica.
- [ ]

## Invariantes preservadas
| Invariante | Como este procedimento a preserva |
|---|---|
| | |

## Permissões
- Quem pode disparar: [ ]
- O que é verificado no servidor: [ ]

## Casos de borda
| Situação | Comportamento esperado |
|---|---|
| entrada vazia | |
| valor zero / negativo / máximo | |
| execução duplicada (dois cliques, retentativa do provedor) | |
| recurso já está no estado final | |
| serviço externo fora do ar | |
| serviço externo lento (acima do tempo limite) | |
| processo morre entre o passo N e N+1 | |

## Falhas e recuperação
| Falha | Detecção | Ação automática | Ação manual | Reversível? |
|---|---|---|---|---|
| | | | | |

## Idempotência
[Rodar duas vezes produz o mesmo resultado? Se não, o que protege — chave, restrição
única, verificação de estado?]

## Observabilidade
- Log de início e fim, com identificador de correlação
- O que registrar: [ ]
- O que **nunca** registrar: [ ]
- Métrica: [ ]
- Alerta quando: [ ]

## Testes que cobrem este POP
| Teste | O que prova |
|---|---|
| `[caminho]` | |

## Aprendizados operacionais
| Data | O que descobrimos operando isto |
|---|---|
| | |
