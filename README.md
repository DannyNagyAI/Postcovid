# Postcovidguiden

Gratis webbapp om att leva med postcovid. Ett projekt av Danne ([dannenagy.com](https://dannenagy.com)).

- `/` En dag med postcovid (svenska)
- `/en/` A day with long COVID (engelska)

Ren HTML, CSS och JavaScript. Inget byggsteg, inga beroenden och inga spårare. Typsnittet Lexend ligger i `fonts/`, så sidan hämtar inget från Google.

## Publicera

1. Importera repot i Vercel eller Netlify (välj "inget ramverk", publiceringsmapp är roten), eller slå på GitHub Pages för grenen `main`.
2. Lägg till domänen `postcovidguiden.com` hos värden. Värden visar exakt vilka DNS-poster du ska lägga in hos domänregistraren (GoDaddy).
3. Slå på HTTPS hos värden. Alla tre värdarna fixar certifikatet gratis, så du behöver inte köpa SSL hos GoDaddy.

Filen `CNAME` används bara av GitHub Pages och kan ligga kvar oavsett värd.

## Filer

- `og-sv.png`, `og-en.png` – delningsbilder för LinkedIn och andra sociala medier
- `favicon.svg`, `apple-touch-icon.png` – ikoner
- `robots.txt`, `sitemap.xml` – för sökmotorer
- `404.html` – sida för adresser som inte finns
- `i-din-takt/` – äldre sida som inte längre länkas från appen

Innehållet ersätter inte vård. Vid akuta besvär, ring 112. För sjukvårdsrådgivning, ring 1177.
