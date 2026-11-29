# Stack — Landing Page Cinematográfica

> Use quando o pedido for site de marketing, página de captura ou vitrine de marca.
> Aqui a Fase F encurta e a Fase A (acabamento) é o coração.
>
> ## ⚠️ Exceção explícita à Regra Zero
> **Neste perfil — e só neste — a Regra Zero e o Portão F do `PROTOCOLO.md` não se
> aplicam.** Não há Design Doc, ADR nem matriz de permissões: recebidas as 4 respostas,
> você constrói. O que continua valendo integralmente: os invariantes de código do
> protocolo, o Portão J adaptado no fim deste arquivo, e o `8-design/acessibilidade.md`.
>
> **Se a página tiver formulário que grava dado de pessoa** (lista de espera, contato,
> agendamento), ela deixa de ser só landing page: o formulário passa a exigir a Fase F
> mínima — onde grava, RLS na tabela, validação no servidor, e o inventário de
> `3-seguranca/privacidade-lgpd.md`. Defina isso antes de construir.

**Percurso F.O.R.J.A. adaptado:**
F = as 4 perguntas abaixo · O = scaffold + fontes + tokens · R = seções, uma a uma ·
J = responsividade, desempenho, acessibilidade · A = polimento + deploy

---

## Fase F — As 4 perguntas (uma única interação, sem acompanhamento)

1. **Qual é o nome da marca e o propósito em uma frase?**
   *ex: "Nura Health — medicina de longevidade de precisão guiada por dados biológicos."*
2. **Escolha uma direção estética** — um dos presets abaixo.
3. **Quais são suas 3 principais propostas de valor?** — frases curtas, viram os 3 cards.
4. **O que os visitantes devem fazer?** — o CTA principal.
   *ex: "Entrar na lista de espera", "Agendar consulta", "Iniciar teste grátis".*

Recebidas as respostas, **construa**. Sem discutir, sem confirmar de novo —
exceto sobre onde o formulário grava, se houver formulário.

---

## Presets Estéticos

Cada preset define paleta, tipografia, identidade e clima das imagens.

### A — Organic Tech · boutique clínica
- **Identidade:** ponte entre laboratório de pesquisa biológica e revista de luxo.
- **Paleta:** Musgo `#2E4036` · Argila `#CC5833` · Creme `#F2F0E9` · Carvão `#1A1A1A`
- **Tipografia:** Plus Jakarta Sans / Outfit · drama: Cormorant Garamond Italic · dados: IBM Plex Mono
- **Imagens:** dark forest, organic textures, moss, ferns, laboratory glassware
- **Frase do herói:** "[Substantivo conceitual] é a/o" + "[Palavra de poder]."

### B — Midnight Luxe · editorial sombrio
- **Identidade:** clube privado encontra ateliê de relojoeiro.
- **Paleta:** Obsidiana `#0D0D12` · Champagne `#C9A84C` · Marfim `#FAF8F5` · Ardósia `#2A2A35`
- **Tipografia:** Inter · drama: Playfair Display Italic · dados: JetBrains Mono
- **Imagens:** dark marble, gold accents, architectural shadows, luxury interiors
- **Frase do herói:** "[Substantivo aspiracional] encontra a/o" + "[Palavra de precisão]."

### C — Brutalist Signal · precisão bruta
- **Identidade:** sala de controle do futuro — densidade de informação, zero decoração.
- **Paleta:** Papel `#E8E4DD` · Vermelho Sinal `#E63B2E` · Off-white `#F5F3EE` · Preto `#111111`
- **Tipografia:** Space Grotesk · drama: DM Serif Display Italic · dados: Space Mono
- **Imagens:** concrete, brutalist architecture, raw materials, industrial
- **Frase do herói:** "[Verbo direto] a/o" + "[Substantivo de sistema]."

### D — Vapor Clinic · biotecnologia neon
- **Identidade:** laboratório de sequenciamento dentro de uma boate em Tóquio.
- **Paleta:** Vazio `#0A0A14` · Plasma `#7B61FF` · Fantasma `#F0EFF4` · Grafite `#18181B`
- **Tipografia:** Sora · drama: Instrument Serif Italic · dados: Fira Code
- **Imagens:** bioluminescence, dark water, neon reflections, microscopy
- **Frase do herói:** "[Substantivo de tecnologia] além da/o" + "[Palavra de limite]."

---

## Design System Fixo — nunca altere

**Textura**
- Sobreposição global de ruído via filtro SVG `feTurbulence` inline, opacidade `0.05`.
  Elimina o aspecto chapado de gradiente digital.
- Raios de `rounded-[2rem]` a `rounded-[3rem]` em todo contêiner. Nenhum canto vivo.

**Micro-interações**
- Botão com sensação magnética: `scale(1.03)` no hover com
  `cubic-bezier(0.25, 0.46, 0.45, 0.94)`.
- Botão com `overflow-hidden` e camada `<span>` de fundo deslizante na transição de cor.
- Link e elemento interativo ganham `translateY(-1px)` no hover.

**Animação**
- `gsap.context()` dentro de `useEffect`, sempre com `ctx.revert()` na limpeza.
- Easing: `power3.out` para entradas, `power2.inOut` para transformações.
- Stagger: `0.08` para texto, `0.15` para cards.

---

## Arquitetura de Seções — a estrutura não muda, só o conteúdo

**A. NAVBAR — "a ilha flutuante"**
Pílula `fixed`, centralizada. Transparente com texto claro sobre o herói; ao passar do
herói, transiciona para `bg-[fundo]/60 backdrop-blur-xl`, texto na cor primária e borda
sutil (`IntersectionObserver` ou ScrollTrigger). Logo em texto, 3–4 links, botão de acento.

**B. HERO — "a cena de abertura"**
`100dvh`, imagem de fundo do Unsplash conforme o clima do preset, com gradiente forte
da cor primária ao preto. Conteúdo no terço inferior esquerdo. Contraste tipográfico de
3 a 5x entre a linha sans bold e a linha serif itálica massiva. Entrada em fade-up
escalonado do GSAP (y: 40 → 0). CTA logo abaixo, na cor de acento.

**C. FEATURES — "artefatos funcionais interativos"**
Três cards derivados das 3 propostas de valor. Precisam parecer micro-interfaces de
software funcionando, não cards de marketing:

1. **Diagnostic Shuffler** — 3 cards sobrepostos que rodam a cada 3s com
   `array.unshift(array.pop())` e salto de mola `cubic-bezier(0.34, 1.56, 0.64, 1)`.
2. **Telemetry Typewriter** — feed monoespaçado que digita caractere a caractere,
   cursor piscando na cor de acento, rótulo "Live Feed" com ponto pulsante.
3. **Cursor Protocol Scheduler** — grade semanal (D S T Q Q S S) com cursor SVG animado
   que entra, move até um dia, clica (`scale(0.95)`), ativa a célula com a cor de acento,
   vai até "Salvar" e desaparece.

Todos: fundo na cor de fundo, borda sutil, `rounded-[2rem]`, sombra, título sans bold
e descrição curta.

**D. PHILOSOPHY — "o manifesto"**
Largura total sobre a cor escura. Textura orgânica em parallax com baixa opacidade.
Duas declarações contrastantes: *"A maioria da [indústria] foca em: [abordagem comum]"*
(neutro, menor) versus *"Nós focamos em: [abordagem diferenciada]"* (massivo, serif
itálica, palavra-chave na cor de acento). Revelação palavra a palavra por ScrollTrigger.

**E. PROTOCOL — "arquivo fixo de empilhamento"**
3 cards de tela cheia empilhando com `pin: true`. O card de baixo reduz para `0.9`,
recebe `blur(20px)` e opacidade `0.5`. Cada card tem sua animação própria em canvas/SVG:
(1) figura geométrica em rotação lenta, (2) linha laser varrendo uma grade de pontos,
(3) onda pulsante estilo EKG com `stroke-dashoffset`. Conteúdo: número do passo em
monoespaçada, título, 2 linhas de descrição.

**F. MEMBERSHIP / PRICING**
Três níveis, o do meio em destaque (fundo primário, CTA de acento, escala levemente
maior ou anel de destaque). Se preço não se aplica, vira uma seção "Comece agora" com
um único CTA grande.

**G. FOOTER**
Cor escura profunda, `rounded-t-[4rem]`. Grade com marca + slogan, colunas de navegação,
links legais. Indicador "Sistema Operacional" com ponto verde pulsante em monoespaçada.

---

## Requisitos técnicos

- **Stack:** React 19 · Tailwind CSS 3.4 · GSAP 3 com ScrollTrigger · Lucide React
- **Fontes:** Google Fonts via `<link>` no `index.html`, conforme o preset
- **Imagens:** URLs reais do Unsplash combinando com o clima do preset.
  **Nunca placeholder.**
- **Arquivos:** um `App.jsx` com os componentes juntos (divida em `components/` se
  passar de 600 linhas) e um `index.css` com Tailwind + ruído + utilitários.
- **Zero placeholder.** Todo card, rótulo e animação totalmente implementados.
- **Mobile-first:** cards empilham, tipografia do herói reduz, navbar comprime.

---

## Portão J adaptado (o que auditar aqui)

- [ ] Todas as imagens carregam de fato (nenhuma URL quebrada).
- [ ] Nenhuma animação vaza no desmonte (`ctx.revert()` em todo `useEffect`).
- [ ] `prefers-reduced-motion` respeitado.
- [ ] Contraste ≥ 4.5:1 — atenção especial a texto claro sobre imagem.
- [ ] Navegação completa por teclado, foco visível.
- [ ] Testado em 375px, 768px e 1440px.
- [ ] Formulário de captura com validação e estado de sucesso reais, não simulados —
      e o destino do dado definido (tabela com RLS, serviço de e-mail ou provedor externo).
- [ ] Nenhum trecho parece template: espaçamento intencional, contraste tipográfico real.

---

**Diretriz:** *não construa um site; construa um instrumento digital.
Cada rolagem intencional, cada animação com peso e profissionalismo.
Erradique todo padrão genérico de IA.*
