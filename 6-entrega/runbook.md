# runbook.md — Operação, Incidente e Post-mortem

> Escrito na Fase A, **antes** de precisar. Durante o incidente ninguém pensa bem
> nem escreve bem — sob pressão, a gente só executa o que já está escrito.
>
> Teste de qualidade deste documento: **alguém que não construiu o sistema consegue
> seguir isto às 2h da manhã?**

---

# PARTE 1 — OPERAÇÃO NORMAL

## Identidade do sistema

| | |
|---|---|
| Nome | |
| O que faz | |
| Usuários | |
| Horário crítico | |
| Dono técnico | |
| Onde roda | |
| Repositório | |

## Endereços

| Recurso | URL / local |
|---|---|
| Produção | |
| Painel do provedor de hospedagem | |
| Painel do banco | |
| Rastreamento de erro | |
| Logs | |
| Verificação de saúde | |
| Painel de métricas | |

## Procedimentos do dia a dia

### Rodar localmente
```
[comandos exatos, do zero]
```

### Aplicar uma migration
```
[comando]
```
⚠️ Backup antes. Ver `2-arquitetura/dados.md`.

### Fazer deploy
```
[comando ou processo]
```

### Reverter o último deploy
```
[passo a passo — ensaiado em: [data]]
```

### Restaurar backup
```
[passo a passo — testado de verdade em: [data]]
```
⚠️ Backup nunca restaurado tem chance real de não funcionar.

### Ligar/desligar uma bandeira de funcionalidade
```
[onde e como]
```

### Rotacionar uma chave vazada
```
[por serviço, o passo a passo — precisa levar menos de 5 minutos]
```

### Ver os logs de um usuário específico
```
[como filtrar por usuarioId ou requisicaoId]
```

## Rotinas agendadas

| Rotina | Quando | O que faz | Como saber se falhou | O que fazer se falhar |
|---|---|---|---|---|
| backup | | | | |
| retenção de dados | | | | |
| reconciliação | | | | |

---

# PARTE 2 — QUANDO QUEBRA

## Primeiros cinco minutos

```
1. ESTANCAR      reverter deploy ou desligar bandeira. Antes de entender.
2. CONFIRMAR     é real? afeta quantos? desde quando?
3. COMUNICAR     avise quem depende, antes de perguntarem
4. INVESTIGAR    agora sim, com o sangramento contido
5. REGISTRAR     anote o horário de cada ação enquanto acontece
```

> **Estancar antes de entender** é contraintuitivo e está certo. Investigar com o
> sistema fora do ar é a pior hora possível para aprender alguma coisa.

## Gravidade

| Nível | Definição | Resposta |
|---|---|---|
| **G1** | sistema fora, ou dado vazando, ou dinheiro errado | agora, largue tudo |
| **G2** | funcionalidade principal quebrada para muitos | em minutos |
| **G3** | funcionalidade secundária, ou poucos afetados | no mesmo dia |
| **G4** | incômodo, com contorno disponível | no próximo ciclo |

## Diagnóstico rápido

| Sintoma | Primeiro lugar a olhar |
|---|---|
| Tudo fora do ar | verificação de saúde · painel do provedor · status do banco |
| Erros em 5xx subindo | rastreador de erro, agrupado por causa |
| Lentidão geral | conexões do banco · consulta lenta · dependência externa |
| Uma funcionalidade quebrada | último deploy que a tocou · bandeira ligada recentemente |
| Login não funciona | provedor de auth · certificado · variável de ambiente |
| Dado errado aparecendo | **cache** · migration recente · condição de corrida |
| Alguém viu dado de outro | **G1** — desligue o acesso, revise RLS, meça o alcance |

## Cenários conhecidos

> Um bloco por incidente que já aconteceu. Este documento cresce a cada post-mortem.

### [Sintoma]
**Como reconhecer:** [ ]
**Causa provável:** [ ]
**Verificar:** `[comando ou consulta]`
**Resolver:** [ ]
**Prevenir:** [item no plano]

## O que NÃO fazer durante um incidente

- Não mude três coisas de uma vez. Você não vai saber o que funcionou.
- Não faça deploy de "correção rápida" sem revisão, a menos que seja o rollback.
- Não apague evidência — logs, dados, estado. Você vai precisar deles no post-mortem.
- Não fique em silêncio. Comunicação escassa gera pânico maior que a falha.
- Não culpe ninguém enquanto está apagando incêndio. Nem depois.

## Escalada

| Quando | Acionar |
|---|---|
| Não resolvido em [X] min | |
| Suspeita de vazamento de dado | dono técnico + responsável por privacidade |
| Dinheiro afetado | |

---

# PARTE 3 — POST-MORTEM

> **Sem culpado.** A pergunta não é *quem errou* — é *o que permitiu que o erro
> chegasse até aqui*. A resposta é sempre um buraco no processo, nunca uma falha
> de caráter.
>
> Post-mortem obrigatório em G1 e G2. Escrito em até 5 dias, enquanto a memória existe.

---

## Post-mortem — [título do incidente]

**Data:** [ ] · **Gravidade:** [ ] · **Duração:** [detecção → resolução]
**Autor:** [ ]

### Impacto
- Quem foi afetado e quantos:
- Por quanto tempo:
- O que deixou de funcionar:
- Dado perdido ou corrompido:
- Dinheiro envolvido:

### Linha do tempo
| Horário | O que aconteceu |
|---|---|
| | mudança que originou o problema |
| | primeiro efeito observável |
| | **detectado** — por quem? por alerta ou por usuário? |
| | primeira ação |
| | mitigado |
| | resolvido |

> **A métrica mais reveladora é a distância entre "primeiro efeito" e "detectado".**
> Se um usuário avisou antes do alerta, o problema real é de observabilidade.

### Causa raiz
> Vá além do sintoma. Pergunte "por quê" cinco vezes.

```
O site caiu
  ↳ por quê? o banco recusou conexões
    ↳ por quê? o limite de conexões estourou
      ↳ por quê? uma rotina abria conexão em laço
        ↳ por quê? não havia limite nem revisão dessa rotina
          ↳ por quê? rotinas agendadas não passavam por revisão de código
                      ← a causa real está aqui
```

### Por que não pegamos antes
- [ ] Faltou teste? Qual teria pego?
- [ ] Faltou alerta? Qual teria disparado?
- [ ] Faltou revisão? O que passou despercebido?
- [ ] Faltou portão no CI?
- [ ] O runbook estava errado ou incompleto?

### O que funcionou
> Registre também. Reforçar o que deu certo é metade do aprendizado.

### Ações corretivas
| # | Ação | Tipo | Dono | Prazo | Feito |
|---|---|---|---|---|---|
| 1 | | prevenir | | | ☐ |
| 2 | | detectar mais cedo | | | ☐ |
| 3 | | responder mais rápido | | | ☐ |

> **Post-mortem sem ação com dono e prazo é redação.**
> Toda ação vira item em `4-construcao/plano-execucao.md`.

### Atualizações neste runbook
- [ ] Novo cenário conhecido adicionado
- [ ] Procedimento corrigido
- [ ] Novo alerta configurado
- [ ] Aprendizado em `7-memoria/findings.md`
