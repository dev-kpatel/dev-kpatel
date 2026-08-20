# 👋 Hi, I’m Krunal Patel

**Software Architect & Technical Lead**  
EdTech | Legacy Modernization & Enterprise Scaling | AI Integrations

🚀 Passionate about automation, scalable web apps, and building tools that simplify complexity.

---

## 🔧 Tech Stack & Skills

- **Languages:** TypeScript, JavaScript, PHP, SQL  
- **Frameworks:** Angular, React, Node.js, Express.js, Slim (PHP), Laravel  
- **Databases:** PostgreSQL, MySQL, Firebase Firestore, Redis  
- **DevOps & Tools:** Docker, Webpack 5, GitHub Actions, Vercel, Stripe, BullMQ  
- **Other:** GenAI/LLM (Google Gemini, OpenAI), Core Web Vitals optimization, System Architecture  

---

## 🌟 Production Repositories & Architectures

*(Below are technical breakdowns of production systems and standalone architectures I've built. 🔗 **[Click here for Live Previews]**)*

### 💳 Financial & eCommerce Logic
- **Stripe Checkout & 1-Click Upsell Engine**  
  *Problem Solved:* Stripe lacks native support for complex multi-invoice upsell flows out of the box.  
  *Architecture (Node/Prisma/Postgres):* Custom payment engine handling multi-invoice and single-invoice upsell chains without requiring customers to re-enter payment details.  
  *Live Preview:* `[https://stripe-checkout-frontend-lyart.vercel.app/]`

- **Monthly Manager (Expense Tracking PWA)**  
  *Problem Solved:* Need for a secure, offline-capable ledger for recurring daily and fixed-rate service expenses.  
  *Architecture (React/Firebase):* Multi-tenant architecture with complex historical pricing algorithms to calculate rate changes over time, dynamic daily quantity tracking, and strict network-loss lock states.  
  *Live Preview:* `[Insert Link]`

### 🧠 EdTech & Generative AI
- **SmartSyllabus (AI-Driven Curriculum PWA)**  
  *Problem Solved:* Automating personalized student learning paths and gamifying math concepts.  
  *Architecture (React/TypeScript/Google AI Studio):* Serverless Firebase platform using Gemini API to generate subject curriculums, embed YouTube tutorials, and generate "BrainGym" algorithmic games.  
  *Live Preview:* `[https://smartsyllabus-elearn.web.app]`

- **AI-Powered Examination Engine (JEE)**  
  *Problem Solved:* Need for highly competitive, complex, and dynamic mock tests.  
  *Architecture (React/Tailwind/Gemini):* GenAI test generation system that merges syllabus topics into hybrid questions. Includes anti-cheat interfaces and dynamic solution-discovery via automated Google Search routing.  
  *Live Preview:* `[https://jee-mock-app.web.app/]`

- **GUJCET Practice Generator (Local AI)**  
  *Problem Solved:* Overcoming external API limits and costs for massive test generation.  
  *Architecture (OpenAI JS SDK / Local Ollama `qwen3.5:4b`):* Memory-optimized batched generation pipeline processing AI requests offline in 20-question chunks with syllabus blueprinting algorithms.  
  *Live Preview:* `[https://gujcet-exam-engine.vercel.app/]`


- **Short URL Redirect & A/B Engine**  
  *Problem Solved:* Need for centralized shortlinks, A/B routing, and dynamic calendar events.  
  *Architecture (Node/Express/Postgres/Docker):* Optimized routing engine for instant standard redirects, automatic traffic splitting, and programmatic generation of `.ics` files with complex recurring event rules.  
  *Live Preview:* `[https://short-url-redirect.vercel.app]`

### 🚀 Performance & Infrastructure
- **PHP Smart Image Resizer (Core Web Vitals)**  
  *Problem Solved:* Failing Core Web Vitals (CWV) metrics due to unoptimized image delivery.  
  *Architecture (PHP 8/Slim 4/GD):* Standalone API intercepting requests to dynamically resize and serve WebP/Progressive JPEGs with intelligent content negotiation and cryptographic ETag disk caching.  
  *Github Repo:* `[https://github.com/dev-kpatel/php-smart-image-resizer]`

### 🏢 Enterprise & Team Infrastructure (Mirasee Highlights)
- **Multi-Tenant Admin & Marketing Hub**  
  *Architecture (Angular/PHP/MySQL):* Unified dashboard across 5 sub-brands featuring a no-code visual builder and a dynamic checkout builder that parses XPS files for 12-month revenue forecasting.

- **MeetMira (Enterprise Scheduling Infrastructure)**  
  *Architecture (Node/TypeScript/BullMQ/Redis):* Custom scheduling platform using Google Workspace Domain-Wide Delegation. Complex Round Robin algorithms checking concurrency across staff calendars to prevent double-bookings.

- **FreeScout Custom Module Suite**  
  *Architecture (Laravel/PHP/MySQL):* Executed a zero-data-loss migration of 200K+ support tickets from HelpScout. Built an IFTTT workflow engine for automated ticket routing and real-time agent notifications.

---

## 🏆 Career Achievements

- 13+ years of experience in Full Stack Development & Software Architecture.
- Scaled internal platforms and LMS ecosystems for a global e-learning company for over 11 years as Technical Lead.
- Known for an automation-first, "Value Architect" mindset: removing complexity, driving business outcomes, and eliminating technical debt.

---

## ✨ About Me

- 🛠️ Solve the immediate problem first, then investigate root causes.
- 📊 Love to optimize: from databases and APIs to CI/CD pipelines and Web Vitals.
- 🤝 Reserved but collaborative — thrive when building robust systems behind the scenes.

---

## 🌍 Find Me Online

- [LinkedIn](https://www.linkedin.com/in/krunalpatel) <!-- Replace with your LinkedIn URL -->
- [Portfolio/Website](https://krunalpatel.in) <!-- Replace with your website URL -->

---

> ⚡ *"Understand the problem first. Then find the simplest architecture that solves it."*
