# ADR — Registro de Decisão Arquitetural

> Um arquivo por decisão, em `2-arquitetura/adr/`, numerado: `0001-escolha-do-banco.md`.
>
> **Quando escrever um ADR:** antes de implementar qualquer decisão que seja cara ou
> impossível de reverter. Escolha de banco, modelo de permissão, formato de dado que sai
> para terceiros, estratégia de autenticação, dependência no núcleo do sistema,
> convenção que vai se espalhar por todo o código.
>
> **Quando NÃO escrever:** decisões reversíveis. Nome de componente, cor, layout,
> ordem de campos. Decida rápido e siga.
>
> **Por que existe:** daqui a seis meses alguém — provavelmente você — vai olhar uma
> escolha estranha e pensar "por que fizeram assim?". Sem o ADR, essa pessoa desfaz a
> decisão e reencontra o problema que ela resolvia. O ADR é o que impede o projeto de
> andar em círculos.
>
> **ADR nunca é editado depois de aceito.** Mudou de ideia? Escreva um novo que
> substitui o anterior, e marque o antigo como substituído. O histórico do raciocínio
> é o valor.

---

# ADR-000X — [Título da decisão, em forma de escolha]

**Data:** [AAAA-MM-DD]
**Status:** proposta | **aceita** | substituída por ADR-000Y | descartada
**Decisores:** [ ]
**Relacionado a:** [design-doc / outros ADRs]

---

## Contexto

[Qual força nos obrigou a escolher. O que estava acontecendo, quais restrições existiam,
o que tinha que ser verdade. Escreva de forma que alguém sem contexto entenda por que
a decisão foi necessária.]

**Restrições que pesaram:**
- [ ]
- [ ]

---

## Decisão

> Em voz ativa e no presente: "Nós vamos usar X."

[A decisão, em uma ou duas frases claras.]

---

## Alternativas consideradas

### [Alternativa A]
- **A favor:** [ ]
- **Contra:** [ ]
- **Por que não:** [o motivo decisivo]

### [Alternativa B]
- **A favor:** [ ]
- **Contra:** [ ]
- **Por que não:** [ ]

---

## Consequências

### Positivas
- [ ]

### Negativas — o preço que estamos pagando
> Toda decisão tem custo. Se você não consegue nomear o custo, você não entendeu a decisão.

- [ ]
- [ ]

### O que fica mais difícil a partir de agora
- [ ]

### O que precisa ser verdade para essa escolha continuar certa
- [ ]

---

## Quando reconsiderar

[Condição concreta e observável, não "se as coisas mudarem".
Ex: "se passarmos de 500 mil linhas na tabela de eventos"
ou "se precisarmos de consulta geoespacial".]

---

## Como reverter, se precisarmos

[Quanto custaria desfazer isso, e por qual caminho. Se a resposta for "não dá",
escreva isso — é a informação mais importante do documento.]
