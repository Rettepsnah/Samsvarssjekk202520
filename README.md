✈️ Compliance Gap Analysis Tool - (EU) 2025/20 

Dette er et frittstående, nettleserbasert verktøy utviklet for å hjelpe organisasjoner med å gjennomføre en GAP-analyse opp mot det nye regelverket (EU) 2025/20 (Ground Handling).

Verktøyet kjører 100% lokalt i nettleseren (client-side), krever ingen installasjon av server eller database, og lagrer data trygt i brukerens lokale nettleser (localStorage) eller via fil-eksport.


🌟 Hovedfunksjoner

Interaktivt Dashboard: Visuell oversikt over fremdrift, samsvarsgrad og nedtelling til ikrafttredelse.

Regelverkssjekk: Komplett liste over krav fra Annex I (Part-ORGH) og Annex II (Part-GH.OPS).

Status-tracking: Marker krav som OK, Delvis, Avvik eller N/A.

Handlingsplan: Automatisk generering av oppfølgingsliste for punkter som krever tiltak, med ansvarlig og frist.

Data-persistens: Automatisk lagring til localStorage slik at du ikke mister arbeid ved oppdatering av siden.

Import/Eksport:

💾 Lagre/Åpne prosjekter som JSON.

📊 Eksport til CSV (Excel).

📄 Generer profesjonell statusrapport som PDF.

Søk og Filtrering: Kraftig søkefunksjon og filtrering på delområder (Subparts) og kravtype (IR/AMC).


📂 Filstruktur

Prosjektet består av fire kjernefiler som utgjør hele applikasjonen:

Plaintext
/
├── index.html      # Applikasjonens struktur og GUI
├── style.css       # Design og layout (CSS Variables for enkel theming)
├── script.js       # All logikk (DOM-manipulasjon, lagring, event listeners)
├── data.js         # Databasen: Inneholder regelverket (JSON-struktur)
└── README.md       # Dokumentasjon

Biblioteker (CDN)
Verktøyet henter følgende biblioteker via CDN (krever internettilgang ved lasting):

Chart.js: For grafiske fremstillinger i dashboardet.

jsPDF & AutoTable: For generering av PDF-rapporter.


🚀 Hvordan kjøre verktøyet

Siden applikasjonen ikke har noen backend, er det svært enkelt å komme i gang:

Last ned eller klon dette repositoriet.

Sørg for at alle filene ligger i samme mappe.

Dobbeltklikk på index.html for å åpne verktøyet i din nettleser.


🛠️ Kodebase og Tilpasning

1. Regelverksdata (data.js)
Alle kravene ligger lagret i en konstant variabel REGULATION_DATA.
For å oppdatere tekst eller legge til nye krav, redigerer du dette objektet.

Struktur:

JavaScript
const REGULATION_DATA = {
    'part-org': [
        { 
            subpart: "GEN", 
            type: "IR", 
            ref: "ORGH.GEN.100", 
            req: "Scope...", 
            ... 
        },
        // ...
    ],
    'part-ops': [ ... ]
};

2. Logikk (script.js)
Logikken er bygget opp rundt objektet appData.

Initialisering: Ved oppstart sjekkes localStorage. Hvis tomt, lastes data fra data.js.

Rendering: Funksjonen renderTable() bygger HTML-tabellene dynamisk basert på dataene.

Lagring: Alle endringer i input-felter trigger updateRow(), som oppdaterer appData og lagrer til localStorage.

3. Design (style.css)
Designet bruker CSS-variabler i :root for farger. Du kan enkelt endre fargetemaet ved å justere disse:

CSS
:root {
    --primary-color: #00305e;  /* Hovedfarge (Header) */
    --accent-color: #0099cc;   /* Aksentfarge (Søk/Tabs) */
    /* ... */
}


⚠️ Disclaimer
Dette verktøyet er ment som et hjelpemiddel for samsvarsvurdering. Selv om regelverksdataene i data.js er basert på (EU) 2025/20, er det brukerens ansvar å verifisere samsvar mot offisielle kilder (EASA/Lovdata). Utviklerne tar ikke ansvar for eventuelle feil i lovtekstene eller manglende krav.


Lisens
Dette prosjektet er åpen kildekode. Du står fritt til å bruke, endre og distribuere det internt i din organisasjon.
