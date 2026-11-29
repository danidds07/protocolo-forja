# Checklist Pré-Deploy

> Percorra inteiro antes de **toda** ida a produção. Sem pular por pressa.

## Antes

- [ ] `3-seguranca/checklist.md` percorrido e demonstrado.
- [ ] `4-construcao/code-review.md` aplicado ao diff completo.
- [ ] NFRs medidos e dentro do alvo (`1-descoberta/requisitos.md`).
- [ ] Todos os testes verdes na build limpa (não só na sua máquina).
- [ ] `tsc --noEmit` e lint sem erro.
- [ ] Build de produção compila e roda localmente.

## Ambiente

- [ ] Produção e teste completamente separados: banco, chaves, buckets, domínios.
- [ ] Nenhuma chave de teste apontando para produção — nem o contrário.
- [ ] Todas as variáveis de ambiente presentes no provedor (compare com a seção 8 do `7-memoria/gemini.md`).
- [ ] Segredos no cofre do provedor, não em arquivo versionado.
- [ ] Chave de serviço/admin usada apenas no servidor.

## Banco

- [ ] Migrations revisadas: são reversíveis? apagam alguma coluna com dado?
- [ ] **Backup feito imediatamente antes da migration.**
- [ ] Migration testada numa cópia dos dados de produção, não num banco vazio.
- [ ] RLS confirmado ativo em produção (não só em desenvolvimento).
- [ ] Índices criados também em produção.

## Deploy

- [ ] Plano de rollback escrito e **ensaiado** antes de precisar dele.
- [ ] Deploy em horário de baixo movimento, com alguém acompanhando.
- [ ] Domínio e certificado válidos; redirecionamento de HTTP → HTTPS ativo.

## Depois — primeiros 15 minutos

- [ ] Cadastro, login e logout funcionam **em produção**.
- [ ] O caminho principal do usuário funciona ponta a ponta, com dado real.
- [ ] Teste de Negação rodado contra **staging** — a suíte cria e edita registros,
      então não roda em produção nem exige credencial de produção no CI.
- [ ] Em produção, verificação somente-leitura: advisors de segurança do provedor
      sem alerta, e uma tentativa manual de leitura cruzada com duas contas descartáveis.
- [ ] Painel de erros sem novidade.
- [ ] Envio de e-mail transacional chegando (e não caindo em spam).
- [ ] Pagamento testado com o modo de teste do provedor, se houver.

## Observabilidade

- [ ] Rastreamento de erro ativo e reportando.
- [ ] Log estruturado, sem dado sensível.
- [ ] Alerta configurado para falha crítica, com destino que alguém realmente lê.
- [ ] **Pelo menos um alerta disparado de propósito e recebido.**
- [ ] Verificação de saúde (health check) respondendo.
- [ ] SLOs sendo medidos (`5-confiabilidade/slo-e-falhas.md`).

## Lançamento

- [ ] Estratégia definida: direto, canário ou bandeira — e justificada.
- [ ] **Ponto sem volta identificado** — a partir de quando não dá mais para reverter.
- [ ] Se há canário, os limites de cada etapa e o que observar entre elas estão escritos.
- [ ] Bandeira nova tem dono e data de remoção.

## Registro

- [ ] `7-memoria/progress.md` com a entrada do deploy: o que subiu, quando, o que observar.
- [ ] `6-entrega/runbook.md` atualizado com o que mudou na operação.
- [ ] Seção de ambiente do `7-memoria/gemini.md` atualizada.
- [ ] Versão marcada (tag) no repositório.

---

**Se algo der errado:** rollback primeiro, diagnóstico depois.
Investigar com o sistema fora do ar é a pior hora para aprender.
