<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/header-dark.svg" />
    <img src="assets/header-light.svg" width="100%" alt="Elyse Messer — Principal Solutions Engineer at Elcano. Connector queen: AI agents, platforms and integrations." />
  </picture>
</p>

<p align="center">
  <a href="https://www.linkedin.com/in/elysemesser"><img alt="LinkedIn" src="https://img.shields.io/badge/LinkedIn-elysemesser-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" /></a>
  <a href="https://github.com/elysemesser"><img alt="GitHub followers" src="https://img.shields.io/github/followers/elysemesser?style=for-the-badge&logo=github&label=Follow&color=181717" /></a>
  <a href="https://github.com/elysemesser"><img alt="Profile views" src="https://komarev.com/ghpvc/?username=elysemesser&color=3A7BD5&style=for-the-badge&label=VIEWS" /></a>
</p>

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/terminal-dark.svg" />
    <img src="assets/terminal-light.svg" width="100%" alt="Terminal: whoami — Elyse Messer, principal solutions engineer; connector queen; AI agents, platforms and integrations. elyse --help: build AI agents and the platforms they run on; connect agents to ad platforms, through MCP; support every tool we run, in production; onboard clients, from kickoff to live." />
  </picture>
</p>

## ✨ About me

<p>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/about-dark.svg" />
  <img src="assets/about-light.svg" width="100%" alt="About me. Motto: complex ≠ complicated. I came to code from marketing and design, started out in front-end, and kept moving up the stack. Now I build AI agents that do the dense work themselves, the platforms they run on, and the integrations that connect them to the systems where the work happens. I'm a Principal Solutions Engineer at Elcano. I build and support the platforms our team and clients run on, from AI agents and integrations to production support. I created Manifest, an AI deal platform that turns a plain-English brief into live programmatic ad deals. Around the team I'm the connector queen: I build the MCP servers that let our agents work safely across the SSPs." />
</picture>
</p>

## 📈 2026 in numbers

<p>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/stats-dark.svg" />
  <img src="assets/stats-light.svg" width="100%" alt="2026 in numbers: 2,100+ pull requests merged, 6,000+ commits, 30+ repositories shipped to in 2026." />
</picture>
</p>

<p><sub>Counted from git history across public and private repositories, including retired ones that GitHub no longer shows on my graph.</sub></p>

## 🧭 What I'm building

<p>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/pipeline-dark.svg" />
  <img src="assets/pipeline-light.svg" width="100%" alt="Manifest — how a brief becomes a live deal: Brief (plain English) → Agent (plans the deal) → Human (reviews and approves) → MCP layer (guards every call) → SSPs (create and update) → Read-back (verifies on-platform)." />
</picture>
</p>

- ⚓ **Manifest, an AI deal platform I designed and built end to end.** Traders describe a deal in plain English; an agent plans it, a person approves it, and it goes live on every SSP the brief names, then gets edited, paused or cloned the same way. It runs on the MCP servers I built for the SSPs.
- 🔍 **Audit engines.** Deep audits compare what was asked for with what is actually live, and catch drift before anyone else does.
- 🪪 **Human-in-the-loop agents in Fleet.** Agents stop for approval before anything that matters, failed calls can be retried, and the agent picks up where it left off once you approve.
- 🧩 **Self-serve tools.** Internal tools the whole team can edit, and capability docs generated from code so they can't drift from what the system does.
- 🔎 **LLM classification in Lens.** Websites, apps and CTV channels sorted into quality tiers, with a cross-provider model fallback chain that retries instead of guessing.
- 🛟 **Production support.** Monitoring, releases and incident response for every tool we run.
- 🤝 **Client onboarding.** New clients set up with their own workflows, integrations and reporting.

## 🛠️ Selected work

<table>
  <tr>
    <td width="50%" valign="top">
      <h3>⚓ Manifest</h3>
      <p><code>creator</code> · <code>architect &amp; engineer</code> · private</p>
      <p><b>An AI deal platform for programmatic advertising.</b> I designed and built it end to end, starting in April 2026, with <b>1,500+ commits</b> so far. It takes a deal from a plain-English brief all the way to live: audit → agent plan → human approval → booking → read-back verification → deal sheets. It also has a chat that can book and edit deals, and deep audits that catch drift.</p>
      <p>Underneath are the <b>MCP servers I built</b> for the SSPs, with full create and update on each.</p>
    </td>
    <td width="50%" valign="top">
      <h3>🤖 <a href="https://github.com/ElcanoTek/fleet">Fleet</a></h3>
      <p><code>contributor</code> · open source</p>
      <p>A general-purpose agent fleet you run yourself: any model, in a sandbox, on a budget. I built its <b>approval experience</b>, the part that keeps a person in charge when an agent wants to do something that matters, and I work across the rest of it: scheduled patrols, long-running chats, multi-account connectors and deployment.</p>
    </td>
  </tr>
  <tr>
    <td valign="top"><sub>Go · Python · MCP · React · TypeScript</sub></td>
    <td valign="top"><sub>Go · TypeScript · MCP · human-in-the-loop</sub></td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h3>🔎 <a href="https://github.com/ElcanoTek/lens">Lens</a></h3>
      <p><code>co-builder</code> · open source</p>
      <p>Classifies websites, apps and CTV channels into quality tiers with IAB content categories. Sites climb an escalating crawl ladder only as far as they need to, then an LLM decides. I built the <b>multi-provider model fallback chain</b>, hardened response parsing so a cut-off answer is retried instead of guessed, spreadsheet uploads, and the move onto the design system.</p>
    </td>
    <td width="50%" valign="top">
      <h3>🎨 <a href="https://github.com/ElcanoTek/flag">Flag</a></h3>
      <p><code>creator</code> · open source · <a href="https://flag.elcanotek.com/">live preview ↗</a></p>
      <p>The company design system: tokens in CSS and JSON kept in sync by CI, WCAG AA contrast checked in both themes, a light/dark theme contract, icons, component specs and an email-safe report template.</p>
    </td>
  </tr>
  <tr>
    <td valign="top"><sub>Python · LLMs · OpenRouter · Firecrawl · web crawling</sub></td>
    <td valign="top"><sub>CSS · design tokens · accessibility · theming</sub></td>
  </tr>
</table>

## 🧰 Toolbox

<p>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/stack-dark.svg" />
  <img src="assets/stack-light.svg" width="100%" alt="Tech stack. AI and agents: Model Context Protocol, tool calling, agentic workflows, multi-model routing, OpenRouter, Claude Code, protocol design. Ad tech: SSPs, DSPs, curation, publishers, buyers, programmatic deals, private marketplaces, audience targeting, CTV, reporting. Back end: Go, chi, Python, httpx, pytest, PostgreSQL, REST and OAuth APIs. Shipping: Docker, Linux, cloud infrastructure, CI/CD, GitHub Actions, Git, browser automation. Front end: React, TypeScript, Next.js, React Native, GraphQL, Storybook, design tokens, WCAG AA." />
</picture>
</p>

## ⛵ The voyage

<p>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/voyage-dark.svg" />
  <img src="assets/voyage-light.svg" width="100%" alt="The voyage so far: 2014, RedCurrent, first lines of code (Java, MongoDB, analytics); 2017, LevelEleven, front-end developer, UI/UX (React, Redux, Salesforce); 2019, Rightpoint, senior front-end developer; 2025, Elcano, senior engineer; 2026, principal solutions engineer (AI agents, integrations, platforms)." />
</picture>
</p>

## 💼 Experience

<p>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/experience-dark.svg" />
  <img src="assets/experience-light.svg" width="100%" alt="Experience. 2025 to now: Elcano, Principal Solutions Engineer — designed and built Manifest end to end, taking a plain-English brief to live deals; MCP servers that let agents work safely on every SSP; human approval for agents in Fleet and model fallbacks in Lens; production support for every tool, and client onboarding. 2019 to 2025: Rightpoint, Senior Front-end Developer — secure React Native app for a government client; e-commerce design system in Next.js, TypeScript, AEM and MUI; immersive 3D world in React and Pano2VR driven by Contentful; SharePoint UIs and design systems; styles engineer on Unqork. 2017 to 2019: LevelEleven, Front-end Developer, UI/UX — Salesforce front ends in React, Redux and Apex; AppExchange releases and customer demos; QA, hiring and training. 2017 to 2019: Bread Factory Studios, Front-end Developer — client-facing scoping, personas and wireframes; React and Gatsby front ends. 2014 to 2017: RedCurrent, Content Manager, where I started coding — an events app covering 5 US cities; Java scrapers filling its MongoDB events database; content tooling; analytics, social and interns. 2014 to 2015: Offline Publishing, Marketing and Design Coordinator — a digital magazine that reached number 4 in the iOS Newsstand. Education: Grand Circus bootcamp, 2017; B.S. Marketing, Oakland University, 2014." />
</picture>
</p>

## 🌿 Off the clock

<p>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/hobbies-dark.svg" />
  <img src="assets/hobbies-light.svg" width="100%" alt="Off the clock: hiking, skiing, travel, photography, organic cooking, board games, interior design, painting and crafts." />
</picture>
</p>

<p align="center">
  <b>Let's build something beautiful, effortless and trustworthy.</b>
</p>

<p align="center">
  <a href="https://www.linkedin.com/in/elysemesser"><img alt="Connect on LinkedIn" src="https://img.shields.io/badge/Connect-LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" /></a>
  <a href="https://github.com/elysemesser?tab=followers"><img alt="Follow on GitHub" src="https://img.shields.io/github/followers/elysemesser?style=for-the-badge&logo=github&label=Follow%20on%20GitHub&color=181717" /></a>
</p>

<p align="center">
  <img src="assets/footer.svg" width="100%" alt="Complex ≠ complicated. Thanks for sailing by." />
</p>
