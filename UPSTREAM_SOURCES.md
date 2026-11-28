# CyberTick OS — fonti upstream e dipendenze

Verifica del 27 novembre 2026. Fonti primarie: repository del manutentore, LineageOS, AOSP e TeamWin. **Inventario verificato delle dipendenze individuate, non manifest completo riprodotto della release.** I pin candidati sono separati dall'unico commit kernel collegato direttamente al binario. Non è stata compilata una ROM.

## Revisione Claude — 27 novembre 2026 (prevale sul testo seguente se in contrasto)

Lock **candidato**: [manifests/candidate-n7100-19.1.xml](manifests/candidate-n7100-19.1.xml) (voci aggiunte o estese fissate per SHA; mai usato per un sync).

- Manifest LineageOS al cutoff: `44eb475992ce82a86924de9991a3f1c9bd025274`, da passare a `repo init -b`. La maggior parte dei checkout AOSP usa `android-12.1.0_r22`, non tutti; due seguono rami mobili.
- Device `9a395be8…` e hardware `bb54b043…`: coincidono byte per byte con i file di configurazione confrontati (7 ciascuno). Il branch device risulta pubblicato dopo la build.
- **STLport chiuso:** per n7100 non compila nulla; la libreria nella ROM arriva dai blob.
- **Mancavano dall'inventario** i fork html6405 di build, soong, bionic, art, frameworks base/av/native, telephony, lineage_interfaces, adb, bt, libhidl, netd e vendor_lineage.
- Aperti: rebase locali non pubblicati, due differenze nel common, directory vendor da rigenerare dalla ROM, toolchain/ambiente.
- Il ramo `lineage-19.1` ha ricevuto modifiche dopo il cutoff: un sync per nome di branch non ricostruisce la baseline.

## Artefatto di riferimento

`19.1-20230125-HTML6405-n7100.zip`, 542.023.710 byte, SHA-256:

```text
f77d24222c629fbf16585298b4ee1eda67ad29041bf6a12d5a07c7a36c609801
```

Origine: cartella MEGA indicata nella [guida html6405 per n7100](https://www.mhs-solutions.com/instructions-n7100/). Già verificati MAC MEGA, CRC dell'intero ZIP, assert dispositivo e hash della copia trasferita. L'impronta locale è un identificatore dell'input, non una firma pubblicata dall'autore. Metadati: Android API32, `lineage_n7100-userdebug`, build ID `SQ3A.220705.004`, build 2023-01-25 e patch dichiarata 2023-01-05. Il fingerprint Samsung 4.3 del prodotto è un override di compatibilità e non identifica la versione Android reale.

Nel payload esaminato non è stato individuato un manifest `repo -r` della release. I manifest VINTF/APEX descrivono interfacce o moduli, non le revisioni Git di tutti i sorgenti.

## Grafo di dipendenze osservato

```text
LineageOS/android : lineage-19.1 (manifest base, non lock della release HTML6405)
  device/samsung/n7100                         html6405/android_device_samsung_n7100
    device/samsung/smdk4412-common             html6405/android_device_samsung_smdk4412-common
    kernel/samsung/smdk4412                    html6405/android_kernel_samsung_smdk4412
    hardware/samsung                          fork HTML6405, candidato lineage-19.1-exynos4
      exynos4/hal + exynos/multimedia + exynos4/nfc
    external/stlport                          LineageOS 66a8b10f…; non compila nulla per n7100
    vendor/samsung/n7100                      blob e makefile generati da verificare
    vendor/samsung/smdk4412-common-treble       blob e makefile generati da verificare
    vendor/lineage                            config piattaforma e servizi del ramo
  build, Soong, frameworks, packages, ART/Bionic, prebuilts, JDK e altri progetti
                                               revisioni esatte della release ancora mancanti
```

[Il lineage.dependencies del device](https://github.com/html6405/android_device_samsung_n7100/blob/9a395be858dbcf03e8a28c5e37c6b5d7e1dad305/lineage.dependencies) elenca common, kernel, hardware Samsung e stlport con `repository` e `target_path`, **senza fissare remoti e revisioni**. Il branch di dipendenza non si deduce automaticamente da quello del device. La ricerca di `lineage.dependencies` nel common ha restituito 404: questo non dimostra assenza di altre dipendenze espresse nei makefile.

## Repository, revisioni e stato

| Componente | Fonte e revisione osservata | Cosa è provato / cosa manca |
|---|---|---|
| Manifest base | [LineageOS/android, lineage-19.1](https://github.com/LineageOS/android/tree/lineage-19.1) | È il punto di partenza della piattaforma. Non è il manifest risolto né il local manifest HTML6405 del 2023 |
| Device n7100 | [html6405/android_device_samsung_n7100](https://github.com/html6405/android_device_samsung_n7100/tree/9a395be858dbcf03e8a28c5e37c6b5d7e1dad305), pin osservato `9a395be858dbcf03e8a28c5e37c6b5d7e1dad305` sul ramo lineage-19.1 | AndroidProducts, BoardConfig, lineage_n7100.mk, n7100.mk e script estrazione recuperati. Pin candidato, non attestazione del checkout usato dall'autore |
| Common Exynos4412 | [html6405/android_device_samsung_smdk4412-common](https://github.com/html6405/android_device_samsung_smdk4412-common/tree/ee3bb13d8658f798f3313c4488be4e72c4bb81d5), pin `ee3bb13d8658f798f3313c4488be4e72c4bb81d5` sul ramo lineage-19.1 | Recuperati BoardCommonConfig, common.mk, proprietary-files e script estrazione. Contiene prebuilt e configurazioni legacy da censire individualmente |
| Kernel | [html6405/android_kernel_samsung_smdk4412](https://github.com/html6405/android_kernel_samsung_smdk4412/commit/7bb1407896fd9bdfadd0414bc952adbc3174ad76), `7bb1407896fd9bdfadd0414bc952adbc3174ad76` | Collegamento forte: il boot originale contiene `3.0.101-HTML6405-g7bb1407896fd`; la short SHA risolve a questo commit. Non esclude patch locali/dirty tree non dichiarati |
| Hardware Samsung | [html6405/android_hardware_samsung](https://github.com/html6405/android_hardware_samsung/tree/bb54b0435ad58535d2ea3dfa68398cda0e9f8e70), branch candidato lineage-19.1-exynos4, pin osservato `bb54b0435ad58535d2ea3dfa68398cda0e9f8e70` | Il common include hardware/samsung/exynos4x12.mk e percorsi HAL/OMX; il file del fork candidato risolve tali inclusioni. Non provata l'identità del ramo/commit usato nella release |
| STLport | [LineageOS/android_external_stlport](https://github.com/LineageOS/android_external_stlport), `66a8b10f0d9836bb33ea0a1c32962619c7a9ee32` | **Chiuso**: contiene solo prebuilt per dispositivi Nexus; la `libstlport.so` della ROM viene dai blob |
| Vendor device | [html6405/android_vendor_samsung](https://github.com/html6405/android_vendor_samsung), [proprietary_vendor_samsung](https://github.com/html6405/proprietary_vendor_samsung) | Repository candidati, non vendor lock. Il secondo espone anche lineage-19.0, non prova un set 19.1 corrispondente. Non copiare blob da un altro Note II |
| Vendor common | [android_vendor_samsung_smdk4412-common](https://github.com/html6405/android_vendor_samsung_smdk4412-common), [proprietary_vendor_samsung_smdk4210](https://github.com/html6405/proprietary_vendor_samsung_smdk4210) | Al controllo espongono rispettivamente main e lineage-23.2; non sono automaticamente equivalenti al percorso common-treble della release 19.1 |
| Config Lineage | [vendor/lineage ramo19.1](https://github.com/LineageOS/android_vendor_lineage/tree/lineage-19.1) e fork html6405 | Il fork esiste (include `HACK: disable ro.adb.secure`, che non verrà applicata). Il suo stato esatto al momento della build non è pubblicato nelle fonti trovate |
| Recovery | [TWRP n7100 ufficiale](https://dl.twrp.me/n7100/twrp-3.7.0_9-0-n7100.img.html) | Immagine 3.7.0_9-0 verificata e funzionante. La versione/chiave della recovery non firma automaticamente gli APK del sistema |
| Google Apps | [MindTheGapps 12.1 ARM](https://github.com/MindTheGapps/12.1.0-arm/releases/tag/MindTheGapps-12.1.0-arm-20231025_200802), [mapping Lineage](https://wiki.lineageos.org/gapps/) | Pacchetto installato e verificato, separato dal prodotto. Non dimostra certificazione o diritto di ridistribuire APK Google nella ROM CyberTick |

Le branch predefinite di diversi repository del manutentore sono oggi più recenti. Non usare il default di un clone come versione storica. I pin osservati del device/common non sono stati scelti solamente per vicinanza temporale, ma restano comunque **candidati** senza una provenienza della build completa.

## Configurazione kernel e toolchain

Il [BoardConfig del dispositivo](https://github.com/html6405/android_device_samsung_n7100/blob/9a395be858dbcf03e8a28c5e37c6b5d7e1dad305/BoardConfig.mk) seleziona `kernel/samsung/smdk4412` e `lineageos_n7100_defconfig`. Il [BoardCommonConfig](https://github.com/html6405/android_device_samsung_smdk4412-common/blob/ee3bb13d8658f798f3313c4488be4e72c4bb81d5/BoardCommonConfig.mk) disabilita Clang per il kernel, usa `prebuilts/gcc/$(HOST_OS)-x86/arm/arm-linux-androideabi-4.9/bin` e prefisso `arm-linux-androidkernel-`.

Il binario kernel della ROM identifica GCC **4.9.x 20150123 (prerelease)** e una compilazione del 25 gennaio 2023. Occorre ancora identificare il repository e commit esatto del prebuilt, eventuali patch, ambiente e configurazione finale generata. Non sostituire indiscriminatamente questo compilatore con Apple Clang o un GCC moderno. La toolchain dell'intera piattaforma Android include altri prebuilts/JDK/Clang: la stringa GCC del kernel non li identifica.

## Blob e script: problemi concreti prima del build

- Il prodotto eredita `vendor/samsung/n7100/n7100-vendor.mk` e il common eredita `vendor/samsung/smdk4412-common-treble/smdk4412-common-vendor.mk`. Questi percorsi sono obblighi da risolvere, non prova che il repository candidato sia corretto.
- `proprietary-files.txt` del common include Mali/EGL/GLES, firmware camera e Wi-Fi, RIL/feature di terzi e un componente DRM con hash storico. Percorsi e contenuti devono essere confrontati con System/Vendor della ROM fissata, poi censiti con SHA-256 e provenienza per file.
- Gli script `extract-files.sh` recuperati cercano `vendor/cm/build/tools/extract_utils.sh`, mentre il prodotto usa `vendor/lineage`. È un'incongruenza verificata: la procedura di estrazione non è pronta senza identificare la versione corretta dell'helper o una patch motivata e verificata. Anche i percorsi vecchi system/vendor rispetto a Vendor separata richiedono controllo.
- `common.mk` include prebuilt e configurazioni specifiche, compresi `linkerconfig`, libc/shim legacy e un file chiamato `configs/MagiskHide`. Il nome non prova che Magisk sia installato nella baseline, ma il contenuto e gli effetti vanno esaminati prima di riusarli. Non aggiungere root, spoofing o bypass della sicurezza nel prodotto CyberTick.
- La dimensione Data nel tree candidato e la fstab recovery non si assumono identiche: la geometria reale è stata misurata sul telefono. Non generare PIT o resize dalla sola lettura di una costante del tree.

I blob si possono tecnicamente recuperare dal pacchetto fissato per l'analisi di compatibilità, senza EFS o dati personali. **Disponibilità tecnica e diritto di distribuzione sono distinti.** Non pubblicare un archivio vendor prima della revisione dei termini applicabili.

## Manifest e licenze: gate aperti

Per parlare di ricostruzione completa servono `repo manifest -r`, local manifest, patch non committate, config finale, elenco/hash/provenienza blob, revisioni degli strumenti, variabili di build, target-files e schema firme della release. Non sono disponibili in forma completa verificata. Non è stata provata né una compilazione funzionale né l'identità bit per bit con lo ZIP originale.

Licenze:

- File BoardConfig del device: header Apache 2.0 verificato. Non estendere quell'header a tutto ciò che il tree copia.
- Kernel: [COPYING al commit identificato](https://github.com/html6405/android_kernel_samsung_smdk4412/blob/7bb1407896fd9bdfadd0414bc952adbc3174ad76/COPYING) recuperato, GPL v2. Distribuendo kernel/binari modificati occorre rispettare gli obblighi sui sorgenti corrispondenti e notice; le eccezioni/obblighi delle singole parti restano da esaminare.
- AOSP/Lineage: licenze per progetto e file, non una licenza unica di tutto il prodotto. [AOSP licensing](https://source.android.com/docs/setup/contribute/licenses).
- Vendor, firmware, DRM, Google Apps, modelli AI, voci e asset: censimento e termini specifici ancora necessari; un repository pubblico non concede automaticamente il diritto di ridistribuire ogni blob.
- Font/asset CyberTick: riferimenti e punti aperti in ARCHITECTURE.md. Chiavi private, EFS e backup Data non appartengono al repository pubblico.

## Cosa manca per chiudere l'audit upstream

1. Gli input esatti della release non sono nelle fonti trovate: costruire e validare una baseline ricostruita con differenze dichiarate. Non contattare il manutentore o pubblicare richieste senza istruzione dell'utente.
2. Completare toolchain e variabili d'ambiente; applicare le serie html6405 registrando conflitti; verificare ogni inclusione dei makefile.
3. Riparare la procedura di estrazione in modo documentato e generare il vendor inventory con hash/licenze; niente blob casuali o provenienti da EFS.
4. Eseguire in un ambiente Linux adatto il primo build neutro, salvare manifest risolto e target-files, confrontare con baseline e ripetere la pipeline.
5. Chiudere firma, termini di distribuzione e test hardware prima del candidato CyberTick installabile.

Questa consegna termina con l'inventario e i blocchi espliciti. **Non afferma che tutte le dipendenze storiche siano state recuperate.** Non è stato inventato un manifest installabile o una toolchain bloccata a partire da soli nomi di branch.
