# Setup — Agentic Team in Mistral Vibe

Vereist: een Mistral-account met toegang tot **Mistral Studio**
(console.mistral.ai) — connectors registreer je daar centraal, waarna ze in
Vibe (voorheen Le Chat) beschikbaar zijn. Op Team/Enterprise kan een
beheerder custom connectors eerst moeten toestaan.

1. **Voeg de connector toe in Studio**: in de zijbalk onder *Context* →
   **Connectors** → *New connector* → *Add custom connector*.
2. **Vul de server in**: Protocol: **MCP**. Server: `https://connector.agentic-team.ai/mcp`
   (voor iedereen dezelfde, bevat geen geheim). Title: vrij te kiezen —
   Mistral maakt van `Agentic Team` zelf `Agentic-team`. Description is
   optioneel.
3. **Authenticatie**: Studio herkent zelf **OAuth2.1** en opent
   *Advanced OAuth Settings*. Daar:
   - *OAuth flow*: laat **Authorization Code - Custom credentials** staan.
     Kies niet *Dynamic Registration (DCR)* en niet *Client Credentials*.
   - *Client ID*: `https://www.agentic-team.ai/oauth/clients/mistral`
   - *Client Secret*: leeg laten.
   - *Redirect URI* vult Mistral zelf in
     (`https://callback.mistral.ai/v1/integrations_auth/oauth2_callback`) en
     *Token endpoint authentication* blijft op **POST** staan.
   - Issuer, de endpoints, PKCE en de scope haalt Studio zelf op — daar
     verander je niets aan.
4. **Log in**: klik *Create and connect*. Je komt op onze pagina *Inloggen en
   koppelen* (met als terugkeeradres callback.mistral.ai). Log in met Google,
   Microsoft of een maillink, op het e-mailadres waarop je voor de licentie
   bent uitgenodigd. Een maillink is een kwartier geldig; rond hem af in
   hetzelfde venster. Er is geen sleutel om te bewaren, en je eigen
   werkruimte werkt gewoon mee.
5. **Controleer in Studio**: de connector staat erin met verbinding
   *default* op **Valid** en de lijst met tools.
6. **Per gesprek activeren**: klik in Vibe (chat.mistral.ai) op **+** naast
   het invoerveld → *Connectors* → *Agentic-team* (verschijnt als chip in het
   invoerveld). Plak daarna de inhoud van `AGENT-INSTRUCTIE.md` als eerste
   bericht.
7. Test met *"Start mijn dag"* — Vibe hoort het orchestrator-playbook per
   fase op te halen.

Let op: of Vibe vóór schrijfacties (les indienen, bronprofiel opslaan) om
jouw bevestiging vraagt, bepaalt Vibe zelf — reken er niet op en lees het
resultaat na. Zelfde licentie als je Claude-plugin: één team, meerdere
omgevingen.

**Terugval**: lukt inloggen in jouw omgeving niet, gebruik dan de sleutelroute
in plaats van stap 2 en 3:

1. Server: `https://www.agentic-team.ai/api/mcp/k/PLAK-HIER-JE-SLEUTEL/mcp`
   (vervang het placeholder-segment door je licentiesleutel; de URL is
   daarmee geheim — deel hem niet).
2. Authenticatie: leeg laten.
