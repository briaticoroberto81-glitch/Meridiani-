# Meridiana 12 — progetto Android

Progetto iniziale Android Studio in Kotlin per un widget Home-screen destinato anche a HONOR MagicOS.

## Funzioni incluse
- Quadrante circolare color bronzo/ottone con numeri romani I–XII e 60 tacche dei minuti; ogni quinta tacca è più lunga.
- Gnomone centrale e ombra orientata in base all'ora civile locale del telefono.
- Data e ora digitale secondarie.
- Widget ridimensionabile.
- Aggiornamento su cambio ora, fuso, data e avvio del dispositivo.
- Aggiornamento richiesto ogni minuto tramite allarme non esatto; Android/MagicOS può ritardare o raggruppare gli aggiornamenti per risparmiare batteria.

## Aprire e compilare
1. Installa Android Studio su un computer.
2. Estrai lo ZIP e apri la cartella `Meridiana12`.
3. Lascia che Gradle completi la sincronizzazione.
4. Collega HONOR Magic8 Lite con debug USB attivo oppure genera un APK da **Build > Build Bundle(s) / APK(s) > Build APK(s)**.
5. Sul telefono, tieni premuto sulla schermata Home, apri **Widget** e aggiungi **Meridiana 12**.

## Nota importante
Questo è il progetto sorgente iniziale, non un APK già compilato. Per la compilazione serve Android Studio con Android SDK installato. MagicOS può limitare o raggruppare gli aggiornamenti in background: la posizione dell'ombra viene ricalcolata ogni volta che il widget riceve un aggiornamento, ma non è garantita un'animazione fluida continua in Home. Il disegno è una meridiana decorativa sincronizzata con l'ora civile, non una simulazione astronomica della posizione del Sole.


## Compilazione cloud senza PC (da smartphone)
Il progetto include `.github/workflows/build-apk.yml` per compilare l'APK su GitHub Actions:
1. Crea un repository GitHub vuoto dal browser del telefono.
2. Carica i contenuti di questa cartella nel repository (puoi usare il caricamento file di GitHub; assicurati di includere anche `.github/workflows/build-apk.yml`).
3. Apri la scheda **Actions**, seleziona **Build Meridiana 12 APK** e avvia **Run workflow** se non è partito automaticamente.
4. Quando il workflow termina, apri la sua esecuzione e scarica l'artifact **Meridiana12-debug-apk**.
5. Estrai lo ZIP dell'artifact e installa `app-debug.apk` sul telefono.

L'APK debug è firmato con una chiave di debug generata dalla build, adatta a prove personali. Non è una release firmata per la distribuzione sul Play Store.
