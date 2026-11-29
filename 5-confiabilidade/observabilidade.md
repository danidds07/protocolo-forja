# Observabilidade

> Um sistema observável responde perguntas que você não previu ao construí-lo.
> A pergunta de teste: *"o usuário X reclamou que a ação Y falhou às 14h32.
> Consigo descobrir o que aconteceu sem abrir o código?"*
>
> Se a resposta for não, o sistema é uma caixa preta — e caixa preta em produção
> é ansiedade permanente.

---

## 1. Os três pilares, na ordem de implantação

| Pilar | Responde | Quando implantar |
|---|---|---|
| **Rastreamento de erro** | o que quebrou e onde | Fase O — primeiro de todos |
| **Log estruturado** | o que aconteceu, nesta requisição | Fase O |
| **Métrica** | quanto, com que frequência, tendência | Fase A |
| **Rastro distribuído** | onde o tempo foi gasto | quando houver mais de um serviço |

Comece pelos dois primeiros. Métrica sem erro rastreado é vaidade.

---

## 2. Log estruturado

**Estruturado significa JSON, não frase.** Frase não se filtra, não se agrega, não se
correlaciona.

```
❌ console.log("pedido criado para o cliente " + email)
✅ log.info("pedido.criado", {
     requisicaoId, usuarioId, pedidoId, totalCentavos, duracaoMs
   })
```

### Campos obrigatórios em toda linha
| Campo | Para quê |
|---|---|
| `requisicaoId` | correlacionar tudo que aconteceu numa requisição |
| `usuarioId` | reconstituir a experiência de uma pessoa |
| `evento` | nome estável e filtrável (`pedido.criado`) |
| `nivel` | debug / info / warn / error |
| `horario` | ISO 8601 em UTC |
| `duracaoMs` | em operações |

### Níveis — use com disciplina
- **error** — precisa de ação humana. Se você registra `error` para coisa normal,
  seu painel vira ruído.
- **warn** — anômalo mas tratado. Retentativa que funcionou, fallback acionado.
- **info** — eventos de negócio: criou, pagou, cancelou, entrou.
- **debug** — desligado em produção.

### O que registrar
- Toda operação de escrita: quem, o quê, resultado, duração.
- Toda chamada externa: qual, duração, resultado, tentativa número.
- Toda negação de autorização — **vale ouro** em investigação de segurança.
- Todo fallback ou degradação acionada.
- Toda transição de estado de entidade importante.

### O que NUNCA registrar
Senha · token · chave · número de cartão · CPF · dado de saúde · corpo inteiro de
requisição autenticada · conteúdo pessoal do usuário.

> Log vaza por caminhos que você não controla: painel do provedor, ferramenta de
> terceiro, exportação, print de tela. Trate o log como semipúblico.

---

## 3. Rastreamento de erro

- [ ] Ativo desde a Fase O — antes de existir funcionalidade
- [ ] Erro agrupado por causa, não por ocorrência
- [ ] Cada erro carrega: usuário, requisição, versão do código, passos anteriores
- [ ] Erro esperado (validação, 404) **não** vira alerta — só erro inesperado
- [ ] **Já provocamos um erro de propósito e ele apareceu.** Ferramenta configurada e
      nunca verificada é ferramenta que não existe.

---

## 4. Métricas que importam

**Para requisições — o padrão RED:**
| Métrica | O que é | Por que importa |
|---|---|---|
| **R**ate | requisições por segundo | detecta pico e queda de tráfego |
| **E**rrors | % que falha | o sintoma que o usuário sente |
| **D**uration | p50, p95, p99 | média engana; a cauda é onde dói |

> **Sempre percentil, nunca média.** Média de 200ms pode esconder 5% de usuários
> esperando 8 segundos. O p99 é a experiência do usuário mais insatisfeito —
> e ele é quem reclama.

**Para recursos — o padrão USE:** utilização, saturação, erros.
(conexões do banco em uso, tamanho da fila, memória)

**Métricas de negócio** — as que dizem se o produto funciona, não só o servidor:
| Métrica | Por quê |
|---|---|
| [cadastros / dia] | o funil está vivo? |
| [ação principal / dia] | o valor está sendo entregue? |
| [taxa de conclusão do fluxo] | onde as pessoas desistem |
| [falhas de pagamento] | dinheiro que não entrou |

Uma queda em métrica de negócio detecta problemas que nenhuma métrica técnica pega —
como uma funcionalidade quebrada que não gera erro.

---

## 5. Identificador de correlação

Gere um `requisicaoId` na entrada, propague por tudo, devolva no cabeçalho da resposta
e mostre na mensagem de erro do usuário.

**Por que muda tudo:** o usuário manda um print com "erro req_a1b2c3", você filtra por
esse id e vê a requisição inteira — a validação, a consulta, a chamada externa, o erro.
Sem isso, você procura por horário e torce.

---

## 6. Verificação de saúde

```
GET /api/saude
{ "estado": "ok", "versao": "a1b2c3", "banco": "ok", "horario": "..." }
```
- Verifica dependências críticas de verdade (uma consulta trivial ao banco).
- Responde rápido — é chamada com frequência.
- Não expõe detalhe interno para quem não está autenticado.

---

## 7. Painel mínimo

Uma tela que responde, em dez segundos: **está tudo bem agora?**

1. Taxa de erro nas últimas 24h
2. Latência p95 e p99 do fluxo principal
3. Requisições por minuto
4. Erros mais frequentes, agrupados
5. As duas ou três métricas de negócio principais
6. Estado das dependências externas

---

## 8. Checklist

- [ ] Rastreamento de erro ativo e **verificado com erro provocado**
- [ ] Log estruturado em JSON, com `requisicaoId` em toda linha
- [ ] Nenhum dado sensível no log — verificado lendo o log de verdade
- [ ] Toda escrita e toda chamada externa registram duração e resultado
- [ ] Negação de autorização é registrada
- [ ] Latência medida em percentil, não em média
- [ ] Métricas de negócio existem, não só técnicas
- [ ] `requisicaoId` devolvido ao usuário na mensagem de erro
- [ ] Verificação de saúde respondendo
- [ ] Painel mínimo existe e alguém olha
