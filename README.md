# Landing Page — Empréstimo com Bitcoin

Landing page estática de vendas para o curso **Empréstimo com Bitcoin** (Elídio Segundo).
Arquivo único (`index.html`), sem build step, pronta para hospedar em qualquer lugar.

## Como abrir localmente

```
open index.html
```

Ou abra pelo Live Server do VSCode se quiser hot-reload.

## Checklist antes de publicar

### 1. VSL (VTurb) — já integrada

A VSL do VTurb (`vid-68cead402d6fd371c793e045`) já está embedada dentro do bloco `<div class="vsl" id="vturb-player">` em `index.html`. Para trocar por outra VSL:

1. Atualize o `id` do `<vturb-smartplayer id="vid-XXXXXXXX">`
2. Atualize a URL do `s.src` do script para o novo player

### 2. Trocar o link dos CTAs

Todos os botões de compra têm `href="#"` ou `href="#checkout"`. Faça um **Find & Replace**:

| De | Para |
|---|---|
| `href="#"` (nos botões "Comprar com desconto") | URL do checkout da Hotmart |
| `href="#checkout"` (topbar + CTA motivacional + sticky mobile) | URL do checkout da Hotmart *ou* deixe como `#checkout` para rolar até a seção de preço |

CTAs que existem no arquivo:
- Topbar — "Quero acesso"
- Hero — "Garantir agora"
- Abaixo da VSL — "Quero garantir meu acesso"
- Motivacional — "Quero me libertar"
- Pricing — "Comprar com desconto" ← **principal**
- Última chance — "Comprar com desconto" ← **principal**
- Sticky mobile — "Quero acesso — R$ 149,90"

### 3. Trocar as imagens placeholder

Substitua os arquivos na pasta `assets/`:

- `assets/manhattan.jpg` — foto de Manhattan (proporção ~4:3 recomendada)
- `assets/autor.jpg` — foto do Elídio (quadrada, mínimo 400×400)
- `assets/og-image.jpg` — 1200×630 para compartilhamento em redes sociais

> Se os arquivos não existirem, o `onerror` inline mostra um fundo laranja/escuro — não quebra o layout.

### 4. Ajustar meta tags (SEO + Open Graph)

No `<head>`, procure o bloco `<!-- META -->` e revise:

- `<title>`
- `<meta name="description">`
- `<meta property="og:*">` (título, descrição, imagem)

### 5. (Opcional) Adicionar pixel de rastreamento

Cole o pixel do Facebook / Google Tag Manager logo antes do `</head>` ou antes do `</body>`.

## Hospedagem

### Hotmart Pages
Faça upload do `index.html` + pasta `assets/` direto pelo painel.

### Vercel / Netlify / Cloudflare Pages
Arraste a pasta inteira para o drag-and-drop do painel. Deploy em segundos.

### GitHub Pages
```
git init && git add . && git commit -m "init"
# Crie um repo no GitHub e faça push
# Settings → Pages → Deploy from branch → main
```

## Estrutura

```
.
├── index.html      # página única (HTML + CSS inline + JS mínimo)
├── assets/         # imagens
│   ├── manhattan.jpg
│   ├── autor.jpg
│   └── og-image.jpg
└── README.md
```

## Testes recomendados

- **DevTools → Device Toolbar:** iPhone SE, iPhone 14 Pro, iPad, Desktop 1440px
- **Lighthouse (mobile):** meta Performance ≥ 95
- **Teclado:** Tab percorre CTAs, Enter/Espaço abre FAQ
- **VSL:** confirme que o embed do VTurb preenche 16:9 em todos os breakpoints

## Paleta de cores (tokens CSS)

```css
--bg:       #FFFFFF    /* fundo */
--bg-alt:   #FAF7F2    /* seções alternadas */
--bg-dark:  #0F0F10    /* faixas de contraste */
--accent:   #F26B1A    /* laranja CTA */
--accent-2: #D95A10    /* laranja hover */
--gold:     #F7931A    /* amarelo-bitcoin */
```

Editáveis no topo do `<style>` em `index.html`.
