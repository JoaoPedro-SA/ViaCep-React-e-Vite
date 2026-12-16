# ViaCep — React + Vite

Projeto de estudo front-end criado com Vite e React, com estrutura de páginas e roteamento simples.

## Estado atual do projeto

- Estrutura inicial Vite + React em `src/`
- Rotas simples em `src/pages` (Home, Atividade, NotFound)
- ESLint configurado (`eslint.config.js`)

## Tecnologias

- Vite (servidor de desenvolvimento e build)
- React
- React Router
- ESLint

## Como rodar localmente

Pré-requisito: Node.js 18 ou superior.

```bash
npm install
npm run dev
```

Por padrão, o Vite abre em `http://localhost:5173` (o terminal informa a porta se ela for diferente).

## Build e lint

```bash
npm run build
npm run preview
npm run lint
```

## Estrutura

- `index.html` — entrada da aplicação
- `src/main.jsx` — bootstrap do React
- `src/pages/` — páginas existentes (`Home.jsx`, `Atividade.jsx`, `NotFound.jsx`)
- `vite.config.js` — configuração do Vite
