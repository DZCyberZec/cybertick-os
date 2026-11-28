# CyberTick OS

Progetto di ROM Android personalizzata. Prima piattaforma: Samsung Galaxy Note II **GT-N7100** (ARM32, 2 GB di RAM, OpenGL ES 2.0).

## Stato: progettazione

**Non esiste ancora una ROM CyberTick OS.** In questo repository non ci sono immagini da installare e nulla è stato compilato. La base di riferimento è una LineageOS 19.1 non ufficiale di terze parti.

- [Architettura](ARCHITECTURE.md)
- [Roadmap a gate](ROADMAP.md)
- [Compatibilità hardware della base](HARDWARE_COMPATIBILITY.md)
- [Fonti upstream](UPSTREAM_SOURCES.md)
- [Lock candidato dei sorgenti](manifests/candidate-n7100-19.1.xml), con [pin per percorso](manifests/lineage-pins-19.1.tsv): corretto, **mai usato per un sync o una build**

> **G0 non ancora chiuso:** la revisione tecnica indipendente delle correzioni è superata; manca l'approvazione della strategia. Il difetto del manifest precedente (`extend-project` senza `path`, 25 checkout con commit errato) risulta chiuso al secondo riesame. Anche i problemi segnalati da quel riesame risultano chiusi al terzo. La base va fissata al commit, non al ramo: `repo init -u https://github.com/LineageOS/android.git -b 44eb475992ce82a86924de9991a3f1c9bd025274`. Due progetti della base seguono ancora rami mobili (`tools/repohooks` e un kernel `bluejay`) e vanno fissati o esclusi.

## Avvertenze

Hardware e software legacy: non adatto a dati o credenziali importanti. Nessuna garanzia di compatibilità, certificazione Google o aggiornamenti di sicurezza completi.

## Licenza

Il materiale di prima parte è sotto [licenza MIT](LICENSE). Non copre componenti di terzi (AOSP, LineageOS, kernel GPL, blob, Google Apps, font), che mantengono le proprie licenze, né concede diritti sul nome o sul logo CyberTick. Progetto non affiliato a Samsung, Google o LineageOS.
