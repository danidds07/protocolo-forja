# Checklist de Design

> Fase A — acabamento. Aplicar **depois** que funciona, nunca antes.
> Meta: erradicar todo padrão genérico de IA.

## Sistema, não decoração

- [ ] Escala de espaçamento definida e respeitada (4/8/12/16/24/32/48/64/96). Nada de valor solto.
- [ ] Escala tipográfica com **contraste real** — título 3 a 5x maior que o corpo,
      não 1.2x. Timidez tipográfica é a marca registrada do template genérico.
- [ ] Máximo 2 famílias de fonte (3 se uma for monoespaçada para dados).
- [ ] Paleta fechada: 1 primária, 1 de acento, 1 fundo, 1 texto, mais tons neutros.
      A cor de acento aparece **pouco** — por isso ela funciona.
- [ ] Raio de borda consistente em todo o app. Um único sistema, sem misturar.
- [ ] Sombra vem de um sistema de elevação (2 ou 3 níveis), não improvisada por componente.

## Hierarquia

- [ ] Cada tela tem **uma** ação primária, visualmente óbvia.
- [ ] Ação secundária é claramente subordinada; destrutiva é claramente perigosa.
- [ ] O olho sabe para onde ir em menos de um segundo.
- [ ] Densidade de informação proposital: agrupamento por proximidade, não por caixinha.

## Movimento

- [ ] Toda animação tem propósito: orientar atenção ou dar continuidade espacial.
      Animação decorativa é ruído.
- [ ] Duração entre 150ms e 400ms. Mais que isso atrapalha; menos, ninguém percebe.
- [ ] Easing natural (`cubic-bezier`, `power2/3.out`), nunca `linear` para movimento de UI.
- [ ] Escalonamento (stagger) sutil: ~0.08s para texto, ~0.15s para blocos.
- [ ] Transição de estado é animada; aparecimento de conteúdo não pisca nem salta.
- [ ] `prefers-reduced-motion` respeitado.
- [ ] Toda animação tem limpeza no desmonte do componente (sem vazamento).

## Acabamento que separa profissional de genérico

- [ ] Textura sutil onde há área grande e chapada (ruído leve, gradiente com direção).
- [ ] Botão com micro-interação de peso: leve escala e/ou elevação no hover, com easing.
- [ ] Estado de foco visível e bonito — não o contorno padrão do navegador.
- [ ] Imagem real e bem escolhida. Nenhum placeholder cinza chega à entrega.
- [ ] Texto de interface escrito por gente: específico, curto, sem "Ops! Algo deu errado."
- [ ] Estado vazio é uma oportunidade, não um vácuo.
- [ ] Nada de alinhamento acidental: tudo se apoia numa grade.

## Acessibilidade — não é opcional

- [ ] Contraste ≥ 4.5:1 em texto normal, ≥ 3:1 em texto grande e em ícone informativo.
- [ ] Toda a interface é operável **só pelo teclado**, na ordem correta.
- [ ] Foco sempre visível.
- [ ] Rótulo em todo campo (rótulo de verdade, não só placeholder).
- [ ] Texto alternativo em imagem que carrega informação; `alt=""` em imagem decorativa.
- [ ] Cor nunca é o único portador de significado (erro tem ícone/texto, não só vermelho).
- [ ] Alvo de toque mínimo de 44×44px.
- [ ] Estrutura de cabeçalhos correta e hierárquica.

## Responsividade

- [ ] Desenhado a partir do celular, não espremido depois.
- [ ] Tipografia do herói reduz no mobile sem virar sopa.
- [ ] Cards empilham; tabela vira lista ou rola horizontalmente com indicação clara.
- [ ] Navegação colapsa para uma versão minimalista e utilizável com o polegar.
- [ ] Testado em 375px, 768px e 1440px.

---

**Teste final:** coloque a tela ao lado de um produto que você admira.
Se a diferença for óbvia, o trabalho não acabou.
