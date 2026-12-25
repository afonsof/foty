# CLAUDE.md

Contexto técnico do projeto **foty** para o Claude Code.

## O que é este projeto

Site estático pessoal de Juliana & Afonso — um "Food of the Year" anual que lista os top 5 de cada categoria gastronômica (restaurante, sobremesa, bebida, fast food) por ano. Publicado em `afonsof.com/foty`.

## Stack

- **Eleventy 3.x** — SSG, processa Nunjucks + SCSS
- **Nunjucks** — template engine (usado no `index.html`)
- **Sass** — compilado via extensão customizada no `eleventy.config.js`
- **GitHub Actions** → **GitHub Pages** — deploy automático ao push em `main`
- Sem framework JS no frontend. HTML/CSS puro no output.

## Arquivos-chave

| Arquivo | Papel |
|---|---|
| `index.html` | Único template Nunjucks — itera sobre `winners.years` |
| `_data/winners.json` | Fonte de dados principal — anos, categorias, vencedores |
| `_data/coordinates.json` | Coordenadas `[lng, lat]` indexadas pela URL do Google Maps |
| `assets/main.scss` | Estilos principais (entry point do SCSS) |
| `eleventy.config.js` | Config do Eleventy: passthrough de `assets/`, extensão SCSS |

## Convenções dos dados

### `_data/winners.json`

```
years[]
  year: number
  categories[]
    id: "restaurante" | "sobremesa" | "bebida" | "fastfood"
    winners[]
      place: number          # 1–5; pode haver empate (dois com place=2)
      name: string           # nome do estabelecimento
      dish?: string          # prato ou bebida específica
      emoji: string          # fallback visual se imagem falhar
      flag?: string          # emoji de bandeira do país
      link?: string          # URL Google Maps (maps.app.goo.gl)
      image?: string         # caminho relativo: "assets/items/nome.jpg"
      location?: string      # endereço textual (usado raramente)
```

- A categoria `id` controla o ícone exibido no template — não mudar os valores existentes.
- Empates são representados com o mesmo valor em `place` (ex: dois itens com `place: 2`).
- `image` tem prioridade sobre `emoji` no template.
- Imagens ficam em `assets/items/` e são copiadas para `_site/` via `addPassthroughCopy`.

### `_data/coordinates.json`

```
coordinates:
  "<url-google-maps>": [longitude, latitude]
```

- Indexado pela mesma URL usada em `winners.json`.
- Formato GeoJSON: longitude primeiro, depois latitude.

## Como o Eleventy processa o projeto

- `eleventy.config.js` registra extensão `.scss` → compila com `sass.compileString()` e emite `.css`.
- Arquivos SCSS com nome começando em `_` são ignorados (parciais).
- `assets/` é copiado integralmente para `_site/assets/`.
- O template `index.html` acessa `winners` diretamente (Eleventy injeta `_data/*.json` como variáveis globais pelo nome do arquivo).

## Comandos

```bash
npm start    # dev server com live reload (porta 8080)
npm run build  # build para _site/
```

## Deploy

Push para `main` dispara o workflow `.github/workflows/deploy.yml`:
1. Build com Node 20
2. Upload do artefato `_site/`
3. Deploy para GitHub Pages

Não há variáveis de ambiente nem secrets necessários.

## O que NÃO existe neste projeto

- Nenhum banco de dados ou backend
- Nenhum bundler (webpack, vite, etc.) — o Eleventy cuida de tudo
- Nenhum framework JS (React, Vue, etc.)
- Nenhum sistema de autenticação
- Nenhum arquivo de testes
