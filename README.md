# 🍽️ FOTY — Food of the Year

Site pessoal de Juliana & Afonso que registra os **melhores restaurantes, bebidas, sobremesas e fast foods do ano**.

Acesse em: [afonsof.com/foty](https://www.afonsof.com/foty)

## Sobre

A cada ano, elegemos os top 5 de cada categoria com base nas experiências gastronômicas vividas ao longo do ano — no Brasil e no mundo. Cada vencedor tem foto, nome do prato, bandeira do país e link para o Google Maps.

**Categorias:**
- 🍛 Restaurante
- 🍰 Sobremesa
- 🧋 Bebida
- 🍔 Fast Food

## Stack

- **[Eleventy (11ty)](https://www.11ty.dev/)** — gerador de site estático
- **Sass/SCSS** — estilos, compilados pelo próprio Eleventy
- **Nunjucks** — template engine
- **GitHub Actions** — deploy automático para GitHub Pages

## Desenvolvimento

```bash
npm install
npm start     # servidor local com live reload em http://localhost:8080
```

## Build

```bash
npm run build   # gera o site em _site/
```

O deploy acontece automaticamente ao fazer push para `main`.

## Adicionando um novo ano

1. Abra `_data/winners.json`
2. Adicione um novo objeto ao array `years`:

```json
{
  "year": 2025,
  "categories": [
    {
      "id": "restaurante",
      "winners": [ ... ]
    },
    {
      "id": "sobremesa",
      "winners": [ ... ]
    },
    {
      "id": "bebida",
      "winners": [ ... ]
    },
    {
      "id": "fastfood",
      "winners": [ ... ]
    }
  ]
}
```

### Estrutura de cada vencedor

```json
{
  "place": 1,
  "name": "Nome do restaurante",
  "dish": "Nome do prato",
  "emoji": "🍜",
  "flag": "🇧🇷",
  "link": "https://maps.app.goo.gl/...",
  "image": "assets/items/nome-da-imagem.jpg"
}
```

| Campo   | Obrigatório | Descrição |
|---------|-------------|-----------|
| `place` | sim | Posição (1 a 5) |
| `name`  | sim | Nome do restaurante/estabelecimento |
| `dish`  | não | Nome do prato ou bebida |
| `emoji` | sim | Emoji fallback caso a imagem não carregue |
| `flag`  | não | Bandeira do país de origem |
| `link`  | não | URL do Google Maps |
| `image` | não | Caminho da imagem em `assets/items/` |

### Adicionando coordenadas

Para cada novo local com `link`, adicione as coordenadas em `_data/coordinates.json`:

```json
{
  "https://maps.app.goo.gl/...": [longitude, latitude]
}
```

## Estrutura do projeto

```
foty/
├── _data/
│   ├── winners.json       # dados dos vencedores por ano e categoria
│   └── coordinates.json   # coordenadas [lng, lat] de cada local
├── assets/
│   ├── items/             # fotos dos pratos
│   ├── main.scss          # estilos principais
│   └── logo.png / logo-share.png
├── _site/                 # output gerado (não commitar)
├── index.html             # template Nunjucks
├── eleventy.config.js     # configuração do Eleventy + SCSS
└── .github/workflows/
    └── deploy.yml         # CI/CD para GitHub Pages
```
