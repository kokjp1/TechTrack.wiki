# 🎶 Vinyl Insights

> *Where music meets data.*

---

## 📀 Over het project
**Vinyl Insights** is een interactieve data-visualisatie die de brug slaat tussen **muziekbeleving** en **data-analyse**.  
Centraal staat een minimalistische **vinyl-plaat** die realtime reageert op wat jij luistert via **Spotify**.  
De visualisatie combineert de **Spotify API** met **D3.js** om een dynamische, audiovisuele ervaring te creëren waarin muziek letterlijk tot leven komt.

---

## 🧩 Conceptuele kern
De vinyl-plaat fungeert als het **esthetische middelpunt** van de interface.  
Wanneer je muziek afspeelt, begint de plaat zachtjes te draaien — pauzeer je, dan stopt hij.  
Achter de plaat gloeit een subtiele **kleur-gradient**, afgeleid van de album-art van de huidige track.  
Elke visuele beweging is gekoppeld aan Spotify-data:

| Spotify API | D3-functie | Visuele actie |
|--------------|-------------|----------------|
| `/me/player/currently-playing` | `d3-timer` / `d3-transition` | Animatie: draaiing bij play/pause |
| `item.album.images[0].url` | `d3-color` / `d3-interpolateRgb` | Dynamische glow op basis van albumkleur |
| `item.popularity` | `d3-scaleLinear` | Schaal vinyl subtiel op populariteit |
| *(optioneel)* Track-stats | `d3-shape` | Extra grafieken rondom de vinylplaat |

Het project draait dus om **visuele vertaling van audio-data** — een balans tussen functionele data-weergave en artistieke expressie.

---

## 🧠 Doel
Het doel van Vinyl Insights is te onderzoeken **hoe data-visualisatie kan bijdragen aan een meer tastbare muziekervaring**.  
Waar traditionele visualisaties vaak puur informatief zijn, richt Vinyl Insights zich op **gevoel, ritme en esthetiek** — zonder de data-nauwkeurigheid te verliezen.

---

## 🛠 Technologie
- **D3.js** — voor SVG-rendering, animaties en kleurinterpolatie  
- **Spotify Web API** — voor live-data van de huidige track  
- **HTML / CSS / JavaScript (ES6)** — front-end structuur  
- *(optioneel)* Web Playback SDK — om daadwerkelijke audio-sync te realiseren  

---

## 🔮 Toekomstige uitbreidingen
- Visualisatie van **dansbaarheid**, **energy** of **tempo**  
- Vergelijking van luistergewoonten per gebruiker  
- Alternatieve weergaves zoals **vinyl-groeven** of **golflijnen**  
- Uitbreiding naar **album- en artiestanalyse**

---

## 👤 Auteur
**James Kok**  
Front-end / data-visualisatie designer  
[GitHub ↗](https://github.com/kokjp1)

---

### 📄 Footer
*Vinyl Insights — An exploration of data, rhythm, and visual harmony.*
