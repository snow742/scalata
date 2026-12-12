# Aggiornamento automatico di Scalata

Questa procedura la segue l'attività programmata che gira a mezzanotte (ora italiana) per preparare i consigli del giorno dopo, e poi ogni ora fino alle 2 per esiti e conferme. Si modifica **solo `data.json`**. Tutti gli orari sono Europe/Rome.

## Regole fisse

- Campionati: NBA, Serie A, Serie B, Liga, Segunda División, Premier League, Championship, Ligue 1, Ligue 2, Saudi Pro League, Liga 1 Romania, Champions League, Europa League.
- **Mercati da considerare tutti**, scegliendo per ogni partita la giocata con la probabilità più alta tra quelle a quota ≥ 1,40:
  - Calcio: 1X2, doppia chance (1X, X2, 12), GG/NG, Over/Under 1,5 · 2,5 · 3,5, Multigol (es. 1-3, 2-4).
  - NBA: vincente (testa a testa), handicap (spread), totale punti over/under, punti di una squadra.
  Per GG/NG e Over/Under la probabilità di mercato si calcola dalle due quote (sì/no, over/under) togliendo il margine; per il modello usa le probabilità BTTS e O/U di Forebet o simili.
- Si consigliano **solo quote da 1,40 in su**. In `consigli` metti 8–12 candidate con il campo `scalata` valorizzato: la web app mostra solo quelle con `scalata: true`. Tutte le scalate sono **all-in** (tutta la cassa su ogni step) e partono da **50 €**.
- Probabilità `p` = 75% probabilità di mercato senza margine (quote 1X2 o del mercato scelto, normalizzate) + 25% modello statistico (Forebet o simile). Mai inventare quote, risultati o statistiche: se un dato non si trova da fonti affidabili, non si usa.
- **Giocata da scalata** (campo `scalata: true`): solo se TUTTE queste condizioni sono vere, altrimenti `scalata: false`:
  1. `p ≥ 0.62` (per GG/NG, Over/Under e Multigol `p ≥ 0.65`).
  2. Mercato e modello sono d'accordo: entrambe le probabilità (mercato senza margine e modello statistico) sono ≥ 0.58 e distano al massimo 12 punti.
  3. **Per i mercati gol** servono anche i numeri recenti a favore, da fonti come Forebet, FootyStats, SofaScore, Flashscore: per GG entrambe le squadre hanno segnato in almeno 7 delle ultime 10 partite e la squadra di casa ha GG in almeno 6 delle ultime 10; per Over 2,5 almeno 6 delle ultime 10 di entrambe con 3+ gol e gol attesi (xG) totali ≥ 2,8; per Over 1,5 almeno 8 su 10; per Under/NG le condizioni opposte. Riporta questi numeri nei `pros`.
  4. Nessuna assenza pesante non ancora prezzata (bomber, portiere titolare; per l'NBA le stelle) e nessuna partita senza motivazioni (es. squadra già qualificata che fa turnover).
- Soglie scalate: Prudente quota 1,40–1,50, Rischiosa quota 1,50–1,70, e in entrambe lo step deve essere `scalata: true`. Se non c'è, quel giorno la scalata non gioca. Tris: tre partite diverse con quota ≥ 1,40 ciascuna, quota totale ≥ 3,00, scelte tra le giocate con `scalata: true` (se non ce ne sono tre, il tris non gioca).
- Una scalata gioca **un solo step al giorno** e solo se lo step precedente ha già l'esito. Se nessuna partita rispetta la soglia, quel giorno la scalata non gioca.

## Cosa fare a ogni esecuzione

1. **Esiti.** Per ogni step o consiglio con `esito: "wait"` la cui partita è finita (calcio: 2 ore dopo il calcio d'inizio; NBA: 3 ore), cerca il risultato finale da almeno una fonte affidabile (sito della lega, UEFA, Flashscore/Diretta, ESPN). Scrivi `risultato` (es. "3-0") e `esito`: `"ok"` se la giocata è vinta, `"ko"` se persa. Per il tris: `"ok"` solo se vincono tutte e tre. Se il risultato non è ancora certo, lascia `"wait"`.
   - Aggiorna anche la riga corrispondente in `registro`.
   - Step `"ko"` → il ciclo finisce: `fine: "sbagliata"`, `fine_data` = giorno dello step.
   - Ultimo step (`n`) `"ok"` → `fine: "riuscita"`, `fine_data` = giorno dello step.
2. **A mezzanotte, una volta al giorno (se `giorno` in data.json non è già domani):** prepara i consigli del giorno successivo, così al mattino si vede subito cosa si può giocare e cosa no.
   - Imposta `giorno` = domani, `titolo` = "Consigli di <giorno della settimana di domani> <numero> <mese>".
   - Sostituisci `consigli` con le giocate di domani da 1,40 in su (6–10, ordinate per probabilità), tutte con `stato: "provvisorio"`. Ogni consiglio ha: id, giorno, lega, fase, data, ora, casa, osp, mercato (es. "GG/NG", "Over/Under 2,5", "Doppia chance", "Esito finale 1X2", "Totale punti"), **pick** (segno cortissimo da mostrare nel gettone: "1", "X2", "GG", "NG", "Over 2,5", "Multigol 2-4", "Spurs -3,5", "Over 221,5"), gioco (frase in chiaro, es. "Segnano entrambe"), segno, q, p, pros (massimo 3 motivi brevissimi, meno di 70 caratteri ciascuno), stato e `scalata`.
   - Imposta `tris` con i tre id scelti (quota totale ≥ 3), oppure `null`.
   - Per ogni scalata: se l'ultimo ciclo ha `fine` valorizzato e `fine_data` è prima di domani, aggiungi un ciclo nuovo `{inizio: domani, fine: null, fine_data: null, steps: []}`. Se il ciclo è aperto e l'ultimo step ha l'esito (o non ci sono step), aggiungi lo step di domani con `stato: "provvisorio"`, `esito: "wait"` e i campi `lega`, `partita` ("Casa – Ospite"), `pick` e `mercato` (per il tris: `partita` = "Squadra A + Squadra B + Squadra C", `pick` = "Tris" e `legs` = elenco delle tre giocate, ognuna con `lega`, `partita` "Casa – Ospite", `pick`, `mercato`), oltre a giorno, data, ora, desc, q, p.
   - Aggiungi a `registro` la consigliata del giorno (la più probabile con `scalata: true`).
   - Le partite di domani che non rispettano le soglie non si consigliano: meglio nessuna giocata che una giocata sotto soglia.
3. **Conferme.** Per ogni consiglio o step `"provvisorio"` che inizia entro 3 ore: controlla formazioni, infortuni e quote. Se va ancora bene → `stato: "confermato"`. Se no → sostituiscilo con la migliore alternativa non ancora iniziata che rispetta le stesse regole e mettila `"confermato"`.
4. Aggiorna `aggiornato` con l'ora attuale (ISO con +01:00). Fai commit e push di `data.json` **solo se è cambiato qualcosa**. Non toccare altri file.

## Nomi per il live

La web app legge i punteggi live da ESPN abbinando `lega` e i nomi delle squadre. Usa per `lega` esattamente uno di: NBA, Serie A, Serie B, Liga, Segunda División, Premier League, Championship, Ligue 1, Ligue 2, Saudi Pro League, Liga 1 Romania, Champions League, Europa League. In `partita` scrivi i nomi delle squadre per esteso (es. "San Antonio Spurs – Boston Celtics"), senza note tra parentesi. Il `pick` deve essere uno di: 1, X, 2, 1X, X2, 12, GG, NG, Over N, Under N, Multigol A-B, "<Squadra> +/-N" per gli handicap.

## Formato

Vedi `data.json`: `consigli[]`, `tris`, `scalate[]` (id, nome, desc, base, n, def, cicli[] con inizio, fine, fine_data, steps[] con giorno, data, ora, desc, q, p, stato, esito, risultato) e `registro[]`.
