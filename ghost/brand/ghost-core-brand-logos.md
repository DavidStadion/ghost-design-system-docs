---
id: ghost-core-brand-logos
name: Brand — Logos & Crests
category: brand
figma_file: 7u3dBqNggFnqj9MS4M1yD9
figma_node: 1:1534
figma_page: "Football"
token_source: "DavidStadion/ghost-design-system-tokens"
version: "Ghost Core 2.0"
---

# Brand — Logos & Crests

Club logos and crests stored in the shared Asset Library (`Asset Library — Crests — Logos`). Separate from the main Ghost Core Figma file. Each club/league is a component set with `Team=` and optionally `ColourWay=` variant properties.

Asset library file key: `7u3dBqNggFnqj9MS4M1yD9`

---

## File Structure

```
Football (page 1:1534)
  └── Clubs (frame 27:243)
        └── Logos (frame 27:246)
              ├── EnglishLeagues  (component set 27:254)
              ├── PremierLeague   (component set 27:437)
              ├── ScottishLeagues (component set 682:199)
              ├── La Liga         (component set 27:567)
              ├── MLS             (component set 296:16)
              ├── Bundesliga      (component set 337:16)
              ├── Süper Lig       (component set 692:199)
              ├── Ligue 1         (component set 722:199)
              ├── Portuguese Primeira Liga (component set 740:210)
              ├── SaudiPro        (component set 488:265)
              └── Intl            (component set 307:92)
  └── Competitions (frame 27:650)
        └── Logos — English, UEFA, FIFA, Europe, Saudi, ClubWorldCup
  └── EFC (frame 583:265)
        └── EFC Members (component set 583:4258)
```

---

## Variant Properties

Most component sets use a single property:

| Property | Values                        |
|----------|-------------------------------|
| `Team`   | `Default`, `[Club Name]`, … |

SaudiPro uses two properties:

| Property    | Values                       |
|-------------|------------------------------|
| `Team`      | `Default`, `Al-Ittihad_Club`, `Al-Hilal`, `Al-Nassr`, `Al Ahli`, `Al-Qadsiah`, … |
| `ColourWay` | `Default`, `Colour`, `White`, `Black` |

---

## Club Coverage by League

| League / Set        | Node       | Sample teams                                             |
|---------------------|------------|----------------------------------------------------------|
| English Leagues     | `27:254`   | Arsenal, Aston Villa, Barnsley, Blackburn, Blackpool, Accrington Stanley, AFC Wimbledon, Barrow, Birmingham… |
| Premier League      | `27:437`   | Arsenal, Aston Villa, Brentford, Brighton, Burnley, Chelsea, Crystal Palace, Everton, Bournemouth… |
| Scottish Leagues    | `682:199`  | Aberdeen, Celtic, Dundee, Dundee United, Falkirk, Hearts, Hibs, Kilmarnock, Livingstone… |
| La Liga             | `27:567`   | Barcelona, Atlético Madrid, Athletic Bilbao, Almería, Granada, Getafe, Celta de Vigo, Real Betis, Girona… |
| MLS                 | `296:16`   | Inter Miami, Nashville, NYC, Columbus, Orlando, FC Cincinnati |
| Bundesliga          | `337:16`   | FC Bayern Munich, Borussia Dortmund                      |
| Süper Lig           | `692:199`  | Galatasaray                                              |
| Ligue 1             | `722:199`  | PSG                                                      |
| Portuguesa Primeira | `740:210`  | Benfica                                                  |
| Saudi Pro League    | `488:265`  | Al-Ittihad, Al-Hilal, Al-Nassr, Al Ahli, Al-Qadsiah…   |
| International       | `307:92`   | England, Argentina, Wales, Denmark, Germany, Brazil, Norway, Spain, Nigeria… |
| EFC Members         | `583:4258` | ACM, Ajax, Arsenal, Atletico, Bayern, BVB, Brentford, Celtic, Chelsea… |

---

## Competition Logos

| Competition group | Variants included                                    |
|-------------------|------------------------------------------------------|
| Competitions      | English, UEFA, FIFA, Europe, Saudi, Club World Cup   |

---

## Usage Guidelines

- Always use the correct `ColourWay` variant for the surface the logo appears on
- Default `Team=Default` is a placeholder — never use in production
- Do not recreate or rasterise logo assets — always import from this library
- For new brand forks: confirm which league component set applies and add the specific club variant if not already present

---

## Theming / Cloning Guide

1. **For a new brand** — identify the correct league component set and `Team=` variant
2. **ColourWay** — use `Colour` for light surfaces, `White` for dark/image backgrounds, `Black` for print
3. **Adding a new club** — add a new `Team=` variant to the appropriate league component set in the Asset Library file (not in the brand fork)
4. **Competitions** — use the Competitions logos when displaying tournament/competition context alongside club logos
