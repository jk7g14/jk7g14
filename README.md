# Jaehun Kim

Product Engineer at [Wemeet Mobility](https://wemeetmobility.com/) since Nov 2026. Based in Seoul, South Korea.
10 years of experience since 2016: 7 in full-stack product engineering and 3 in deep learning.
Previously at Eoding (Dec 2019 - Nov 2026), building travel-agency software end to end: a ChatGPT App listed in the OpenAI Apps directory, an ERP AI content agent, and a web builder used by 200+ paying travel agencies.

[Portfolio](https://jk7g14.vercel.app/) · [Résumé (PDF)](https://raw.githubusercontent.com/jk7g14/jk7g14/main/assets/resume.pdf) · [Résumé (JSON)](https://jk7g14.vercel.app/resume.json) · [LinkedIn](https://www.linkedin.com/in/jaehun-kim-290bb8b6/) · jk7g14@gmail.com

## Experience

### Product Engineer, Wemeet Mobility

Nov 2026 - Present · Seoul, South Korea

### Product Builder, Eoding

Jul 2026 - Nov 2026 · Seoul, South Korea

- Owned customer discovery, architecture, and build of Stay, a hotel-selling product for a partner travel agency. Modeled its contracts for 330 hotels and built the Django/htmx ERP editor, Kotlin pricing engine, and Next.js web app.
- Redesigned the one-offer-per-hotel model into multiple offers applied per room, with multi-night discounts, per-person rates, and mandatory or optional surcharges.
- Dropped a plan to give the agent direct database access after a security review. Built validation tooling, a browser runner that fills the existing ERP forms, and an MCP plugin for Codex and Claude Code. Demonstrated one 100+ field hotel setup in 12 minutes with zero warnings. Installed 7 production hotels, trained operators, and fixed a live-install failure the same day.
- Shipped new Stay sales channels in Nov 2026: a hotel site for Air Seoul customers, with prices and booking gated by access links the pricing engine verifies, and Stay hotels in the main site's search through OpenSearch.

### Product Engineer, Eoding

Jul 2023 - Jun 2026 · Seoul, South Korea

- Launched Eoding travel search as a ChatGPT App in Feb 2026, [listed in the OpenAI Apps directory](https://chatgpt.com/apps/app/asdk_app_6943ef14c61881919c11b9ab92b31e6c). Built its MCP server, OpenAI Apps SDK React widgets, and TypeScript/Express API over 15,000+ products across 6,000+ cities.
- Built Eoding Canvas, an ERP AI content agent that creates banners in 2-3 minutes and detail pages in 3-5 minutes from existing product and pricing data. Generated 4,000+ images across 20+ agencies with multi-model fallbacks and quotas.
- Led localization, KRW-USD multi-currency expansion, and multi-region scalability upgrades to the core server. Owned Terraform and GitHub Actions CI/CD with production rollback flows.

### Full-Stack Engineer, Eoding

Sep 2021 - Jun 2023 · Seoul, South Korea

- Built the Next.js web builder used by 200+ paying travel agencies so non-technical staff could manage their own websites.
- Integrated four payment gateway providers into the Django ERP and built authentication shared across products.
- Built Kotlin APIs as the data layer between the Django ERP and the web builder.
- Built the promotion calendar (early-bird, multi-night, overlap, and minimum-stay rules) and Eoding Live, a real-time dashboard for reservations and sales.

### Software Engineer, Eoding

Dec 2019 - Aug 2021 · Seoul, South Korea

- Co-developed core Django ERP modules that automate product and reservation workflows, with real-time ERP-to-web sync.
- Led development of the modular React/Next.js web builder. In 2020, delivered 38 agency website themes in one month with reusable components.

### Deep Learning Engineer, Finfra Co., Ltd

Jan 2017 - Dec 2019 · Seoul, South Korea

- Built plant-growth computer vision for KIST. Built autoencoder anomaly detection on 300GB+ of KT DS web-server logs with distributed TensorFlow and Hadoop.
- Built web applications with an Elm frontend and a Python Flask backend.

### Cloud Researcher, Korea Software Information & Communication

Sep 2016 - Jan 2017 · Seoul, South Korea

- Researched deep learning and built a distributed GPU TensorFlow cluster (25 PCs, Ubuntu 16.04) and a Hadoop cluster (47 PCs, CentOS 7).
- Served as a teaching assistant for Deep Learning and IoT classes.

### Software Engineer, Woongjin Think Cube

Sep 2011 - Feb 2012 · South Korea

Held during undergraduate studies, before the BS in 2014.

- Designed the architecture and developed the iPad interactive fairy tale app "Kong-Jwi Pat-Jwi".
- Built reusable image-transformation modules using affine transforms for subsequent projects.

### Teaching Assistant, KT Econovation Center

Aug 2011 - Sep 2011 · South Korea

Held during undergraduate studies, before the BS in 2014.

- Helped teach iOS, Objective-C, and the iOS SDK.

## Education

- University of Southampton: MSc, Artificial Intelligence (Sep 2014 - Nov 2015)
- Sangmyung University: BS, Computer Science (Mar 2007 - Aug 2014)

## Skills

- AI: LLM applications, AI agents, Model Context Protocol (MCP), OpenAI Apps SDK, Vercel AI SDK, TensorFlow, computer vision, anomaly detection
- Engineering: TypeScript, JavaScript, Python, Kotlin, SQL, Next.js, React, Node.js, Express, Django, htmx, OpenSearch, MariaDB, Redis, Solidity
- Delivery: customer discovery, operator training, Terraform, GitHub Actions, CI/CD, AWS, Docker
- Languages: Korean (native), English (professional working proficiency)

## Awards

- [Kaggle](https://www.kaggle.com/cinnabon) bronze medal, The Nature Conservancy Fisheries Monitoring (Apr 2017): 143rd of 2,293, solo entry.

## Public work

- [Eoding ChatGPT App](https://chatgpt.com/apps/app/asdk_app_6943ef14c61881919c11b9ab92b31e6c) (Eoding, Feb 2026): Travel product search inside ChatGPT over live ERP inventory, built on MCP and the OpenAI Apps SDK.
- [Stay setup guide](https://github.com/eoding/stay-setup-guide) (Eoding, Sep 2026): Public toolkit I built at Eoding that turns one hotel contract into a validated input guide and fills ERP screens via a browser runner or MCP server.
- [gemini-image-mcp](https://github.com/jk7g14/gemini-image-mcp) (Feb 2026): MCP server and JavaScript module for generating and editing images with the Gemini API.
- [miniAMM-front](https://github.com/jk7g14/miniAMM-front) (Aug 2025 - Sep 2025, cohort project): Next.js frontend for a Uniswap V2-style AMM on the Flare Coston2 testnet ([live demo](https://mini-amm-front.vercel.app/)). Solidity contracts with Foundry tests and a local geth chain with Blockscout are in [cohort-1-assignments-public](https://github.com/jk7g14/cohort-1-assignments-public).
- [deep-trading-bot](https://github.com/jk7g14/deep-trading-bot) (Dec 2018): TensorFlow DQN prototype that trades a simulated Bitcoin portfolio on historical price data. The BitMEX futures version with long and short agents is described in the [write-up](https://jk7g14.vercel.app/archive/deep-trading-agent/) (Mar 2019).
- [ethermembership](https://github.com/jk7g14/ethermembership) (2018): Ethereum smart contracts for website membership plans.

Last updated: 2026-12-12. This page follows the [canonical résumé record (JSON Resume)](https://jk7g14.vercel.app/resume.json).
