# Aggiornamento automatico di Scalata

Questa procedura la segue l'attività programmata che gira a mezzanotte (ora italiana) per preparare i consigli del giorno dopo, e poi ogni ora per esiti e conferme (anche di notte, per le partite giapponesi del mattino). Si modifica **solo `data.json`**. Tutti gli orari sono Europe/Rome.

## Regole fisse

- Campionati: NBA, Serie A, Serie B, Liga, Segunda División, Premier League, Championship, Ligue 1, Ligue 2, Saudi Pro League, Liga 1 Romania, J1 League (Giappone), Champions League, Europa League.
- **Mercati da considerare tutti**, scegliendo per ogni partita la giocata con la probabilità più alta tra quelle a quota ≥ 1,40:
  - Calcio: 1X2, doppia chance (1X, X2, 12), GG/NG, Over/Under 1,5 · 2,5 · 3,5, Multigol (es. 1-3, 2-4).
  - NBA: vincente (testa a testa), handicap (spread), totale punti over/under, punti di una squadra.
  Per GG/NG e Over/Under la probabilità di mercato si calcola dalle due quote (sì/no, over/under) togliendo il margine; per il modello usa le probabilità BTTS e O/U di Forebet o simili.
- Si consigliano **solo quote da 1,40 in su**. In `consigli` metti 15–20 candidate con il campo `scalata` valorizzato: la web app mostra solo quelle con `scalata: true`. Tutte le scalate sono **all-in** (tutta la cassa su ogni step) e partono da **50 €**.
- Probabilità `p` = 75% probabilità di mercato senza margine (quote 1X2 o del mercato scelto, normalizzate) + 25% modello statistico (Forebet o simile). Mai inventare quote, risultati o statistiche: se un dato non si trova da fonti affidabili, non si usa.
- **Giocata da scalata** (campo `scalata: true`): l'obiettivo è che ogni giorno le scalate giochino, scegliendo la migliore giocata disponibile. `scalata: true` se TUTTE queste condizioni sono vere:
  1. `p ≥ 0.60` (per GG/NG, Over/Under e Multigol `p ≥ 0.62`).
  2. Il modello statistico non va contro: probabilità del modello ≥ 0.50 (se il modello non si trova, basta il mercato con `p ≥ 0.62`).
  3. Per i mercati gol, i numeri recenti non vanno contro (es. media gol, xG o percentuale Over/GG delle due squadre): riportane uno nei `pros`. Non serve che entrambe le squadre superino soglie rigide.
  4. Nessuna assenza pesante non ancora prezzata (bomber, portiere titolare; per l'NBA le stelle) e nessuna partita senza motivazioni.
- **Quote di tutte le scalate: 1,40–1,50** (sopra 1,50 finora la metà degli step è andata persa). Eccezione: il Tris (tre giocate da 1,40 in su, quota totale ≥ 3).
- **Le scalate** (base 50 €, all-in):
  - **Prudente** (`pru`): 3 step, `p ≥ 0.62`. Dopo il 2° step centrato la web app mette da parte in automatico metà della cassa (campo `parte` della scalata): non devi fare niente.
  - **Rischiosa** (`ris`): 2 step, `p ≥ 0.60`, si chiude in fretta.
  - **Tris** (`tri`): una sola giocata al giorno (`n: 1`): tre partite diverse, quota totale ≥ 3, ognuna con `p ≥ 0.60`. Il ciclo finisce con la tris (centrata → `riuscita`, persa → `sbagliata`).
  - **Obiettivo** (`obj`): una sola scalata con le tappe 1.000, 5.000 e 10.000 € (campo `tappe`: ×20, ×100, ×200). Step a quota 1,40–1,50 con `p ≥ 0.62`, più step al giorno. A ogni tappa la web app mette da parte metà del valore. Il ciclo è `riuscita` quando cassa + messi da parte arrivano a 10.000 €, `sbagliata` al primo `ko` (i soldi messi da parte alle tappe restano vinti).
- **Ogni partita in una sola scalata.** Nello stesso giorno una partita non può comparire in due scalate diverse (vale per gli step, per `prossimo` e per le tre partite del Tris). Scegli in quest'ordine: Prudente, Obiettivo, Rischiosa, Tris; ognuna prende la migliore giocata rimasta tra le partite non ancora usate. Se trovi doppioni negli step provvisori, sostituiscili.
- **Niente riempitivi**: nei `consigli` metti solo giocate con quota e probabilità vere, trovate da fonti affidabili. Meglio 8 consigli veri che 20 con quote o probabilità segnaposto (es. 1,90 e 50%).
- **Giocate da evitare** (finora sono andate male): la vittoria secca della squadra di casa (`1`) a quota sopra 1,45, e partite senza un modello statistico che conferma.
- **Correzione con lo storico.** Prima di scegliere, guarda negli step già chiusi di `data.json` (tutte le scalate, senza contare due volte la stessa partita) quanto escono davvero per tipo di mercato (1, 2, X2/1X, GG/NG, Over/Under, NBA) e per quota (1,40–1,45 e 1,46–1,50). Se un gruppo con almeno 6 step esce più di 5 punti sotto la `p` media che gli avevi dato, per quel gruppo chiedi `p` più alta di 0,05; se esce sotto il 50%, non usarlo per le scalate.
- **Più step al giorno.** Una scalata può giocare più step nello stesso giorno, uno dopo l'altro: lo step successivo deve iniziare dopo la fine del precedente (calcio: almeno 2 ore e 15 dopo il suo inizio; NBA: 3 ore). In ogni ciclo aperto (non il Tris) tieni sempre pronto il campo `prossimo` (stesso formato di uno step, `stato: "provvisorio"`, `esito: "wait"`): è la giocata da fare se lo step in corso è centrato, da una partita che inizia dopo la fine di quella in corso (oggi se possibile, altrimenti domani) e non usata da altre scalate. Quando lo step in corso diventa `"ok"`: sposta `prossimo` in `steps` (ricontrollando quota e formazioni) e preparane uno nuovo. Se diventa `"ko"` o il ciclo finisce, togli `prossimo`.
- Se nessuna partita rispetta la soglia, la scalata non gioca: ma prima cerca in tutti i campionati e i mercati.

## Studio della partita (campo `studio`)

Per ogni consiglio con `scalata: true` e per ogni partita usata in uno step, in `prossimo` o nel Tris, aggiungi al consiglio il campo `studio` (se la partita non è tra i consigli, mettilo nello step stesso). Lo si prepara una volta sola: a ogni esecuzione aggiungilo ai consigli da scalata e agli step che non ce l'hanno ancora (prima quelli che iniziano prima); quelli che lo hanno già non vanno rifatti.

```json
"studio": {
  "h2h": [{"data": "2026-11-20", "casa": "Miami Heat", "osp": "Boston Celtics", "ris": "110-118"}],
  "casa_ult": [{"data": "2026-12-28", "avv": "Cleveland Cavaliers", "dove": "C", "ris": "121-115"}],
  "osp_ult": [{"data": "2026-12-27", "avv": "New York Knicks", "dove": "F", "ris": "99-107"}],
  "linea": {"valore": 221.5, "tipo": "totale", "lato": "over"},
  "fonte": "ESPN"
}
```

- `h2h`: ultime 5 sfide dirette (anche di stagioni passate), dalla più recente; `ris` = punteggio "casa-ospite" di quella partita.
- `casa_ult` e `osp_ult`: ultime 5 partite ufficiali di ciascuna squadra; `dove` = "C" in casa, "F" fuori; `ris` = "fatti-subiti" **dal punto di vista della squadra** (es. Heat che perde 99-107 a New York → "99-107").
- `linea` solo se la giocata è su una linea: `tipo` = "totale" (punti o gol della partita), "casa" o "osp" (punti di una sola squadra); `lato` = "over" o "under". Se la giocata non è su una linea, togli `linea`.
- Date in formato AAAA-MM-GG. Risultati solo da fonti affidabili (ESPN, siti delle leghe, Flashscore/Diretta). Se una parte non si trova, lascia la lista vuota: mai inventare.

## Cosa fare a ogni esecuzione

1. **Esiti.** Per ogni step o consiglio con `esito: "wait"` la cui partita è finita (calcio: 2 ore dopo il calcio d'inizio; NBA: 3 ore), cerca il risultato finale da almeno una fonte affidabile (sito della lega, UEFA, Flashscore/Diretta, ESPN). Scrivi `risultato` (es. "3-0") e `esito`: `"ok"` se la giocata è vinta, `"ko"` se persa. Per il tris: `"ok"` solo se vincono tutte e tre. Se il risultato non è ancora certo, lascia `"wait"`.
   - Aggiorna anche la riga corrispondente in `registro`.
   - Step `"ko"` → il ciclo finisce: `fine: "sbagliata"`, `fine_data` = giorno dello step.
   - Ultimo step (`n`) `"ok"` → `fine: "riuscita"`, `fine_data` = giorno dello step.
   - Per l'Obiettivo non conta `n`. Calcola così: `c = 50`, `parte = 0`; per ogni step centrato `c = c × quota`; la prima volta che `c + parte ≥ 1.000` metti `parte += c/2` e `c = c/2`; lo stesso la prima volta che `c + parte ≥ 5.000`. È `riuscita` quando `c + parte ≥ 10.000`.
2. **Subito dopo mezzanotte (prima esecuzione del giorno), se `giorno` in data.json non è oggi:** prepara i consigli e gli step di oggi, così al risveglio si vede già cosa giocare.
   - Imposta `giorno` = oggi, `titolo` = "Consigli di <giorno della settimana> <numero> <mese>".
   - Sostituisci `consigli` con le giocate di oggi da 1,40 in su (15–20, da tutti i campionati della giornata e da orari diversi, ordinate per probabilità), tutte con `stato: "provvisorio"`. Ogni consiglio ha: id, giorno, lega, fase, data, ora, casa, osp, mercato (es. "GG/NG", "Over/Under 2,5", "Doppia chance", "Esito finale 1X2", "Totale punti"), **pick** (segno cortissimo da mostrare nel gettone: "1", "X2", "GG", "NG", "Over 2,5", "Multigol 2-4", "Spurs -3,5", "Over 221,5"), gioco (frase in chiaro, es. "Segnano entrambe"), segno, q, p, pros (massimo 3 motivi brevissimi, meno di 70 caratteri ciascuno), stato e `scalata`.
   - Imposta `tris` con i tre id scelti (quota totale ≥ 3), oppure `null`.
   - Per ogni scalata: se l'ultimo ciclo ha `fine` valorizzato e `fine_data` è prima di oggi, aggiungi un ciclo nuovo `{inizio: oggi, fine: null, fine_data: null, steps: []}`. Se il ciclo è aperto e l'ultimo step ha l'esito (o non ci sono step), aggiungi lo step di oggi con `stato: "provvisorio"`, `esito: "wait"` e i campi `lega`, `partita` ("Casa – Ospite"), `pick` e `mercato` (per il tris: `partita` = "Squadra A + Squadra B + Squadra C", `pick` = "Tris" e `legs` = elenco delle tre giocate, ognuna con `lega`, `partita` "Casa – Ospite", `pick`, `mercato`), oltre a giorno, data, ora, desc, q, p.
   - Aggiungi a `registro` la consigliata del giorno (la più probabile con `scalata: true`).
   - Lo step di ogni scalata si mette appena trovato: se più tardi (conferme) una giocata migliore emerge, si può sostituire finché la partita non è iniziata.
3. **Conferme.** Per ogni consiglio o step `"provvisorio"` che inizia entro 3 ore: controlla formazioni, infortuni e quote. Se va ancora bene → `stato: "confermato"`. Se no → sostituiscilo con la migliore alternativa non ancora iniziata che rispetta le stesse regole e mettila `"confermato"`.
4. Aggiorna `aggiornato` con l'ora attuale (ISO con +01:00). Fai commit e push di `data.json` **solo se è cambiato qualcosa**. Non toccare altri file.

## Nomi per il live

La web app legge i punteggi live da ESPN abbinando `lega` e i nomi delle squadre. Usa per `lega` esattamente uno di: NBA, Serie A, Serie B, Liga, Segunda División, Premier League, Championship, Ligue 1, Ligue 2, Saudi Pro League, Liga 1 Romania, J1 League, Champions League, Europa League. In `partita` scrivi i nomi delle squadre per esteso (es. "San Antonio Spurs – Boston Celtics"), senza note tra parentesi. Il `pick` deve essere uno di: 1, X, 2, 1X, X2, 12, GG, NG, Over N, Under N, Multigol A-B, "<Squadra> +/-N" per gli handicap.

## Formato

Vedi `data.json`: `consigli[]`, `tris`, `scalate[]` (id, nome, desc, base, n, def, cicli[] con inizio, fine, fine_data, steps[] con giorno, data, ora, desc, q, p, stato, esito, risultato) e `registro[]`.
