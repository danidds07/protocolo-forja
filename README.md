# Protocolo F.O.R.J.A. v2.0
**Fundação → Ossatura → Realização → Julgamento → Ativação**

Montei este protocolo depois de ver agentes de IA saindo codando antes de entender o problema e chamando de pronto o que ainda não tinha sido testado. São 35 documentos em cinco fases; cada fase termina num portão objetivo, e o agente só avança quando passa por ele.

Tem design doc com alternativas, requisitos com número, modelo de ameaças STRIDE, SLOs, ADRs e checklists de segurança e LGPD. É o método que sigo hoje para planejar projetos com Claude Code e Codex.

---

## O que mudou da v1 para a v2

| v1 | v2 |
|---|---|
| Constituição + plano | **Design Doc obrigatório**: alternativas, trade-offs, modos de falha |
| "Deve ser rápido" | **NFRs quantificados**: número e condição de medição |
| Entidades e campos | **Invariantes e máquinas de estado explícitas** |
| Checklist de segurança | **Modelo de ameaças STRIDE** feito na Fase F, antes do código |
| Deploy no fim | **Esqueleto ambulante em produção na Fase O**, com CI desde o commit 1 |
| (não tinha) | **Definição de Preparado** além da Definição de Pronto |
| (não tinha) | **SLO, orçamento de erro e tabela de modos de falha** por dependência |
| (não tinha) | **Migrations em expansão/contração** e tratamento de concorrência |
| (não tinha) | **Runbook, resposta a incidente e post-mortem sem culpado** |
| (não tinha) | **Privacidade e LGPD** com inventário e direitos do titular |
| (não tinha) | **ADRs**: o histórico do raciocínio, para o projeto não andar em círculos |
| (não tinha) | **Pré-mortem**: escrever o fracasso antes de começar |

---

## Como usar

### 1. Comece um projeto
Copie a pasta inteira para a raiz do projeto novo.

### 2. A primeira mensagem para o agente

> Leia `PROTOCOLO.md` e siga o F.O.R.J.A. do início.
> Quero construir: **[uma frase]**.
> Comece pela Fase F e conduza a entrevista de descoberta.

### 3. Ao retomar numa nova sessão

> Leia `PROTOCOLO.md`, `7-memoria/gemini.md`, `4-construcao/plano-execucao.md`
> e `7-memoria/progress.md`. Diga em que fase estamos e qual é o próximo passo.

### 4. Para uma landing page

> Leia `PROTOCOLO.md` e `stacks/landing-page.md`. Me faça as 4 perguntas e construa.

### 5. Para revisar algo que já existe

> Leia `PROTOCOLO.md` e rode `3-seguranca/checklist.md` e `4-construcao/code-review.md`
> contra este código. Demonstre cada item, não presuma.

---

## Mapa dos arquivos

```
PROTOCOLO.md                     o cérebro: fases, portões, invariantes

0-fundamentos/
  principios.md                  como decidir quando o protocolo não cobre
  anti-padroes.md                o que denuncia falta de senioridade

1-descoberta/
  entrevista.md                  as 8 perguntas + as que ninguém faz e sempre importam
  requisitos.md                  histórias, critérios de aceite, NFRs com número
  pre-mortem.md                  escreva o fracasso antes de começar

2-arquitetura/
  design-doc.md                  ★ o artefato central: nada de código antes dele
  adr.md                         modelo de registro de decisão cara de reverter
  adr/                           os ADRs do projeto, numerados (0001-…, 0002-…)
  pop/                           os POPs do projeto
  dominio.md                     linguagem, invariantes, máquinas de estado
  api.md                         contrato-primeiro, erros, idempotência, paginação
  dados.md                       schema, migrations expand/contract, concorrência
  pop.md                         procedimento operacional padrão

3-seguranca/
  threat-model.md                STRIDE por fronteira de confiança: feito na Fase F
  checklist.md                   auditoria adversarial + os 12 ataques
  privacidade-lgpd.md            inventário, minimização, direitos do titular

4-construcao/
  plano-execucao.md              fatias verticais ordenadas por risco
  padroes-codigo.md              regra de dependência, nomes, erros, tipos
  testes.md                      estratégia por camada, Teste de Negação
  code-review.md                 as 7 perguntas adversariais

5-confiabilidade/
  slo-e-falhas.md                SLO, orçamento de erro, modos de falha, alertas
  observabilidade.md             log estruturado, métricas RED, correlação
  performance.md                 orçamentos, conta de guardanapo, as 6 causas reais

6-entrega/
  pipeline.md                    CI, bandeiras, canário, reversão
  pre-deploy.md                  antes de toda ida a produção
  runbook.md                     operação, incidente, post-mortem

7-memoria/
  gemini.md                      ★ a lei do projeto
  progress.md                    o diário de bordo
  findings.md                    aprendizados que custaram tempo

8-design/
  ui.md                          o que separa profissional de genérico
  acessibilidade.md              WCAG 2.1 AA

stacks/
  nextjs-supabase.md             stack padrão, com as 5 armadilhas de RLS
  landing-page.md                presets estéticos e seções cinematográficas
```

---

## As sete ideias que fazem isso funcionar

**1. O documento é o lugar barato de estar errado.**
Mudar de ideia no Design Doc custa dez minutos. Depois que existe dado em produção,
custa semanas.

**2. Requisito sem número é desejo.**
"Rápido" não é verificável. "p95 < 400ms com 50 mil registros" é.

**3. Duas alternativas, no mínimo.**
Se você só considerou uma, você não escolheu: aceitou. E não sabe o que abriu mão.

**4. Produção na semana 1, vazia.**
O esqueleto ambulante transforma o deploy de evento assustador em rotina chata.

**5. Segurança na Fase F, não na Fase J.**
Modelo de ameaças antes do código é barato. Depois é retrabalho. Em produção é incidente.

**6. Falha é requisito, não exceção.**
A rede cai, a API fica lenta, o usuário clica duas vezes. Cada modo de falha tem
comportamento implementado, não esperança.

**7. Portões, não boa vontade.**
Cada fase termina em uma checagem objetiva. "Pronto, só falta" não existe.

---

## Nota sobre os documentos vivos

`gemini.md` é a lei. `design-doc.md` é o plano. Os ADRs são o cartório.
`progress.md` e `findings.md` são a memória.

Não é burocracia: é o que permite retomar o projeto sem recomeçar, e o que impede
alguém (provavelmente você, daqui a seis meses) de desfazer uma decisão e
reencontrar o problema que ela resolvia.

---

## Licença e autor

Feito por [Daniel Augusto Silva](https://github.com/danidds07). Uso livre sob a [licença MIT](LICENSE).
