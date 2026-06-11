# sokfirma.no MCP-server

[MCP-server](https://modelcontextprotocol.io/) som gir AI-assistenter (Claude, ChatGPT m.fl.) direkte tilgang til norske selskapsdata — selskapsoppslag, regnskap, roller, aksjonærer, konsern, anbud, stillingsannonser og mer, som 34 verktøy.

**Server-URL:** `https://mcp.sokfirma.no/`

MCP-tilgang er tilgjengelig for [Pro-abonnenter](https://sokfirma.no/priser) (299 kr/mnd).

## Kom i gang

Raskeste vei (Claude på web eller desktop):

1. Bli Pro-bruker på [sokfirma.no/priser](https://sokfirma.no/priser)
2. I Claude: **Settings → Connectors → Add custom connector**, lim inn `https://mcp.sokfirma.no/`
3. Godkjenn tilgangen i nettleseren (OAuth) — du logger inn med din sokfirma-konto

Deretter kan du spørre Claude ting som:

> «Hent regnskapstallene for Bouvet ASA de siste tre årene og sammenlign med bransjen.»

> «Finn aktive offentlige anbud innen programvareutvikling med frist de neste 30 dagene.»

> «Hvem sitter i styret i selskap 974442167, og hvilke andre selskaper har de roller i?»

## Dokumentasjon

| Side | Innhold |
|---|---|
| [Oppsett per klient](oppsett.md) | Tilkobling fra claude.ai, Claude Desktop, Claude Code, Cursor, Windsurf, ChatGPT |
| [Verktøy-referanse](verktoy.md) | Alle 34 verktøy med beskrivelse og kvotekost |

## Hvordan det virker

- **Transport:** Streamable HTTP (standard MCP).
- **Autentisering:** OAuth 2.1 (anbefalt — brukes automatisk av claude.ai og Claude Desktop) eller en manuell MCP-nøkkel (`sk_mcp_...`) fra [dashbordet](https://sokfirma.no/dashboard/api).
- **Kvote:** Verktøykall teller mot samme daglige kvote som [REST-API-et](../api/README.md) — 500 vektede kall per dag. Hvert verktøy koster 1, 3 eller 5 avhengig av tyngde. Ingen kredittrekk.
- **Norske beskrivelser:** Verktøyene er beskrevet på norsk, slik at assistenten forstår norsk fagterminologi (org.nr, NACE, kunngjøringer, prokura osv.).

## REST-API

Bygger du noe programmatisk i stedet? Samme data er tilgjengelig som vanlig REST på [api.sokfirma.no](../api/README.md).

## Vilkår og kontakt

- [Vilkår](https://sokfirma.no/vilkar) · [Personvern](https://sokfirma.no/personvern)
- Spørsmål? [sokfirma.no/kontakt](https://sokfirma.no/kontakt)
