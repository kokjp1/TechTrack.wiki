## Voorbeeld van hoe spotify /currently-playing teruggeeft. 

[Demo Fetch JSON ↗](https://github.com/kokjp1/TechTrack/blob/main/wiki/currently-playing.json)

Hier zie je een voorbeeld van alle data die spotify teruggeeft onder de "now playing" endpoint. Dit geeft eigenlijk al heel veel data weer omdat het een volledig track ID teruggeeft, waaronder een heleboel dingen vallen zoals album en artiest. In mijn geval is wel meer dan de helft van deze data onnodig. Dingen als `available_markets`, en technische dingen zoals `external_url` ga ik niet gebruiken. Ik moet deze data dus flink gaan filteren. 

Mijn doel is om een eigen object te maken van de current track, met alleen de data die ik nodig heb. Op deze manier kan ik gewoon een eigen data object aanroepen in mijn bestanden en hoef ik maar een keertje de data heel goed te filteren/opschonen.

Idealiter ga ik zelfs aan de slag met een svelte store om het in elk bestand heel makkelijk beschikbaar te maken.

Ik heb in [🎧 Spotify Endpoints ↗](Spotify-API-Endpoints) een lijst gemaakt van welke endpoints/data uit dit JSON bestand me waardevol lijken