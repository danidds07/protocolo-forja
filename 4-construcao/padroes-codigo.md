# Padrões de Código

> Consistência vale mais que preferência pessoal. Um projeto com um padrão medíocre
> aplicado com disciplina é mais fácil de manter que um com cinco padrões ótimos misturados.

---

## 1. Regra de dependência — a única regra estrutural que importa

```
   interface  →  aplicação  →  domínio
                     ↓
              infraestrutura
```

**As setas nunca se invertem.**

| Camada | Contém | Pode importar | Nunca importa |
|---|---|---|---|
| **domínio** | tipos, invariantes, regras puras | nada | banco, HTTP, framework |
| **aplicação** | casos de uso, orquestração | domínio | detalhe de interface |
| **infraestrutura** | banco, APIs, arquivos | domínio | aplicação |
| **interface** | telas, componentes, rotas | aplicação | infraestrutura direta |

**Por que isso importa na prática:** a regra de negócio fica testável sem banco, sem
rede e sem framework. Trocar de provedor vira mexer numa camada, não no sistema todo.
E o código fica legível, porque cada arquivo tem um motivo só para existir.

**O teste rápido:** o arquivo de regra de negócio importa alguma coisa de banco ou HTTP?
Se sim, a camada vazou.

> Em projeto pequeno, isso pode ser só uma separação de pastas — não precisa de
> abstração cerimonial. O que não pode é a regra de negócio morar dentro do componente
> de tela.

---

## 2. Nomes

| Regra | Certo | Errado |
|---|---|---|
| Descreve o conteúdo, não o tipo | `pedidosPendentes` | `arr2`, `dados`, `lista` |
| Booleano é pergunta afirmativa | `estaAtivo`, `podeEditar` | `naoInativo`, `flag` |
| Função é verbo | `calcularTotal`, `enviarConfirmacao` | `total`, `handler2` |
| Vocabulário do negócio, sempre o mesmo | `agendamento` em tudo | `booking` aqui, `appointment` ali |
| Sem abreviação que só você entende | `quantidade` | `qtd`, `qty`, `q` |
| Constante nomeada, não número solto | `DIAS_PARA_EXPIRAR` | `30` |

**Nome longo e certo vence nome curto e ambíguo.** Você digita uma vez e lê cinquenta.

---

## 3. Funções

- **Uma coisa só.** Se o nome tem "e", são duas funções.
- **Retorno antecipado** em vez de `if` aninhado. Trate os casos excepcionais no topo
  e deixe o caminho feliz no nível zero de indentação.
- **Poucos parâmetros.** Mais de três? Passe um objeto nomeado — na chamada,
  `criarPedido({ clienteId, itens })` se lê sozinho.
- **Sem parâmetro booleano que muda o comportamento.** `salvar(true)` não diz nada.
  Duas funções com nomes diferentes dizem.
- **Sem efeito colateral escondido.** Função chamada `calcularTotal` não grava no banco.

---

## 4. Erros

```
❌ catch {}                          // some em silêncio
❌ catch (e) { console.log(e) }      // some em silêncio, com log
❌ catch (e) { throw new Error("erro") }  // apaga o contexto original

✅ trate onde você pode DECIDIR o que fazer
✅ propague com contexto adicionado quando não pode decidir
✅ na borda, converta em resposta com código estável e mensagem humana
```

**Erro esperado não é exceção.** "E-mail já cadastrado" é um resultado possível da
operação, não uma falha excepcional — modele como valor de retorno, não como `throw`.

**Toda chamada externa tem tempo limite.** Sem exceção.

---

## 5. Tipos

- `strict` ligado. Sempre.
- **Derive o tipo do schema de validação**, não escreva os dois. Uma fonte da verdade.
- **Tipos estreitos.** `status: 'rascunho' | 'pago'` vence `status: string`.
- **Torne o estado ilegal impossível.** União discriminada vence objeto com metade
  dos campos opcionais:
  ```
  ❌ { status: string, pagoEm?: Date, canceladoEm?: Date }
  ✅ | { status: 'rascunho' }
     | { status: 'pago'; pagoEm: Date }
     | { status: 'cancelado'; canceladoEm: Date; motivo: string }
  ```
- `any` só com comentário justificando e dívida registrada em `4-construcao/plano-execucao.md`.
- `as` (asserção) é uma mentira para o compilador. Prefira validar de verdade.

---

## 6. Estrutura de arquivos

**Organize por funcionalidade, não por tipo de arquivo.**

```
❌ components/  hooks/  utils/  types/     ← tudo espalhado, nada junto
✅ pedidos/{componentes, consultas, acoes, tipos, testes}
```

Quando você mexe em pedidos, tudo está no mesmo lugar. Quando pedidos morre,
apaga-se uma pasta.

**Regras:**
- Um arquivo tem um motivo para existir.
- Passou de ~300 linhas? Provavelmente tem duas responsabilidades dentro.
- `utils/` que vira depósito de coisas sem casa é sintoma — cada função ali pertence
  a algum domínio.

---

## 7. Comentários

- **Explique o porquê, nunca o quê.** Se você precisa explicar o quê, o código está ruim.
- Comentário que envelhece mal é pior que nenhum. Comente o que não muda: a razão.
- Casos legítimos: decisão contraintuitiva, armadilha de biblioteca, referência a
  regra de negócio ou ADR, aviso de segurança.

```
✅ // A API do provedor devolve 200 mesmo em falha; o erro real vem no corpo. Ver ADR-0007.
✅ // Ordem importa: o estoque precisa ser reservado antes de cobrar (RN-14).
❌ // incrementa o contador
```

---

## 8. Commits

Um commit = uma mudança coerente que deixa o projeto funcionando.

```
tipo(escopo): o que mudou, no imperativo

feat(pedidos): permite cancelar pedido pago com estorno
fix(auth): corrige sessão expirando antes do prazo
refactor(estoque): extrai cálculo de reserva
docs(adr): registra escolha do provedor de pagamento
```

**Nunca no mesmo commit:** refatoração + mudança de comportamento. Quando quebrar,
você não vai saber qual das duas foi.

---

## 9. Dependências

Antes de instalar, pergunte:
- [ ] Resolve um problema que eu tenho **hoje**?
- [ ] Vale mais que as vinte linhas que eu escreveria?
- [ ] É mantida? Quando foi a última publicação?
- [ ] O nome está certo? (erro de digitação em nome de pacote é vetor de ataque real)
- [ ] Quanto ela pesa no cliente?
- [ ] Se ela for abandonada, quanto custa sair?

Versões travadas, arquivo de lock versionado, `audit` limpo.

---

## 10. Quando refatorar

**Refatore quando:**
- você precisa mexer numa área e a estrutura atual atrapalha,
- a terceira duplicação apareceu e o padrão real ficou visível,
- um nome está mentindo sobre o que a coisa faz.

**Não refatore quando:**
- só porque poderia ficar mais bonito,
- no mesmo commit de uma mudança de comportamento,
- sem teste cobrindo o que você está mexendo.

**Regra do escoteiro, com limite:** deixe o arquivo um pouco melhor do que encontrou —
mas não transforme uma correção de bug numa reforma. A revisão fica impossível.
