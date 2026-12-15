# Website da Base dos Dados

Wiki do repositório [`basedosdados/website`](https://github.com/basedosdados/website): o front-end Next.js que serve [basedosdados.org](https://basedosdados.org) (pt), [data-basis.org](https://data-basis.org) (en) e [basedelosdatos.org](https://basedelosdatos.org) (es).

## Primeiros passos

- [Arquitetura](Arquitetura) — como o site é montado, de onde vêm os dados e como funciona a autenticação
- [Setup local](Setup-local) — qual backend usar e problemas comuns (o passo a passo está no [README](https://github.com/basedosdados/website/blob/main/README.md))
- [Fluxo de trabalho](Fluxo-de-trabalho) — Git Flow: uma branch, três PRs (`development`, `staging`, `main`), nunca squash
- [CONTRIBUTING](https://github.com/basedosdados/website/blob/main/CONTRIBUTING.md) — como publicar posts no blog

## Referência

- [CI/CD e deploy](CI-CD-e-deploy) — workflows, ambientes, variáveis, Helm e GKE
- [Internacionalização e domínios](Internacionalizacao-e-dominios) — traduções, os 3 domínios, ingress e rotas por idioma
- [Stripe](Stripe) — fluxo de pagamento e rotas `pages/api/stripe`
- [Estrutura do front-end](Estrutura-do-front-end) — pastas, atomic design, hooks, conteúdo, estilos e convenções
- [Rotas da API Next](Rotas-da-API-Next) — mapa de `pages/api/*` e o que cada rota chama no backend
- [Chatbot](Chatbot) — páginas, streaming de mensagens, rotas `pages/api/chatbot` e controle de acesso
- [Conteúdo editorial](Conteudo-editorial) — blog trilíngue, docs, estudos de caso, FAQs e termos por dentro
- [Testes A/B](Testes-AB) — `useABTestVariant`, testes em andamento e como medir
- [Eventos do GA](Eventos-do-GA) — `dataLayer` → GTM → GA4, catálogo de eventos e como adicionar um novo

## Testes

- [Testes](Testes) — testes unitários com Vitest, testes end-to-end com Cypress e boas práticas

## Wikis relacionadas

- [Backend](https://github.com/basedosdados/backend/wiki) — API Django/GraphQL consumida pelo website
