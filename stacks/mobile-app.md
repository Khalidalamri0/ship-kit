# My mobile app stack

Chosen for one thing: one person can build, ship and maintain it.

| Layer | Choice | Why |
| --- | --- | --- |
| App | Expo + React Native + expo-router | One codebase for iOS, Android and web. File-based routing the agent understands instantly. |
| Builds | EAS Build + EAS Submit | iOS builds in the cloud. No Xcode wrestling. TestFlight in one command. |
| Language | TypeScript (strict) | The type checker catches most of what the agent gets wrong. |
| Backend | Express on Railway | Push to GitHub, it deploys. Logs and env vars in one place. |
| Database | Postgres + Drizzle ORM | Schema in code, shared between app and server, migrations the agent can write. |
| Auth | Clerk | Phone/email OTP and sessions without building auth yourself. |
| Payments | RevenueCat | In-app subscriptions across iOS and Android without touching receipts. |
| Analytics | Mixpanel or PostHog | Funnels from day 1. PostHog adds session recordings. |
| AI features | OpenAI or Anthropic API, called from the server only | Keys never ship inside the app. |

## Rules I learned the hard way

- Never call AI or payment APIs directly from the app. Always through your server.
- Keep one `shared/` folder for types and schema so the app and server never disagree.
- Use a dev build from day 1 if you will need any native module.
- Store money as integers.
