# Pipeline e Lançamento

> Deploy tem que ser rotina chata, não evento assustador.
> A diferença é feita na Fase O, quando o caminho até produção é construído antes
> de existir o que entregar.

---

## 1. Ambientes

| Ambiente | Para quê | Dados | Quem acessa |
|---|---|---|---|
| **Local** | desenvolver | falsos ou cópia anonimizada | você |
| **Prévia** | revisar cada mudança | falsos | quem revisa |
| **Produção** | usuários reais | reais | usuários |

**Regras:**
- Nenhuma credencial de produção fora de produção. Nunca.
- Nenhum dado real fora de produção — se precisar, anonimize antes de copiar.
- Prévia o mais parecida possível com produção. Divergência de ambiente é a origem
  clássica do "funcionava aqui".
- Cada ambiente com seu banco, suas chaves, seu bucket.

---

## 2. Integração contínua — desde o primeiro commit

```
push
 ├─ instala dependências (com lock)
 ├─ verificação de tipos          → falha bloqueia
 ├─ lint                          → falha bloqueia
 ├─ testes de unidade             → falha bloqueia
 ├─ testes de integração          → falha bloqueia
 ├─ TESTE DE NEGAÇÃO              → falha bloqueia (destaque próprio)
 ├─ auditoria de dependências     → alta/crítica bloqueia
 ├─ busca por segredo no diff     → qualquer achado bloqueia
 ├─ build de produção             → falha bloqueia
 └─ deploy de prévia              → link no pull request
```

**O portão de CI só vale se ninguém puder contorná-lo.** CI que pode ser ignorado
"só dessa vez" não é portão, é sugestão.

---

## 3. Trunk-based — ramos curtos

- Ramos de **um a dois dias**, não semanas.
- Fusão frequente na principal. Ramo longo gera conflito grande e revisão impossível.
- Trabalho grande vai atrás de **bandeira de funcionalidade**, não de ramo longo.
- A principal está **sempre entregável**.

---

## 4. Bandeiras de funcionalidade

> Separam **entregar código** de **liberar funcionalidade** — e essa separação é o que
> torna o deploy seguro.

```
if (bandeira("novo-checkout", usuario)) { novoFluxo() } else { fluxoAtual() }
```

**Use quando:** a mudança é grande, arriscada, precisa de liberação gradual, ou você
quer poder desligar em segundos sem fazer deploy.

**Disciplina obrigatória:**
- Toda bandeira nasce com **data de remoção**.
- Bandeira que ficou permanente virou configuração — renomeie e trate como tal.
- Máximo de ~10 bandeiras ativas. Acima disso, o número de combinações de estado
  do sistema fica impossível de testar.
- Registre no plano quem é o dono de cada bandeira.

---

## 5. Estratégias de lançamento

| Estratégia | Como | Quando usar |
|---|---|---|
| **Direto** | 100% de uma vez | mudança pequena e reversível |
| **Canário** | 5% → 25% → 50% → 100%, observando entre etapas | mudança relevante |
| **Bandeira** | código entregue desligado, ligado depois | funcionalidade grande |
| **Sombra** | roda em paralelo sem efeito, só compara | mudança em cálculo crítico |

**Entre cada etapa do canário, observe de verdade:** taxa de erro, latência,
métrica de negócio. Avançar sem olhar é lançamento direto com passos extras.

---

## 6. Deploy com migration — a sequência segura

> A regra que evita o incidente clássico: durante o deploy, a versão antiga e a nova
> rodam ao mesmo tempo.

```
1. Backup do banco
2. Migration EXPANSIVA (só adiciona; a versão antiga continua funcionando)
3. Deploy do código novo
4. Observar
5. Migration CONTRATIVA (remove o que ficou para trás) — em deploy posterior, dias depois
```

**Nunca** faça migration destrutiva no mesmo deploy do código que para de usar a
coluna. Se precisar reverter o código, o dado já foi.

---

## 7. Reversão

| Situação | Ação |
|---|---|
| Código quebrado | reverter para a versão anterior |
| Funcionalidade com problema | desligar a bandeira (segundos) |
| Migration expansiva | geralmente não precisa reverter |
| Migration contrativa | **restaurar backup** — por isso ela vem sempre depois |

**Regra de ouro:** estanque primeiro, entenda depois. Reverter e investigar com calma
é sempre melhor que depurar com o sistema fora do ar.

**O rollback precisa ter sido ensaiado** antes de precisar. Ensaie na Fase O.

---

## 8. Segredos

- Nos segredos do provedor, nunca em arquivo versionado
- Diferentes por ambiente
- Rotacionáveis — e você sabe como, em menos de 5 minutos
- Nenhum segredo em variável com prefixo público
- Busca por segredo no CI, bloqueando o merge

**Quando um segredo vazar:** revogue primeiro, investigue depois. Trocar a chave leva
minutos; descobrir se alguém usou leva horas.

---

## 9. Ponto sem volta

Em toda mudança, identifique explicitamente: **a partir de que momento não dá mais
para reverter?**

Exemplos: migration contrativa aplicada · e-mail disparado para a base · webhook
enviado a terceiro · dado antigo apagado · integração de pagamento migrada.

**Escreva isso no Design Doc** e trate tudo antes desse ponto como reversível
e tudo depois com cuidado redobrado.

---

## 10. Checklist do pipeline

- [ ] CI roda desde o primeiro commit
- [ ] CI bloqueia merge quando falha, sem contorno
- [ ] Teste de Negação é portão próprio no CI
- [ ] Busca por segredo ativa
- [ ] Prévia automática por pull request
- [ ] Produção com banco, chaves e bucket próprios
- [ ] Nenhuma credencial de produção fora de produção
- [ ] Rollback ensaiado
- [ ] Bandeiras com dono e data de remoção
- [ ] Migrations em expansão/contração
