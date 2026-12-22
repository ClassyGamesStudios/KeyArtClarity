# Payments and rewards

How money comes in from developers and goes out to players. Draft, December 2026.
Numbers to play with live in the Lark sheet "Key Art Clarity - Unit Economics"
(Lark > 6 - Projects > Key Art Clarity).

## The model

- Developers buy credits. One simple price, no tiers, no subscription.
- Draft price: $1 per credit, 25 credits for one capsule test (one asset, 100 battles).
- Players earn XP for each vote and swap it for gift cards.
- Draft reward: XP worth 1 cent per vote, so a $5 Steam card is about 500 votes.
- Prices are before VAT.

## Money in: Stripe

Use **Stripe Checkout** (Stripe's hosted payment page). We never touch card
numbers, and Stripe gives us Apple Pay, Google Pay and fraud screening (Radar)
for free.

- Flow: developer picks an amount, goes to Checkout, pays, and a Stripe webhook
  (`checkout.session.completed`) adds the credits to their account. Credits are
  added only by the webhook, never by the redirect back to our site.
- Fees (Stripe UK standard pricing, checked Dec 2026): UK cards 1.5% + 20p,
  EEA cards 2.5% + 20p, other international cards 3.15% + 20p, plus 2% when
  Stripe converts currency. Disputes cost £20.
- The 20p fixed fee hurts small payments, so set a minimum purchase
  (for example $25).
- **Stripe Tax** (optional) works out and adds VAT at checkout: 0.5% per
  transaction with Checkout. Worth it once we sell to consumers or many countries.
  Ask the accountant before turning it on.

## Money out: Tremendous

[Tremendous](https://www.tremendous.com/pricing/) sends gift cards by email or
via its API.

- Free to use. Gift cards cost face value, with no platform or sending fee.
- Fund the account by bank transfer (free). Funding by card costs 3%.
- Catalogue has 2,000+ gift cards in 200+ countries, including Steam USD
  ($5, $10, $20, $25, $30, $50, $100, $150, $200) and European Steam cards.
  Check the live catalogue for the countries we need.
- PayPal and bank payouts cost 4-6%. Leave them off and offer gift cards only.
- Known issue: in November 2026 Tremendous listed Steam USD among cards with
  vendor delivery delays. Check catalog-status.tremendous.com before launch.
- Flow: player redeems XP in our app, we call the Tremendous API to send the
  card to their email, and we log the order ID against the redemption.

## Keeping it cheap to run

- **Bots and reward farming** are the main risk once XP turns into money.
  - Require Steam sign-in to earn XP (the app already has Steam OpenID).
  - Add Cloudflare Turnstile (free bot check) on sign-up and redemption,
    since the site is already on Cloudflare.
  - Cap XP per day and hold a new account's first redemption for a few days.
  - Flag accounts that vote faster than a human could or always pick the same side.
- **Email** (waitlist confirmations, receipts, reward notices): use Amazon SES,
  which the studio already has (eu-central-1).
- **Unredeemed XP** is margin. Set a minimum redemption ($5) and an
  XP expiry (for example 12 months) in the terms.
