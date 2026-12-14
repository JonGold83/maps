# Mapy – dlaždice ortofot pro jongold83.github.io/JonGaussianSplatts

Vlastní dlaždice fotogrammetrických map (export z WebODM převedený na WebP), které používá mapová stránka webu
[Gaussian Splaty z dronu](https://jongold83.github.io/JonGaussianSplatts/).

Struktura (XYZ, Web Mercator):
- `<lokalita-datum>/ortho/{z}/{x}/{y}.webp` – ortofoto
- `<lokalita-datum>/dsm/{z}/{x}/{y}.webp` – barevný model povrchu (náhled)
- `<lokalita-datum>/elev/{z}/{x}/{y}.png` – výšky v RGB (Terrarium: výška = R·256 + G + B/256 − 32768 m), z `odm_dem/dsm.tif` skriptem `tools/dem2terrarium.py`

| Složka | Lokalita | Zdroj |
|---|---|---|
| `domy-2026-11-07` | Domy nad Vltavským údolím, 7. 11. 2026 | WebODM, šikmé snímky, GSD 1 cm (ortofoto do z23, DSM do z21, výšky z15–20, 302,8–331,7 m) |
| `domy-2026-07-21` | Domy nad Vltavským údolím, 21. 7. 2026 | WebODM (projekt 3, 81 fotek, přepočet s 11 vlícovacími body z Emlidu, 12. 12. 2026), GSD 2,2 cm; ortofoto do z22, DSM do z21, výšky z15–20 (elipsoidické) |
| `klecany-2025-08-10` | Stavba Klecany (domy), 10. 8. 2025 | WebODM projekt 4 (Air 2S, 216 fotek), GSD 1,2 cm; výšky 153,9–175,9 m (bez RTK) |
| `skola-2025-05-24` | Stavba školy Klecany, 24. 5. 2025 | WebODM projekt 5 (SKOLA 01), GSD 1,5 cm; výšky 225,7–263,8 m (bez RTK) |
| `skola-2025-05-31` | Stavba školy Klecany, 31. 5. 2025 | WebODM projekt 5 (SKOLA 02), GSD 1,5 cm; výšky 199,2–241,9 m (bez RTK) |
| `skola-2025-06-07` | Stavba školy Klecany, 7. 6. 2025 | WebODM projekt 5 (SKOLA 03), GSD 1,4 cm; výšky 250,3–273,6 m (bez RTK) |
| `skola-2025-06-14` | Stavba školy Klecany, 14. 6. 2025 | WebODM projekt 5 (SKOLA 04), GSD 1,4 cm; výšky 198,1–232,1 m (bez RTK) |
| `skola-2025-07-05` | Stavba školy Klecany, 5. 7. 2025 | WebODM projekt 5 (SKOLA 05), GSD 1,5 cm; výšky 254,8–294,9 m (bez RTK) |
| `skola-2025-08-10` | Stavba školy Klecany, 10. 8. 2025 | WebODM projekt 5 (SKOLA 06), GSD 1,5 cm; výšky 156,2–185,2 m (bez RTK) |
| `skola-2026-08-29` | Stavba školy Klecany, 29. 8. 2026 | WebODM projekt 5 (SKOLA 10, M3E bez RTK); výšky 320,8–346,1 m |
| `skola-2026-10-17` | Stavba školy Klecany, 17. 10. 2026 | WebODM projekt 5 (SKOLA 11, M3E RTK fix) – reference zarovnání školy; výšky 317,9–344,3 m |

14. 12. 2026: verze školy bez RTK (skola 2025-05-24 … 2026-08-29) a klecany-2025-08-10 nahrazeny narovnanými dlaždicemi (společné vyrovnání na RTK let, ±5–10 cm); posun (shift) v maps.js už nemají.
