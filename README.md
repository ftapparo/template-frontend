# Modelo Frontend

![Node](https://img.shields.io/badge/node-20%2B-339933?logo=node.js&logoColor=white)
![npm](https://img.shields.io/badge/npm-10%2B-CB3837?logo=npm&logoColor=white)
![React](https://img.shields.io/badge/react-18.3.1-61DAFB?logo=react&logoColor=000)
![TypeScript](https://img.shields.io/badge/typescript-5.8.3-3178C6?logo=typescript&logoColor=white)
![Vite](https://img.shields.io/badge/vite-5.4.19-646CFF?logo=vite&logoColor=white)
![TailwindCSS](https://img.shields.io/badge/tailwindcss-4.1.18-06B6D4?logo=tailwindcss&logoColor=white)
![Radix UI](https://img.shields.io/badge/radix--ui-primitives-161618)
![Vitest](https://img.shields.io/badge/vitest-3.2.4-6E9F18?logo=vitest&logoColor=white)

Modelo frontend para iniciar novos projetos com React + TypeScript, layout administrativo, tema padronizado e design system interno reutilizável.

## Sobre

Este repositório foi criado para ser uma base pública de novos projetos.  
Objetivo: acelerar setup inicial, manter consistência visual e permitir evolução com suporte a LLMs (Codex/Copilot).

## Como usar este modelo

Você pode usar de duas formas:

1. Clique em **Use this template** no GitHub para criar um novo repositório.
2. Faça um **Fork** deste repositório.

Depois, clone o repositório criado para sua máquina.

## Stack técnica (versões usadas)

- React `18.3.1`
- TypeScript `5.8.3`
- Vite `5.4.19`
- Tailwind CSS `4.1.18`
- Radix UI (`@radix-ui/*` na linha `1.x`)
- TanStack React Query `5.83.0`
- React Router DOM `6.30.1`
- Sonner `1.7.4`
- Vitest `3.2.4`

## Requisitos

- Node.js 20+
- npm 10+

## Instalação

```bash
npm install
```

## Execução local

```bash
npm run dev
```

## Build e pré-visualização

```bash
npm run build
npm run preview
```

## Scripts úteis

```bash
npm run lint
npm run test
npm run test:coverage
npm run test:ui
```

## Instruções para LLMs (Codex/Copilot)

Este projeto possui um guia oficial para assistentes de código:

- `docs/llm-style-guide.md` -> fonte única de verdade (tema, tipografia, tokens e reuso de componentes)
- `AGENTS.md` -> entrada para agentes
- `.github/copilot-instructions.md` -> entrada para GitHub Copilot (VSCode)

Se você alterar o padrão do projeto, atualize primeiro `docs/llm-style-guide.md`.

## Contribuições

Contribuições são bem-vindas para evoluir o modelo.

Fluxo recomendado:

1. Faça um Fork do projeto
2. Crie uma branch para sua melhoria (`feat/minha-melhoria`)
3. Commit suas alterações
4. Abra um Pull Request com descrição clara do que foi alterado

## Autor

Projeto mantido por **Flavio**.

Se você encontrou este repositório publicamente, pode usar como base para seus projetos.