<div align="center">

![Awesome Email Forwarding & Routing](assets/banner.svg)

# ✉️ Awesome Email Forwarding & Routing

<a href="https://github.com/ishandutta2007/Awesome-Awesome-Awesome"><img src="https://img.shields.io/badge/Awesome-%E2%9C%94-blueviolet?style=flat-square&logo=github" alt="Awesome"/></a><a href="https://discord.gg/jc4xtF58Ve"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord" /></a>
<a href="https://github.com/ishandutta2007/Awesome-Email-Forwarding-Routing/stargazers"><img src="https://img.shields.io/github/stars/ishandutta2007/Awesome-Email-Forwarding-Routing?style=flat-square&color=gold" alt="GitHub_Stars" /></a>
<a href="https://github.com/ishandutta2007/Awesome-Email-Forwarding-Routing/pulls"><img src="https://img.shields.io/badge/PRs-welcome-brightgreen.svg?style=flat-square" alt="PRs Welcome" /></a>
<a href="https://github.com/ishandutta2007"><img alt="GitHub followers" src="https://img.shields.io/github/followers/ishandutta2007?label=Follow" /></a>

**Curated List of SaaS Platforms & Open-Source GitHub Projects for Custom Domain Email Forwarding, Aliasing, Transactional Email APIs & Self-Hosted Mail Routing** 🚀  
*Last updated: December 2026*

</div>

---

This repository tracks notable **SaaS platforms** and **open-source projects** for **Email Forwarding, Custom Domain Aliasing, Transactional Email Delivery, and Self-Hosted Mail Routing**. Whether you need free inbound email forwarding (`you@yourdomain.com` → your inbox), a developer-friendly transactional email API, or a self-hosted MTA stack for full data sovereignty, this guide compares pricing, free tier limits, company scale, and GitHub popularity.

## 📑 Table of Contents
- [📊 Sector Overview & Market Dynamics](#-sector-overview--market-dynamics)
- [☁️ SaaS / Hosted Platforms](#️-saas--hosted-platforms)
- [🛠️ Open-Source GitHub Projects](#️-open-source-github-projects)
- [🤝 How to Contribute](#-how-to-contribute)
- [⚠️ Disclaimer](#️-disclaimer)
- [📈 Star History](#-star-history)
- [💖 Support](#-support)

---

## 📊 Sector Overview & Market Dynamics

The global email infrastructure, transactional email API, and mail routing market is estimated at **$3B–$5B+ annually** (part of the broader $15B+ email marketing and messaging ecosystem), driven by SaaS notifications, custom domain aliasing, and privacy-focused email routing. The sector is **moderately fragmented**: hyperscalers and established CPaaS/infrastructure giants (Amazon SES, Twilio SendGrid, Sinch Mailgun, Cloudflare) capture the majority of high-volume enterprise and developer traffic, while agile challengers (Resend) and bootstrapped/open-source specialists (Forward Email, ImprovMX, Stalwart, Postal) thrive by serving developer-experience, privacy, and cost-predictable niches.

---

## ☁️ SaaS / Hosted Platforms

| Product | Company Size (Revenue / Valuation) | Pricing (Starting Tier) | Free Tier Limits | Best For / Notes |
| :--- | :--- | :--- | :--- | :--- |
| **[Amazon SES](https://aws.amazon.com/ses/)** | **~$716.92B** annual revenue (2025); **~$2.70T–$2.86T** market cap (Amazon) | **$0.10 per 1,000 emails** (pay-as-you-go); dedicated IPs from $15/mo (managed) or $24.95/mo (standard) | **First 12 months:** up to **3,000 message charges/month** free for new AWS customers (sandbox mode initially restricts to verified identities) | AWS-native teams wanting the lowest per-email cost at volume |
| **[Cloudflare Email Routing](https://developers.cloudflare.com/email-service/)** | **~$2.17B** annual revenue (2025); **~$119B–$125B** market cap (Cloudflare) | **$5/month** (Workers Paid, includes 3,000 outbound emails/mo, then $0.35 per 1,000) | **Free forever:** **unlimited inbound forwarding**; outbound sending limited to **verified destination addresses only** | Teams already on Cloudflare wanting unlimited inbound forwarding with a low-cost path to outbound sending |
| **[SendGrid](https://sendgrid.com/)** | **~$5.07B** parent annual revenue (2025); **~$25B–$30B** parent market cap (Twilio) | **$19.95/month** (Essentials, 50,000+ emails/mo, 1,000 teammates, 2,500 email validations) | **Free forever:** **<3,000 emails/month** (100/day), 1 teammate, 1 event webhook, 3-day email activity history | Teams wanting a mature transactional email platform with a clear upgrade path |
| **[Mailgun](https://www.mailgun.com/)** | **~$2.5B–$2.6B** parent annual revenue (Sinch); acquired for **~$1.9B** ($132M ARR at acquisition) | **$15/month** (Basic, 10,000 emails/mo, no daily limit, 5 inbound routes, $1.80/1,000 overage) | **Free forever:** **100 emails/day**, 1 custom sending domain, 1 API key, 1 inbound route, 1-day log retention | Developers wanting a proven API with granular plan scaling |
| **[Resend](https://resend.com/)** | **~$10M+ ARR** (est.); **$21M–$22M** total funding | **$20/month** (Pro, 50,000 emails/mo, 10 domains, $0.90 per 1,000 overage) | **Free forever:** **3,000 emails/month** (capped at **100 emails/day**, 3 domains, no overage) | Developers wanting a modern API with transparent overage rates and no daily caps on paid plans |
| **[ImprovMX](https://improvmx.com/)** | **~$350K+ ARR** (at acquisition); **~$1.0M–$1.75M** est. valuation | **$50/year** (Light, up to 25 people, 150,000 receiving / 750 sending per month via SMTP) | **Free forever:** **500 emails/day receiving**, **0 sending** | Small teams wanting a low flat-rate forwarding plan with optional SMTP sending |
| **[Forward Email](https://forwardemail.net/)** | **Bootstrapped** (undisclosed revenue; serves 500,000+ domains) | **$3/month** (Enhanced Protection, unlimited aliases, 10 GB pooled storage, DMARC, API access) | **Free forever:** **unlimited inbound forwarding**, 50 MB attachment limit, catch-all, regex filtering, webhooks (**0 outbound sending**) | Individuals and teams wanting unlimited aliases and privacy-focused forwarding without per-user pricing |

---

## 🛠️ Open-Source GitHub Projects

*Sorted by GitHub_Stars (descending). Click any Stars_Badge to view its stargazers.* ⭐

- **[docker-mailserver](https://github.com/docker-mailserver/docker-mailserver)** <a href="https://github.com/docker-mailserver/docker-mailserver/stargazers"><img src="https://img.shields.io/github/stars/docker-mailserver/docker-mailserver?style=social&color=white" alt="docker-mailserver stars" /></a>  
  Production-ready, fullstack but simple mail server (SMTP, IMAP, LDAP, Antispam, Antivirus, DKIM, DMARC) running in a single Docker container with easy virtual alias & forwarding configuration.

- **[Postal](https://github.com/postalserver/postal)** <a href="https://github.com/postalserver/postal/stargazers"><img src="https://img.shields.io/github/stars/postalserver/postal?style=social&color=white" alt="Postal stars" /></a>  
  A complete, open-source mail delivery platform for incoming & outgoing email—built for websites and web servers as a self-hosted alternative to SendGrid, Mailgun, or Postmark.

- **[Stalwart Mail Server](https://github.com/stalwartlabs/mail-server)** <a href="https://github.com/stalwartlabs/mail-server/stargazers"><img src="https://img.shields.io/github/stars/stalwartlabs/mail-server?style=social&color=white" alt="Stalwart Mail Server stars" /></a>  
  Modern, all-in-one, memory-safe mail & collaboration server written in Rust, supporting JMAP, IMAP4, POP3, and SMTP with built-in DMARC/DKIM/SPF, Sieve scripting, and flexible routing.

- **[Mailu](https://github.com/Mailu/Mailu)** <a href="https://github.com/Mailu/Mailu/stargazers"><img src="https://img.shields.io/github/stars/Mailu/Mailu?style=social&color=white" alt="Mailu stars" /></a>  
  Container-first mail server suite bundling Postfix, Dovecot, Rspamd, and a web admin panel—ideal for teams wanting a Docker-native mail stack with forwarding and aliasing capabilities.

- **[SimpleLogin](https://github.com/simple-login/app)** <a href="https://github.com/simple-login/app/stargazers"><img src="https://img.shields.io/github/stars/simple-login/app?style=social&color=white" alt="SimpleLogin stars" /></a>  
  Open-source email aliasing solution that lets you create unlimited email aliases, forward incoming mail to your real inbox, and reply anonymously without exposing your true address.

- **[Maddy](https://github.com/foxcpp/maddy)** <a href="https://github.com/foxcpp/maddy/stargazers"><img src="https://img.shields.io/github/stars/foxcpp/maddy?style=social&color=white" alt="Maddy stars" /></a>  
  Composable all-in-one mail server written in Go that replaces Postfix, Dovecot, OpenDKIM, and OpenDMARC with a single daemon and clean routing configuration.

- **[AnonAddy (addy.io)](https://github.com/anonaddy/anonaddy)** <a href="https://github.com/anonaddy/anonaddy/stargazers"><img src="https://img.shields.io/github/stars/anonaddy/anonaddy?style=social&color=white" alt="AnonAddy stars" /></a>  
  Open-source anonymous email forwarding service designed to protect your privacy with custom domains, PGP/GPG encryption, and catch-all/regex alias routing.

- **[Forward Email](https://github.com/forwardemail/forwardemail.net)** <a href="https://github.com/forwardemail/forwardemail.net/stargazers"><img src="https://img.shields.io/github/stars/forwardemail/forwardemail.net?style=social&color=white" alt="Forward Email stars" /></a>  
  100% open-source, privacy-focused email forwarding and hosting platform supporting custom domains, catch-all addresses, webhooks, and regex filtering.

- **[Ovoo](https://github.com/ovoo/ovoo)** <a href="https://github.com/ovoo/ovoo/stargazers"><img src="https://img.shields.io/github/stars/ovoo/ovoo?style=social&color=white" alt="Ovoo stars" /></a>  
  Self-hosted anonymous email aliasing and forwarding service featuring a Go-based REST API, Vue.js web UI, Postfix Milter integration, and Socketmap bridge.

### 🧱 Traditional MTA Stack
- **Postfix + Dovecot + OpenDKIM + OpenDMARC** — The de facto open-source MTA stack for self-hosted email. Postfix handles SMTP routing and forwarding; Dovecot provides IMAP/POP3 storage; OpenDKIM signs outbound mail; OpenDMARC enforces DMARC policies.

---

## 🤝 How to Contribute

1. Fork the repo.
2. Add/edit entries in `README.md` (follow existing table/list format).
3. Include: name, link, 1–2 sentence description, and whether it's SaaS or open-source.
4. Submit a PR with a short explanation.

---

## ⚠️ Disclaimer

- This is a **community-curated** list — not exhaustive and not an endorsement.
- Email forwarding and routing services handle sensitive communications; **self-hosted options keep email data on your infrastructure**, while SaaS platforms transmit data to third parties. Review privacy policies and data residency requirements before routing production mail.
- **Forwarding and transactional sending are different problems.** Validate whether you need inbound forwarding (Cloudflare, Forward Email, ImprovMX), outbound transactional sending (Mailgun, SendGrid, Resend, SES), or self-hosted aliasing/routing before committing.

---

## 📈 Star History
[![Star History Chart](https://www.star-history.com/svg?repos=ishandutta2007/Awesome-Email-Forwarding-Routing&type=date&legend=top-left)](https://www.star-history.com/#ishandutta2007/Awesome-Email-Forwarding-Routing&type=date&legend=top-left)

---

## 💖 Support

Thank you for checking out **Awesome Email Forwarding & Routing**! 🙏  
If you found this list helpful, please consider:
- ⭐ **Starring** the repository
- 🍴 **Forking** and contributing new tools or updates
- 📢 **Sharing** it with your team or community
- ☕ **[Buy me a coffee / Sponsor on GitHub](https://github.com/sponsors/ishandutta2007)**
