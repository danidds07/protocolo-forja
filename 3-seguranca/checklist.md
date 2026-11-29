# Checklist de Segurança

> Rode na **Fase O** (seção A), na **Fase J** (tudo) e antes de **todo** deploy.
> Regra: não responda "acho que sim". **Demonstre.** Tente de fato quebrar.
> Antes deste checklist, o `3-seguranca/threat-model.md` já deve existir — ele diz onde olhar com mais atenção.

---

## A. Fundação — antes de qualquer funcionalidade

- [ ] **RLS ativo em toda tabela.** Inclusive nas "sem dado sensível". Sem exceção.
- [ ] Toda tabela tem política escrita a partir da Matriz de Permissões do `7-memoria/gemini.md`.
- [ ] Tabela sem política permanece **inacessível** (esse é o padrão correto, não um bug).
- [ ] **Teste de Negação existe e passa:** usuário A não lê, edita nem apaga dado de B.
      → Comprovado rodando de verdade, com dois usuários reais.
- [ ] A chave de serviço (`service_role` / admin) **nunca** aparece em código do cliente.
      Só em ambiente de servidor, e usada apenas onde RLS precisa ser contornado de propósito.
- [ ] `.env` está no `.gitignore`. `git log -p | grep -i "key\|secret\|token"` não retorna nada.

## B. Autenticação e sessão

- [ ] Senha com mínimo razoável e verificada contra listas de senhas vazadas, se disponível.
- [ ] Sessão expira. Logout invalida a sessão **no servidor**, não só no navegador.
- [ ] Recuperação de senha usa token de uso único, com prazo curto de validade.
- [ ] Limite de tentativas em login, cadastro e recuperação de senha.
- [ ] E-mail é confirmado antes de dar acesso a recurso sensível.
- [ ] Trocar de senha encerra as outras sessões.

## C. Autorização — o erro mais comum e mais caro

- [ ] **Toda** verificação de permissão acontece no servidor. Esconder o botão não é segurança.
- [ ] Teste manual: troque o id na URL / no corpo da requisição para um id de outro usuário.
      Precisa dar 403 ou 404, **nunca** 200 com o dado do outro.
- [ ] Rota de admin verifica papel no servidor a cada requisição, não uma vez no login.
- [ ] Usuário não consegue promover a si mesmo alterando um campo de papel/plano na requisição.
- [ ] Id sequencial exposto? Prefira uuid — id previsível convida a enumeração.

## D. Entrada — confiança zero

- [ ] Todo corpo de requisição, parâmetro de URL e webhook passa por schema de validação
      **antes** de tocar a lógica.
- [ ] Consultas parametrizadas ou ORM. Nenhuma string de SQL concatenada com valor do usuário.
- [ ] Conteúdo enviado pelo usuário é escapado na renderização. Nada de HTML cru sem sanitização.
- [ ] Upload: tipo verificado pelo conteúdo (não só pela extensão), tamanho limitado,
      armazenado fora da raiz pública, nome do arquivo sanitizado.
- [ ] Webhook de terceiro tem assinatura verificada. Sem assinatura válida, ignora.
- [ ] Redirecionamento nunca aceita URL arbitrária do usuário (lista de permissão apenas).

## E. Dados sensíveis

- [ ] **Preço, total, desconto, permissão e papel são recalculados no servidor.**
      Nada disso é aceito do cliente. Nunca.
- [ ] Senha com hash forte e salt (nunca em texto puro, nunca com hash rápido tipo MD5/SHA1).
- [ ] Log não contém senha, token, cartão, CPF nem corpo inteiro de requisição autenticada.
- [ ] Mensagem de erro para o usuário não vaza stack trace, nome de tabela ou versão de lib.
- [ ] Dado pessoal: sabe-se onde está, quem acessa, e existe caminho de exclusão.

## F. Rede e configuração

- [ ] HTTPS obrigatório, redirecionamento de HTTP ativo.
- [ ] Cookie de sessão com `HttpOnly`, `Secure`, `SameSite`.
- [ ] CORS restrito às origens conhecidas. Nada de `*` em rota autenticada.
- [ ] Cabeçalhos de segurança: `Content-Security-Policy`, `X-Content-Type-Options`,
      `Referrer-Policy`, `Strict-Transport-Security`.
- [ ] Limite de requisições nas rotas caras, públicas ou de autenticação.
- [ ] Variáveis com prefixo público (`NEXT_PUBLIC_*`) contêm **apenas** o que pode ser lido
      por qualquer pessoa na internet. Confira uma a uma.

## G. Dependências

- [ ] `npm audit` sem vulnerabilidade alta ou crítica.
- [ ] Versões travadas (`package-lock.json` versionado).
- [ ] Cada dependência nova foi conferida: é mantida? tem downloads? o nome está certo?
      (erro de digitação em nome de pacote é vetor de ataque real)

## H. Operação

- [ ] Backup automático ativo **e restauração testada de verdade** pelo menos uma vez.
- [ ] Exclusão é lógica antes de ser física, onde faz sentido.
- [ ] Existe alerta quando erro em produção dispara.
- [ ] Sabe-se como revogar uma chave vazada em menos de 5 minutos.

## I. Concorrência e integridade

- [ ] Operação que movimenta dinheiro tem chave de idempotência.
- [ ] "Não pode ter dois" é garantido por índice único, não por `select` antes do `insert`.
- [ ] Edição de formulário usa bloqueio otimista (versão) ou aceita conscientemente
      que a última escrita ganha.
- [ ] Contador usa `set n = n + 1`, nunca ler-somar-escrever.
- [ ] Escrita em mais de uma tabela está em transação.
- [ ] Efeito colateral externo (e-mail, webhook, cobrança) acontece **depois** do commit.

## J. Disponibilidade

- [ ] Toda chamada externa tem tempo limite explícito.
- [ ] Toda listagem tem `limit` — não existe consulta que pode retornar a tabela inteira.
- [ ] Rota cara tem limite de requisições.
- [ ] Upload tem limite de tamanho e de quantidade.
- [ ] Entrada com coleção tem número máximo de itens.
- [ ] Expressão regular sobre entrada do usuário não tem retrocesso catastrófico.

---

## Teste final: pense como atacante

Antes de liberar, tente de verdade cada um destes:

1. Entrar com a conta A e requisitar `/api/[recurso]/[id-do-recurso-do-usuario-B]`.
2. Alterar o preço no corpo da requisição de checkout para `1`.
3. Enviar `{"role": "admin"}` no cadastro ou na atualização de perfil.
4. Enviar `<script>alert(1)</script>` em todo campo de texto e ver se executa em algum lugar.
5. Enviar `' OR 1=1 --` em todo campo de busca.
6. Chamar o webhook diretamente, sem assinatura.
7. Subir um `.php` ou `.svg` com script embutido no campo de foto de perfil.
8. Repetir a mesma requisição de pagamento 5 vezes seguidas.
9. Abrir o painel de rede do navegador e procurar qualquer segredo no que trafega.
10. Disparar a mesma ação em duas abas ao mesmo tempo e ver se duplica.
11. Pedir uma listagem com `limite=999999`.
12. Deslogar em uma aba e continuar usando a outra.

**Passou nos doze sem sucesso do atacante?** Só então a Fase J está fechada.
Registre em `7-memoria/progress.md` que os doze foram executados, com a data.
