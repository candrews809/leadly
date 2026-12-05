# Leadly

Lead generation for local-service businesses. Pick a market, pull every matching business in it, save the ones worth calling, find their contact email, and track which outreach converts.

I built Leadly to automate the prospecting work I was doing by hand.

## How it fits together

| Repo | Role |
|---|---|
| [leadly-backend](https://github.com/candrews809/leadly-backend) | API: accounts, lead pipeline, email finder, billing, conversion tracking |
| [leadly-outreach-engine](https://github.com/candrews809/leadly-outreach-engine) | Scheduled cold-email sender running on GitHub Actions |
| This repo | Product overview and documentation |

```
User ──> Leadly web pages ──> leadly-backend ──> Google Places (business search)
                                    │        ──> business websites (email finder)
                                    │        ──> Stripe (checkout, trials, webhooks)
                                    │        ──> Resend (notification email)
                                    └──> MongoDB (users, leads, conversions)

leadly-outreach-engine (GitHub Actions, scheduled) ──> sends and logs outreach
```

## Features

- **Market search:** query businesses by type and location through Google Places, then pull details for any result.
- **Lead pipeline:** save, list and delete leads per account.
- **Email finder:** scans a lead's own website for a contact address.
- **Plans and billing:** Stripe checkout with free trials; plan limits enforced server-side; payment events confirmed by signed webhook.
- **Conversion tracking:** a tracking pixel endpoint plus a metrics endpoint to see what turned into a sale.
- **Webhooks out:** each account can register its own webhook URL to receive new leads.

## Status

Working backend and onboarding flow. Built and maintained by [Cole Andrews](https://github.com/candrews809).
