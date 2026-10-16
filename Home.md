# Website da Base dos Dados

Wiki do repositório [`basedosdados/website`](https://github.com/basedosdados/website): o front-end Next.js que serve [basedosdados.org](https://basedosdados.org) (pt), [data-basis.org](https://data-basis.org) (en) e [basedelosdatos.org](https://basedelosdatos.org) (es).

> Esta wiki está sendo reorganizada. Páginas marcadas com ⚠️ ainda descrevem uma versão antiga do projeto e serão reescritas.

## Primeiros passos

- [Arquitetura](Arquitetura) — como o site é montado, de onde vêm os dados e como funciona a autenticação
- [Setup local](Setup-local) — qual backend usar e problemas comuns (o passo a passo está no [README](https://github.com/basedosdados/website/blob/main/README.md))
- [Fluxo de trabalho](Fluxo-de-trabalho) — Git Flow: uma branch, três PRs (`development`, `staging`, `main`), nunca squash
- [CONTRIBUTING](https://github.com/basedosdados/website/blob/main/CONTRIBUTING.md) — como publicar posts no blog

## Referência

- [CI/CD e deploy](CI-CD-e-deploy) — workflows, ambientes, variáveis, Helm e GKE
- [Internacionalização e domínios](Internacionalizacao-e-dominios) — traduções, os 3 domínios, ingress e rotas por idioma
- [Stripe](Stripe) — fluxo de pagamento e rotas `pages/api/stripe`
- [Front-End](Front-End) ⚠️ — organização dos componentes e estilos

## Testes

- [Testes com o Cypress](Testes-com-o-Cypress) — testes end-to-end
- [Como fazer bons testes](Como-fazer-bons-testes) — checklist de testes manuais

## Wikis relacionadas

- [Backend](https://github.com/basedosdados/backend/wiki) — API Django/GraphQL consumida pelo website
