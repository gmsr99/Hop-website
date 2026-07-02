# HOP — Website

Landing page estática do **HOP** (cuidados para coelhos), construída a partir do design de Figma "Oscar-website".

Site 100% estático — sem build, sem dependências. É só `index.html` + `styles.css` + `assets/`.

## Estrutura

```
index.html          — página única com todas as secções
styles.css          — estilos (paleta, layout, responsivo)
assets/img/         — imagens otimizadas para web (~2 MB)
assets/svg/         — cloud.svg (as restantes decorações são SVG inline no HTML)
assets/img/_src/    — originais em alta resolução do Figma (ignorados no deploy)
```

## Pré-visualizar localmente

```bash
# opção 1: abrir o ficheiro diretamente
open index.html

# opção 2: servidor local
npx serve .        # ou:  python3 -m http.server 3000
```

## Deploy no Vercel

Como é um site estático, o Vercel serve os ficheiros tal como estão (framework: **Other**, sem build).

**Opção A — Vercel CLI (mais rápido):**
```bash
npm i -g vercel
vercel          # primeira vez: faz login e cria o projeto (deploy de preview)
vercel --prod   # publica em produção
```

**Opção B — GitHub + Vercel:**
1. `git init && git add . && git commit -m "HOP website"`
2. Cria um repo no GitHub e faz push.
3. Em https://vercel.com/new importa o repo → Deploy.

**Opção C — Drag & drop:**
Arrasta a pasta do projeto para https://vercel.com/new (sem `_src`).

## Paleta

| | |
|---|---|
| Verde da marca | `#718736` |
| Verde-escuro (botões) | `#34432b` |
| Amarelo (sol) | `#fee81d` |
| Azul (nuvens) | `#9fd0ec` |
| Texto | `#1e1e1e` |
