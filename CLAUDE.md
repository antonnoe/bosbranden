# CLAUDE.md

Repo: bosbranden

## Wat dit is
Brandrisico Frankrijk: een Nederlandstalige tool met het verwachte bosbrandgevaar per departement (Météo des forêts), Vigilance, NASA FIRMS-satellietwaarnemingen, FR-Alert-meldingen, een rookmodule (windbaan vanaf hittebronnen) en een nieuwslade (bron: README.md).

## Live adres
https://bosbranden.vercel.app (README.md). In app/layout.tsx is de standaardwaarde voor NEXT_PUBLIC_SITE_URL https://bosbranden.nederlanders.fr.

## Opbouw
- app/: pagina's `/` (page.tsx), `/start`, `/rook`; API-routes onder app/api: danger, waarnemingen, rookpluimen, vigilance (plus vigilance/debug), fr-alert, nieuws, assistent, satellietbeeld, status, status/vervaldata, debug (plus debug/media).
- components/: React-componenten en CSS-modules (waaronder components/kaart met de Leaflet-schil).
- lib/: servercode en pure logica (meteofrance, vigilance, firms, rookdrift, rookbeoordeling, mediakoppeling, nieuws-*, fr-alert, assistent-*, enzovoort).
- data/: nieuwsbronnen, uitleg, vervaldata, FR-Alert-fallback, assistent-prompt, noodsignalen, nieuwsfeiten.
- scripts/: tests (`npm test`), generate-map.mjs, probeer-feeds.mjs, meet-nieuws-cache.mjs, key-vervaldatum.ts.
- docs/: UX-BESLUITEN.md en NIEUWS-AFNAME-UIT-NLFR-MENU.md. Verder INVENTARISATIE.md, public/ (departementen.geojson, infographics) en ning/bosbranden.html.
- .github/workflows/feedcontrole.yml: wekelijkse controle van de nieuwsfeeds.

## Techniek
Next.js 15 (App Router) met React 19 en TypeScript. Leaflet wordt direct gebruikt, zonder react-leaflet. @anthropic-ai/sdk voor de AI-duider. Tests draaien met `node --experimental-strip-types` via `npm test`.

## Externe diensten en namen van omgevingsvariabelen
- Météo-France (Météo des forêts en Vigilance): METEOFRANCE_API_KEY.
- NASA FIRMS: FIRMS_MAP_KEY.
- Anthropic (route /api/assistent): ANTHROPIC_API_KEY.
- Overig: VIGILANCE_DEBUG (opent /api/vigilance/debug, nooit op production), NEXT_PUBLIC_SITE_URL, NIEUWS_SAMENVAT_URL (samenvattingsdienst, standaard if-tools-api op Vercel), VERCEL_ENV.
- Zonder sleutel: Open-Meteo (wind), IGN Géoplateforme (kaarttegels en geocodering), NASA GIBS, fr-alert.gouv.fr (HTML-scrape), regionale nieuwsfeeds.

## Hoe het live gaat
Vercel (framework Next.js), de omgevingsvariabelen staan in Vercel. Controle na deploy: /api/debug, /api/waarnemingen en /. Embedden kan met `?embed=1` (README.md).

## Regels en besluiten
- Bron README.md: een satellietdetectie heet satellietwaarneming, hittebron of detectie en is geen bevestigde natuurbrand. Een ontbrekend fenomeen bij Vigilance betekent niet beoordeeld, nooit niveau 1. De Vigilance-schaal en de brandrisicoschaal worden niet in één legenda gemengd. Leaflet blijft een bewuste uitzondering, geen precedent voor losse dependencies.
- Bron docs/UX-BESLUITEN.md: navigatie met drie bestemmingen (Start, Kaart, Rookpaden). Postcode blijft optioneel. "Heel Frankrijk" staat op vaste plek. Persoonlijk kerncijfer met radius 75 km vanaf het departementmiddelpunt.

## Laatst nagelopen
Laatst nagelopen: 5 november 2026
