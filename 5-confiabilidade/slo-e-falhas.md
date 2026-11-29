# SLO e Modos de Falha

> "O sistema tem que ser confiável" não é meta — é desejo.
> Meta é: **quanto** de falha é aceitável, medida **como**, e o que fazemos quando
> estourar. Este arquivo transforma desejo em número.

---

## 1. SLI, SLO e orçamento de erro

- **SLI** — o que medimos. *Ex: % de requisições que respondem em menos de 400ms.*
- **SLO** — o alvo. *Ex: 99% das requisições em menos de 400ms, medido em 30 dias.*
- **Orçamento de erro** — o quanto podemos falhar sem quebrar a promessa.

| SLO | Indisponibilidade permitida em 30 dias |
|---|---|
| 99% | ~7 horas |
| 99,5% | ~3,6 horas |
| 99,9% | ~43 minutos |
| 99,99% | ~4 minutos |

> **Não escolha 99,99% por ambição.** Cada nove custa muito mais que o anterior,
> e a maioria dos produtos não precisa. Escolha o número que a operação real consegue
> sustentar, e seja honesto sobre ele.
>
> **Para que serve o orçamento de erro:** enquanto sobra orçamento, pode-se arriscar
> e lançar rápido. Quando o orçamento acaba, a prioridade vira estabilidade até
> ele se recompor. É o que evita a discussão eterna entre "quero lançar" e "quero segurar".

---

## 2. SLOs deste projeto

| # | Indicador | Como é medido | Alvo | Janela | Situação |
|---|---|---|---|---|---|
| S1 | Disponibilidade do fluxo principal | % de requisições sem 5xx | 99,5% | 30 dias | |
| S2 | Latência da ação principal | p95 | < 400ms | 30 dias | |
| S3 | Sucesso do [processo crítico] | % concluídos sem erro | 99,9% | 30 dias | |
| S4 | Latência de carregamento inicial | LCP p75 | < 2,5s | 28 dias | |

**Fora do SLO** (deliberadamente): [relatórios pesados, rotinas noturnas, tela de admin]

---

## 3. Modos de falha por dependência

> Para **cada** coisa fora do seu processo. Preencha antes de integrar, não depois.

### [Nome da dependência — banco, API de pagamento, e-mail, IA…]

| Pergunta | Resposta |
|---|---|
| O que quebra se ela sumir? | |
| É crítica ou pode degradar? | crítica / degradável |
| Tempo limite | [número em ms] |
| Retentativa? | quantas · espera crescente · com variação aleatória? |
| É seguro repetir? | sim / não — se não, o que protege |
| Fallback | cache · valor padrão · fila para depois · falhar limpo |
| O que o usuário vê | [mensagem exata] |
| O estado fica consistente? | |
| Como detectamos que caiu | |

**Repita este bloco para cada dependência.**

---

## 4. Tempos limite — nunca deixe o padrão

> Chamada sem tempo limite é a causa mais comum de "o site inteiro travou".
> Uma dependência lenta segura suas conexões até o seu app parar.

| Chamada | Tempo limite | Motivo |
|---|---|---|
| Consulta simples ao banco | 2s | acima disso é bug de consulta |
| Consulta de relatório | 15s | e roda fora do caminho do usuário |
| API de pagamento | 10s | o provedor demora mesmo |
| API de e-mail | 5s | assíncrono; falha não bloqueia |
| API de IA | 30s | + resposta em fluxo, se possível |
| Requisição total (borda) | 30s | limite acima do qual desistimos |

**Regra do orçamento:** a soma dos tempos limite internos precisa caber no tempo limite
externo. Se a borda desiste em 30s, não adianta a chamada interna esperar 45s.

---

## 5. Retentativa — com cuidado

**Só repita** erro transitório: rede, tempo esgotado, 429, 5xx.
**Nunca repita** 4xx que não seja 429 — a requisição está errada, repetir não conserta.

**Regras:**
- Espera exponencial com variação aleatória. Sem a variação, todos os clientes voltam
  ao mesmo tempo e derrubam o serviço que estava se recuperando.
- Máximo de 3 tentativas na maioria dos casos.
- **Só repita operação idempotente.** Repetir uma cobrança não idempotente cobra duas vezes.
- Depois de N falhas seguidas, **pare de tentar** por um período (disjuntor).
  Insistir contra um serviço caído só piora a recuperação dele e a sua.

---

## 6. Degradação graciosa

> A pergunta: **o que ainda funciona quando [X] cai?**

| Se cair | O app fica | O usuário vê | Implementado? |
|---|---|---|---|
| Serviço de e-mail | funcionando; e-mails vão para fila | "confirmação em instantes" | ☐ |
| Serviço de IA | funcionando sem a sugestão | seção some, sem erro na cara | ☐ |
| Serviço de busca | funcionando com busca simples no banco | busca menos precisa | ☐ |
| CDN de imagem | funcionando | espaço reservado, sem quebrar layout | ☐ |
| Banco | **não funciona** | página de manutenção honesta | ☐ |

Sistema bem projetado não tem só dois estados (funciona / não funciona).
Tem uma escada de degradação.

---

## 7. Consistência sob falha

Para cada operação que toca mais de um lugar:

| Operação | O que acontece se falhar no meio | Fica consistente? | Como reconciliamos |
|---|---|---|---|
| criar pedido + reservar estoque | | | mesma transação |
| pagar + notificar + emitir nota | | | fila com retentativa + verificação periódica |

**Padrões úteis:**
- **Transação** quando tudo está no mesmo banco. Simples e confiável — prefira.
- **Caixa de saída**: grave a intenção do efeito na mesma transação e processe depois.
  Resolve o problema clássico do e-mail enviado com a transação revertida.
- **Reconciliação periódica**: uma rotina que compara o nosso estado com o do provedor
  e corrige divergência. Para dinheiro, isso não é luxo — é obrigatório.

---

## 8. Alertas

> **Alerte em sintoma que o usuário sente, não em causa interna.**
> "CPU em 90%" pode ser normal. "Taxa de erro em 5%" nunca é.

| Alerta | Condição | Gravidade | Quem recebe | O que fazer | Runbook |
|---|---|---|---|---|---|
| Taxa de erro alta | 5xx > 2% por 5 min | urgente | | | `runbook.md#erro-alto` |
| Latência degradada | p95 > 2× o alvo por 10 min | atenção | | | |
| Fluxo crítico falhando | qualquer falha em [processo] | urgente | | | |
| Orçamento de erro consumido | 75% do mês | atenção | | congelar risco | |
| Certificado vencendo | 14 dias | atenção | | | |
| Fila crescendo | > N itens por 15 min | atenção | | | |

**Regra do alerta:** todo alerta precisa ser **acionável**. Se ninguém faz nada quando
ele dispara, ele não é alerta — é ruído, e ruído treina a equipe a ignorar alerta de verdade.

**Teste seus alertas.** Dispare um de propósito na Fase A. Alerta não testado tem
chance real de nunca chegar.

---

## 9. Checklist

- [ ] Todo SLO tem número, janela e forma de medir
- [ ] Toda dependência externa tem tempo limite explícito
- [ ] Toda retentativa é sobre operação idempotente
- [ ] Toda retentativa tem espera crescente com variação aleatória
- [ ] Existe comportamento definido para cada dependência caída
- [ ] Efeito colateral externo acontece depois do commit
- [ ] Operação de dinheiro tem reconciliação
- [ ] Todo alerta é acionável e tem runbook
- [ ] Pelo menos um alerta foi disparado de propósito e chegou
