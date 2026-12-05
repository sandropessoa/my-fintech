# My Fintech | Tela de Início

Tela inicial da My Fintech, feita com HTML e Tailwind CSS, responsiva (mobile first) e sem JavaScript.

## Como abrir
Abra `dist/index.html` no navegador. O CSS já está gerado em `dist/css/styles.css`, então funciona sem internet.

## Estrutura (padrão do capítulo 7 da FIAP)
- `src/input.css`: arquivo de entrada do Tailwind (`@import "tailwindcss"`) e cores da identidade visual
- `dist/index.html`: a página
- `dist/css/styles.css`: CSS gerado pelo Tailwind (build). É ele que o HTML usa.

## Desenvolvimento
Precisa do Node.js.

```bash
npm install      # só na primeira vez (cria node_modules)
npm run build    # gera e fica atualizando dist/css/styles.css
```
