# Estratégia de Testes

> **Não persiga cobertura percentual. Persiga risco coberto.**
> 90% de cobertura em código trivial e 0% na regra de permissão é pior que 40% no
> lugar certo — porque dá uma sensação falsa de segurança.

---

## 1. A pergunta que define o que testar

> **"O que acontece se isto estiver errado e ninguém perceber?"**

| Resposta | Prioridade | Exemplo |
|---|---|---|
| Alguém vê dado de outro | **máxima** | política de RLS |
| Dinheiro errado | **máxima** | cálculo de total, estorno |
| Dado corrompido ou perdido | **máxima** | transição de estado, migration |
| Fluxo principal para de funcionar | alta | criar/pagar/entregar |
| Tela feia | baixa | espaçamento |
| Texto com typo | baixa | rótulo |

Comece de cima. Sempre.

---

## 2. Pirâmide — mais na base

```
        ╱ ponta a ponta ╲       poucos, só os fluxos que dão dinheiro
      ╱─────────────────╲
    ╱   integração        ╲     médio — onde as peças se encontram
  ╱─────────────────────────╲
╱      unidade                ╲ muitos, rápidos, baratos
```

| Nível | Testa | Quantidade | Velocidade |
|---|---|---|---|
| **Unidade** | regra pura, cálculo, transição de estado, validação | muitos | ms |
| **Integração** | consulta + banco real, RLS, API + validação | médio | s |
| **Ponta a ponta** | fluxo completo pelo navegador | poucos | min |

**Pirâmide invertida** (muitos testes de navegador, poucos de unidade) é lenta,
instável e cara de manter. Se você depende só de teste de navegador, cada erro
demora minutos para aparecer e não diz onde está.

---

## 3. O que testar em cada nível

### Unidade — a base
- Cálculo com dinheiro, data, quantidade, imposto, desconto
- **Transições de estado**: as permitidas funcionam, as proibidas são rejeitadas
- **Invariantes de domínio**: prove que não podem ser violadas
- Validação: entrada válida passa, cada tipo de inválida é rejeitada com o erro certo
- Formatação e transformação

### Integração — onde mora a maioria dos bugs reais
- **Políticas de RLS, pelo lado que nega** ← o mais importante do projeto
- Consulta com banco de verdade, incluindo o caso vazio
- Restrições do banco realmente impedem o estado ilegal
- Migration aplica e desfaz
- API: autenticação, autorização, validação, formato de erro
- Idempotência: a segunda chamada não duplica
- Concorrência: duas escritas simultâneas se comportam como o esperado

### Ponta a ponta — poucos e valiosos
Só os fluxos onde falhar é caro:
1. Cadastrar → entrar → fazer a ação principal
2. O fluxo que envolve dinheiro, do início ao fim
3. Recuperação de senha

Não teste variação de layout aqui. É caro e instável.

---

## 4. O Teste de Negação — obrigatório

> Escrito na Fase O, antes de qualquer funcionalidade. Roda para sempre.
> É a apólice de seguro do projeto inteiro.

```
Para CADA tabela com dado de usuário:

  test("usuário A não LÊ dado de B")
  test("usuário A não EDITA dado de B")
  test("usuário A não APAGA dado de B")
  test("usuário A não CRIA dado EM NOME de B")   ← o mais esquecido
  test("visitante não lê nada")
```

O quarto é o que a maioria dos projetos esquece: sem `with check` no `insert`,
o usuário não vê o dado alheio, mas cria dado em nome dele.

---

## 5. Casos de borda — a lista de sempre

Para toda entrada, percorra:

| Categoria | Casos |
|---|---|
| **Vazio** | string vazia, lista vazia, nulo, indefinido, formulário em branco |
| **Limite** | zero, um, o máximo, o máximo + 1, negativo |
| **Texto** | acento, emoji, aspas, `<script>`, quebra de linha, 10 mil caracteres, espaço no início/fim |
| **Número** | zero, negativo, decimal onde espera inteiro, número gigante, notação científica |
| **Data** | ontem, hoje, futuro distante, 29 de fevereiro, virada de ano, fuso diferente, horário de verão |
| **Concorrência** | dois cliques, duas abas, dois usuários, retentativa do provedor |
| **Estado** | já está no estado final, já foi apagado, foi editado por outro |
| **Rede** | tempo esgotado, resposta parcial, resposta 200 com corpo de erro |

Não teste todas em tudo. Teste as relevantes para aquele campo, e **sempre** teste
vazio e limite.

---

## 6. Como escrever um bom teste

**Estrutura: preparar → agir → verificar.** Visualmente separadas.

**O nome do teste é a especificação.**
```
❌ test("teste do pedido")
❌ test("deve funcionar")
✅ test("rejeita cancelamento de pedido já enviado")
✅ test("usuário A não consegue ler pedido do usuário B")
```
Quando ele falhar daqui a três meses, o nome precisa contar o que quebrou.

**Uma asserção conceitual por teste.** Teste que verifica cinco coisas falha e você
não sabe qual.

**Teste comportamento, não implementação.** Refatorar não deve quebrar teste.
Se quebra, o teste estava amarrado ao "como", não ao "o quê".

**Sem lógica dentro do teste.** Sem `if`, sem laço, sem cálculo — se o teste precisa
de lógica, ele mesmo pode ter bug.

**Teste independente.** Não depende de ordem nem de estado deixado por outro.

**Nomeie os dados.** `usuarioSemPermissao`, `pedidoJaEnviado` — não `user1`, `p2`.

---

## 7. Duplo de teste — use com parcimônia

| Tipo | Quando | Cuidado |
|---|---|---|
| **Real** | sempre que der | prefira o banco de verdade num container |
| **Falso** | implementação simples em memória | mantenha fiel ao real |
| **Simulação (mock)** | serviço externo caro ou lento | mock demais testa o mock |

**Nunca simule o seu próprio banco.** Um teste de RLS contra um banco simulado prova
exatamente nada. Use o banco de verdade, num ambiente de teste.

**Simule só a fronteira externa** — pagamento, e-mail, IA. E teste também o caso em
que ela falha.

---

## 8. Testes que valem por muitos

**Baseados em propriedade** — em vez de casos escolhidos a dedo, gere centenas e
verifique que uma propriedade sempre vale:
```
para qualquer lista de itens:
  total == soma dos subtotais
  total >= 0
  arredondamento nunca perde nem cria centavo
```
Excelente para cálculo com dinheiro e transformação de dados.

**Teste de regressão** — todo bug corrigido ganha um teste que falharia antes da
correção. Sem exceção. É a única forma de o bug não voltar.

**Instantâneo (snapshot)** — útil para saída complexa e estável (e-mail gerado,
JSON de exportação). Perigoso se você atualiza o instantâneo sem olhar — aí ele
só documenta o bug.

---

## 9. Testes instáveis

> Teste que falha às vezes é pior que teste inexistente: ele treina todo mundo a
> ignorar falha.

**Causas comuns:** espera fixa em vez de esperar a condição · dependência de ordem ·
data/hora real · aleatoriedade · estado compartilhado entre testes · rede de verdade.

**Regra:** teste instável é **consertado ou removido em 48h**. Nunca "roda de novo pra ver".

---

## 10. Portões de CI

Falha o build:
- [ ] Erro de tipo
- [ ] Aviso de lint
- [ ] Qualquer teste vermelho
- [ ] **Teste de Negação vermelho** (destaque próprio — é o mais crítico)
- [ ] Vulnerabilidade alta ou crítica em dependência
- [ ] Segredo detectado no diff
- [ ] Migration sem RLS na tabela nova (verificação automatizada, se possível)

Avisa mas não bloqueia:
- Cobertura caiu muito
- Tamanho do pacote cresceu além do orçamento
- Dependência desatualizada

---

## 11. Checklist por fatia

- [ ] Cada critério de aceite tem teste correspondente
- [ ] A regra de permissão é testada pelo lado que **nega**
- [ ] As invariantes envolvidas têm teste
- [ ] Transições de estado proibidas são testadas como rejeitadas
- [ ] Casos de borda relevantes cobertos
- [ ] Concorrência testada, se há escrita
- [ ] Falha da dependência externa testada
- [ ] Nenhum teste novo é instável
