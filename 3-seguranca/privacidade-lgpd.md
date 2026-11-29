# Privacidade e LGPD

> A LGPD (Lei 13.709/2018) vale para qualquer sistema que trate dado de pessoa
> natural no Brasil. Não é assunto só de empresa grande: se o seu app guarda nome,
> e-mail, telefone ou CPF, ele está no escopo.
>
> **Isto é orientação de engenharia, não parecer jurídico.** Para projeto com dado
> sensível, exposição financeira relevante ou base grande, consulte um advogado.
> O que está aqui é o que cabe ao sistema fazer.

---

## 1. Inventário de dados pessoais

> Preencha na Fase F. Não dá para proteger o que você não sabe que tem.

| Dado | Categoria | Por que coletamos | Base legal | Retenção | Onde vive |
|---|---|---|---|---|---|
| nome | comum | identificar | execução de contrato | enquanto a conta existir | `cliente.nome` |
| e-mail | comum | login e comunicação | execução de contrato | | |
| CPF | comum (identificador) | emissão fiscal | obrigação legal | 5 anos | |
| endereço | comum | entrega | execução de contrato | | |
| [saúde / biometria / etc] | **sensível** | | consentimento específico | mínima | |

**Dado sensível** (art. 5º, II) inclui saúde, origem racial, religião, opinião política,
vida sexual, dado genético e biométrico. Exige base legal mais restrita e cuidado maior.
**Dado de criança e adolescente** exige consentimento de responsável e tratamento no
melhor interesse do menor.

---

## 2. Minimização — a regra que mais protege

> A pergunta antes de cada campo de formulário: **"o que quebra se eu não coletar isto?"**
> Se a resposta for "nada", não colete.

- [ ] Todo campo coletado tem uma finalidade escrita na tabela acima.
- [ ] Nenhum campo é coletado "porque pode ser útil um dia".
- [ ] Dado que não é mais necessário é apagado ou anonimizado.
- [ ] Log não guarda dado pessoal além do necessário para investigar.
- [ ] Não enviamos a terceiros mais dado do que a integração exige.

**Dado que você não tem é dado que não vaza, não precisa de retenção, não aparece em
pedido de exclusão e não entra em relatório de incidente.**

---

## 3. Direitos do titular

A pessoa pode pedir. O sistema precisa conseguir atender.

| Direito | O que o sistema precisa saber fazer | Existe? |
|---|---|---|
| **Confirmação e acesso** | listar todo dado que temos sobre uma pessoa | ☐ |
| **Correção** | permitir editar dado incorreto | ☐ |
| **Portabilidade** | exportar em formato legível por máquina (JSON/CSV) | ☐ |
| **Eliminação** | apagar ou anonimizar, respeitando retenções legais | ☐ |
| **Informação sobre compartilhamento** | dizer com quem compartilhamos | ☐ |
| **Revogação de consentimento** | desfazer o que dependia só do consentimento | ☐ |

**Implementação prática mínima:** uma rota administrativa que, dado um id de usuário,
exporta tudo em JSON e outra que executa a exclusão/anonimização. Não precisa ser
autoatendimento na v1 — precisa **existir** e ser executável em tempo razoável.

**Anonimizar em vez de apagar** quando há obrigação legal de manter o registro:
substitua nome, e-mail e documento por valores irreversíveis, mantendo o registro
contábil ou estatístico.

---

## 4. Segurança exigida

A LGPD exige medidas técnicas adequadas. Na prática, para um app web:

- [ ] Transporte criptografado (HTTPS obrigatório, sem exceção)
- [ ] Senha com hash forte e salt
- [ ] Controle de acesso por papel, com o mínimo privilégio necessário
- [ ] RLS ativo — dado de um titular não é acessível por outro
- [ ] Dado crítico criptografado em repouso
- [ ] Log de acesso a dado sensível: quem acessou, o quê, quando
- [ ] Backup criptografado, com restauração testada
- [ ] Segredos fora do repositório e rotacionáveis

---

## 5. Compartilhamento com terceiros

> Todo serviço externo que recebe dado pessoal é um operador. Você continua responsável.

| Serviço | Que dado recebe | Para quê | Onde ficam os servidores | Tem contrato/DPA? |
|---|---|---|---|---|
| [e-mail transacional] | e-mail, nome | enviar confirmação | | ☐ |
| [pagamento] | | | | ☐ |
| [analytics] | | | | ☐ |
| [IA / LLM] | **o que exatamente?** | | | ☐ |

> **Atenção especial a serviços de IA:** mandar conteúdo do usuário para um modelo
> externo é compartilhamento de dado pessoal. Precisa de base legal, precisa estar na
> política de privacidade, e o dado precisa ser o mínimo necessário.

---

## 6. Transparência

- [ ] Existe política de privacidade acessível, em linguagem clara
- [ ] Ela lista: quais dados, para quê, com quem compartilhamos, por quanto tempo,
      como exercer direitos, e como falar com o responsável
- [ ] Consentimento, quando é a base legal, é **específico e destacado** — não escondido
      num "aceito os termos" genérico
- [ ] Cookie não essencial só depois de consentimento
- [ ] Existe canal para o titular exercer os direitos, e alguém responde

---

## 7. Retenção

| Dado | Prazo | O que acontece ao fim | Como é executado |
|---|---|---|---|
| conta inativa | [ ] | anonimizar | rotina agendada |
| log de acesso | [ex: 6 meses] | apagar | |
| dado fiscal | [ex: 5 anos] | manter | obrigação legal |
| backup | [ex: 30 dias] | expira automaticamente | |

**Retenção "para sempre" é o padrão preguiçoso e é o oposto do que a lei espera.**
Defina um prazo para cada linha.

---

## 8. Se vazar

Plano mínimo, escrito antes de precisar:

1. **Conter** — revogar chave, derrubar acesso, isolar.
2. **Avaliar** — que dado, de quantas pessoas, qual risco real.
3. **Registrar** — o que aconteceu, quando foi detectado, o que foi feito.
4. **Comunicar** — a ANPD e os titulares afetados quando houver risco ou dano relevante.
   A Resolução CD/ANPD nº 15/2024 fixa o prazo em **3 dias úteis contados da ciência**
   do incidente, por formulário próprio da ANPD, com conteúdo mínimo: descrição do
   incidente, dados e titulares afetados (número e categorias), data da ocorrência e
   da ciência, medidas técnicas de segurança adotadas antes e depois, riscos, e os
   contatos do encarregado.
   *Confirme o prazo e o formulário vigentes no site da ANPD antes de acionar —
   regulamento muda.*
5. **Corrigir** — post-mortem sem culpado e ações com dono e prazo.

Detalhes operacionais em `6-entrega/runbook.md`.

---

## 9. Checklist de fase

**Fase F:** inventário preenchido · base legal por dado · minimização aplicada ao
formulário · terceiros mapeados

**Fase O:** RLS ativo · HTTPS · segredos fora do repositório · log sem dado sensível

**Fase J:** exportação e exclusão testadas de verdade · log de acesso a dado sensível
funcionando · nenhum dado pessoal em log ou em mensagem de erro

**Fase A:** política de privacidade publicada · rotina de retenção agendada ·
plano de vazamento no runbook · encarregado (DPO) e canal de contato definidos
