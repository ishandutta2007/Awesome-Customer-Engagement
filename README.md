# Awesome-Customer-Engagement

## Top Customer Engagement Tools Ecosystem
**Curated List of SaaS Products & Open-Source GitHub Projects**
*Focused on Omnichannel Messaging, Journey Orchestration, Push & In-App Notifications, Behavioral Triggers & Lifecycle Marketing*
**Last updated: August 2026**

This repository tracks notable **SaaS platforms** and **open-source projects** for **Customer Engagement**. These tools enable product and marketing teams to orchestrate personalized, multi-channel campaigns (push, in-app, email, SMS, webhooks, and more), build event-triggered journeys, segment users, and drive retention and activation through real-time messaging.

**Examples** include Braze, CleverTap, MoEngage, Iterable, Insider, WebEngage, Leanplum, Airship, Emarsys, and Customer.io (the category leaders and widely adopted platforms).

**Open-source emphasis**: This section is heavily expanded with every major active project for self-hosting, multi-channel notification infrastructure, journey builders, push services, and marketing automation — ideal for product-led teams, privacy-conscious organizations, and companies that want full control over user data and messaging logic without per-MAU lock-in.

Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites / GitHub repos.

## Table of Contents
- [SaaS/Hosted Platforms](#saas-hosted-platforms)
- [Open-Source GitHub Projects](#open-source-github-projects)
- [How to Contribute](#how-to-contribute)
- [Disclaimer](#disclaimer)

## SaaS/Hosted Platforms
- **[Braze](https://www.braze.com/)**  
  Enterprise customer engagement platform offering sophisticated journey orchestration, real-time personalization, and multi-channel messaging (push, in-app, email, SMS, content cards) at scale.
- **[CleverTap](https://clevertap.com/)**  
  Mobile-first engagement and analytics platform with strong real-time segmentation, push delivery, in-app messaging, and retention tools.
- **[MoEngage](https://www.moengage.com/)**  
  AI-powered customer engagement platform focused on mobile and omnichannel campaigns, personalization, and analytics for consumer brands.
- **[Iterable](https://iterable.com/)**  
  Cross-channel marketing and customer engagement platform known for flexible data models, visual workflows, and scalable email/SMS/push orchestration.
- **[Insider](https://useinsider.com/)**  
  AI-driven personalization and engagement platform spanning web, mobile, email, SMS, and other channels with strong retail and e-commerce focus.
- **[WebEngage](https://webengage.com/)**  
  Omnichannel customer engagement platform with journey designers, segmentation, and multi-channel messaging for mid-market and enterprise teams.
- **[Leanplum](https://www.leanplum.com/)** (CleverTap ecosystem)  
  Mobile engagement and A/B testing platform historically strong in in-app messaging, push, and experimentation (now part of the broader CleverTap family).
- **[Airship](https://www.airship.com/)**  
  Mobile-centric customer engagement platform specializing in push notifications, in-app experiences, and lifecycle messaging.
- **[Emarsys](https://emarsys.com/)** (SAP)  
  Omnichannel marketing and customer engagement suite with strong personalization, automation, and enterprise integrations.
- **[Customer.io](https://customer.io/)**  
  Behavioral messaging platform popular with product-led growth teams for event-triggered emails, push, SMS, and in-app messages with transparent pricing.
- **[OneSignal](https://onesignal.com/)**  
  Widely used push notification and messaging platform with free tier and multi-channel capabilities (often compared as a lighter alternative).
- **[Klaviyo](https://www.klaviyo.com/)**  
  Leading engagement platform for e-commerce and DTC brands, especially strong in email and SMS automation.

## Open-Source GitHub Projects
- **[Novu](https://github.com/novuhq/novu)**  
  Leading open-source notification infrastructure. Unified API and workflow engine for in-app Inbox, email, SMS, push, and chat. Embeddable components, digests, preferences, and 60+ provider integrations. Highly popular for product and transactional messaging.
- **[Dittofeed](https://github.com/dittofeed/dittofeed)**  
  Open-source (MIT) customer engagement platform for automating transactional and marketing messages across email, SMS, mobile push, WhatsApp, Slack, and more. Developer-friendly alternative to Customer.io and similar tools with journey and segmentation features.
- **[Laudspeaker](https://github.com/laudspeaker/laudspeaker)**  
  Open-source customer engagement and product onboarding platform explicitly positioned as an alternative to Braze, OneSignal, Customer.io, Appcues, and Pendo. Visual journey builder, segmentation, multi-channel messaging (push, email, SMS, webhooks), and event-triggered flows.
- **[Parcelvoy](https://github.com/parcelvoy/platform)**  
  Open-source multi-channel marketing automation platform supporting data-driven emails, SMS, push notifications, journeys, segmentation, and campaigns. Self-hostable with modern architecture.
- **[listmonk](https://github.com/knadh/listmonk)**  
  High-performance, self-hosted newsletter and mailing list manager (single binary, Go + PostgreSQL). Excellent for email campaigns, transactional mail, and list management with a modern dashboard.
- **[Mautic](https://github.com/mautic/mautic)**  
  Mature open-source marketing automation platform with campaign builders, segmentation, lead scoring, email/SMS, landing pages, and multi-channel engagement capabilities.
- **[Chatwoot](https://github.com/chatwoot/chatwoot)**  
  Open-source customer engagement suite offering live chat, omnichannel inbox (web, email, WhatsApp, social), shared team inbox, and re-engagement tools — strong complement or alternative for conversational engagement.
- **[MagicPush](https://github.com/Magic-Push/MagicPush)**  
  Open-source push notification service for web, Android, and iOS with scheduling, tracking, and automation flows — positioned as a self-hosted OneSignal-style alternative.
- **[Chaskiq](https://github.com/chaskiq/chaskiq)**  
  Full-featured open-source messaging platform for marketing, support, and sales with live chat, bots, campaigns, onboarding tours, and multi-channel capabilities.

### Additional Strong Open-Source Options
- Notification and workflow engines built on top of **Novu** or custom Temporal/workflow systems.
- Self-hosted email stacks combining **listmonk** or **Mautic** with open MTAs.
- Product analytics platforms with engagement features (**PostHog** cohorts + webhooks triggering messaging).
- Emerging AI-native growth platforms and config-driven mobile engagement tools appearing on GitHub.
- Community journey builders and segmentation engines that integrate with open CDPs or warehouses.

**Frameworks for building custom systems**: Combine **Novu** (or **Dittofeed** / **Laudspeaker**) as the core multi-channel messaging and journey layer with **listmonk** or **Mautic** for email strength, **Chatwoot** for conversational channels, and open analytics (PostHog or similar) for behavioral triggers — creating a fully owned, privacy-friendly customer engagement stack.

## How to Contribute
1. Fork the repo.
2. Add/edit entries in `README.md` (follow existing format).
3. Include: name, link, 1–2 sentence description, and whether it's SaaS or open-source.
4. Submit PR with a short explanation.

Star the repo if you find it useful!

## Disclaimer
- This is a **community-curated** list — not exhaustive and not an endorsement.
- Customer engagement tools should be evaluated for deliverability, data privacy (GDPR/CCPA), channel reliability, scalability of journeys, and total cost of ownership (including infrastructure for self-hosted options).
- Self-hosted open-source solutions require proper email authentication (SPF/DKIM/DMARC), push certificate management, data security, and ongoing maintenance.
---
**Made for product managers, growth engineers, marketing technologists, and anyone who wants open, controllable, and cost-effective customer engagement infrastructure.**
Let's make multi-channel messaging and lifecycle engagement more open, self-hostable, and free from per-user pricing lock-in.
