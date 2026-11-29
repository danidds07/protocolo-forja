# Acessibilidade

> Alvo: **WCAG 2.1 nível AA** nos fluxos principais.
> Não é fase separada nem enfeite: é requisito, e a maior parte custa quase nada
> se for feita desde o começo — e muito se for remendada no fim.

---

## 1. Os quatro princípios

| Princípio | Significa | Falha típica |
|---|---|---|
| **Perceptível** | dá para perceber a informação | imagem sem alternativa, contraste baixo |
| **Operável** | dá para usar por qualquer meio | só funciona com mouse, foco invisível |
| **Compreensível** | dá para entender | erro genérico, ordem confusa |
| **Robusto** | funciona com tecnologia assistiva | `div` fazendo papel de botão |

---

## 2. Teclado — o teste mais rápido e mais revelador

> **Guarde o mouse e use o app inteiro.** Cinco minutos que encontram mais problemas
> que qualquer ferramenta automática.

- [ ] Todo elemento interativo é alcançável por `Tab`
- [ ] A ordem do `Tab` segue a ordem visual
- [ ] O foco é **sempre visível** — e bonito, não o contorno padrão apagado
- [ ] `Enter` e `Espaço` ativam botões
- [ ] `Esc` fecha modal, menu e painel
- [ ] Ao abrir modal, o foco entra nele; ao fechar, volta para quem abriu
- [ ] Foco fica **preso** dentro do modal aberto (não vaza para a página atrás)
- [ ] Nenhuma armadilha de foco: sempre dá para sair de qualquer componente
- [ ] Existe "pular para o conteúdo" antes da navegação longa
- [ ] Nada só funciona com hover ou arrastar — sempre há alternativa

---

## 3. Semântica

**Use o elemento certo.** É a decisão que resolve mais problema de acessibilidade
de uma vez só.

| Precisa de | Use | Não use |
|---|---|---|
| ação | `<button>` | `<div onClick>` |
| navegação | `<a href>` | `<div onClick>` |
| formulário | `<form>` | `<div>` com botão solto |
| lista | `<ul>` / `<ol>` | `<div>` repetido |
| tabela de dados | `<table>` com `<th>` | grade de `<div>` |

Um `<button>` nativo já vem com foco, ativação por teclado, papel anunciado e
estado desabilitado. Recriar isso num `<div>` dá trabalho e quase nunca fica completo.

**Cabeçalhos em hierarquia:** um `<h1>` por página, sem pular níveis.
Quem usa leitor de tela navega por cabeçalhos como quem lê um sumário.

**Marcos:** `<header>`, `<nav>`, `<main>`, `<footer>` — um `<main>` por página.

---

## 4. Formulários

- [ ] Todo campo tem `<label>` associado — **placeholder não é rótulo**
      (some quando a pessoa digita, e some da memória junto)
- [ ] Campo obrigatório é indicado em texto, não só com asterisco colorido
- [ ] Erro aparece **junto do campo**, descrito em texto, e é anunciado
- [ ] Erro diz o que fazer: "A data precisa ser futura", não "Inválido"
- [ ] Após erro, o foco vai para o primeiro campo com problema
- [ ] Campos relacionados agrupados em `<fieldset>` com `<legend>`
- [ ] `autocomplete` correto em nome, e-mail, telefone, endereço
- [ ] O tipo do teclado é adequado no celular (`type="email"`, `inputmode="numeric"`)
- [ ] O que a pessoa digitou é preservado quando dá erro

---

## 5. Contraste e cor

| Elemento | Mínimo |
|---|---|
| Texto normal | 4.5:1 |
| Texto grande (≥ 24px, ou 19px em negrito) | 3:1 |
| Ícone e borda que carregam informação | 3:1 |
| Indicador de foco | 3:1 contra o entorno |

- [ ] **Cor nunca é o único portador de significado.** Erro tem ícone e texto,
      não só vermelho. Gráfico tem padrão ou rótulo, não só cor.
- [ ] Texto sobre imagem tem sobreposição garantindo contraste no ponto mais claro
- [ ] Funciona em escala de cinza — teste com um filtro
- [ ] Texto desabilitado ainda é legível

---

## 6. Imagem e mídia

- [ ] Imagem informativa tem `alt` que **transmite a informação**, não descreve o arquivo
- [ ] Imagem decorativa tem `alt=""` — para o leitor pular
- [ ] Ícone sozinho como botão tem rótulo acessível
- [ ] Gráfico tem alternativa em texto ou tabela
- [ ] Vídeo tem legenda; áudio tem transcrição
- [ ] Nada toca sozinho; se tocar, dá para pausar

---

## 7. Movimento

- [ ] `prefers-reduced-motion` respeitado — anima menos ou não anima
- [ ] Nada pisca mais de 3 vezes por segundo (risco de convulsão)
- [ ] Carrossel e animação em laço podem ser pausados
- [ ] Nada se move sozinho por mais de 5 segundos sem controle

```css
@media (prefers-reduced-motion: reduce) {
  *, *::before, *::after {
    animation-duration: 0.01ms !important;
    animation-iteration-count: 1 !important;
    transition-duration: 0.01ms !important;
  }
}
```

---

## 8. Conteúdo dinâmico

- [ ] Mensagem que aparece sem recarregar (sucesso, erro, notificação) é anunciada
      com região dinâmica (`aria-live`)
- [ ] Estado de carregamento é anunciado, não só um girador visual
- [ ] Alteração de contexto (mudança de página, abertura de modal) é perceptível
- [ ] Rolagem infinita tem alternativa navegável por teclado

---

## 9. Toque e tamanho

- [ ] Alvo de toque de no mínimo 44×44px
      *(44px é a SC 2.5.5, nível **AAA** na WCAG 2.1. O mínimo AA de 24×24px só
      existe na WCAG 2.2, SC 2.5.8. Adotamos 44px como regra da casa — acima do exigido.)*
- [ ] Espaço suficiente entre alvos adjacentes
- [ ] Funciona com zoom de 200% sem quebrar nem exigir rolagem horizontal
- [ ] Funciona em retrato e paisagem
- [ ] Nada depende de gesto complexo sem alternativa simples

---

## 10. ARIA — a regra número um

> **A melhor ARIA é a que você não precisou escrever.**
> Um `<button>` nativo vence qualquer `role="button"` com `tabindex` e manipulador
> de tecla escritos à mão.

Quando precisar:
- `aria-label` para elemento sem texto visível
- `aria-describedby` para ligar campo à mensagem de erro
- `aria-expanded` em acordeão e menu
- `aria-live="polite"` em região que atualiza sozinha
- `aria-current="page"` no item ativo da navegação

**ARIA errada é pior que ARIA nenhuma** — ela mente para o leitor de tela.

---

## 11. Como testar

**Manual — 10 minutos, pega a maioria**
1. Navegue o fluxo principal só com teclado
2. Amplie a 200%
3. Ative `prefers-reduced-motion` no sistema
4. Aplique filtro de escala de cinza
5. Ouça uma tela com o leitor do sistema (VoiceOver / NVDA / Narrador)

**Automático — pega ~30%, não substitui o manual**
- Lighthouse (aba de acessibilidade)
- axe DevTools
- Verificador de contraste no design

---

## 12. Checklist de entrega

- [ ] Fluxo principal 100% operável por teclado
- [ ] Foco visível em toda parte
- [ ] Contraste conferido em todo texto
- [ ] Todo campo com rótulo real
- [ ] Erros descritos em texto e associados ao campo
- [ ] Alternativa em toda imagem informativa
- [ ] Cabeçalhos em hierarquia, um `<h1>` por página
- [ ] `prefers-reduced-motion` respeitado
- [ ] Zoom 200% sem quebrar
- [ ] Alvos de toque com 44px (regra da casa, acima do mínimo AA)
- [ ] Uma tela testada com leitor de tela de verdade
