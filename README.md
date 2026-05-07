# IA no Dia a Dia

Material de treinamento interativo sobre uso de Inteligência Artificial no dia a dia da clínica — voltado para os setores de **Atendimento, Comercial e Marketing**.

O projeto é um conjunto de slides HTML estáticos construídos sobre [Reveal.js](https://revealjs.com/), com tema custom em tons de azul + bordô, animações em cascata e visão do apresentador própria.

---

## Estrutura

```
Apresentação I.A/
├── index.html                  ← Hub: menu de entrada com cards
├── styles.css                  ← Design system compartilhado (cores, fontes, componentes)
├── Modulo1_Conceitos.html      ← Conceitos essenciais
├── Modulo2_Aplicacao.html      ← Aplicação na clínica
├── Modulo3_Prompts.html        ← A ciência dos prompts (OCFT, Modo Roteiro)
├── Modulo4_Modelos.html        ← Modelos (ChatGPT/Claude/Gemini) e LGPD
└── Apresentacao_Completa.html  ← Treinamento integral em uma só sessão
```

---

## Como rodar

Não há build nem dependências para instalar. É só abrir o `index.html` em qualquer navegador moderno (Chrome, Edge, Firefox).

```bash
# Windows
start index.html

# macOS
open index.html

# Linux
xdg-open index.html
```

> **Dica:** se preferir servir via HTTP local (algumas funcionalidades como `iframe` na visão do apresentador funcionam melhor em `http://`), use:
> ```bash
> python -m http.server 8000
> # depois acesse http://localhost:8000
> ```

---

## Atalhos de teclado (Reveal.js)

| Tecla              | Ação                                                  |
| ------------------ | ----------------------------------------------------- |
| `Espaço` / `→`     | Avançar para o próximo slide ou fragmento             |
| `←`                | Voltar                                                |
| `F`                | Tela cheia                                            |
| `S`                | Abre a **visão do apresentador** (só na Apresentação Completa) |
| `Esc` / `O`        | Visão geral de todos os slides                        |
| `B` / `.`          | Pausar (tela preta)                                   |

---

## Visão do Apresentador

Disponível **apenas no arquivo `Apresentacao_Completa.html`**.

Apertando **S** durante a apresentação, abre uma segunda janela mostrando:

- O **próximo slide** ocupando 100% da largura (visualização grande para o apresentador antecipar o conteúdo)
- **Tempo decorrido** desde o início da sessão
- **Notas do slide atual** (se houver `<aside class="notes">…</aside>` dentro do `<section>`)
- **Progresso** (slide X de Y)

A janela do apresentador atualiza automaticamente conforme você avança. Não precisa de servidor, plugins extras nem instalação.

---

## Customização

### Cores e tipografia

Toda a paleta vive em [styles.css](styles.css) na seção `:root`. Variáveis principais:

```css
--primary: #60a5fa;        /* azul vibrante */
--baby-blue: #93c5fd;      /* azul bebê */
--cyan: #22d3ee;
--bordo: #991b1b;          /* vermelho bordô (destaques críticos) */
--green: #4ade80;
--orange: #fb923c;
--yellow: #fbbf24;
```

Mudar qualquer uma dessas variáveis reflete em todos os módulos automaticamente.

### Adicionar imagens

Cada espaço reservado para imagem é um bloco com classe `.img-slot`. Para inserir uma imagem real, troque o conteúdo do bloco por uma tag `<img>`:

```html
<!-- Antes -->
<div class="img-slot">
  <svg>…</svg>
  Espaço para imagem — descrição
</div>

<!-- Depois -->
<div class="img-slot">
  <img src="caminho/sua-imagem.jpg" alt="Descrição">
</div>
```

A imagem é automaticamente recortada e arredondada pelo CSS.

### Adicionar/editar slides

Cada slide é uma `<section>` dentro do `<div class="slides">`. Componentes prontos disponíveis:

| Componente              | Descrição                                                 |
| ----------------------- | --------------------------------------------------------- |
| `.cover-slide`          | Capa centralizada com gradiente no título                 |
| `.module-badge`         | Badge azul-bebê no topo do slide                          |
| `.pill`                 | Etiqueta pequena para categorizar (cor configurável)      |
| `.compare-grid` + `.compare-card.bad/.good` | Comparação lado a lado (ruim vs bom)   |
| `.feature-grid` + `.feature-card`           | Grid de cards com ícone + título + texto |
| `.prompt-box` (`good`/`bad`/`warn`/`tip`)   | Caixa de prompt com label colorido     |
| `.danger-grid` + `.danger-block`            | Blocos vermelho-bordô para alertas    |
| `.pros-cons` + `.pro/.con`                  | Cards de prós e contras (modelos)      |
| `.stat-card`            | Cartão de estatística com número grande em gradiente      |
| `.quote-block`          | Frase de impacto centralizada com gradiente               |
| `.glass-card`           | Card com vidro fosco (glassmorphism)                      |
| `.split` / `.split.flip`| Layout duas colunas (texto + imagem)                      |
| `.img-slot`             | Placeholder para imagem                                   |

### Animações em cascata

Adicione `class="fragment slide-up"` a qualquer elemento para que ele apareça em cascata (subindo) ao apertar espaço:

```html
<div class="feature-card fragment slide-up">…</div>
<div class="feature-card fragment slide-up">…</div>
<div class="feature-card fragment slide-up">…</div>
```

Outras animações disponíveis: `scale-in` e os fragments nativos do Reveal (`fade-in`, `fade-out`, `fade-up`, `highlight-current-blue` etc).

### Slide de impacto (grow → shrink)

Use `class="impact-slide"` na `<section>` com um `.impact-title` grande. Quando um `<p class="fragment impact-sub">` aparece, o título encolhe automaticamente:

```html
<section class="impact-slide">
  <h2 class="impact-title">A IA não substitui pessoas</h2>
  <p class="fragment impact-sub">Pessoas que usam IA substituirão pessoas que não usam.</p>
</section>
```

(Implementado via classe `.phase-2` adicionada por JS no evento `fragmentshown`.)

---

## Responsividade

- **≥ 1920px** (telas 4K/27"): fontes ampliadas via media query
- **768–1919px**: tamanho padrão dos slides (1280×800)
- **≤ 768px**: layouts em coluna única, fontes reduzidas
- **≤ 480px**: ajustes finos para celular

O Reveal.js está configurado com `width: 1280, height: 800, maxScale: 2.0`, o que permite que o slide ocupe a tela inteira em monitores grandes sem perda de qualidade.

---

## Tecnologias

- **HTML/CSS** puros (sem build)
- **[Reveal.js 4.3.1](https://revealjs.com/)** via CDN (cdnjs)
- **Google Fonts** (Inter + JetBrains Mono) via `@import` em CSS
- **SVG inline** para ícones (sem dependências de fontes de ícone)

Nenhuma dependência precisa ser instalada — tudo é carregado via CDN.

---

## Conteúdo dos módulos

| Módulo | Tema | Slides |
| ------ | ---- | ------ |
| 1 — Conceitos | Amador vs avançado, alucinação, contexto como cura | 7 |
| 2 — Aplicação | Atendimento, Comercial, Marketing, Regra do Gerente | 6 |
| 3 — Prompts | Fórmula OCFT, Tokens, Modo Roteiro | 5 |
| 4 — Modelos | ChatGPT/Claude/Gemini (prós e contras), LGPD, mensagem final | 8 |
| Completa | Tudo unificado com divisores entre as partes | ~30 |
