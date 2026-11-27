# Design

## Palette (from the GA Instagram)
| Token | Hex | Use |
|---|---|---|
| `--bg` | `#140807` | page background (dark burgundy) |
| `--bg2` | `#22100d` | cards |
| `--ink` | `#fbeedd` | text (cream) |
| `--gold` | `#fbe3a9` | Instagram cream — buttons, prices |
| `--flame` | `#e0a15a` | gold of the GA bull logo |
| `--red` | `#8e1a1e` | GA burgundy — tags, text on cream |

Change them in the `:root` block at the top of `index.html`.

## Typography
- Headings: **Anton** (uppercase)
- Body: **Inter**

## Sections
1. Hero — 3D rotating döner (Three.js), logo, live open/closed badge, rating 4,6
2. Marquee
3. Why GA — 4 strengths
4. Menu — 14 dishes, category tabs, price on card, click → story + fun fact
5. Fait maison — photos + checklist
6. Stats counters
7. Instagram gallery + lightbox
8. Reviews carousel (real quotes)
9. Hours + Google Maps embed
10. Final CTA, footer

## Interactions
Order modal (Instagram / Google Maps / phone), 3D tilt cards, magnetic buttons, ember particles, cursor glow, scroll reveals. `prefers-reduced-motion` is respected.

## Version téléphone
- Barre d'onglets en bas : Menu · Appeler · Y aller · Commander
- Döner 3D en haut de l'écran (photo si la 3D ne charge pas), titre en dessous
- Onglets du menu qui restent visibles et défilent horizontalement
- Fiche plat en tiroir (bottom sheet), fermeture par glissement vers le bas
- Vibration légère au toucher (Android), 3D allégée, effets souris désactivés
