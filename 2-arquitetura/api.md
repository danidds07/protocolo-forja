# Design de API

> Vale para rota HTTP, server action, RPC ou função pública de módulo.
> **Contrato primeiro:** o formato de entrada e saída é decidido e escrito antes da
> implementação. O contrato é a especificação executável.

---

## 1. Regras não negociáveis

1. **Toda entrada é validada por schema na borda**, antes de tocar a lógica.
2. **A identidade vem da sessão, nunca do corpo da requisição.** Nada de `user_id`
   enviado pelo cliente para dizer quem ele é.
3. **Autorização é verificada no servidor, a cada requisição.** Não uma vez, no login.
4. **Valor sensível é recalculado**, nunca aceito: preço, total, desconto, papel, plano.
5. **Toda chamada que sai do processo tem tempo limite.**
6. **Operação que pode ser repetida é idempotente**, ou protegida por chave de idempotência.
7. **Erro tem código estável** (para o código tratar) e mensagem humana (para a pessoa ler).
8. **Nenhum detalhe interno vaza no erro:** sem stack trace, sem nome de tabela,
   sem versão de biblioteca.

---

## 2. Esqueleto de toda operação de escrita

A ordem importa. Cada passo protege o seguinte.

```
1. Autenticar        → quem é? sem sessão válida, para aqui
2. Validar formato   → schema; entrada malformada nunca chega na lógica
3. Autorizar         → esta pessoa pode fazer isto com este recurso?
4. Carregar estado   → o recurso existe? em que estado está?
5. Validar transição → a máquina de estado permite esta mudança?
6. Recalcular        → preço, total, permissão — no servidor
7. Persistir         → em transação, se toca mais de uma tabela
8. Efeitos colaterais→ e-mail, webhook, fila — depois do commit, nunca dentro
9. Invalidar cache   → revalidar o que ficou obsoleto
10. Responder        → contrato de saída
```

**Erro comum:** disparar o e-mail no passo 8 antes do commit do passo 7.
A transação falha, o e-mail já saiu, e o usuário recebe confirmação de algo que
não aconteceu.

---

## 3. Contrato — modelo

```
OPERAÇÃO: criarPedido
TIPO:     escrita
ATOR:     cliente autenticado

ENTRADA (validada por schema)
{
  itens: [{ produtoId: uuid, quantidade: int >= 1 <= 99 }]  // 1..50 itens
  cupom?: string  // máx 32 caracteres, alfanumérico
  chaveIdempotencia: uuid  // obrigatória
}

NÃO ACEITA DO CLIENTE
  precoUnitario, total, desconto  → recalculados no servidor
  clienteId                       → vem da sessão

SAÍDA — 201
{ id: uuid, status: "rascunho", totalCentavos: int, criadoEm: iso8601 }

ERROS
  401 nao_autenticado          "Faça login para continuar."
  403 sem_permissao            "Você não pode fazer isso."
  404 produto_nao_encontrado   "Um dos produtos não existe mais."
  409 estoque_insuficiente     "Restam apenas N unidades de X."
  (mesma chave + mesmo corpo → 200/201 com a resposta ORIGINAL, não é conflito)
  409 chave_reutilizada        mesma chave de idempotência com corpo diferente
  422 entrada_invalida         { campo: motivo }
  429 muitas_requisicoes       "Aguarde alguns instantes."
  500 erro_interno             "Algo falhou do nosso lado. Já fomos avisados."

EFEITOS COLATERAIS
  reserva estoque (mesma transação)
  e-mail de confirmação (após commit, com retentativa)

IDEMPOTÊNCIA
  chaveIdempotencia guardada por 24h; repetição devolve a resposta original

TEMPO LIMITE
  operação total: 5s · consulta ao banco: 2s
```

---

## 4. Taxonomia de erros

> Um catálogo fechado. O cliente trata pelo **código**, o usuário lê a **mensagem**.

| Código HTTP | Quando | Cliente deve |
|---|---|---|
| 400 | requisição malformada (JSON quebrado) | corrigir e não repetir igual |
| 401 | sem sessão ou sessão expirada | renovar sessão ou logar |
| 403 | autenticado mas sem permissão | não repetir; mostrar limitação |
| 404 | não existe **ou não é visível para este ator** | tratar como inexistente |
| 409 | conflito de estado ou concorrência | recarregar e tentar de novo |
| 422 | entrada válida em formato, inválida em regra | mostrar erro por campo |
| 429 | limite de requisições | esperar o tempo informado |
| 5xx | falha nossa | pode repetir com espera crescente |

**Formato único de erro:**
```json
{
  "erro": "estoque_insuficiente",
  "mensagem": "Restam apenas 2 unidades de Camiseta Preta.",
  "campos": { "itens[0].quantidade": "máximo 2" },
  "rastreio": "req_a1b2c3"
}
```

> **404 em vez de 403 para recurso alheio:** dizer "403, existe mas você não pode ver"
> confirma a existência do recurso para quem está sondando. Para recursos privados,
> prefira 404.

---

## 5. Idempotência

**Precisa de chave de idempotência** toda operação que:
- movimenta dinheiro,
- cria recurso que não pode duplicar,
- dispara efeito externo irreversível (e-mail, mensagem, envio).

**Como funciona:**
1. O cliente gera um uuid por intenção (não por tentativa) e envia.
2. O servidor guarda `chave → resposta` numa tabela, com prazo de validade.
3. Chave repetida com o mesmo corpo devolve a resposta guardada **com o status
   original** (200/201) — retentativa bem-sucedida não é conflito.
4. Chave repetida com corpo **diferente** devolve `409 chave_reutilizada`.
5. **A garantia vem do índice único no banco**, não de um `select` antes do `insert`:
   entre a verificação e a escrita existe uma janela de corrida.

**Naturalmente idempotentes** (não precisam de chave): `GET`, `PUT` com estado completo,
`DELETE` do mesmo recurso.

---

## 6. Paginação

**Sempre pagine listas.** Sem exceção — a lista que hoje tem 10 itens terá 100 mil.

- **Cursor** (preferido): estável quando há inserções, escala bem.
  `?cursor=<opaco>&limite=50` → `{ dados: [...], proximoCursor: "..." }`
- **Offset**: só para listas pequenas e conhecidas. Degrada com profundidade e
  pula/duplica itens quando algo é inserido durante a navegação.

Limite máximo obrigatório (ex: 100). Limite pedido maior é **cortado**, não recusado.

---

## 7. Versionamento e compatibilidade

**Enquanto só o seu próprio front consome:** evolua livremente, com deploy coordenado.

**Assim que alguém de fora consome, mudança quebradora precisa de expansão/contração:**
1. Adicione o novo campo/comportamento, mantendo o antigo funcionando.
2. Anuncie a descontinuação, com prazo.
3. Migre os consumidores.
4. Só então remova.

**É mudança quebradora:** remover ou renomear campo; mudar tipo; tornar campo opcional
em obrigatório; adicionar validação mais restrita; mudar significado de valor existente;
mudar código de erro.

**Não é:** adicionar campo opcional na entrada; adicionar campo na saída
(desde que o cliente ignore o que não conhece).

---

## 8. Limite de requisições

| Tipo de rota | Sugestão | Por quê |
|---|---|---|
| Login / cadastro / recuperar senha | 5 / min por IP | força bruta |
| Escrita autenticada | 60 / min por usuário | abuso e engano |
| Leitura autenticada | 300 / min por usuário | |
| Rota pública cara (busca, relatório) | 20 / min por IP | custo |
| Webhook de terceiro | por assinatura, não por IP | |

Resposta `429` sempre informa quando tentar de novo.

---

## 9. Webhooks recebidos

- **Verifique a assinatura antes de qualquer coisa.** Sem assinatura válida, ignore.
- **Responda rápido** (2xx) e processe depois. Provedor que espera, desiste e reenvia.
- **Assuma entrega duplicada e fora de ordem.** Guarde o id do evento; ignore repetido;
  compare data do evento antes de sobrescrever estado.
- **Nunca confie no corpo** para valores sensíveis — consulte o provedor para confirmar.

---

## 10. Checklist de revisão de contrato

- [ ] A identidade vem da sessão, não do corpo
- [ ] Todo campo de entrada tem tipo, obrigatoriedade e limite
- [ ] Existe limite máximo em toda coleção da entrada
- [ ] Valores sensíveis não são aceitos do cliente
- [ ] Todos os erros previstos estão catalogados com código estável
- [ ] Nenhuma mensagem de erro vaza detalhe interno
- [ ] Listas são paginadas com limite máximo
- [ ] Operação repetível é idempotente
- [ ] Tempo limite definido
- [ ] Efeitos colaterais acontecem depois do commit
- [ ] Cache invalidado onde necessário
- [ ] Registrado em log com identificador de correlação
