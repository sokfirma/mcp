# Verktøy-referanse

[← Tilbake til MCP-oversikten](README.md)

MCP-serveren eksponerer **34 verktøy**. **Kost** er kvotevekten per kall — verktøykall teller mot samme daglige kvote (500/dag) som [REST-API-et](../api/kvoter-og-grenser.md).

Organisasjonsnummer (`org_no`) er alltid 9 siffer. Liste-verktøy støtter paginering via `offset` og er bevisst begrenset (typisk 25–50 rader per kall) for å passe i assistentens kontekstvindu.

## Selskapsoppslag

| Verktøy | Kost | Beskrivelse |
|---|---|---|
| `lookup_company` | 1 | Selskapsdetaljer via org.nr — navn, org.form, bransje, adresse, ansatte, status |
| `search_companies` | 5 | Fritekstsøk etter selskaper på navn eller org.nr, med filtre (kommune, bransje, org.form) |
| `get_company_roles` | 1 | Roller og styre — daglig leder, styremedlemmer, revisor m.m. |
| `get_company_kunngjoeringer` | 1 | Kunngjøringer — konkursåpning, fusjon, godkjente årsregnskap m.m. |
| `get_company_fullmakt` | 1 | Signaturrett og prokura |
| `get_company_neighbors` | 1 | Andre selskaper på samme adresse |
| `get_company_similar` | 5 | Semantisk lignende selskaper (AI-basert likhetssøk) |

## Økonomi og regnskap

| Verktøy | Kost | Beskrivelse |
|---|---|---|
| `get_company_financials` | 3 | Regnskapstall per år — omsetning, resultat, eiendeler, gjeld |
| `get_annual_accounts_detail` | 3 | Komplett årsregnskap — detaljert resultatregnskap og balanse, linje for linje |
| `get_company_benchmark` | 3 | Bransjepercentiler — hvor selskapet rangerer innen sin bransje på omsetning, marginer og soliditet |

## Eierskap og konsern

| Verktøy | Kost | Beskrivelse |
|---|---|---|
| `get_company_shareholders` | 1 | Aksjonærliste med eierandeler |
| `get_company_ownership_chain` | 3 | Eierskapskjeden oppover (kontrollerende eiere, >50 %) |
| `get_company_konsern` | 1 | Konsernstruktur — morselskap og datterselskaper |
| `get_company_network_graph` | 3 | Nettverksgraf — personer og relaterte selskaper rundt et selskap |

## Personer

| Verktøy | Kost | Beskrivelse |
|---|---|---|
| `get_person_detail` | 1 | Rolleoversikt for en person — hvilke selskaper personen har roller i |
| `search_people` | 5 | Søk etter personer i styrer og roller på navn |
| `get_person_network_graph` | 5 | Personens nettverk — selskaper og forbindelser |

## Feeds og endringer

| Verktøy | Kost | Beskrivelse |
|---|---|---|
| `get_new_companies` | 1 | Nyregistrerte selskaper siste dager, med filtre |
| `get_recent_bankruptcies` | 1 | Konkurser siste dager, med filtre |
| `get_company_changes` | 1 | Siste endringer i norske selskaper (roller, regnskap, selskapsdata m.m.) |

## Markedsanalyse og statistikk

| Verktøy | Kost | Beskrivelse |
|---|---|---|
| `market_analysis` | 3 | Filtrert selskapsliste — bransje, kommune/fylke, ansatte, omsetning, sortering |
| `list_nace_divisions` | 1 | Alle 87 2-sifrede NACE-divisjoner med antall selskaper. Bruk denne først for å finne riktig bransjekode |
| `list_nace_classes` | 1 | NACE-klasser (4–5 siffer) innenfor en divisjon |
| `get_industry_stats` | 1 | Bransjestatistikk for en NACE-kode eller -prefiks |
| `get_kommune_stats` | 1 | Kommunestatistikk — antall selskaper, ansatte, omsetning |
| `get_fylke_stats` | 1 | Fylkesrangering — toppselskaper i et fylke |

## Offentlig støtte og IP

| Verktøy | Kost | Beskrivelse |
|---|---|---|
| `get_company_grants` | 1 | Offentlig finansiering — tilskudd, lån, forskningsstøtte, FoU-skattefradrag |
| `get_company_ip` | 1 | Immaterielle rettigheter — varemerker, patenter, design |

## Offentlige anbud

| Verktøy | Kost | Beskrivelse |
|---|---|---|
| `search_tenders` | 5 | Fullt anbudssøk — fritekst, status, CPV, geografi, verdi, datoer |
| `get_active_tenders` | 3 | Aktive anbud akkurat nå, nærmeste frist først |
| `get_tender` | 1 | Fullt anbudsdetalj for én kunngjøring (notice_id) |
| `get_company_tenders` | 1 | Anbud en organisasjon har vunnet eller utlyst |

## Stillingsannonser

| Verktøy | Kost | Beskrivelse |
|---|---|---|
| `search_stillinger` | 3 | Søk i aktive stillingsannonser — fritekst, kommune, fylke, yrke. Kontaktinformasjon er aldri inkludert |
| `get_company_stillinger` | 1 | Aktive stillingsannonser for en organisasjon, med aggregater |

## Tips for gode resultater

- **Be assistenten finne org.nr først.** De fleste verktøyene tar org.nr — `search_companies` (eller `lookup_company` hvis du har nummeret) er naturlig startpunkt.
- **Bransjesøk:** be assistenten bruke `list_nace_divisions` → `list_nace_classes` for å finne riktig NACE-kode før `market_analysis`.
- **Store resultatsett pagineres.** Svar over en viss størrelse kuttes automatisk med et hint om å hente neste side via `offset`.
