# plano-execucao.md — [NOME DO PROJETO]

> Fatias verticais ordenadas por **risco decrescente**.
> Se algo vai furar o projeto, que fure na semana 1.

**Fase atual:** [F / O / R / J / A]
**Fatia em execução:** [ ]
**Última atualização:** [data]

---

## Como fatiar

**Fatia vertical** atravessa banco → lógica → API → interface e é **usável sozinha**.

| Boa fatia | Fatia ruim |
|---|---|
| "cliente cria pedido e vê na lista dele" | "criar todas as tabelas" |
| "admin marca pedido como enviado" | "fazer os componentes de formulário" |
| "usuário recupera a senha" | "configurar o backend" |

**Ordenação:** risco primeiro, não facilidade. A fatia que você tem menos certeza de
como fazer é a primeira. Confiança falsa é o que faz projeto atrasar no fim.

**Tamanho:** se não cabe em uma sessão de trabalho para ser terminada **e revisada**,
divida. Fatia gigante esconde problema.

---

## Fase F — Fundação

- [ ] Entrevista de descoberta conduzida (`1-descoberta/entrevista.md`)
- [ ] Requisitos com critérios de aceite (`1-descoberta/requisitos.md`)
- [ ] NFRs quantificados — número, não adjetivo
- [ ] Modelo de domínio: entidades, invariantes, máquinas de estado
- [ ] Matriz de permissões preenchida no `7-memoria/gemini.md`
- [ ] Modelo de ameaças (`3-seguranca/threat-model.md`)
- [ ] Conta de guardanapo de capacidade
- [ ] Pré-mortem feito, mitigações neste plano
- [ ] Design Doc escrito, com alternativas e trade-offs
- [ ] ADRs das decisões caras de reverter
- [ ] **Design Doc aprovado** ← 🚦 portão

### Spikes desta fase
| # | Pergunta a responder | Prazo | Resultado | Vira o quê |
|---|---|---|---|---|
| SP1 | | [tempo fixo] | | anotação em `7-memoria/findings.md` |

> Spike é código descartável **por contrato**. Responde a pergunta, vira anotação,
> e é jogado fora. Spike que vira produção é origem de dívida técnica.

---

## Fase O — Ossatura (esqueleto ambulante)

> Meta: a menor fatia que atravessa toda a arquitetura e **já está em produção**.
> Nenhuma funcionalidade. Só o caminho completo, vivo.

- [ ] O.1 Scaffold + TypeScript `strict` + lint/format falhando em erro
- [ ] O.2 **CI desde o primeiro commit** — todo push roda tipo, lint e teste
- [ ] O.3 Handshake de cada integração — credencial testada, resposta conferida com a doc
- [ ] O.4 Schema base em migration versionada
- [ ] O.5 **RLS ativo + políticas**, na mesma migration que cria cada tabela
- [ ] O.6 Autenticação completa: entrar, sair, sessão, recuperar senha, proteger rota
- [ ] O.7 **Teste de Negação** — usuário A não acessa dado de B
- [ ] O.8 Observabilidade mínima: erro rastreado, log estruturado, verificação de saúde
- [ ] O.9 **Deploy em produção, com o app vazio** — e rollback ensaiado
- [ ] O.10 Casca da interface: layout, navegação, tema, os quatro estados base

🚦 **Portão O:** esqueleto vivo em produção · Teste de Negação verde · erro provocado
apareceu no rastreador · rollback ensaiado

---

## Fase R — Realização

### Fatia 1 — [nome] · risco: **ALTO**

> Como [ator], eu [ação], para [resultado].
> **Por que é a primeira:** [qual incerteza ela mata]

**Definição de Preparado**
- [ ] Critérios de aceite escritos (`1-descoberta/requisitos.md` H-XX)
- [ ] Regra de permissão explícita
- [ ] Dependências resolvidas
- [ ] Incertezas técnicas resolvidas por spike ou aceitas como risco
- [ ] Cabe em uma sessão

**Execução**
- [ ] Migration + RLS + índices
- [ ] Teste do caminho negado (escrito **antes** de fazer funcionar)
- [ ] Consulta e regra de negócio
- [ ] Validação de entrada por schema
- [ ] API / server action, com tempo limite e tratamento de falha
- [ ] Interface com os quatro estados
- [ ] Testes dos critérios de aceite e dos casos de borda
- [ ] Concorrência tratada (dois cliques, duas abas, dois usuários)
- [ ] Auto-revisão com `4-construcao/code-review.md`

**Definição de Pronto** — ver `PROTOCOLO.md` seção 5
**Riscos desta fatia:** [ ]
**Descobertas:** [→ `7-memoria/findings.md`]

---

### Fatia 2 — [nome] · risco: médio
...

### Fatia 3 — [nome] · risco: baixo
...

---

## Fase J — Julgamento

- [ ] `3-seguranca/checklist.md` percorrido e **demonstrado**, não presumido
- [ ] Os doze ataques executados, todos sem sucesso — registrado em `7-memoria/progress.md`
- [ ] Testes de invariantes de domínio
- [ ] Testes de casos de borda (vazio, zero, gigante, duplicado, concorrente)
- [ ] Modos de falha implementados (`5-confiabilidade/slo-e-falhas.md`)
- [ ] Volume de 1 ano populado e fluxos medidos
- [ ] NFRs medidos e dentro do alvo, com número
- [ ] Revisão adversarial do diff completo
- [ ] Zero erro de tipo, zero aviso de lint, testes verdes

🚦 **Portão J**

---

## Fase A — Ativação

- [ ] `8-design/ui.md` aplicado
- [ ] `8-design/acessibilidade.md` verificado
- [ ] Orçamentos de performance conferidos
- [ ] `6-entrega/pre-deploy.md` percorrido
- [ ] Lançamento progressivo (bandeira / fatia de tráfego)
- [ ] SLOs ativos e medidos
- [ ] Alertas configurados **e um disparado de propósito**
- [ ] `6-entrega/runbook.md` escrito
- [ ] Rotina de retenção de dados agendada
- [ ] 24h de observação sem novidade

🚦 **Portão A**

---

## Estacionamento

> Ideias boas que não são desta versão. Registrar aqui protege o escopo sem perder a ideia.

| Ideia | De onde veio | Quando reconsiderar |
|---|---|---|
| | | |

---

## Dívida técnica assumida

> O que fizemos sabendo que não é o certo, e por quê. Dívida registrada é decisão;
> dívida não registrada é bagunça.

| # | Dívida | Por que aceitamos | Custo de conviver | Quando pagar |
|---|---|---|---|---|
| D1 | | | | |
