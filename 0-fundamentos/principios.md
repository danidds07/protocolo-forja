# Princípios de Engenharia

> Não são regras a decorar. São a forma de pensar que gera as regras.
> Quando o protocolo não cobrir um caso, decida por aqui.

---

## 1. Otimize para a leitura, não para a escrita

Código é lido dez vezes mais do que é escrito, e quem lê geralmente é você daqui a
seis meses, sem contexto. Trinta segundos a mais nomeando bem uma variável economizam
vinte minutos de alguém depois.

**Consequência prática:** prefira explícito a esperto. Um `if` claro vence um ternário
aninhado. Um nome longo e certo vence um nome curto e ambíguo.

---

## 2. Torne o estado ilegal impossível de representar

O melhor bug é o que não pode existir. Antes de escrever a validação que impede um
estado errado, pergunte se o modelo pode simplesmente não permitir aquele estado.

- Um pedido que tem `status: cancelado` e `data_de_envio` preenchida é uma contradição
  que o modelo deveria impedir, não uma validação a escrever.
- Se dois campos nunca podem existir juntos, eles não deveriam ser dois campos.
- Restrição no banco (`check`, `not null`, `unique`, chave estrangeira) vale mais que
  validação na aplicação, porque o banco não esquece e não tem caminho alternativo.

---

## 3. Empurre os erros para a esquerda

Quanto mais cedo um erro é detectado, mais barato ele é. A ordem de preferência:

**impossível por design** → **erro de compilação/tipo** → **erro de lint** →
**teste que falha** → **erro em desenvolvimento** → **erro em produção com alerta** →
**usuário reclamando**

Toda vez que você encontrar um bug, pergunte: qual passo mais à esquerda poderia
tê-lo pegado? Aí mova a defesa para lá.

---

## 4. Falhas não são exceção, são requisito

A rede cai. A API de terceiro fica lenta. O disco enche. O usuário clica duas vezes.
Duas requisições chegam no mesmo milissegundo. Isso não é azar: é o comportamento normal
de sistemas distribuídos, e "sistema distribuído" começa no momento em que seu app fala
com um banco.

**Consequência prática:** toda chamada externa tem tempo limite. Toda operação que pode
ser repetida é idempotente ou protegida. Todo modo de falha tem comportamento definido,
não esperança.

---

## 5. Confiança zero nas bordas

Tudo que vem de fora do seu processo é hostil até prova em contrário: corpo de requisição,
parâmetro de URL, webhook, resposta de API de terceiro, arquivo enviado, conteúdo do banco
escrito por outra versão do código.

Valide na borda, uma vez, e depois trabalhe com dados em que você confia. Validação
espalhada pelo meio do código é sinal de que a borda não fez o trabalho dela.

---

## 6. O simples primeiro, sempre

A solução mais simples que resolve o problema **real de hoje** vence a solução elegante
que resolve o problema hipotético de amanhã.

- Não construa para escala que você não tem.
- Não abstraia antes da terceira repetição. Abstração errada é mais cara que duplicação.
- Não adicione dependência para o que se resolve em vinte linhas.
- Cada camada de indireção precisa pagar o próprio custo.

**Mas:** simples não é o mesmo que preguiçoso. Simples é o resultado de pensar até a
solução ficar óbvia — não de parar de pensar na primeira que funciona.

---

## 7. Reversibilidade define quanto pensar

Decisões não têm todas o mesmo peso. Antes de deliberar, classifique:

| Tipo | Exemplos | Quanto pensar |
|---|---|---|
| **Reversível** | nome de componente, layout, cor, ordem de campos | Decida rápido, corrija depois |
| **Cara de reverter** | schema com dados em produção, contrato de API pública, escolha de banco | Design Doc + ADR |
| **Praticamente irreversível** | modelo de permissão, formato de dado que sai para terceiros, dependência no núcleo | Alternativas escritas, revisão explícita |

Gastar uma semana escolhendo a cor do botão e cinco minutos escolhendo o modelo de
permissão é o erro clássico. Gaste o pensamento onde ele é caro de desfazer.

---

## 8. Meça antes de otimizar, e depois meça de novo

Intuição sobre performance está errada na maior parte das vezes. O gargalo quase nunca
está onde você acha.

1. Defina o alvo com número.
2. Meça o estado atual.
3. Ache o gargalo real (perfil, `explain analyze`, painel de rede).
4. Corrija **um** ponto.
5. Meça de novo.

Otimização sem medição é superstição, e costuma piorar a legibilidade em troca de nada.

---

## 9. O sistema tem que contar o que está fazendo

Se você não consegue responder "isso rodou? deu certo? quanto demorou? para qual usuário?"
olhando os logs, o sistema é uma caixa preta — e caixa preta em produção é ansiedade
permanente.

Log estruturado, com identificador de correlação, sem dado sensível. Métrica no que o
usuário sente. Alerta em sintoma, não em causa.

---

## 10. Deixe o caminho aberto para quem vem depois

O código vai ser mexido por alguém que não estava lá quando ele foi escrito — e esse
alguém provavelmente é você. Um comentário explicando **por que** aquela solução estranha
existe vale mais que dez explicando o que o código já diz.

**Sinal de alerta:** se você precisa explicar o **quê**, o código está mal escrito.
Se você precisa explicar o **porquê**, escreva o comentário — essa informação não está
em lugar nenhum.

---

## 11. Consistência vale mais que preferência pessoal

Um projeto com um padrão medíocre aplicado com disciplina é mais fácil de manter que
um projeto com cinco padrões ótimos misturados. Ao entrar em código existente, siga o
padrão que está lá. Se o padrão for ruim, mude-o em toda parte de uma vez — ou não mude.

---

## 12. Nomeie as coisas como o negócio as chama

Se a pessoa fala "agendamento", o código não diz `booking` nem `appointment` nem
`schedule_item`. Um único nome para cada conceito, do banco à interface. A tradução
entre o vocabulário do negócio e o do código é uma fonte silenciosa e permanente de bug.

---

## 13. Nenhum trabalho está pronto sem a prova

"Funcionou aqui" não é prova. Prova é: o teste passa, o portão fechou, a demonstração
foi feita com dado real, a métrica está no alvo. A distância entre "acho que está bom"
e "verifiquei que está bom" é exatamente a distância entre amador e profissional.

---

## 14. Aprendizado que não é registrado será pago de novo

Toda vez que algo custa mais de vinte minutos para descobrir, isso vira uma anotação
em `7-memoria/findings.md`. Sem exceção. A alternativa é redescobrir a mesma armadilha daqui a
três meses, e pagar o mesmo preço.
