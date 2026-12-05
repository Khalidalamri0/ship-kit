# Pre-launch checklist

Run this before every release that real users will touch.

## Test like a stranger

- [ ] On a real phone, not the simulator or a laptop.
- [ ] On mobile data, not office Wi-Fi.
- [ ] Logged out, as a brand-new user, from the very first screen.
- [ ] **Inside the in-app browser** of the platform your traffic comes from (TikTok, Instagram, X, Snapchat). Many users never leave it, and it breaks things a normal browser does not.
- [ ] In Arabic and in English. Check RTL layout on every screen.
- [ ] On the smallest phone you support.

## The money path

- [ ] Complete a real purchase or subscription end to end with your own card.
- [ ] The payment methods your market actually uses are on (in Saudi: mada, Apple Pay, STC Pay, not only cards or bank transfer).
- [ ] The homepage or first screen shows the product and the price without scrolling.
- [ ] Failed payment shows a clear message and a way to retry.

## Reliability

- [ ] Every API route that returns user data checks the user is allowed to see it.
- [ ] No secrets in the app bundle or the repo. `.env` is gitignored.
- [ ] Error tracking is on, so you see crashes before users report them.
- [ ] Backend health check is green after deploy.

## Visibility

- [ ] Analytics fires for every step of the core funnel (see `templates/analytics-events.md`).
- [ ] Session recording or heatmaps are on for the first weeks. Watch at least 5 real sessions after launch.
- [ ] A dashboard with your one number at the top.

## Support

- [ ] A visible way to contact you (WhatsApp, email).
- [ ] Privacy policy and terms pages are live and linked.
