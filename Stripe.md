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
| `getPlans` | — | `query allStripePrice(active: true)` | Planos e preços ativos |
| `createSubscription` | `p` = priceId, `c` = cupom (opcional) | `mutation createStripeSubscription` | `clientSecret` |
| `validateStripeCoupon` | `p` = priceId, `c` = cupom | `mutation validateStripeCoupon` | `isValid`, `discountAmount`… |
| `startChatbotTrial` | `p` = priceId | `mutation startChatbotTrial` | `chatbotTrialEndsAt`, `started` |
| `getSubscriptionActive` | `p` = id da conta, `t` = tipo de assinatura (opcional) | `query allAccount(id)` | Assinatura ativa da conta |
| `removeSubscription` | `p` = subscriptionId | `mutation deleteStripeSubscription` | Cancela no fim do período |
| `removeSubscriptionImmediately` | `p` = subscriptionId | `mutation deleteStripeSubscriptionImmediately` | Cancela na hora |

Quem usa: `components/organisms/PaymentSystem.js`, `components/organisms/componentsUserPage/PlansAndPayment.js`, `pages/prices.js` e `pages/chatbot-lp.js`.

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

Os dados do cartão vão direto do navegador para o Stripe, sem passar pelo website ou pelo backend.

## Webhooks

O Stripe notifica o **backend**, não o website. O backend usa [dj-stripe](https://dj-stripe.dev/) (rotas em `/payment/`) e trata, em `backend/apps/account_payment/webhooks.py`:

- `customer.subscription.created`, `.updated`, `.deleted`, `.paused`, `.resumed`
- `customer.updated`
- `setup_intent.succeeded`

É nos webhooks que o backend libera ou remove o acesso: grupo do Google para o BD Pro e `has_chatbot_access` para o chatbot. Se um pagamento foi aprovado e o acesso não apareceu, o problema provavelmente está no webhook do backend, não no front-end.

## Testando

- Cartões de teste: [docs.stripe.com/testing](https://docs.stripe.com/testing). Exemplo: `4242 4242 4242 4242`, qualquer data futura e qualquer CVC.
- O fluxo de pagamento tem teste E2E em `next/cypress/e2e/payment.cy.js`, que usa `cypress-plugin-stripe-elements`. Veja [Testes com o Cypress](Testes-com-o-Cypress).

## Problemas comuns

### O formulário de pagamento não aparece (`clientSecret` vazio)

`/api/stripe/createSubscription` responde **200 com `null`** quando a mutation devolve `clientSecret: null`, porque a rota não repassa o campo `errors`. Para ver o motivo real, chame a mutation direto no backend com o token do usuário:

```graphql
mutation ($priceId: ID!, $coupon: String) {
  createStripeSubscription(priceId: $priceId, coupon: $coupon) { clientSecret errors }
}
```

Causa comum em staging: **"You cannot combine currencies on a single customer"**. O cliente no Stripe já tem assinatura ou fatura em outra moeda (por exemplo, BRL) e o `priceId` escolhido é de outra (por exemplo, USD). Use um preço na mesma moeda ou outro usuário de teste.

### `getPlans` registra erro 400 no log

É esperado. A rota tenta primeiro buscar os preços com o campo `currency` e, se o backend recusar, repete a busca sem ele. O erro 400 da primeira tentativa aparece no log, mas a resposta final vem correta.

### `getSubscriptionActive` responde 404

Significa que a conta não tem assinatura com `isActive: true` do tipo pedido (`t=bd_pro` ou `t=chatbot`). Assinaturas canceladas ou expiradas continuam na conta, mas inativas.
