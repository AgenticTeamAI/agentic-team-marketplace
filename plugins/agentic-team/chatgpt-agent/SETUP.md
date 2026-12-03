# Setup — Agentic Team in ChatGPT en Codex

**Eerst de eerlijke stand.** Agentic Team staat nog niet in de
openbare plugin-directory van OpenAI. Tot die publicatie werkt het team
in **Codex** en in de **werkmodus** van de ChatGPT-desktopapp.
In de **gewone chat** werken de tools (nog) niet betrouwbaar: de skill laadt
wel, maar ChatGPT kan melden dat de tools "in deze sessie niet beschikbaar"
zijn. Daarvoor is route 2 hieronder, zonder garantie.

Vereist: een ChatGPT-abonnement waarop plugins zijn toegestaan. Of je een
plugin kunt installeren hangt volgens OpenAI af van je abonnement, workspace,
rol en regio; op Business, Enterprise en Edu kan een workspace-admin plugins
en eigen MCP-servers eerst moeten toestaan.

## Route 1 — de plugin (Codex en werkmodus)

1. **Voeg de marketplace toe**: in de ChatGPT-desktopapp via Plugins →
   *Add marketplace* → `AgenticTeamAI/agentic-team-marketplace`. In de Codex
   CLI: `codex plugin marketplace add AgenticTeamAI/agentic-team-marketplace`.
2. **Installeer Agentic Team** uit die marketplace. De connector
   (`https://connector.agentic-team.ai/mcp`, voor iedereen dezelfde, bevat geen geheim) zit in de
   plugin; je hoeft hem niet zelf toe te voegen.
3. **Log in** op het e-mailadres waarop je bent uitgenodigd: je vraagt een
   inloglink aan, of je logt in met Google of Microsoft op datzelfde adres.
   Er is geen sleutel om te bewaren, en je eigen werkruimte werkt gewoon mee.
4. **Begin** in Codex of in werkmodus met *"Start mijn dag"* of *"Hoe gebruik
   ik mijn team?"*. Je plakt niets: de skills in de plugin halen het juiste
   playbook per fase op. Schrijfacties (les indienen, bronprofiel opslaan)
   vragen om jouw bevestiging.
5. **Bijwerken**: in de Codex CLI met `codex plugin marketplace upgrade`;
   in de desktopapp na het verversen van de marketplace en een herstart van
   de app.

## Route 2 — de gewone chat (tot publicatie, zonder garantie)

Dit is de route die OpenAI beschrijft om een eigen MCP-server in ChatGPT te
koppelen. Of hij in jouw account of workspace beschikbaar is, bepaalt
OpenAI.

1. Ga naar **chatgpt.com/plugins**, kies de plusknop en dan **Add custom
   MCP server**.
2. Naam: `Agentic Team`. MCP Server URL: `https://connector.agentic-team.ai/mcp`.
   Authenticatie: **OAuth**. Log in zoals bij route 1, stap 3.
3. Lees de risicowaarschuwing, kies *I understand and want to continue* en
   daarna **Create as a plugin**.
4. Start een nieuw gesprek, typ `@` en kies Agentic Team. Plak daarna
   de inhoud van `AGENT-INSTRUCTIE.md` als eerste bericht en test met
   *"Start mijn dag"*.

Lukt inloggen in jouw omgeving niet, dan werkt de sleutelroute ook: MCP
Server URL `https://www.agentic-team.ai/api/mcp/k/PLAK-HIER-JE-SLEUTEL/mcp`
   (vervang het placeholder-segment door je licentiesleutel; de URL is
   daarmee geheim — deel hem niet). Authenticatie: **No authentication**.

Zelfde licentie als je Claude-plugin: één team, meerdere omgevingen.
