# Awesome-Email-Forwarding-Routing

## Top Email Forwarding & Routing Ecosystem

**Curated List of SaaS Products & Open-Source GitHub Projects**  
*Focused on Custom Domain Aliasing, Transactional Delivery & Self-Hosted Mail Routing*  
**Last updated: March 2026**

This repository tracks notable **SaaS platforms** and **open-source projects** for **Email Forwarding & Routing**. These tools help organizations receive and send email on custom domains—covering everything from free forwarding services that route `you@yourdomain.com` to an existing inbox, to transactional email APIs that deliver application notifications at scale, and self-hosted MTA stacks that put you in full control of the routing layer.

**Examples** include Cloudflare Email Routing, ImprovMX, Forward Email, Mailgun, SendGrid, Resend, Amazon SES, and Ovoo (the category leaders).

**Open-source emphasis**: This section highlights every major active project for self-hosted email aliasing, open-source MTA configuration, and community-driven mail routing—ideal for privacy-conscious users and teams seeking data sovereignty, avoiding per-email delivery fees, and maintaining full control over their mail flow. The open-source landscape is genuinely functional: **Ovoo** provides a self-hosted anonymous email aliasing service with a REST API and Postfix milter integration , while **Forward Email's free tier** offers unlimited inbound forwarding with regex filtering and webhook delivery .

Contributions welcome! Open an PR to add/update entries. Keep descriptions factual and link to official sites.

## Table of Contents
- [SaaS/Hosted Platforms](#saas-products)
- [Open-Source GitHub Projects](#open-source-github-projects)
- [How to Contribute](#how-to-contribute)
- [Disclaimer](#disclaimer)

## SaaS/Hosted Platforms

- **[Cloudflare Email Routing](https://developers.cloudflare.com/email-service/)**  
  **The most generous free inbound routing tier.** **Inbound emails are unlimited and free on both Workers Free and Paid plans** . **Outbound sending on Workers Free is limited to verified destination addresses only**—sending to any other recipient requires Workers Paid, which includes **3,000 emails/month then $0.35 per 1,000** . **Sends to verified destination addresses are free on every plan** and don't count toward the quota . Best for teams already on Cloudflare wanting unlimited inbound forwarding with a low-cost path to outbound sending.

- **[ImprovMX](https://improvmx.com/)**  
  **Free forwarding with strict daily limits and paid SMTP sending.** **Free: 500 emails/day receiving, 0 sending** . **Light: $50/year** covers up to 25 people with **150,000 emails/month receiving and 750/month sending** via SMTP . **Premium: $?** (paid) increases sending to 12,000/month; **Pro: 450,000 receiving / 60,000 sending**; **Enterprise: unlimited** . **Overage on paid plans: $1.80 per 1,000 emails** . Best for small teams wanting a low flat-rate forwarding plan with optional SMTP sending.

- **[Forward Email](https://forwardemail.net/)**  
  **Unlimited domains and aliases on every tier, with privacy-focused encryption.** **Free: unlimited inbound forwarding**, spam protection, **50 MB attachment limit**, catch-all addresses, multiple recipients per alias, **send emails to webhooks**, and **regex filtering**—but **no outbound sending** . **Enhanced Protection: $3/month** adds **unlimited aliases, 10 GB pooled storage, unlimited outbound (reputation-based), DMARC reporting, and API access** . **Team: $9/month** adds **900 outbound/day, unlimited team members, shared access, and priority support** . **All plans include unlimited domains** . Best for individuals and teams wanting unlimited aliases and privacy-focused forwarding without per-user pricing.

- **[Mailgun](https://www.mailgun.com/)**  
  **Developer-focused transactional email API with a free daily cap.** **Free: 100 emails/day**, 1 custom sending domain, 1 API key, 1 inbound route, **1-day log retention** . **Basic: $15/month** (10,000 emails, no daily limit, 5 inbound routes) . **Foundation: $35/month** (50,000 emails, 1,000 domains, template builder) . **Scale: $90/month** (100,000 emails, SAML SSO, dedicated IP pools, 30-day log retention) . **Overage from $1.80/1,000 emails** on Basic, dropping to **$1.10/1,000** on Scale . Best for developers wanting a proven API with granular plan scaling.

- **[SendGrid](https://sendgrid.com/)**  
  **The most established transactional email platform with a free tier.** **Free: $0/month** for **<3,000 emails** with 1 teammate, 1 event webhook, and 3-day email activity history . **Essentials: from $19.95/month** adds 1,000 teammates, 2,500 email validations, and dynamic templates . **Pro: from $89.95/month** adds 5,000 validations and 7-day history . **Premier: custom** for high-volume senders . Best for teams wanting a mature platform with a genuine free entry point and clear upgrade path.

- **[Resend](https://resend.com/)**  
  **Modern transactional email API with predictable overage pricing.** **Free: 3,000 emails/month** (limited to **100 emails/day**, no overage) . **Pro: $20/month** for 50,000 emails, **$0.90 per 1,000 overage** . **Scale: from $90/month** for 100,000 emails, dropping to **$0.46/1,000** at 2.5M volume . **Dedicated IPs: $30/month** on Scale for >3,000 emails/day . **3 domains on Free, 10 on Pro, 1,000 on Scale** . Best for developers wanting a modern API with transparent overage rates and no daily caps on paid plans.

- **[Amazon SES](https://aws.amazon.com/ses/)**  
  **The lowest per-email cost at scale, with a 12-month free tier.** **New customers: up to 3,000 message charges free each month for the first 12 months** (outbound, inbound, and Virtual Deliverability Manager) . **Pay-as-you-go pricing** is metered per message—**~$0.10 per 1,000 emails** at low volume, **~$250 for 2.5M emails** per third-party comparison . **Dedicated IPs: $24.95/month standard, or $15/month plus usage for managed IPs** . **Sandbox mode** initially restricts sending to verified identities until a limit increase is requested . Best for AWS-native teams wanting the lowest cost per email at volume.

## Open-Source GitHub Projects

- **[Ovoo](https://pkg.go.dev/github.com/ovoo/ovoo)**  
  **The most complete self-hosted anonymous email aliasing and forwarding service.** **Go-based REST API** with a **Vue.js web interface** . **Two core concepts**: a **protected address** (your real inbox) and **aliases** (randomly generated addresses that forward to it) . **Replies keep your real email hidden** . **Three components**: **Ovoo API** (manages aliases, users, protected addresses, and custom domains with DNS verification), **Ovoo Milter** (implements Sendmail Milter protocol for Postfix—rewrites headers to forward incoming mail to the matching protected address), and **Ovoo Socketmap** (Postfix Socketmap protocol bridge for relay-domain validation) . **Authentication**: OIDC, API keys, or username/password . **Roadmap includes IaC for GCP, AWS, and VPS deployments** . **Best for privacy-conscious users and teams** wanting a self-hosted email aliasing service—essentially a self-hosted SimpleLogin/AnonAddy alternative with Postfix integration.

- **No open-source transactional email API exists** — **Delivering outbound email at scale requires IP reputation management, bounce processing, and ISP relationships** that are operational services, not software. Open-source projects can handle aliasing and forwarding (Ovoo) but the actual outbound delivery layer remains a commercial service.

### Additional Strong Open-Source Options

- **Postfix + Dovecot + OpenDKIM + OpenDMARC** — **The de facto open-source MTA stack** for self-hosted email. Postfix handles SMTP routing and forwarding; Dovecot provides IMAP/POP3 storage; OpenDKIM signs outbound mail; OpenDMARC enforces DMARC policies. **Best for administrators wanting full control** over their mail routing layer—requires DNS configuration (SPF, DKIM, DMARC, PTR) and IP reputation management.
- **Mailu** — **Container-first mail server suite** bundling Postfix, Dovecot, Rspamd, and a web admin panel. **Best for teams wanting a Docker-native mail stack** with forwarding and aliasing capabilities.
- **docker-mailserver** — **Docker-based mail server** with POP3/IMAP/SMTP, DKIM signing, Rspamd spam filtering, and quota management. **Best for small teams** wanting a maintainable self-hosted mail server.

**Frameworks for building custom systems**: The open-source path to email forwarding and routing is **aliasing + MTA**. Use **Ovoo** for a self-hosted aliasing service with Postfix integration, or **Postfix + Dovecot** for a full MTA stack. For transactional outbound delivery at scale, **Cloudflare Email Routing** (free inbound, low-cost outbound) or **Amazon SES** (lowest per-email cost) are the practical options—no open-source project replicates the IP reputation and deliverability infrastructure of commercial ESPs.

## How to Contribute

1. Fork the repo.
2. Add/edit entries in `README.md` (follow existing format).
3. Include: name, link, 1–2 sentence description, and whether it's SaaS or open-source.
4. Submit PR with a short explanation.

Star the repo if you find it useful!

## Disclaimer

- This is a **community-curated** list — not exhaustive and not an endorsement.
- Email forwarding and routing services handle sensitive communications; **self-hosted options keep email data on your infrastructure**, while SaaS platforms transmit data to third parties. Review privacy policies and data residency requirements before routing production mail.
- **Forwarding and transactional sending are different problems.** **Cloudflare Email Routing offers unlimited free inbound forwarding** but outbound sending to non-verified addresses requires Workers Paid . **Forward Email's free tier is forwarding-only**—no outbound sending, no storage . **ImprovMX's free tier allows 500 emails/day receiving but 0 sending** . **Mailgun, SendGrid, Resend, and Amazon SES are transactional sending platforms**—they deliver outbound email but do not provide inbound forwarding at the same scale. **Ovoo is the only open-source aliasing solution** with Postfix integration—it handles forwarding but not outbound delivery . **Validate whether you need inbound forwarding (Cloudflare, Forward Email, ImprovMX), outbound transactional sending (Mailgun, SendGrid, Resend, SES), or self-hosted aliasing (Ovoo)** before committing.

---

**Made for developers, system administrators, and organizations building email routing infrastructure.**  
Let's make email forwarding and routing more open, privacy-preserving, and cost-predictable.
