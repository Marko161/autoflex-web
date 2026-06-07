# AutoFlex — firemná webová stránka

Statická webová stránka pre **AutoFlex, s.r.o.** — autoservis a pneuservis v Žiline.

## Technológie

Plain HTML, CSS a vanilla JavaScript. Žiadne build-kroky, žiadne závislosti.

## Stránky

| Súbor | Popis |
|---|---|
| `index.html` | Domovská stránka (hero, služby, o nás, recenzie, cenník, galéria, formulár) |
| `sluzby.html` | Kompletný prehľad služieb |
| `kontakt.html` | Kontaktné údaje, mapa, fakturačné info |
| `ochrana-osobnych-udajov.html` | GDPR / ochrana osobných údajov |
| `404.html` | Stránka nenájdená |

## Nasadenie

Deployed via **Netlify** (Git-based continuous deployment).
Každý push do hlavnej vetvy spustí automatický deploy.

> **Poznámka:** `.htaccess` obsahuje Apache konfiguráciu (redirecty, cache, bezpečnostné hlavičky).
> Na Netlify tieto pravidlá nemajú efekt — pre Netlify-natívne redirecty a hlavičky použite `netlify.toml`.
