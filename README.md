# SoulUp — Gamificação que recompensa atitudes sustentáveis

A **SoulUp** é uma plataforma de gamificação sustentável que transforma atitudes ecológicas individuais em impacto coletivo mensurável. Cada ação (reciclar, usar transporte limpo, economizar água ou energia) é enviada, validada e convertida em pontos, ranking e recompensas.

Projeto da equipe **NextCode** (turma 1TDSPO, Análise e Desenvolvimento de Sistemas — FIAP), desenvolvido para o Challenge do 2º semestre.

**[Acessar a aplicação](https://challenge-soul-up-2-semestre.vercel.app)**

![Página inicial da SoulUp](docs/prints/home.jpg)

## O problema

Muitas pessoas já praticam ações sustentáveis, mas não enxergam o impacto acumulado dessas atitudes nem recebem incentivo para continuar. A SoulUp reconhece cada ação, pontua e soma tudo numa visão coletiva de sustentabilidade.

## Funcionalidades

| Página | Rota | O que faz |
| --- | --- | --- |
| Início | `/` | Propósito da SoulUp, o problema da invisibilidade das ações e os indicadores da plataforma |
| Sobre | `/sobre` | Informações institucionais e conceituais da solução |
| Plataforma | `/plataforma` | Simulador de pontuação: escolha as ações da semana e veja a nota de 0 a 100 |
| Validar ação | `/validar` | Envio de uma ação (link do vídeo) para validação, com o peso de cada tipo de ação |
| Ranking | `/ranking` | Classificação dos participantes pela pontuação, vinda da API |
| Usuários | `/usuarios` | Cadastro, edição e exclusão de participantes (CRUD na API) |
| Detalhe do usuário | `/usuarios/:id` | Dados e vídeos de um participante (rota com parâmetro) |
| Detalhe do vídeo | `/videos/:id` | Vídeo enviado, com validação e exclusão |
| Integrantes | `/integrantes` | Equipe NextCode |
| FAQ | `/faq` | Dúvidas frequentes |
| Contato | `/contato` | Formulário de contato |

## Telas

### Simulador de pontuação
![Simulador de pontuação com as ações disponíveis](docs/prints/plataforma.jpg)

### Validação de ação
![Formulário de envio de ação sustentável](docs/prints/validar.jpg)

### Equipe
![Página de integrantes da NextCode](docs/prints/integrantes.jpg)

### Celular
<img src="docs/prints/mobile.jpg" alt="Página inicial no celular" width="300">

## Tecnologias

| Tecnologia | Uso no projeto |
| --- | --- |
| [React 18](https://react.dev/) | Interface com componentes reutilizáveis |
| [TypeScript](https://www.typescriptlang.org/) | Tipagem estática (inclusive dos dados da API, em `src/types/api.ts`) |
| [Vite](https://vite.dev/) | Servidor de desenvolvimento e build |
| [React Router 6](https://reactrouter.com/) | Rotas, incluindo `useParams` e `useNavigate` |
| [Tailwind CSS 4](https://tailwindcss.com/) | Estilização e sistema visual |
| API Java (Spring Boot) | Usuários, vídeos e ranking, hospedada no Render |
| [Vercel](https://vercel.com/) | Hospedagem do front-end |

## Integração com a API

O arquivo [`src/services/api.ts`](src/services/api.ts) concentra as chamadas para a API Java (`https://challenge-java-sustent-game.onrender.com`):

- **Usuários:** listar, buscar, criar, atualizar e excluir (`/usuario`)
- **Vídeos:** listar, buscar, enviar, atualizar, validar e excluir (`/video`)

Em desenvolvimento, o Vite encaminha `/api` para a API (proxy). Em produção, o `vercel.json` faz o mesmo papel com um rewrite. Para chamar a API diretamente, crie um `.env` com `VITE_API_URL=<url da API>` (a API precisa liberar CORS).

> A API está no plano gratuito do Render e "dorme" quando fica sem uso. A primeira chamada pode levar alguns segundos; as telas mostram o estado de carregamento enquanto isso.

## Como rodar

Pré-requisito: [Node.js](https://nodejs.org/) 18 ou mais novo (vem com o npm).

```bash
git clone https://github.com/Rochagx/Challenge_SoulUp_2Semestre.git
cd Challenge_SoulUp_2Semestre
npm install
npm run dev
```

Abra o endereço mostrado no terminal (normalmente http://localhost:5173).

| Comando | O que faz |
| --- | --- |
| `npm run dev` | Servidor de desenvolvimento |
| `npm run build` | Verifica os tipos e gera a versão de produção em `dist/` |
| `npm run preview` | Serve o build de produção localmente |

## Estrutura

```text
src/
├── assets/        # Logos, fotos dos integrantes e imagens
├── components/    # Header, Footer, Layout, Button, Card, Modal, ApiStatus…
├── hooks/         # useDocumentMeta (título e descrição de cada página)
├── lib/           # Classes de estilo e funções de formatação
├── pages/         # Uma página por rota
├── services/      # api.ts: chamadas para a API Java
├── types/         # Tipos dos dados da API
├── App.tsx        # Rotas
└── main.tsx       # Ponto de entrada
```

## Equipe NextCode

| Nome | RM | LinkedIn | GitHub |
| --- | --- | --- | --- |
| Guilherme dos Santos Rocha | 570005 | [LinkedIn](https://www.linkedin.com/in/guilherme-rocha-tech/) | [@Rochagx](https://github.com/Rochagx) |
| Giovanni Della Crucce Azevedo Santana | 572752 | [LinkedIn](https://www.linkedin.com/in/giovanni-santana-7bb590249/) | [@giovannidcas](https://github.com/giovannidcas) |
| César Anastácio dos Anjos Ledres | 573833 | [LinkedIn](https://www.linkedin.com/in/c%C3%A9sar-ledres-679240318/) | [@cesarledres](https://github.com/cesarledres) |
| Caio Gonçalves Feixas | 569956 | [LinkedIn](https://www.linkedin.com/in/caio-gon%C3%A7alves-450008322/) | [@caiofeixas](https://github.com/caiofeixas) |
| Théo Caria Gonçalves | 572914 | [LinkedIn](https://www.linkedin.com/in/theo-caria-801834395/) | [@theo4321](https://github.com/theo4321) |

FIAP — Análise e Desenvolvimento de Sistemas, turma 1TDSPO · Av. Paulista, 1106, São Paulo, SP
