## waar ik aan dacht voor mijn project:

- In het midden een vinyl plaat die half afgesneden is zodat hij minimalistisch eruit ziet. Die vinyl plaat staat stil, maar begint met spelen zodra de gebruiker iets afspeelt op spotify zelf (live sync). Deze hele vinyl plaat is eigenlijk meer een esthetiek itempje dan iets waardevols. Het is de visuele esthetieke epitoom van de dataVISUALISATIE. Deze vinyl player zal ook play pause next controls hebben (indien mogelijk met de API). verder zal er iets van een gradient of glow achter de vinyl plaat zitten op basis van de kleur van de album cover in het midden van de VinylPlaat

## waar ik verder aan dacht wat betreft echte data was:

- Je ziet informatie over de track die je op dit moment luistert en dsu op de vinyl plaat staat. Ik weet nog niet wat voor informatie over de track beschikbaar is. Ik hoop op iets van een backstory over het liedje, wat info over de artiest, wat de ranking van spotify is, hoeveel luisteraars, dansbaarheid score en weet ik t wat allemaal. Ik moet nog even goed kijken wat de spotify API allemaal aanbied. Voor nu is dit een beetje wat ik in mn hoofd heb. Afhangend van hoe snel en soepel dit gaat zal ik het natuurlijk verder uitbreiden maar om te beginnen is dit mijn idee.

## Koppeling Spotify ↔ D3 ↔ Visuele Feature

* Laten genereren door ChatGPT aan de hand van mijn eigen concept briefing 

| Spotify API (veld/endpoint) | D3 endpoint | Visuele feature / actie |
| --- | --- | --- |
| **N.v.t.** (geen API nodig) | `d3-selection` | **Vinyl tekenen** als SVG (halve plaat) |
| `/me/player` of `/me/player/currently-playing` → `is_playing`, `progress_ms`, `item.duration_ms` | `d3-timer` *(of)* `d3-transition` | **Animatie**: plaat draait bij play, stopt bij pause; progress kan mee bewegen |
| `item.album.images[0].url` (zelfde endpoint als boven) | `d3-interpolateRgb`, `d3-color` | **Glow**: kleur/gradient uit albumcover |
| `item.popularity` (via `currently-playing` of `/tracks/{id}`) | `d3-scaleLinear` + `d3-selection` | **Grootte** vinyl schaalt subtiel met popularity |
| **N.v.t.** (algemene data-vis slots, later invulbaar) | `d3-shape` (*bv.* `arc`, `lineRadial`) | **Overige grafieken** (radar/boog, optioneel) |

## name contenders:

* Orbitune
* Spectra
* Sonora


## Bronnen:

https://d3js.org/api

https://developer.spotify.com/documentation/web-api

https://developer.spotify.com/documentation/web-playback-sdk