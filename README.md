# clone-tabnews

Projeto de estudo: um clone do [TabNews](https://www.tabnews.com.br) feito com Next.js.

## Tecnologias

- [Next.js](https://nextjs.org) (Pages Router) e React
- PostgreSQL 16, rodando em Docker
- [Jest](https://jestjs.io) para os testes
- [Prettier](https://prettier.io) para a formatação do código

## Estrutura

```
infra/       configuração do banco (compose.yaml) e conexão (database.js)
pages/       páginas e rotas da API do Next.js
  api/v1/    endpoints da API
tests/       testes de integração
```

## Como rodar

Pré-requisitos: Node.js (versão em `.nvmrc`) e Docker.

```bash
nvm install
npm install
npm run dev
```

O `npm run dev` sobe o container do Postgres e inicia o Next.js em
`http://localhost:3000`. As variáveis do banco ficam em `.env.development`.

## Scripts

| Script                  | O que faz                                           |
| ----------------------- | --------------------------------------------------- |
| `npm run dev`           | Sobe o banco e inicia o servidor de desenvolvimento |
| `npm run services:up`   | Sobe o container do Postgres                        |
| `npm run services:stop` | Para o container sem removê-lo                      |
| `npm run services:down` | Para e remove o container                           |
| `npm run build`         | Gera o build de produção                            |
| `npm start`             | Roda o build de produção                            |
| `npm test`              | Roda os testes (com o servidor já rodando)          |
| `npm run test:watch`    | Roda os testes em modo watch                        |
| `npm run lint:check`    | Verifica a formatação com o Prettier                |
| `npm run lint:fix`      | Corrige a formatação com o Prettier                 |

## API

| Método | Rota             | Descrição                                 |
| ------ | ---------------- | ----------------------------------------- |
| GET    | `/api/v1/status` | Status da aplicação e conexão com o banco |

## Licença

MIT
