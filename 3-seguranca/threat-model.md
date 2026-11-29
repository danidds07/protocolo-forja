# threat-model.md — Modelo de Ameaças

> Feito na **Fase F**, antes do código. Segurança pensada aqui é barata;
> pensada na Fase J é retrabalho; descoberta em produção é incidente.
>
> Não precisa ser longo. Precisa ser honesto.

---

## 1. O que estamos protegendo

| Ativo | O que é | Se vazar | Se for alterado | Se sumir |
|---|---|---|---|---|
| [dado de cliente] | | | | |
| [dado financeiro] | | | | |
| [credencial] | | | | |
| [reputação/disponibilidade] | | | | |

**Classificação:**

| Nível | Definição | Exemplos neste projeto | Tratamento exigido |
|---|---|---|---|
| **Público** | pode ser lido por qualquer um | catálogo, página institucional | — |
| **Interno** | só usuários autenticados | lista de produtos com preço de custo | RLS + sessão |
| **Sensível** | só o dono e admin | pedido, endereço, telefone | RLS estrita + log de acesso |
| **Crítico** | dano real se vazar | saúde, documento, cartão, dado de menor | criptografia + acesso auditado + retenção mínima |

---

## 2. Quem são os adversários

> Realista, não paranóico. Nem todo projeto enfrenta ataque dirigido.
> Todo projeto enfrenta os dois primeiros.

| Adversário | Motivação | Capacidade | É relevante aqui? |
|---|---|---|---|
| **Usuário curioso** | ver o que não deveria | painel de rede, trocar id na URL | **sempre sim** |
| **Robô automatizado** | credencial, spam, mineração | varredura em massa, força bruta | **sempre sim** |
| **Concorrente** | raspar dados, prejudicar | ferramentas comuns | |
| **Usuário interno** | acesso além do necessário | credencial legítima | |
| **Atacante dirigido** | dado valioso específico | tempo e recursos | |

---

## 3. Fronteiras de confiança

> Uma fronteira é todo lugar onde dado ou controle passa de um domínio de confiança
> para outro. **Toda fronteira é um ponto de validação obrigatório.**

```
[Navegador]  ──①──▶  [Servidor / Server Actions]  ──②──▶  [Banco + RLS]
     │                        │
     └──③──▶ [Storage]        └──④──▶ [APIs externas]
                              ◀──⑤─── [Webhooks de terceiros]
```

| # | Fronteira | O que atravessa | Validação obrigatória |
|---|---|---|---|
| ① | navegador → servidor | entrada do usuário | schema + sessão + autorização |
| ② | servidor → banco | consultas | RLS + consulta parametrizada |
| ③ | navegador → storage | upload | tipo real, tamanho, nome sanitizado, escopo |
| ④ | servidor → externo | dados nossos | não mandar mais que o necessário; tempo limite |
| ⑤ | externo → servidor | webhook | **assinatura verificada antes de tudo** |

---

## 4. STRIDE por fronteira

> Seis perguntas por fronteira. Rápido de fazer, e pega quase tudo que importa.

| Categoria | Pergunta | Fronteira | Ameaça concreta | Mitigação | Onde é implementada |
|---|---|---|---|---|---|
| **S**poofing (forjar identidade) | dá pra se passar por outro? | ① | | sessão no servidor, id vem da sessão | |
| **T**ampering (adulterar) | dá pra alterar dado em trânsito ou em repouso? | ① ⑤ | preço alterado no corpo | recalcular no servidor | |
| **R**epudiation (negar autoria) | conseguimos provar quem fez? | ② | | log com autor e horário | |
| **I**nformation disclosure (vazar) | dá pra ver o que não deveria? | ② ③ | id trocado na URL | RLS + 404 em vez de 403 | |
| **D**enial of service (derrubar) | dá pra tornar indisponível? | ① ④ | consulta cara sem limite | limite de requisições, paginação, tempo limite | |
| **E**levation of privilege (escalar) | dá pra virar admin? | ① | `role` no corpo da requisição | papel só do servidor | |

**Como usar:** para cada fronteira do diagrama, percorra as seis linhas. Onde a
resposta for "sim, dá", vira uma linha na tabela de riscos abaixo.

---

## 5. Riscos identificados

| # | Ameaça | Probabilidade | Impacto | Decisão | Mitigação | Verificado? |
|---|---|---|---|---|---|---|
| T1 | | alta/média/baixa | alto/médio/baixo | mitigar / aceitar / evitar | | ☐ |
| T2 | | | | | | ☐ |

**Regra:** ameaça de impacto alto **precisa** de mitigação implementada e **testada**,
não apenas planejada. A coluna "Verificado" só é marcada depois de uma demonstração
real na Fase J.

---

## 6. Riscos aceitos conscientemente

> O que sabemos que não estamos protegendo, e por quê. Registrar é o que separa
> risco assumido de descuido.

| Risco | Por que aceitamos | O que faríamos se acontecesse | Revisar quando |
|---|---|---|---|
| | | | |

---

## 7. Segredos e credenciais

| Segredo | Onde vive | Quem acessa | Como rotacionar | Prazo de rotação |
|---|---|---|---|---|
| | | | | |

- [ ] Nenhum segredo no repositório — verificado com busca no histórico do git
- [ ] Nenhum segredo em variável com prefixo público
- [ ] Nenhum segredo em log
- [ ] **Sabemos revogar qualquer chave em menos de 5 minutos** e já testamos

---

## 8. Superfície de ataque

> Tudo que aceita entrada do mundo. Mantenha a lista curta e conhecida.

| Superfície | Autenticada? | Limite de requisições? | Validação | Observação |
|---|---|---|---|---|
| `/api/[ ]` | | | | |
| upload de [ ] | | | | |
| webhook de [ ] | | | | |
| link público de [ ] | | | | |

**Toda superfície nova entra nesta tabela antes de ir para produção.**
