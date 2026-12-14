# Econverse — Desafio Front-end

Implementação de uma interface de e-commerce baseada em um protótipo do Figma, com foco em fidelidade visual, componentização e experiência responsiva.

## Objetivo

Reproduzir a experiência de uma loja virtual, organizando a interface em componentes reutilizáveis e apresentando produtos de forma dinâmica.

## Funcionalidades

- Layout responsivo para desktop, tablet e dispositivos móveis.
- Cabeçalho com busca, navegação e categorias.
- Banner principal e vitrines de produtos.
- Carregamento de produtos a partir de um arquivo JSON.
- Modal de detalhes do produto com controle de quantidade.
- Estados de carregamento e tratamento de erros.
- Newsletter com validação e aceite de termos.
- Elementos de navegação e rodapé institucional.

## Tecnologias

- React
- TypeScript
- Vite
- Sass / SCSS Modules
- Fetch API
- JSON

## Organização

```text
src/
├── assets/
├── components/
│   ├── Banner/
│   ├── Brands/
│   ├── Categories/
│   ├── Footer/
│   ├── Header/
│   ├── PartnersBanners/
│   ├── ProductModal/
│   └── ProductShelf/
├── styles/
├── App.tsx
└── main.tsx
```

## Como executar

```bash
git clone https://github.com/Janinevbf/teste-front-end.git
cd teste-front-end
npm install
npm run dev
```

Para gerar a versão de produção:

```bash
npm run build
```

## Competências demonstradas

Desenvolvimento de interfaces com React e TypeScript, componentização, consumo de dados, gerenciamento de estados de interface, responsividade, estilização modular e atenção a detalhes de UI/UX.

## Status

Projeto de portfólio desenvolvido a partir de um desafio de front-end.