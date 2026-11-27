# CyberTick OS

Progetto di ROM Android personalizzata. Prima piattaforma: Samsung Galaxy Note II **GT-N7100** (ARM32, 2 GB di RAM, OpenGL ES 2.0).

## Stato: progettazione

**Non esiste ancora una ROM CyberTick OS.** In questo repository non ci sono immagini da installare e nulla è stato compilato. La base di riferimento è una LineageOS 19.1 non ufficiale di terze parti.

- [Architettura](ARCHITECTURE.md)
- [Roadmap a gate](ROADMAP.md)
- [Compatibilità hardware della base](HARDWARE_COMPATIBILITY.md)
- [Fonti upstream](UPSTREAM_SOURCES.md)
- [Lock candidato dei sorgenti](manifests/candidate-n7100-19.1.xml): **difettoso, non usarlo** (vedi sotto)

> **Revisione indipendente G0: non superata.** Nel manifest candidato le voci `extend-project` senza `path`, con lo stesso nome progetto, si sovrascrivono: secondo il confronto con il manifest base, 25 checkout riceverebbero un commit diverso da quello indicato. Inoltre alcuni documenti contengono ancora affermazioni incoerenti (per esempio su STLport, chiuso in una sezione e aperto in un'altra). Le correzioni sono in corso. La roadmap dovrà anche anticipare la rimozione degli indebolimenti di sicurezza prima di qualunque installazione.

## Avvertenze

Hardware e software legacy: non adatto a dati o credenziali importanti. Nessuna garanzia di compatibilità, certificazione Google o aggiornamenti di sicurezza completi.

## Licenza

Il materiale di prima parte è sotto [licenza MIT](LICENSE). Non copre componenti di terzi (AOSP, LineageOS, kernel GPL, blob, Google Apps, font), che mantengono le proprie licenze, né concede diritti sul nome o sul logo CyberTick. Progetto non affiliato a Samsung, Google o LineageOS.
