# Buxheti i familjes

Aplikacion i thjeshtë në shqip për menaxhimin e buxhetit familjar, i ndërtuar për telefon.

## Çfarë bën
- Shënon të hyrat e çdo muaji (rrogë, bonus, biznes e të tjera).
- Shënon shpenzimet sa herë që ndodhin, sipas kategorive: Ushqim, Banesa, Fatura, Transport, Shëndet, Fëmijët & shkolla, Argëtim, Tjetër.
- Tregon sa ka mbetur nga muaji dhe shpenzimet sipas kategorive.
- Jep statistika në fund të muajit: kursimi, mesatarja ditore, shpenzimi më i madh, grafiku i kategorive dhe krahasimi me muajin e kaluar.
- Ka temë të çelët dhe të errët sipas telefonit.

## Si ta përdorësh
Aplikacioni është një skedar i vetëm (`index.html`), pa instalime dhe pa server.
Të dhënat ruhen në shfletuesin e telefonit (`localStorage`), nuk dërgohen askund.

## Publikimi në GitHub Pages
1. Krijo një repozitor të ri në GitHub, p.sh. `buxheti-familjar`.
2. Ngarko përmbajtjen e kësaj dosjeje (`index.html`, `README.md`, `LICENSE`, `.gitignore`).
3. Hap **Settings → Pages**.
4. Te **Source** zgjidh **Deploy from a branch**, pastaj dega `main` dhe dosja `/ (root)`, dhe shtyp **Save**.
5. Pas rreth një minute aplikacioni hapet te `https://EMRI-YT.github.io/buxheti-familjar/`.
6. Hape lidhjen në telefon dhe zgjidh "Shto në ekranin kryesor" për ta përdorur si aplikacion.

## Shënim
Të dhënat janë të lidhura me shfletuesin dhe pajisjen. Nëse pastron të dhënat e shfletuesit, ato fshihen.

## Licenca
MIT
