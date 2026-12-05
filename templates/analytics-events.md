# Starter analytics plan

Track the funnel, not everything. Name events `object_action` in past tense.

## Core events

| Event | When it fires | Key properties |
| --- | --- | --- |
| `app_opened` | App launch or site load | `source`, `utm_campaign`, `is_first_open` |
| `screen_viewed` | Every screen/page | `screen_name` |
| `signup_started` | User taps sign up | `method` |
| `signup_completed` | Account created | `method` |
| `onboarding_step_completed` | Each onboarding step | `step_name`, `step_index` |
| `core_action_completed` | The one job your product exists for | depends on product |
| `checkout_started` | User begins paying | `value`, `currency`, `items` |
| `payment_completed` | Money received | `value`, `currency`, `payment_method` |
| `payment_failed` | Payment error | `error_code`, `payment_method` |

## The funnel to watch

`app_opened` → `signup_completed` → `core_action_completed` → `checkout_started` → `payment_completed`

The biggest drop between two steps is your next feature. Not the idea you are excited about.

## Also turn on

- Session recordings for the first weeks after launch.
- Rage-click and error tracking. Repeated taps on one spot usually mean something looks tappable and is not, or is broken on that device.
