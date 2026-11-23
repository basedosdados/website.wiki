# Integração com Stripe

Como o website lida com assinaturas (BD Pro, chatbot) via Stripe. A lógica de negócio e a comunicação com a API do Stripe ficam no **backend**, na [wiki do backend sobre Stripe](https://github.com/basedosdados/backend/wiki/Stripe). O website só:

1. pede ao backend para criar a assinatura e recebe um `clientSecret`;
2. renderiza o formulário do Stripe com esse `clientSecret`;
3. confirma o pagamento direto com o Stripe, no navegador.

O website **não** usa `stripe-node` nem recebe webhooks.

## Componentes

```
navegador                       website (pages/api/stripe/*)          backend (GraphQL)             Stripe
───────────────────────────────────────────────────────────────────────────────────────────────────────────
PaymentSystem ── fetch ──────► createSubscription ── mutation ──────► createStripeSubscription ──► cria Subscription
              ◄── clientSecret ◄──────────────────── clientSecret ◄─────────────────────────────────┘
<Elements clientSecret>
  <PaymentElement/>
stripe.confirmPayment / confirmSetup ───────────────────────────────────────────────────────────────► processa
                                                                                    webhook ◄──────── eventos
                                                                       (dj-stripe, /payment/...)
```

## Chave publicável

O front-end usa só a **chave publicável** (`pk_...`):

```js
// components/organisms/PaymentSystem.js
const stripePromise = loadStripe(process.env.NEXT_PUBLIC_KEY_STRIPE)
```

- Localmente: `NEXT_PUBLIC_KEY_STRIPE` no `.env`. Use a chave de **teste** (`pk_test_...`) e um backend em modo teste (local ou staging).
- Em CI: secret `NEXT_PUBLIC_KEY_STRIPE` de cada GitHub Environment, passado como build-arg. Veja [CI/CD e deploy](CI-CD-e-deploy).
- A chave secreta (`sk_...`) fica **só no backend**.

## Rotas da API (`pages/api/stripe/`)

Todas leem o token do cookie (`req.cookies.token`) e chamam o GraphQL do backend com `Authorization: Bearer <token>`. Os IDs chegam na query string codificados em base64 (`btoa`) e são decodificados com `atob`.

| Rota | Parâmetros | Operação GraphQL | Retorno |
|---|---|---|---|
| `getPlans` | — | `query allStripePrice(active: true)` | Preços ativos com `productSlug`, `interval` e `region`, sem os produtos "empresas" |
| `createSubscription` | `p` = priceId, `c` = cupom (opcional) | `mutation createStripeSubscription` | `clientSecret` |
| `validateStripeCoupon` | `p` = priceId, `c` = cupom | `mutation validateStripeCoupon` | `isValid`, `discountAmount`… |
| `startChatbotTrial` | `p` = priceId | `mutation startChatbotTrial` | `chatbotTrialEndsAt`, `started` |
| `reactivateSubscription` | `p` = id da conta, `t` = tipo (`bd_pro`/`chatbot`), `pr` = priceId (opcional), `c` = cupom (opcional) | `mutation reactivateStripeSubscription` | `clientSecret` (SetupIntent), `ok: true` (reativou na hora) ou `400 { error }` com a mensagem do backend |
| `getSubscriptionActive` | `p` = id da conta, `t` = tipo de assinatura (opcional) | `query allAccount(id)` | `_id` da assinatura ativa do tipo pedido |
| `removeSubscription` | `p` = subscriptionId, **ou** `p` = id da conta + `t` = tipo | `mutation deleteStripeSubscription` | Cancela no fim do período |
| `removeSubscriptionImmediately` | `p` = subscriptionId | `mutation deleteStripeSubscriptionImmediately` | Cancela na hora |

Quem usa: `components/organisms/PaymentSystem.js`, `components/organisms/componentsUserPage/PlansAndPayment.js`, `pages/prices.js`, `pages/chatbot-lp.js` e `fetchChatbotPlan` em `utils.js`.

## Seleção de planos (`constants/stripePlans.js`)

Cada preço é identificado por **`productSlug` + `interval` + `region`**, nunca pelo `amount`. O valor muda quando alguém reprecifica no dashboard do Stripe, e selecionar pelo valor quebrava a escolha do plano.

| Chave | `productSlug` | `interval` |
|---|---|---|
| `bd_pro_month` | `bd_pro` | `month` |
| `bd_pro_year` | `bd_pro` | `year` |
| `bd_chatbot_month` | `chatbot` | `month` |
| `bd_chatbot_year` | `chatbot` | `year` |

- `selectPlans(edges)` resolve as 4 chaves a partir da resposta do `getPlans`. Ela é usada em `PlansAndPayment.js`, `prices.js` e `chatbot-lp.js`.
- `findPlan(edges, filtro, região, chave)` busca um preço só. `fetchChatbotPlan` usa essa função.
- A região vendida hoje é só `br` (`PlanRegion`). Todo Price no Stripe precisa ter o metadata **`region`**, senão ele não é encontrado.
- Sem nenhum preço compatível, `findPlan` registra um `console.warn` e devolve `undefined`. Com mais de um, avisa e usa o primeiro.

Para adicionar uma região ou um produto, crie os Prices no Stripe com `region` no metadata e ajuste `PlanKeys`/`planFilters`.

## Fluxo de pagamento (`PaymentSystem.js`)

1. Quando `plan` ou `coupon` muda, o componente chama `customerCreatPost(plan, coupon)`.
2. **Trial do chatbot:** se `enableChatbotTrial` estiver ativo, chama antes `/api/stripe/startChatbotTrial`. Se `trial.started`, o trial começa sem cartão: `clientSecret` vira `null`, `onSucess` é chamado e o formulário não é renderizado.
3. Se não houver trial, chama `/api/stripe/createSubscription`, que retorna o `clientSecret`. O backend devolve um destes dois:
   - `pi_..._secret_...`: **PaymentIntent**, para cobrança imediata;
   - `seti_..._secret_...`: **SetupIntent**, para salvar o cartão em cobranças futuras (por exemplo, com cupom de 100% ou trial).
4. O formulário é renderizado com `<Elements stripe={stripePromise} options={{ clientSecret, appearance }}>` e `<PaymentElement/>`.
5. No submit (`PaymentForm`):
   - se o `clientSecret` começa com `seti_`, usa `stripe.confirmSetup({ elements, redirect: 'if_required' })`;
   - caso contrário, usa `stripe.confirmPayment({ elements, redirect: 'if_required' })`.
6. O resultado chama `onSucess()` (status `succeeded`) ou `onErro()` (por exemplo, `card_declined`).

Com a prop `reactivation` (`{ userId, type, sendPrice }`), o passo 1 chama `/api/stripe/reactivateSubscription` no lugar de `createSubscription` e do trial. Veja [Reativação de assinatura](#reativação-de-assinatura).

Os dados do cartão vão direto do navegador para o Stripe, sem passar pelo website ou pelo backend.

## Reativação de assinatura

Quem tem assinatura do **chatbot** ou do **BD Pro** ainda `trialing`/`active`, mas com cancelamento agendado, pode desfazer o cancelamento. BD Pro Empresas fica de fora (o front não oferece a opção).

**Quando aparece** (`utils.js`):

- `canReactivateSubscription(user, product)`: o usuário tem a assinatura do produto e ela tem `canceledAt`. O backend preenche `canceledAt` tanto para `cancel_at` quanto para `cancel_at_period_end`.
- `getCampaignSubscriptionAction(user, product)`: decide o que fazer com um link de campanha (`/prices?checkout=...&coupon=...`). Sem assinatura → `checkout`; com cancelamento agendado → `reactivate`; com assinatura ativa sem cancelamento → `dismiss` (o link é ignorado).
- Nos cards de `PlansAndPayment.js`, o botão de cancelar (que ficava desabilitado) vira **"Continuar assinatura"**.

**Regras do checkout de reativação**:

- **Trial do chatbot**: mantém os dias grátis restantes, permite trocar mensal/anual (`canSwitchIntervalOnReactivation`) e **sempre** pede cartão (SetupIntent), mesmo que o Customer já tenha um salvo.
- **Assinatura paga**: mantém o intervalo atual (`getReactivationInterval`). Com cartão salvo, o backend reativa na hora e a rota devolve `ok: true`, sem formulário.
- Só manda `pr` (priceId) quando o intervalo pode mudar (`sendPrice`).
- Erros do backend (cupom de primeira compra, cupom de outro customer etc.) voltam para a etapa do plano, com a mensagem em vermelho (`onReactivationError`). As mensagens já vêm em português.
- Um cupom novo substitui o desconto que a assinatura já tinha.

**Depois do sucesso**: abre um modal próprio. Ao fechar, a página espera o webhook zerar o `canceledAt` (`reactivationReflectedInUserData`) antes de recarregar. No caminho com SetupIntent, quem reativa é o webhook `setup_intent.succeeded` do backend; até ele chegar, a assinatura continua com o cancelamento agendado.

Evento de GA: `subscription_reactivated` (veja [Eventos do GA](Eventos-do-GA)).

Limitação conhecida: `validateStripeCoupon` (a prévia de desconto) ainda não checa as restrições do promotion code, então pode mostrar o desconto de um cupom que a reativação vai recusar.

## Webhooks

O Stripe notifica o **backend**, não o website. O backend usa [dj-stripe](https://dj-stripe.dev/) (rotas em `/payment/`) e trata, em `backend/apps/account_payment/webhooks.py`:

- `customer.subscription.created`, `.updated`, `.deleted`, `.paused`, `.resumed`
- `customer.updated`
- `setup_intent.succeeded` (também finaliza a reativação quando o SetupIntent tem `metadata.action = "reactivate"`)

É nos webhooks que o backend libera ou remove o acesso: grupo do Google para o BD Pro e `has_chatbot_access` para o chatbot. Se um pagamento foi aprovado e o acesso não apareceu, o problema provavelmente está no webhook do backend, não no front-end.

## Testando

- Cartões de teste: [docs.stripe.com/testing](https://docs.stripe.com/testing). Exemplo: `4242 4242 4242 4242`, qualquer data futura e qualquer CVC.
- O fluxo de pagamento tem teste E2E em `next/cypress/e2e/payment.cy.js`, que usa `cypress-plugin-stripe-elements`. Veja [Testes](Testes).
- No CI, o Cypress roda contra o **staging deployado**, não contra o código do PR. Se o PR mexe nas rotas de Stripe, o teste só reflete a mudança depois que ela chega em `staging`. Para testar o código da branch, rode localmente com `NEXT_PUBLIC_BASE_URL_FRONTEND=http://localhost:3000`.
- O spec assina e cancela um BD Pro de verdade (modo teste) com o usuário do Cypress. O `before` cancela qualquer assinatura que tenha sobrado, usando `getSubscriptionActive` + `removeSubscriptionImmediately`.

## Problemas comuns

### O formulário de pagamento não aparece (`clientSecret` vazio)

`/api/stripe/createSubscription` responde **200 com `null`** quando a mutation devolve `clientSecret: null`, porque a rota não repassa o campo `errors`. Para ver o motivo real, chame a mutation direto no backend com o token do usuário:

```graphql
mutation ($priceId: ID!, $coupon: String) {
  createStripeSubscription(priceId: $priceId, coupon: $coupon) { clientSecret errors }
}
```

Causa comum em staging: **"You cannot combine currencies on a single customer"**. O cliente no Stripe já tem assinatura ou fatura em outra moeda (por exemplo, BRL) e o `priceId` escolhido é de outra (por exemplo, USD). Use um preço na mesma moeda ou outro usuário de teste.

### Um plano não aparece ou o preço fica vazio

Procure no console do navegador o aviso `Stripe price "<chave>" for region "br" not found`. Ele aparece quando nenhum preço ativo bate com `productSlug` + `interval` + `region`. Normalmente falta o metadata `region` no Price do Stripe, ou o `productSlug` está diferente. Se o aviso for de *matched N active prices*, existe mais de um preço ativo para a mesma combinação: desative o antigo no Stripe.

### `getSubscriptionActive` responde 404

Significa que a conta não tem assinatura com `isActive: true` do tipo pedido (`t=bd_pro` ou `t=chatbot`). Assinaturas canceladas ou expiradas continuam na conta, mas inativas.

### Cancelamento não encontra a assinatura

Sintomas: o botão de cancelar falha, ou o Cypress encontra o usuário de teste com BD Pro ativo e falha em cascata (não acha "BD Grátis" nem "Comparar planos").

Se o usuário do Cypress ficou com assinatura presa, rodar o spec localmente contra o staging faz o `before` cancelar a sobra.
