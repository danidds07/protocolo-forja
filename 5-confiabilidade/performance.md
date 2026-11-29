# Performance e Capacidade

> Regra de ouro: **meça antes, meça depois, e nunca otimize por intuição.**
> O gargalo quase nunca está onde você acha.

---

## 1. Orçamentos

> Orçamento é um número acordado **antes**. Sem ele, "está lento" vira opinião.

### Frontend
| Métrica | Alvo | Limite | Medido em |
|---|---|---|---|
| LCP (maior conteúdo) | < 2,5s | 4s | p75, 4G, celular mediano |
| INP (interação) | < 200ms | 500ms | p75 |
| CLS (deslocamento) | < 0,1 | 0,25 | p75 |
| JS na primeira carga | < 200 KB | 350 KB | comprimido |
| Imagem acima da dobra | < 200 KB | | otimizada e dimensionada |

### Backend
| Métrica | Alvo | Limite |
|---|---|---|
| Leitura simples | p95 < 200ms | 500ms |
| Escrita | p95 < 400ms | 1s |
| Listagem paginada | p95 < 300ms | 800ms |
| Relatório pesado | assíncrono | nunca no caminho do usuário |
| Consultas por requisição | ≤ 5 | 10 |

> **A regra das consultas por requisição** é a que mais pega N+1 cedo.
> Meça isso em desenvolvimento e falhe o teste quando estourar.

---

## 2. Conta de guardanapo — faça na Fase F

Cinco minutos aqui evitam surpresa de arquitetura.

```
USUÁRIOS
  [N] usuários ativos × [M] sessões/dia × [K] ações/sessão = [X] ações/dia
  Pico: normalmente 10 a 20% do dia em 1 hora → [X × 0,15] ações/hora → [Y] req/s

DADOS
  [linhas novas]/dia × 365 = [linhas]/ano
  × [bytes por linha] = [tamanho] em 1 ano
  A consulta principal varre quantas linhas? Com índice, quantas?

TEMPO
  Cada ação: [n] consultas × [t]ms + [r]ms de rede = [T]ms
  Cabe no orçamento? Se não, o que muda?

CUSTO
  [Y] req/s × [custo] + [tamanho] de banco × [custo] = [R$]/mês
  Isso é aceitável no cenário de sucesso?
```

**A pergunta final:** onde isso dói primeiro, e a que volume?
Escreva a resposta no Design Doc. É o que evita reprojetar sob pressão.

---

## 3. As causas reais, em ordem de frequência

Antes de qualquer otimização exótica, verifique estas seis. Elas explicam a
grande maioria dos problemas de performance em aplicação web.

**1. N+1** — consulta dentro de laço.
*Sintoma:* lento proporcional à quantidade de itens na lista.
*Correção:* uma consulta com junção, ou busca em lote com `in`.

**2. Índice faltando.**
*Sintoma:* `explain analyze` mostra `Seq Scan` em tabela grande.
*Correção:* índice na coluna de filtro, junção, ordenação ou política de RLS.

**3. Trazer dado demais.**
*Sintoma:* `select *`, lista sem paginação, imagem em tamanho original.
*Correção:* só as colunas usadas, sempre paginado, imagem dimensionada.

**4. Trabalho no caminho do usuário que podia ser assíncrono.**
*Sintoma:* a requisição espera e-mail, relatório ou chamada de IA.
*Correção:* fila, e resposta imediata com estado "processando".

**5. Cascata de requisições.**
*Sintoma:* o navegador busca A, depois B, depois C, em série.
*Correção:* paralelize o que é independente; busque no servidor o que der.

**6. JavaScript demais.**
*Sintoma:* a página aparece mas não responde por segundos.
*Correção:* menos código no cliente, carregamento sob demanda, componentes de servidor.

---

## 4. Método de investigação

Sempre nesta ordem. Pular passo leva a otimizar o que não importa.

1. **Reproduza com número.** "Está lento" não é dado. "3,2s no p95 na tela X" é.
2. **Ache a camada.** É rede, servidor ou banco? O painel de rede do navegador
   e o log de duração respondem em dois minutos.
3. **Meça dentro da camada.** No banco, `explain analyze`. No servidor, duração por passo.
4. **Corrija UM ponto.**
5. **Meça de novo.** Melhorou? Quanto? Se não melhorou, **desfaça** — não acumule
   complexidade que não pagou.
6. **Registre em `7-memoria/findings.md`** o que era e o que resolveu.

---

## 5. Cache — o último recurso, não o primeiro

> Cache esconde o problema em vez de resolver, e adiciona a classe de bug mais difícil
> que existe: dado velho aparecendo de forma imprevisível.
>
> Antes de cachear, pergunte: **dá para simplesmente ser rápido?** Índice certo e
> consulta certa costumam ser mais rápidos que cache mal invalidado.

Se for cachear, defina antes:
| Pergunta | Resposta |
|---|---|
| O que exatamente? | |
| Por quanto tempo? | |
| O que invalida? | |
| Dado velho é aceitável? Por quanto tempo? | |
| Pode conter dado de um usuário? **Cuidado.** | |

> **Cache por usuário nunca pode ser compartilhado.** É um dos caminhos mais fáceis
> para vazar dado de uma pessoa para outra — e o bug é intermitente, o que o torna
> difícil de detectar.

---

## 6. Testar com volume real

O teste com três registros mente. Antes da Fase J:

- [ ] Popular o banco com volume de 1 ano estimado
- [ ] Rodar os fluxos principais e medir
- [ ] Conferir os planos de consulta (`explain analyze`) das consultas quentes
- [ ] Testar a listagem na página 50, não só na página 1
- [ ] Testar com o usuário que tem mais dados, não com o usuário médio

---

## 7. Checklist

- [ ] Orçamentos definidos com número antes de construir
- [ ] Conta de guardanapo feita e registrada no Design Doc
- [ ] Nenhuma consulta dentro de laço
- [ ] Índice em toda coluna de filtro, junção e política de RLS
- [ ] Toda listagem paginada com limite máximo
- [ ] Imagens otimizadas, dimensionadas e sob demanda fora da primeira dobra
- [ ] Trabalho pesado fora do caminho do usuário
- [ ] Testado com volume de 1 ano
- [ ] Latência medida em p95/p99, não em média
- [ ] Toda otimização foi medida antes e depois
