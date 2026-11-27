# Architettura (proposta, non ancora implementata)

Approccio **ibrido su sorgenti**: i moduli CyberTick si sviluppano e si testano separatamente, poi si integrano in una ROM compilata da sorgenti. Le patch alla piattaforma restano il minimo necessario.

| Funzione | Forma |
|---|---|
| CyberTick Boot | risorsa di prodotto |
| CyberTick Home | app di sistema senza privilegi |
| CyberTick SystemUI e Lockscreen | overlay e patch minime |
| CyberTick Settings | voce di sistema e app propria |
| Boxy AI Assistant | app in sandbox, testo e push-to-talk, backend remoto via HTTPS |
| CyberTick Security Center | sola lettura: stato reale di sicurezza del dispositivo |
| CyberTick Developer Tools | diagnostica con obiettivo scelto esplicitamente |
| CyberTick Update | pacchetti firmati con chiavi proprie |

## Principi
- Prodotto sotto `vendor/cybertick/`; il codice specifico del dispositivo resta nel suo target, per facilitare il porting.
- Chiavi di firma proprie, mai nel repository. Nessuna chiave di test pubblica in una release.
- Nessun segreto nella ROM, nessun microfono attivo a riposo.
- Nessun root aggiunto, nessun signature spoofing, ADB spento di default nelle release.
- SELinux enforcing è un obiettivo con un gate proprio, non ancora raggiunto.

## Percorso dei sorgenti
Prima una baseline ricostruita e confrontata con la base di riferimento, poi le correzioni upstream successive, infine CyberTick. La ricostruzione identica della base non è possibile con le fonti pubbliche trovate.
