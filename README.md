# César Tocha — Portfólio Dev Front-End

Landing page de portfólio pessoal desenvolvida como projeto final da disciplina de HTML e CSS.  
O site apresenta minhas habilidades, projetos e informações de contato, com foco em semântica, acessibilidade e performance.

---

## Como executar

Abra o arquivo `index.html` diretamente no navegador — nenhuma dependência ou servidor é necessário.

---

## Checklist de implementação

### 1. Estrutura Semântica Rigorosa (Módulo 01)
Utilizei exclusivamente tags semânticas HTML5:
- `<header role="banner">` para o cabeçalho fixo com navegação
- `<nav aria-label="...">` para o menu de links
- `<main id="main-content">` envolvendo todo o conteúdo principal
- `<section aria-labelledby="...">` para cada bloco temático (Hero, Sobre, Habilidades, Projetos, Contato)
- `<article>` para o texto da seção "Sobre"
- `<aside>` para as informações de contato alternativas
- `<figure>` e `<figcaption>` para imagens e ilustrações
- `<footer role="contentinfo">` para o rodapé

Isso garante uma estrutura compreensível para leitores de tela (NVDA, VoiceOver) e motores de busca.

---

### 2. Sistema de Design com Variáveis CSS (Módulo 02)
Todo o esquema visual está centralizado no bloco `:root {}` do `style.css`:

```css
:root {
  --color-bg:      #0f1117;
  --color-primary: #6366f1;
  --font-body:     'Inter', system-ui, sans-serif;
  --space-8:       2rem;
  /* ... */
}
```

Para trocar a identidade visual do projeto inteiro (cores, fontes, espaçamentos) basta editar esse único bloco — nenhuma outra linha precisa ser tocada.

---

### 3. Layout Híbrido — Flex & Grid (Módulo 03)
Combinação estratégica das duas ferramentas:

| Contexto | Técnica | Motivo |
|---|---|---|
| Header (logo + nav) | **Flexbox** | Alinhamento em eixo único, justificação entre extremos |
| Botões da hero (Demo / GitHub) | **Flexbox** | Alinhamento horizontal com `gap` |
| Seção Hero | **CSS Grid** (2 colunas) | Posicionamento de texto + card de código |
| Seção Sobre | **CSS Grid** (foto + texto) | Controle preciso de proporções |
| Grid de Habilidades | **CSS Grid** (`auto-fit`) | Grade responsiva sem media query |
| Grid de Projetos | **CSS Grid** (`auto-fit`) | Distribui cards automaticamente |
| Seção Contato | **CSS Grid** (form + aside) | Layout assimétrico fixo |
| Footer | **Flexbox** | Texto e link de volta ao topo lado a lado |

---

### 4. Interface Responsiva (Módulo 04)
Estratégia mobile-first com dois breakpoints:

- **≤ 900px (tablet):** hero, sobre e contato colapsam para coluna única; o card de código sobe acima do texto.
- **≤ 640px (mobile):** menu hamburger é ativado; botões ocupam largura total; projetos empilham em coluna única.

Uso de `clamp()` para tipografia fluida:
```css
font-size: clamp(1.875rem, 5vw, 3rem);
```

---

### 5. Microinterações de Feedback (Módulo 05)
- **Animações de entrada:** elementos começam com `opacity: 0` e `transform: translateY/translateX`. O `IntersectionObserver` adiciona a classe `.is-visible` quando o elemento entra na viewport.
- **Hover nos botões:** `translateY(-2px)` + `box-shadow` com brilho na cor primária.
- **Hover nos cards:** `translateY(-6px)` + destaque da borda em roxo.
- **Sublinhado animado no menu:** pseudo-elemento `::after` expande `width` de 0 a 100%.
- **Cartão de código flutuante:** `animation: float 4s ease-in-out infinite` cria um efeito de levitação suave.
- **`prefers-reduced-motion`:** todas as animações de transformação são desabilitadas para quem configurou movimento reduzido no sistema.

---

### 6. Curadoria de Código com IA (Módulo 06)
O componente de **formulário de contato** (`<form class="contact-form">`) foi gerado inicialmente com auxílio de IA e depois refinado manualmente:

**O que a IA gerou:**
- Estrutura básica dos campos `<input>`, `<textarea>` e `<button>`, com `label` associado por `for/id`.

**O que eu validei e ajustei:**
- Adicionei `aria-required="true"` e `aria-describedby` em cada campo para vincular as mensagens de erro ao campo correto para leitores de tela.
- Adicionei `role="alert"` e `aria-live="polite"` nos `<span>` de erro, fazendo leitores de tela anunciarem os erros automaticamente sem redirecionar o foco.
- Incluí `aria-invalid="true"` via JavaScript ao detectar campos inválidos.
- Substituí o `action` por JavaScript com validação client-side, pois não há back-end neste projeto.
- Ajustei o estilo do estado de erro (borda vermelha com `box-shadow`) para que a indicação seja visual e não dependa apenas da cor.

---

### 7. Dark Mode Nativo (Pesquisa)
Usei a media query `@media (prefers-color-scheme: light)` para sobrescrever as variáveis CSS quando o sistema do usuário está em tema claro:

```css
@media (prefers-color-scheme: light) {
  :root {
    --color-bg:   #f8fafc;
    --color-text: #0f172a;
    /* ... */
  }
}
```

O site padrão é escuro (dark-first). Ao detectar preferência por tema claro, todas as cores mudam automaticamente via variáveis — sem nenhuma classe extra no HTML.

---

### 8. Sticky Header e Scroll Snap (Pesquisa)
**Sticky header:**
```css
.site-header {
  position: sticky;
  top: 0;
  z-index: 100;
  backdrop-filter: blur(12px);
}
```
O header acompanha a rolagem sem sair do topo. O `backdrop-filter: blur` cria um efeito de vidro fosco sobre o conteúdo.

**Scroll Snap:**
```css
html { scroll-snap-type: y proximity; }
.scroll-section { scroll-snap-align: start; }
```
Com `proximity`, o snap se ativa apenas quando o usuário está próximo do início de uma seção, tornando a experiência suave sem prender o scroll bruscamente.

---

### 9. Otimização de Performance e Assets (Pesquisa)
- **WebP com fallback:** o elemento `<picture>` serve `avatar.webp` para navegadores modernos e cai para `.png` em navegadores antigos.
- **Lazy loading nativo:** `loading="lazy"` e `decoding="async"` em todas as imagens não visíveis inicialmente.
- **Font display swap:** `?display=swap` na URL do Google Fonts garante que o texto seja exibido com a fonte do sistema enquanto a fonte customizada carrega, evitando FOIT (Flash of Invisible Text).
- **Preconnect:** `<link rel="preconnect">` para os domínios do Google Fonts reduz o tempo de handshake da conexão.
- **CSS e JS embutidos/inline apenas o necessário:** nenhuma biblioteca de terceiros; todo o JavaScript é vanilla e minimalista.
- **`aspect-ratio` nas imagens:** evita layout shift (CLS) reservando o espaço antes do carregamento.

---

### 10. Acessibilidade Avançada com Teclado (Pesquisa)
- **`:focus-visible`:** mostra anel de foco apenas para navegação por teclado, sem interferir na aparência para usuários de mouse:
```css
:focus-visible {
  outline: 3px solid var(--color-primary);
  outline-offset: 3px;
}
:focus:not(:focus-visible) { outline: none; }
```
- **Botão hamburger acessível:** `aria-controls`, `aria-expanded` e `aria-label` explícitos; o estado é atualizado via JavaScript a cada clique.
- **Links externos:** `rel="noopener noreferrer"` em links para `_blank`; `<span class="sr-only">(abre em nova aba)</span>` anuncia para leitores de tela.
- **Formulário:** `aria-required`, `aria-invalid`, `aria-describedby` e `role="alert"` garantem que erros sejam comunicados sem depender de cor.
- **Classe `.sr-only`:** oculta visualmente texto auxiliar mantendo-o disponível para tecnologias assistivas.
- **`aria-hidden="true"`** em elementos puramente decorativos (ícones emoji, animações visuais).

---

## Tecnologias utilizadas
- HTML5 semântico
- CSS3 (Grid, Flexbox, Custom Properties, Animations)
- JavaScript vanilla (sem frameworks)
- Google Fonts — Inter + Fira Code
