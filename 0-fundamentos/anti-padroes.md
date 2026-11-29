# Anti-padrões — o que denuncia falta de senioridade

> Use como revisão rápida antes de fechar qualquer coisa.
> Cada item vem com o sinal, o custo real e a correção.

---

## Planejamento

**Começar pelo código.**
Sinal: existe arquivo em `app/` e não existe Design Doc.
Custo: a primeira decisão de schema errada custa dias depois que há dado em produção.
Correção: Regra Zero do protocolo. O documento é o lugar barato de estar errado.

**Escopo elástico.**
Sinal: a Estrela Guia tem "e" no meio; a lista de fora-de-escopo está vazia.
Custo: nada fica pronto porque tudo está pela metade.
Correção: escreva o que **não** será feito com a mesma seriedade do que será.

**Requisito com adjetivo.**
Sinal: "tem que ser rápido", "tem que ser seguro", "tem que escalar".
Custo: ninguém sabe se entregou; discussão sem fim na hora da aceitação.
Correção: número e condição. "p95 < 400ms com 50 mil registros."

**Fatia horizontal.**
Sinal: a primeira tarefa é "criar todas as tabelas" ou "fazer todos os componentes".
Custo: semanas sem nada usável, e o risco só aparece no fim.
Correção: fatia vertical que atravessa banco → lógica → tela e é usável sozinha.

**A primeira solução que funciona.**
Sinal: o Design Doc tem uma alternativa considerada — a escolhida.
Custo: você não sabe o que abriu mão porque não olhou.
Correção: duas alternativas mínimo, com o motivo do descarte escrito.

---

## Segurança

**Autorização no cliente.**
Sinal: o botão de admin está escondido com um `if`, e a rota não checa nada.
Custo: qualquer pessoa com o painel de rede aberto vira admin.
Correção: a verificação que vale é a do servidor. Sempre.

**RLS "depois".**
Sinal: tabela criada em uma migration, RLS planejado para outra.
Custo: a janela entre as duas é uma tabela pública na internet.
Correção: `enable row level security` na mesma migration que cria a tabela.

**Política de leitura sem política de escrita.**
Sinal: existe `for select`, não existe `with check` no insert.
Custo: o usuário não lê o dado alheio, mas cria dado em nome dele.
Correção: toda tabela precisa das quatro operações pensadas, mesmo que para negar.

**Confiar no que o cliente mandou.**
Sinal: o preço, o total, o `role` ou o `user_id` vêm do corpo da requisição.
Custo: compra de R$ 1.000 por R$ 1,00. Escalada de privilégio.
Correção: recalcule no servidor. O dono vem da sessão, nunca do formulário.

**Chave de serviço "só pra resolver rápido".**
Sinal: `service_role` numa rota de aplicação.
Custo: você desligou o RLS naquele caminho e provavelmente esqueceu.
Correção: se precisou mesmo, isole, documente e teste. Se não precisou, tire.

---

## Dados

**Dinheiro em ponto flutuante.**
Sinal: `total: number` guardando reais.
Custo: centavos somem, o financeiro não fecha, e o bug é intermitente.
Correção: inteiro em centavos, sempre.

**Data sem fuso.**
Sinal: `timestamp` sem `tz`, ou data como string.
Custo: o relatório do dia 1º inclui pedidos do dia 31 — ou não inclui.
Correção: `timestamptz`, UTC no armazenamento, fuso na exibição.

**Migration destrutiva direta.**
Sinal: `drop column` ou `rename` num deploy só.
Custo: a versão antiga do app, ainda rodando, quebra em produção.
Correção: expansão/contração — adiciona, migra, passa a usar, só então remove.

**Índice esquecido.**
Sinal: coluna usada em filtro, junção ou política de RLS sem índice.
Custo: consulta de 0,1ms vira 170ms, e depois 11 segundos.
Correção: índice em toda chave estrangeira e em toda coluna de filtro.

**Concorrência ignorada.**
Sinal: ler, calcular e escrever sem transação nem versão.
Custo: dois cliques simultâneos geram dois pedidos, ou um saldo errado.
Correção: transação, bloqueio otimista ou chave de idempotência.

---

## Código

**Tratamento de erro que engole.**
Sinal: `catch {}` ou `catch (e) { console.log(e) }`.
Custo: o sistema falha em silêncio e ninguém descobre até o usuário reclamar.
Correção: trate onde você pode decidir o que fazer; propague o resto com contexto.

**Chamada externa sem tempo limite.**
Sinal: `fetch` sem `AbortController`, cliente de API com padrão infinito.
Custo: uma dependência lenta trava toda a sua aplicação.
Correção: tempo limite explícito em toda chamada que sai do processo.

**Abstração prematura.**
Sinal: uma camada genérica criada para o segundo caso de uso.
Custo: mais difícil de entender que a duplicação que ela evitou.
Correção: espere a terceira repetição. Aí o padrão real já está visível.

**`any` para calar o compilador.**
Sinal: `as any`, `@ts-ignore` sem comentário.
Custo: você desligou exatamente a ferramenta que pegaria o bug de graça.
Correção: entenda o tipo. Se realmente precisar, justifique por escrito e registre a dívida.

**Consulta dentro de laço.**
Sinal: `for (const x of lista) { await busca(x.id) }`.
Custo: 100 itens viram 100 idas ao banco. É o clássico N+1.
Correção: uma consulta com junção, ou uma busca em lote com `in`.

**Número mágico solto.**
Sinal: `if (dias > 30)`, `setTimeout(fn, 86400000)`.
Custo: ninguém sabe se pode mudar, nem o que aquilo significa.
Correção: constante nomeada, perto de onde o conceito vive.

---

## Interface

**Só o estado de sucesso.**
Sinal: a tela é linda com dados e quebra vazia.
Custo: o primeiro uso de todo usuário novo é exatamente o estado vazio.
Correção: carregando, vazio, erro e sucesso — os quatro, sempre.

**Botão que aceita dois cliques.**
Sinal: o envio não desabilita durante a requisição.
Custo: pedido duplicado, cobrança duplicada.
Correção: desabilite no envio; do lado do servidor, chave de idempotência.

**Erro técnico na cara do usuário.**
Sinal: "Error: PGRST116" ou "Ops! Algo deu errado."
Custo: o usuário não sabe o que fazer e você não sabe o que aconteceu.
Correção: mensagem humana com próximo passo para o usuário; detalhe técnico no log.

**Formulário que apaga o que a pessoa digitou.**
Sinal: erro de validação recarrega e limpa os campos.
Custo: a pessoa desiste.
Correção: preserve o preenchido e mostre o erro ao lado do campo certo.

---

## Operação

**Deploy como evento.**
Sinal: o primeiro deploy acontece no fim do projeto.
Custo: descobrir problema de ambiente na véspera de entregar.
Correção: esqueleto ambulante em produção na Fase O, com CI desde o primeiro commit.

**Sem observabilidade.**
Sinal: quando o usuário reclama, você abre o código para adivinhar.
Custo: horas de investigação para cada incidente.
Correção: rastreamento de erro, log estruturado e alerta desde a Fase O.

**Backup que nunca foi restaurado.**
Sinal: "tem backup automático, sim".
Custo: backup não testado tem uma chance real de não funcionar.
Correção: restaure pelo menos uma vez, de verdade, e anote o procedimento.

**Runbook escrito durante o incidente.**
Sinal: não existe documento de operação.
Custo: sob pressão, ninguém pensa bem nem escreve bem.
Correção: runbook na Fase A, atualizado depois de cada incidente.

**Post-mortem com culpado.**
Sinal: a conclusão é "fulano esqueceu".
Custo: as pessoas escondem erro, e o próximo incidente vem sem aviso.
Correção: a pergunta é o que **permitiu** o erro chegar em produção. A resposta é
sempre um buraco no processo, não uma falha de caráter.
