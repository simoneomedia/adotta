# Guida operativa — Amazon → Vision (scarico + anagrafiche)

Giro completo da fare in magazzino. Servono **3 report da Amazon Seller Central** + **3 passaggi nel plugin del sito**.

| # | Report Amazon | Serve per | Cadenza |
|---|---|---|---|
| 1 | Ordini di FBM (Report sugli ordini) | Anagrafiche FBM | giornaliero / ultimi giorni |
| 2 | Report transazioni IVA | Anagrafiche FBA | mensile |
| 3 | Tutti gli ordini (Report sugli ordini) | Scarico magazzino | giornaliero / periodo scelto |

---

## PARTE A — Scaricare i report da Amazon

### Report #1 — Ordini di FBM (per anagrafiche FBM)
1. Menu sinistra → **Ordini** → **Report sugli ordini**.
2. Scheda **"Ordini di FBM"**.
3. (una volta sola) In alto a destra **"Aggiungi o rimuovi colonne Report sugli ordini"** → spunta le colonne: nome acquirente/destinatario, partita IVA acquirente, codice fiscale / tax registration, indirizzo, città, CAP. → Salva.
4. In **"Richiedi report"**: Intervallo di date = **ultimi 7 giorni** (o quelli che servono) → **"Richiesta"**.
5. Attendi che in **"Scarica report"** lo stato sia **"Pronto"** → **"Scarica"**.

### Report #3 — Tutti gli ordini (per lo scarico magazzino)
1. Stessa pagina **Ordini → Report sugli ordini**.
2. Scheda **"Tutti gli ordini"**.
3. Intervallo di date = il periodo da scaricare → **"Richiesta"** → **"Scarica"**.

### Report #2 — Transazioni IVA (per anagrafiche FBA)
_(da completare: Finanza → documentazione/report fiscale → report transazioni IVA, mensile)_

---

## PARTE B — Elaborare nel plugin (Overcom — Gestione Inventario)

### Passo 1 — Anagrafiche FBM  (tab 👤 Anagrafiche)
1. Trascina il **report #1** (Ordini di FBM).
2. Controlla i contatori: 🟢 nuove / 🟡 modificate / ⚪ invariate.
3. **📥 Esporta anagrafiche** → `anagrafiche-clienti.csv`.

### Passo 2 — Anagrafiche FBA  (stesso tab 👤)
1. Trascina il **report #2** (transazioni IVA).
2. I clienti FBM già caricati risultano **invariati** (saltati); escono le **nuove FBA**.
3. **📥 Esporta anagrafiche**.

### Passo 3 — Scarico magazzino  (tab 📉 Scarico Amazon)
1. Trascina il **report #3** (Tutti gli ordini).
2. Controlla pezzi FBM / FBA / offerte da verificare / duplicati.
3. **📥 Scarico totale gestionale** → `COD_ARTICOLO ; QTA ; MAGAZZINO`.
4. **✅ Conferma scarico** (registra: al prossimo report non li ricalcola).

---

## PARTE C — Importare in Vision
1. **Importazione ordini Amazon** → carica il file **scarico** → importa (decremento giacenze).
2. Importa i file **anagrafiche** → creazione/aggiornamento clienti (per P.IVA).
3. Stefania abbina le **fatture** (da Zonwizard) alle anagrafiche per P.IVA.
