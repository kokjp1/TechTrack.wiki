## Sessie samenvatting data opslag

Is het beter om alleen de ID van het liedje op te slaan als de sessie loopt?

Of

Is het beter om het hele data object van het liedje op te slaan als de sessie loopt?

trackId, title, artistNames[], durationMs, popularity, artistPopularity?, image?

startedAt, endedAt, playedMs, counted (true/false o.b.v. drempel)
Waarom niet alleen ID?

Recap zonder extra API-calls (snel, stabiel, geen rate-limit).

Je “bevriest” de sessierealiteit (populariteit kan later wijzigen).

Offline/expired token? Recap blijft werken.