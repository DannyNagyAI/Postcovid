# postcovid.app

Gratis webbapp om att leva med postcovid. Ett projekt av Danne ([dannenagy.com](https://dannenagy.com)).

- `/` En dag med postcovid (svenska)
- `/en/` A day with long COVID (engelska)
- `/i-din-takt/` I din takt, stöd i vardagen

Ren HTML, CSS och JavaScript. Inget byggsteg, inga beroenden och inga spårare. Typsnittet Lexend ligger i `fonts/`, så sidan hämtar inget från Google.

## Publicera

1. Importera repot i Vercel eller Netlify (välj "inget ramverk", publiceringsmapp är roten), eller slå på GitHub Pages för grenen `main`.
2. Lägg till domänen `postcovid.app` hos värden. Värden visar exakt vilka DNS-poster du ska lägga in hos domänregistraren.
3. `.app` kräver HTTPS. Alla tre värdarna fixar certifikatet automatiskt.

Filen `CNAME` används bara av GitHub Pages och kan ligga kvar oavsett värd.

## Filer

- `og-sv.png`, `og-en.png` – delningsbilder för LinkedIn och andra sociala medier
- `favicon.svg`, `apple-touch-icon.png` – ikoner
- `robots.txt`, `sitemap.xml` – för sökmotorer
- `404.html` – sida för adresser som inte finns

Innehållet ersätter inte vård. Vid akuta besvär, ring 112. För sjukvårdsrådgivning, ring 1177.
