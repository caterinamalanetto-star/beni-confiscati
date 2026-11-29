# Beni confiscati alle mafie – dataviz Radar QN

Pagine pubblicate su GitHub Pages. Ogni grafico legge il proprio CSV in `data/`: per aggiornarlo basta cambiare il CSV.

- **Sequestri e confische alle mafie per organizzazione**: https://caterinamalanetto-star.github.io/beni-confiscati/organizzazioni/
- **Immobili confiscati destinati e in gestione per regione**: https://caterinamalanetto-star.github.io/beni-confiscati/regioni/
- **Beni confiscati con confisca definitiva**: https://caterinamalanetto-star.github.io/beni-confiscati/confische-definitive/
- **Comuni che pubblicano l'elenco dei beni confiscati, per regione**: https://caterinamalanetto-star.github.io/beni-confiscati/trasparenza/
- **Mappa dei Comuni con beni confiscati che non pubblicano l'elenco**: https://caterinamalanetto-star.github.io/beni-confiscati/mappa-comuni/

## Dati e fonti

- `data/dia-organizzazioni.csv`: Direzione investigativa antimafia, sequestri e confische di prevenzione (D.Lgs. 159/2011) dal 1992 al 3° trimestre 2026. Valori cumulati in euro correnti, solo operazioni Dia. Nomi delle organizzazioni riscritti in stile giornalistico («Cosa nostra», «Criminalità organizzata pugliese»); la colonna della quota è quella della Dia, il grafico la ricalcola dai valori in euro.
- `data/anbsc-immobili-regioni-2025.csv`: Anbsc, Relazione sull'attività svolta 2025, tabelle 1 (immobili destinati, totale 27.847) e 11 (immobili in gestione, totale 19.414, di cui 44 all'estero) al 31 dicembre 2025. Le colonne `Colonna` e `Riga` sono la posizione nella mappa a quadrati. Mezzogiorno = Abruzzo, Molise, Campania, Puglia, Basilicata, Calabria, Sicilia, Sardegna.
- `data/giustizia-confische-anno.csv`: ministero della Giustizia, Relazione semestrale al Parlamento sui beni sequestrati e confiscati, 1° semestre 2026: tabella 5 (per anno di emissione della confisca, 2021-2025) e tabelle 6 e 7 (totali per area dal 1° gennaio 2021). Solo misure di prevenzione.
- `data/rimandati-comuni-regioni.csv`: Libera, Gruppo Abele, Università di Torino, RimanDATI 4ª edizione, dataset degli enti monitorati. Solo Comuni (1.173); conteggiato come «pubblica» lo stato «Elenco in formato tabellare». Escluso il Comune di Erice per l'errore segnalato nella nota postuma degli autori (22 ottobre 2026); nomi delle regioni uniformati.

- `data/rimandati-comuni-mappa.csv`: stessi Comuni di RimanDATI (Erice escluso) con le coordinate del centro del territorio comunale, calcolate dai confini openpolis/Istat (`openpolis/geojson-italy`). Nomi con caratteri accentati corrotti nel file originale corretti; i Comuni fusi dopo il monitoraggio sono collocati nel nuovo Comune (Grancona → Val Liona, Prestine → Bienno, Tavarnelle Val di Pesa → Barberino Tavarnelle, Zelo Surrigone → Vermezzo con Zelo; Capaccio → Capaccio Paestum, Ionadi → Jonadi, Montebello Ionico → Montebello Jonico, Puegnago sul Garda → Puegnago del Garda per il nome ufficiale).
- `data/regioni-italia.topo.json`, `data/province-italia.topo.json`: confini di regioni e province (comprese le nuove province sarde), openpolis su dati Istat. La colonna `Provincia` della mappa viene da questi confini.

## Snippet per il CMS

Vedi `index.html`: per ogni dataviz c'è l'iframe con lo script inline. Se ci sono più dataviz nello stesso articolo, lo script può restare in ognuna (il controllo `__radarQNv2` evita doppioni).
