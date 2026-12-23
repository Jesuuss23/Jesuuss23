<p align="center">
  <img src="./assets/header.gif" width="100%" alt="Jesús Carhuancho, Full-Stack Developer in Lima, Peru. Animated diagram: messages from WhatsApp, Instagram and a web store pass through AI and business rules and become orders, CRM records and invoices.">
</p>

<p align="center">
  <a href="https://www.linkedin.com/in/jesus-carhuancho-7557723b9"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge" alt="LinkedIn"></a>
  <a href="mailto:jesuscarhuancho23@gmail.com"><img src="https://img.shields.io/badge/Email-EA4335?style=for-the-badge&logo=gmail&logoColor=white" alt="Email"></a>
  <a href="https://github.com/Jesuuss23?tab=repositories"><img src="https://img.shields.io/badge/Repositories-0B111C?style=for-the-badge&logo=github&logoColor=white" alt="Repositories"></a>
  <a href="https://github.com/Jesuuss23?tab=followers"><img src="https://img.shields.io/github/followers/Jesuuss23?style=for-the-badge&logo=github&logoColor=white&label=Followers&labelColor=0B111C&color=2ED678" alt="GitHub followers"></a>
</p>

<p align="center">
  <a href="#about-me">About me</a> &nbsp;·&nbsp;
  <a href="#featured-projects">Featured projects</a> &nbsp;·&nbsp;
  <a href="#more-projects">More projects</a> &nbsp;·&nbsp;
  <a href="#code-in-numbers">Code in numbers</a> &nbsp;·&nbsp;
  <a href="#tech-stack">Tech stack</a> &nbsp;·&nbsp;
  <a href="#contact">Contact</a>
</p>

---

## About me

I am an **AI-augmented full-stack developer** based in Lima, Peru. I build the software businesses use to sell and to serve their customers: **multi-tenant SaaS platforms, CRMs and WhatsApp automation**, from the database to the interface.

- **Conversations that become operations.** WhatsApp and Instagram messages turn into orders, deliveries and customer records.
- **AI with business rules behind it.** Assistants work from the real catalog and the real order flow.
- **Built for the Peruvian market.** Culqi payments and SUNAT electronic invoicing are part of the product.

---

## Featured projects

<table>
  <tr>
    <td width="50%" valign="top">
      <a href="https://github.com/Jesuuss23/WhatsApp-Api-oficial"><img src="./assets/card-whatsapp.svg" width="100%" alt="Animated chat: a customer message gets an AI reply and becomes a saved order"></a>
      <h3><a href="https://github.com/Jesuuss23/WhatsApp-Api-oficial">WhatsApp CRM</a></h3>
      <p>Customer service platform on the official WhatsApp Cloud API: real-time inbox, AI that answers and records orders, visual flows and delivery.</p>
      <p><code>Laravel 13</code> <code>Vue 3</code> <code>Inertia</code> <code>MySQL</code> <code>Redis</code></p>
    </td>
    <td width="50%" valign="top">
      <a href="https://github.com/Jesuuss23/aptio-scorm"><img src="./assets/card-aptio.svg" width="100%" alt="Animated document that becomes interactive slides"></a>
      <h3><a href="https://github.com/Jesuuss23/aptio-scorm">Aptio SCORM</a></h3>
      <p>AI-powered generator that turns source material into interactive e-learning capsules, exported as SCORM packages for any LMS.</p>
      <p><code>NestJS</code> <code>React</code> <code>TypeScript</code> <code>Prisma</code> <code>BullMQ</code></p>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <a href="https://github.com/Jesuuss23/saas-omnicanal-ropa"><img src="./assets/card-retail.svg" width="100%" alt="Animated sales channels updating one shared stock"></a>
      <h3><a href="https://github.com/Jesuuss23/saas-omnicanal-ropa">Omnichannel Retail SaaS</a></h3>
      <p>Online store, WhatsApp sales assistant and point of sale for clothing shops, sharing one catalog, one inventory and one invoicing system.</p>
      <p><code>Spring Boot 4</code> <code>Next.js</code> <code>PostgreSQL</code> <code>Spring AI</code></p>
    </td>
    <td width="50%" valign="top">
      <a href="https://github.com/Jesuuss23/turismo_saas"><img src="./assets/card-tourism.svg" width="100%" alt="Animated plane following a travel route"></a>
      <h3><a href="https://github.com/Jesuuss23/turismo_saas">Tourism SaaS</a></h3>
      <p>CRM and ERP for travel agencies: sales pipeline, customer 360 view, approvals and executive reporting, with strict isolation between tenants.</p>
      <p><code>Laravel 13</code> <code>Next.js 15</code> <code>PostgreSQL RLS</code> <code>Horizon</code></p>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <a href="https://github.com/Jesuuss23/AdminPhoneStore"><img src="./assets/card-phones.svg" width="100%" alt="Animated scan of a used phone"></a>
      <h3><a href="https://github.com/Jesuuss23/AdminPhoneStore">Phone Store Platform</a></h3>
      <p>Phone e-commerce with inventory, orders, warranties and a trade-in program that uses AI to review photos of used devices.</p>
      <p><code>Spring Boot 4</code> <code>React</code> <code>TypeScript</code> <code>PostgreSQL</code> <code>Gemini</code></p>
    </td>
    <td width="50%" valign="top">
      <a href="https://github.com/Jesuuss23/chifa-mi-hogar"><img src="./assets/card-chifa.svg" width="100%" alt="Animated restaurant order moving from received to delivered"></a>
      <h3><a href="https://github.com/Jesuuss23/chifa-mi-hogar">Chifa Mi Hogar</a></h3>
      <p>Restaurant ordering platform with combos, order tracking, delivery routes, a referral program and WhatsApp notifications. Native Android admin app in development.</p>
      <p><code>Laravel 12</code> <code>Tailwind CSS</code> <code>WhatsApp API</code> <code>Kotlin</code></p>
    </td>
  </tr>
</table>

### Under the hood

<details>
<summary><b>WhatsApp CRM</b>: messaging, AI and telephony in one panel</summary>
<br>

- Supports several WhatsApp numbers, plus Messenger and Instagram, in a single inbox.
- Runs AI replies, media downloads and message sending on Redis queues.
- Includes a visual flow builder, internal team chat, roles and permissions.
- Integrates Culqi payments, Twilio and Telnyx calls, and S3 or Cloudflare R2 storage.

</details>

<details>
<summary><b>Aptio SCORM</b>: from a document to a finished course</summary>
<br>

- TypeScript monorepo with separate packages for AI, database, player, exporters and UI.
- Structured AI outputs are validated against JSON schemas before a person reviews them.
- Background workers handle AI, voice, media and export jobs.
- Works with Claude, OpenAI and Gemini, selectable per task.

</details>

<details>
<summary><b>Omnichannel Retail SaaS</b>: one catalog, every sales channel</summary>
<br>

- Modular Spring Boot monolith with data isolated by tenant.
- AI sales assistant that uses tools over the live product catalog.
- Electronic invoicing for SUNAT through Nubefact, and payments through Culqi.
- Two-factor authentication for platform administrators and signed webhooks.

</details>

<details>
<summary><b>Tourism SaaS</b>: security designed in from the start</summary>
<br>

- Double tenant isolation: application scopes plus PostgreSQL Row-Level Security.
- 57 permissions across 13 roles, tested against the functional specification.
- TOTP multi-factor login, append-only audit log and idempotent operations.
- Session token kept in an httpOnly cookie behind a Next.js backend-for-frontend.

</details>

---

## More projects

<details>
<summary><b>View the rest of my work</b></summary>
<br>

| Project | What it does | Built with |
| :-- | :-- | :-- |
| [**TikTok Live Moderation**](https://github.com/Jesuuss23/ModerationLiveTiktok) | Monitors live chat, filters blocked words and detects purchase intent | Laravel, Reverb, Python |
| [**Instagram Moderator**](https://github.com/Jesuuss23/instagram-moderador) | Multi-account Instagram inbox with statistics | Laravel |
| [**Art Gallery**](https://github.com/Jesuuss23/Galeria_arte) | Marketplace for artworks and services, with orders and wallet | Laravel, Alpine.js |
| [**Tech Solutions**](https://github.com/Jesuuss23/TechSolutionsProyect) | Desktop sales and inventory system in a layered architecture | C#, .NET 8 |
| [**Service Estimator**](https://github.com/Jesuuss23/Calculator) | WordPress plugin that quotes cleaning services, with PayPal | PHP, JavaScript |
| [**Rossie Salon Spa**](https://github.com/Jesuuss23/Spa) | Website for a beauty salon | HTML, CSS, JavaScript |
| [**SaaS Turismo**](https://github.com/Jesuuss23/SaasTurismo) | Earlier version of the tourism platform | Laravel, Next.js |
| [**ChifaMiHogar**](https://github.com/Jesuuss23/ChifaMiHogar) | Earlier version of the restaurant platform | Laravel, Alpine.js |

</details>

---

## Code in numbers

<p align="center">
  <img src="./assets/languages.svg" width="100%" alt="Bar chart of languages by lines of code: TypeScript 41.5%, PHP 37.9%, Java 6.1%, Blade 4.9%, Vue 3.6%, other 6.0%.">
</p>

<p align="center">
  <img src="./assets/activity.svg" width="100%" alt="Column chart of commits by month. The peak is November 2026 with 413 commits, followed by December with 254 and October with 100.">
</p>

---

## Tech stack

**Backend**

![Laravel](https://img.shields.io/badge/Laravel-0B111C?style=for-the-badge&logo=laravel&logoColor=FF2D20)
![PHP](https://img.shields.io/badge/PHP-0B111C?style=for-the-badge&logo=php&logoColor=8993BE)
![Spring Boot](https://img.shields.io/badge/Spring_Boot-0B111C?style=for-the-badge&logo=springboot&logoColor=6DB33F)
![Java](https://img.shields.io/badge/Java-0B111C?style=for-the-badge&logo=openjdk&logoColor=ED8B00)
![NestJS](https://img.shields.io/badge/NestJS-0B111C?style=for-the-badge&logo=nestjs&logoColor=E0234E)
![Python](https://img.shields.io/badge/Python-0B111C?style=for-the-badge&logo=python&logoColor=FFD43B)
![.NET](https://img.shields.io/badge/.NET-0B111C?style=for-the-badge&logo=dotnet&logoColor=9B7BEA)

**Frontend and mobile**

![TypeScript](https://img.shields.io/badge/TypeScript-0B111C?style=for-the-badge&logo=typescript&logoColor=3178C6)
![React](https://img.shields.io/badge/React-0B111C?style=for-the-badge&logo=react&logoColor=61DAFB)
![Next.js](https://img.shields.io/badge/Next.js-0B111C?style=for-the-badge&logo=nextdotjs&logoColor=white)
![Vue](https://img.shields.io/badge/Vue-0B111C?style=for-the-badge&logo=vuedotjs&logoColor=4FC08D)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-0B111C?style=for-the-badge&logo=tailwindcss&logoColor=38BDF8)
![Kotlin](https://img.shields.io/badge/Kotlin-0B111C?style=for-the-badge&logo=kotlin&logoColor=A97BFF)

**Data**

![PostgreSQL](https://img.shields.io/badge/PostgreSQL-0B111C?style=for-the-badge&logo=postgresql&logoColor=6C9BD2)
![MySQL](https://img.shields.io/badge/MySQL-0B111C?style=for-the-badge&logo=mysql&logoColor=6FA8C7)
![Redis](https://img.shields.io/badge/Redis-0B111C?style=for-the-badge&logo=redis&logoColor=FF4438)
![Prisma](https://img.shields.io/badge/Prisma-0B111C?style=for-the-badge&logo=prisma&logoColor=white)

**AI, automation and infrastructure**

![WhatsApp Cloud API](https://img.shields.io/badge/WhatsApp_Cloud_API-0B111C?style=for-the-badge&logo=whatsapp&logoColor=25D366)
![Claude](https://img.shields.io/badge/Claude-0B111C?style=for-the-badge&logo=claude&logoColor=D97757)
![Gemini](https://img.shields.io/badge/Gemini-0B111C?style=for-the-badge&logo=googlegemini&logoColor=8E75B2)
![n8n](https://img.shields.io/badge/n8n-0B111C?style=for-the-badge&logo=n8n&logoColor=EA4B71)
![Docker](https://img.shields.io/badge/Docker-0B111C?style=for-the-badge&logo=docker&logoColor=2496ED)
![Nginx](https://img.shields.io/badge/Nginx-0B111C?style=for-the-badge&logo=nginx&logoColor=009639)
![Ubuntu](https://img.shields.io/badge/Ubuntu_VPS-0B111C?style=for-the-badge&logo=ubuntu&logoColor=E95420)

---

## Contact

If your business sells through WhatsApp, or you need a SaaS platform built from the ground up, I would be glad to talk.

**Email:** [jesuscarhuancho23@gmail.com](mailto:jesuscarhuancho23@gmail.com)<br>
**LinkedIn:** [Jesús Carhuancho](https://www.linkedin.com/in/jesus-carhuancho-7557723b9)
