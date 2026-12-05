# My web product stack

| Need | Choice | Why |
| --- | --- | --- |
| Marketing site or web app | Next.js on Vercel | Push to GitHub, it is live with a preview URL per branch. |
| Interactive product (configurators, calculators) | Next.js + client-side state, pricing logic on the server | Users get instant feedback; prices cannot be tampered with. |
| Database and auth | Supabase | Postgres, auth and storage in one project with row-level security. |
| Saudi verification | Authentica | OTP over SMS, WhatsApp or email, plus Nafath, through one API. |
| Payments | Stream | Payment links, subscriptions and installments, with ZATCA-ready invoicing. |
| Analytics | PostHog | Funnels, session recordings and rage-click detection in one tool. |
| Domain and DNS | Any registrar, pointed at the host | Connect early; SSL can take hours. |

## When to build vs. use a platform

- **Selling standard products?** Use a hosted store platform. Your edge is the offer, not the checkout code.
- **Selling something configurable or new?** Build it. That is where an AI-built product beats a template.
