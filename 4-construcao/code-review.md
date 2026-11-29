# Revisão de Código

> Use para revisar o próprio diff antes de fechar qualquer fatia.
> **Leia como se fosse de outra pessoa, e como se você fosse cético.**
>
> A auto-revisão é a checagem mais barata que existe e a mais pulada.

---

## 1. Antes de olhar linha por linha

- [ ] **Entendo o que essa mudança faz e por quê?** Se eu não consigo resumir em uma
      frase, ou está fazendo coisa demais, ou eu não entendi.
- [ ] **Ela resolve o problema certo?** Código impecável resolvendo o problema errado
      continua sendo trabalho jogado fora.
- [ ] **É a mudança mais simples que resolve?** Ou tem generalização que ninguém pediu?
- [ ] **Bate com o `7-memoria/gemini.md` e o Design Doc?** Se divergiu, a lei foi atualizada antes?
- [ ] **Está no tamanho certo?** Diff muito grande não é revisável. Se passar disso,
      divida — a qualidade da revisão cai bruscamente com o tamanho.

---

## 2. As sete perguntas adversariais

> Para cada trecho relevante. É aqui que os bugs reais aparecem.

1. **E se for nulo?** Cada acesso a propriedade e índice de array.
2. **E se rodar duas vezes?** Dois cliques, retentativa, webhook duplicado.
3. **E se a rede cair aqui?** No meio da transação, entre a escrita e o e-mail.
4. **E se o usuário for malicioso?** Ele controla este valor? Vai para uma consulta?
   Vai ser renderizado? Decide uma permissão?
5. **E se dois usuários fizerem isso ao mesmo tempo?** Há leitura-cálculo-escrita?
6. **E se tiver 100 mil registros?** Consulta em laço? Falta índice? Lista sem limite?
7. **E daqui a seis meses?** A próxima pessoa entende? O nome ainda vai fazer sentido?

---

## 3. Segurança — sempre, em toda revisão

- [ ] Nenhuma autorização depende do cliente
- [ ] O dono do recurso vem da **sessão**, não do corpo da requisição
- [ ] Preço, total, papel e permissão são recalculados no servidor
- [ ] Entrada validada por schema antes de tocar a lógica
- [ ] Tabela nova tem RLS ativo na mesma migration, com as quatro operações pensadas
- [ ] `insert`/`update` têm `with check`, não só `using`
- [ ] Nenhum segredo no diff — inclusive em teste e comentário
- [ ] Mensagem de erro não vaza detalhe interno
- [ ] Conteúdo do usuário é escapado na renderização
- [ ] Nenhum uso novo de chave de serviço sem justificativa escrita

---

## 4. Correção

- [ ] Cada critério de aceite tem teste correspondente
- [ ] O caminho que **nega** é testado, não só o que permite
- [ ] Casos de borda tratados: vazio, zero, limite, duplicado
- [ ] Transição de estado passa pela validação única, não é escrita solta
- [ ] Dinheiro em inteiro; data em `timestamptz`
- [ ] Escrita em mais de uma tabela está em transação
- [ ] Efeito colateral externo acontece **depois** do commit
- [ ] Toda chamada externa tem tempo limite
- [ ] Retentativa só sobre operação idempotente

---

## 5. Qualidade

- [ ] Nomes dizem a verdade — nenhum nome mente sobre o que a coisa faz
- [ ] Nenhuma função faz duas coisas
- [ ] Nenhum aninhamento profundo que caberia num retorno antecipado
- [ ] Nenhum número ou string mágica solta
- [ ] Nenhum `any` novo sem justificativa
- [ ] Nenhum `catch` vazio ou que só registra
- [ ] Nenhum `console.log`, `debugger` ou código comentado
- [ ] Nenhum `TODO` — ou vira tarefa no plano, ou é feito agora
- [ ] Comentários explicam o porquê, não o quê
- [ ] A regra de dependência foi respeitada (domínio não importa infraestrutura)

---

## 6. Interface

- [ ] Os quatro estados existem: carregando, vazio, erro, sucesso
- [ ] Estado vazio orienta, não é tela em branco
- [ ] Botão de envio desabilita durante a requisição
- [ ] Erro aparece ao lado do campo certo e preserva o que foi digitado
- [ ] Ação destrutiva confirma e explica o que se perde
- [ ] Funciona em 375px
- [ ] Navegável por teclado, com foco visível

---

## 7. Operação

- [ ] Dá para saber, pelos logs, que isso rodou e se deu certo
- [ ] Erro inesperado chega ao rastreador com contexto
- [ ] Nenhum dado sensível vai para o log
- [ ] Migration é segura com a versão anterior do app ainda rodando
- [ ] Mudança arriscada está atrás de bandeira de funcionalidade

---

## 8. Documentação

- [ ] `7-memoria/progress.md` atualizado
- [ ] Aprendizado que custou tempo foi para `7-memoria/findings.md`
- [ ] Mudança de regra ou schema refletida no `7-memoria/gemini.md`
- [ ] Decisão cara de reverter virou ADR **antes** de ser implementada
- [ ] Dívida assumida está registrada no plano

---

## 9. Sinais de alerta

Se algum aparecer, pare e reconsidere antes de seguir:

| Sinal | O que geralmente significa |
|---|---|
| "Não sei por que isso funciona, mas funciona" | você não entendeu o problema |
| Um `try/catch` foi adicionado para calar um erro | há um bug escondido embaixo |
| Um teste foi alterado para passar | o comportamento mudou sem intenção |
| Uma checagem foi desabilitada | a checagem estava certa |
| O diff tem refatoração + comportamento juntos | ninguém vai conseguir revisar |
| "Depois eu arrumo" | não vai |
| Copiar e colar de um trecho parecido | o parecido pode ter uma diferença crucial |

---

## 10. Ao revisar código de outra pessoa

- **Critique o código, nunca a pessoa.** "Essa função faz duas coisas" e não
  "você fez errado".
- **Separe o que bloqueia do que é sugestão.** Marque explicitamente:
  🔴 bloqueia · 🟡 vale discutir · 🟢 sugestão, sinta-se livre para ignorar.
- **Pergunte antes de afirmar.** "O que acontece se `itens` vier vazio?" costuma ser
  mais produtivo — e mais frequentemente certo — que "isso quebra com lista vazia".
- **Elogie o que está bom.** Revisão que só aponta problema desgasta.
- **Não peça perfeição.** Peça "melhor que estava" e sem os riscos das seções 3 e 4.
