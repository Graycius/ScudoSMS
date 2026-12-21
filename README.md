# Scudo SMS

Client SMS Android con quarantena, filtro chiamate e regole locali. Variante indipendente di [Fossify Messages 1.10.3](https://github.com/FossifyOrg/Messages/tree/1.10.3) sotto licenza GPLv3. L'archivio dei sorgenti include la licenza, la guida `SCUDO.md` e una lista dimostrativa.

## Compilazione di prova

Apri **Actions → Compila Scudo SMS → Run workflow** su `main`. Il flusso verifica lo SHA-256 dello ZIP, esegue i test unitari, compila la variante `fossDebug` e controlla la firma e il nome del pacchetto. Il riepilogo di un'esecuzione conclusa con successo riporta lo SHA-256 dell'APK e il file `ScudoSMS-prova.apk` è disponibile negli artefatti per tre giorni.

La build è di prova e usa una chiave di debug temporanea. Una nuova esecuzione può richiedere la disinstallazione della precedente: recupera prima gli SMS in quarantena. Per l'uso quotidiano occorre una versione di produzione firmata con una chiave permanente e collaudata su dispositivo.

Per una nuova versione del sorgente aggiorna insieme archivio, nome e SHA-256 in `.github/workflows/compila.yml`. Conserva le chiavi private e i messaggi personali fuori dal repository.
