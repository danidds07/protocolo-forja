# Entrevista de Descoberta

> Não é formulário — é investigação. Faça o bloco 1 de uma vez só.
> Os blocos seguintes só nos pontos onde a resposta abriu incerteza.
> **Regra:** toda resposta vaga é insistida. Vagueza aqui vira bug depois.

---

## Bloco 1 — As 8 perguntas obrigatórias

Faça todas de uma vez, numa única interação.

**1. Estrela Guia**
O que a pessoa consegue fazer com esse app que hoje ela não consegue?
Uma frase. *Se tiver "e" no meio, o escopo está grande demais.*

**2. Dor atual**
Como isso é resolvido hoje? Planilha, WhatsApp, papel, na cabeça de alguém, nada?
*A solução atual sempre revela requisitos que ninguém pensa em pedir.*

**3. Atores**
Quem usa? Para cada tipo (visitante, cliente, operador, admin, sistema): o que ele pode
fazer e o que ele nunca pode ver.

**4. Objetos**
Quais são os substantivos do sistema? Como eles se relacionam?
*Pedido, Paciente, Projeto, Turma, Post — o vocabulário do negócio.*

**5. Fonte da verdade**
Onde os dados vivem hoje? Existe planilha, banco ou API com dados reais para ler,
migrar ou sincronizar? Quem é a autoridade quando duas fontes discordarem?

**6. Integrações**
Quais serviços externos entram — pagamento, e-mail, mensageria, IA, armazenamento?
As chaves já existem? Alguém já usou essa API antes?

**7. Regras duras**
O que o sistema **nunca** pode fazer?
*Ex: cliente nunca vê pedido de outro; não dá para cancelar depois de enviado;
não pode agendar dois no mesmo horário.*

**8. Sucesso e fracasso**
Como saberemos, em três meses, que isso deu certo? E qual seria o pior resultado
possível — perda de dado, vazamento, prejuízo, cliente perdido?
*Isso define onde vale gastar rigor.*

---

## Bloco 2 — Aprofundamento (só onde ficou incerto)

### Sobre volume e escala
- Quantos usuários no primeiro mês? E se der muito certo, no primeiro ano?
- Quantos registros da entidade principal por dia? Por mês?
- Existe pico? (fim do mês, segunda de manhã, campanha)
- *Cada resposta vira número no NFR.*

### Sobre dinheiro e risco
- Tem cobrança envolvida? Quem cobra, quando, e o que acontece se falhar no meio?
- Existe dado que, se vazar, causa dano real? (saúde, financeiro, documento, menor de idade)
- Tem prazo legal, contrato ou regulação envolvida?

### Sobre o ciclo de vida do dado
- Algum dado precisa ser apagado? Depois de quanto tempo?
- Alguma coisa precisa de histórico — quem mudou o quê, quando?
- Alguém precisa exportar? Em que formato, para onde?

### Sobre operação
- Quem vai operar isso no dia a dia? Qual o nível técnico dessa pessoa?
- Quando quebrar às 22h de um sábado, quem descobre e quem conserta?
- Existe processo manual que precisa continuar funcionando em paralelo?

### Sobre o já existente
- Existe sistema atual? Ele continua rodando junto ou é substituição?
- Tem identidade visual, logo, paleta, referência de site que a pessoa admira?
- Alguma restrição de tecnologia (hospedagem, provedor, política da empresa)?

---

## Bloco 3 — As perguntas que ninguém faz e sempre importam

Estas quase nunca são respondidas espontaneamente, e cada uma já derrubou projeto:

1. **"O que acontece quando dois usuários fizerem isso ao mesmo tempo?"**
   Dois agendamentos no mesmo horário. Duas compras do último item.

2. **"Esse dado pode ser editado depois? Por quem? E o histórico importa?"**
   Editar um pedido pago não é o mesmo que editar um rascunho.

3. **"O que é 'apagar' aqui — some da tela ou some do banco?"**
   Quase sempre é o primeiro, e quase sempre a pessoa diz "apagar".

4. **"Se a integração de [pagamento/e-mail/IA] estiver fora do ar, o que o usuário vê?"**
   A resposta "não vai estar" está errada. Vai.

5. **"Alguém precisa de acesso que não é nem cliente nem admin?"**
   Suporte, contador, auditor, sócio. Costumam aparecer na semana do lançamento.

6. **"Existe algum caso em que a regra que você acabou de me dar tem exceção?"**
   Sempre existe. Melhor descobrir agora.

7. **"Se eu entregar metade disso em duas semanas, qual metade tem que ser?"**
   Revela a prioridade real, que raramente é a ordem em que foi contada.

---

## Como registrar

Não copie as respostas cruas. Traduza:

| Resposta da pessoa | Vira |
|---|---|
| Estrela Guia, escopo | `1-descoberta/requisitos.md` → visão + fora de escopo |
| Atores e o que cada um pode | `7-memoria/gemini.md` → matriz de permissões |
| Objetos e relações | `2-arquitetura/dominio.md` → entidades e invariantes |
| Regras duras | `2-arquitetura/dominio.md` → invariantes + testes obrigatórios |
| Volume, pico, prazo | `1-descoberta/requisitos.md` → NFRs com número |
| Risco e dado sensível | `3-seguranca/threat-model.md` |
| Integrações | `2-arquitetura/design-doc.md` + `7-memoria/findings.md` |
| Operação e quem conserta | `6-entrega/runbook.md` |

**Ao final, devolva um resumo do que você entendeu e peça confirmação.**
Entender errado com confiança é pior que não entender.
