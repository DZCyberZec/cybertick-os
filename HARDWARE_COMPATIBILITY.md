# CyberTick OS — compatibilità hardware della baseline

Stato: 27 novembre 2026. Target esclusivo di questa prima edizione: Samsung Galaxy Note II **GT-N7100 3G**, `t03g` in recovery e `t03gxx` in Android. Non usare immagini N7105/t0lte. Documento di collaudo, non dichiarazione di compatibilità totale.

## Ricontrollo del 27 novembre 2026, 22:21 (Claude, sola lettura)

Stessa build, `sys.boot_completed=1`, batteria 100% in carica, kernel `3.0.101-HTML6405-g7bb1407896fd`, System 147 MiB liberi, Vendor 409 MiB, Data 6,8 GiB, swap 400 MiB. Nessun FATAL EXCEPTION nel buffer crash (uptime 5 minuti: non dice nulla sulla stabilità). **Nessuna nuova prova funzionale:** la matrice sotto è invariata.

## Baseline misurata

| Voce | Risultato |
|---|---|
| Sistema | LineageOS 19.1-20230125-HTML6405-n7100, Android 12L/API 32, userdebug |
| Architettura | ARMv7, ABI armeabi-v7a/armeabi, nessun ARM64 |
| Grafica | OpenGL ES 2.0, `ro.opengles.version=131072`; display 720×1280 |
| RAM | 2 GB nominali, circa 1,7 GiB visibili; Android ha riportato circa 1 GiB disponibile includendo cache |
| Kernel | 3.0.101-HTML6405-g7bb1407896fd; patch sistema dichiarata 2023-01-05, non prova di patch complete del kernel |
| Storage | SYSTEM 2.147.483.648 byte, HIDDEN/Vendor 587.202.560 byte, BOOT/RECOVERY 8.388.608 byte ciascuna |
| Filesystem | System nella baseline circa 1,5 GiB; dopo GApps circa 147 MiB liberi. Data ext4 circa 10,5 GiB, circa 7 GiB liberi al controllo |
| Recovery | TWRP 3.7.0_9-0 ufficiale, installazione e riavvio verificati |
| Google | MindTheGapps 12.1 ARM32, versione 20231025_200802, profilo ridotto scelto dall'installer |
| Sicurezza | SELinux Permissive e `ro.adb.secure=0` confermati; limiti della baseline, non requisiti da perpetuare |

Le dimensioni delle partizioni sono limiti rigidi distinti dallo spazio dei filesystem. Non espandere System tramite PIT e non spostare Vendor per recuperare spazio. Non promettere compatibilità delle app soltanto perché Android è API 32: ABI, GLES, memoria, servizi Google e requisiti del singolo pacchetto contano separatamente.

## Matrice di collaudo

Legenda: **PASS** = prova descritta realmente eseguita; **PARZIALE** = solo una parte della funzione verificata; **DA PROVARE** = nessun risultato funzionale; **FUORI REQUISITO** = esclusione esplicita dell'utente. La presenza di una feature o HAL non vale come prova del sensore.

| Area | Stato | Evidenza e limite | Prova ancora necessaria |
|---|---|---|---|
| Avvio/Home | PASS preliminare | `sys.boot_completed=1`, configurazione conclusa, Home visualizzata, uptime oltre un'ora durante il primo collaudo | Due riavvii ordinari e uso prolungato nella matrice di accettazione futura |
| Display/touch | PASS preliminare | Home e configurazione utilizzate dall'utente; acquisizione schermo ADB e input funzionanti | Rotazione, luminosità, sospensione/risveglio, accessibilità e multi-touch estesi |
| Ricarica | PASS preliminare | USB powered, Charging, health GOOD, circa 99% e 30 °C nel controllo della nuova analisi | Standby, scarica reale e durata; la capacità residua della batteria non è stata misurata |
| Wi-Fi/Internet | PASS preliminare | Associazione e capability VALIDATED osservate | Riconnessione dopo standby, hotspot e stabilità sotto carico |
| Bluetooth | PARZIALE | Adapter ON raggiunto; poi ripristinato OFF | Pairing, A2DP/HFP, microfono e riconnessione. Accessori disponibili ma utente non disponibile ora |
| Fotocamera posteriore | PASS per anteprima | Sensore aperto e immagine normale confermata dall'utente con telefono sollevato | Foto/video salvati, autofocus/flash e riproduzione non provati |
| Fotocamera anteriore | PARZIALE | Due sensori enumerati, HAL presente | Anteprima reale e acquisizione non provate |
| SIM/RIL | PARZIALE | SIM LOADED, ril-daemon attivo, registrazione corrente voce/dati IN_SERVICE, baseband precedente conservata | Chiamate in ingresso/uscita, SMS e dati mobili reali; utente senza secondo telefono di test disponibile ora |
| Audio/altoparlante | DA PROVARE | Audio HAL e servizio disponibili | Ascolto effettivo, livelli e distorsione; nessun PASS dedotto dal servizio |
| Microfono | DA PROVARE | Feature microphone dichiarata | Registrazione breve concordata, riproduzione e audio in chiamata; non registrare conversazioni ambientali per fare un test |
| GPS | PARZIALE infrastruttura | Feature GPS e provider presenti/abilitati nel dump | Richiesta di posizione reale, satelliti/fix e tempo al fix in condizioni adeguate. Nessuna posizione simulata o coordinata inventata |
| S Pen | FUORI REQUISITO attuale | L'utente dichiara che non gli interessa | Non blocca questa edizione; non rimuovere intenzionalmente supporto upstream né dichiararlo testato |
| Sensori | PARZIALE | Accelerometro, bussola, giroscopio, luce e prossimità dichiarati | Valori fisici, rotazione e prossimità in chiamata |
| Play Store | PASS apertura | Schermata Accedi aperta, tre APK principali Google confrontati con il pacchetto originale | Certificazione Play, login con account di test, download/aggiornamento e persistenza dopo OTA |
| Applicazioni comuni | DA PROVARE | Android/ABI verificati, nessun APK casuale installato | WhatsApp Business, Telegram, Facebook, Instagram, YouTube e Brave da canali ufficiali, versione e compatibilità realmente osservate |
| Stabilità | PARZIALE | Un crash SystemUI nella configurazione iniziale; buffer invariato durante il collaudo successivo | Standby, più riavvii, carico misto e assenza di crash ripetuti; non è una certificazione di affidabilità |
| NFC/cifratura | NON SUPPORTO dichiarato upstream | Limiti descritti dal manutentore, non test di questa sessione | Non prometterli nella release Legacy senza una correzione verificata |
| LTE/VoLTE | NON SUPPORTATI dal target | N7100 è variante 3G | Nessuna modifica software può renderlo un N7105 LTE |

## Esito del gate

**Il collaudo completo non è chiuso.** L'utente ha rinviato chiamate/SMS e audio Bluetooth e ha escluso S Pen dai requisiti attuali. Audio/microfono, fix GPS e prove estese non sono stati completati. Queste limitazioni consentono analisi e documentazione offline; non consentono di dichiarare pronta al rilascio una ROM CyberTick.

Prima dello sviluppo sul dispositivo e del primo flash sperimentale, completare almeno audio/microfono, telefonia di prova, camera anteriore e regressioni di riavvio, oppure ottenere una decisione esplicita sul rischio residuo per un dispositivo esclusivamente da laboratorio. GPS e Bluetooth devono restare nella matrice con stato reale, anche se rinviati. Nessuna deroga è implicita nel solo avanzamento della documentazione.
