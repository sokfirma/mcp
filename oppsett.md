# Oppsett per klient

[← Tilbake til MCP-oversikten](README.md)

Server-URL for alle klienter: `https://mcp.sokfirma.no/`

Det finnes to autentiseringsmåter:

- **OAuth 2.1** (anbefalt) — klienten åpner nettleseren, du logger inn med sokfirma-kontoen din og godkjenner. Tokens roteres automatisk. Støttes av claude.ai og Claude Desktop.
- **MCP-nøkkel** (`sk_mcp_...`) — opprettes på [sokfirma.no/dashboard/api](https://sokfirma.no/dashboard/api) og sendes som Bearer-header. For klienter uten OAuth-støtte.

Begge krever aktivt [Pro-abonnement](https://sokfirma.no/priser).

## Claude (web) og Claude Desktop — anbefalt

1. **Settings → Connectors → Add custom connector**
2. Lim inn `https://mcp.sokfirma.no/`
3. Klikk **Connect** — nettleseren åpner en godkjenningsside på sokfirma.no
4. Logg inn (hvis du ikke allerede er det) og godkjenn

Ferdig — ingen nøkler å håndtere.

> **Feilsøking:** Hvis tilkoblingen henger eller feiler etter at den har virket før, **slett connectoren helt** (via `...`-menyen) og legg den til på nytt. «Reconnect»-knappen gjenbruker gammel tilstand og hjelper sjelden.

## Claude Code (CLI)

```bash
claude mcp add sokfirma -t http \
  -H "Authorization: Bearer sk_mcp_..." \
  -- https://mcp.sokfirma.no/
```

## Cursor / Windsurf

Disse klientene snakker stdio og trenger [`mcp-remote`](https://www.npmjs.com/package/mcp-remote) som bro. Legg til i klientens MCP-konfigurasjon:

```json
{
  "mcpServers": {
    "sokfirma": {
      "command": "npx",
      "args": [
        "mcp-remote",
        "https://mcp.sokfirma.no/",
        "--header",
        "Authorization: Bearer sk_mcp_..."
      ]
    }
  }
}
```

## ChatGPT

Legg til som Custom Connector med URL `https://mcp.sokfirma.no/` og MCP-nøkkelen som Bearer-token.

## Administrere tilganger

På [sokfirma.no/dashboard/api](https://sokfirma.no/dashboard/api) kan du:

- Opprette og slette MCP-nøkler
- Se og trekke tilbake OAuth-godkjente applikasjoner («Autoriserte applikasjoner»)
- Følge med på dagsforbruket av kvoten

## Vanlige problemer

| Symptom | Sjekk |
|---|---|
| «Couldn't reach the MCP server» | Er abonnementet aktivt Pro? Prøv å slette og legge til connectoren på nytt |
| «Authorization failed» | Slett connectoren helt og legg til på nytt (gammel token-tilstand) |
| Nye verktøy vises ikke | Koble fra og til igjen — verktøylisten hentes per tilkobling |
| 403 fra verktøykall | Nøkkelen har feil scope — `sk_api_`-nøkler virker ikke mot MCP, bruk `sk_mcp_` |
