# Compilare il motore Astronomica

La base ScummVM e fissata alla revisione indicata in `SCUMMVM_BASE.json`. Sono necessari tutti i 23 file di `engines/astronomica` e le tre patch di `framework-overlay/video`.

## Preparare i sorgenti

Con Python 3.9 o successivo e Git:

```text
python tools/verify_export.py
python tools/prepare_scummvm.py --destination D:/ScummVM-Astronomica
```

Il secondo comando scarica la revisione prevista, installa il motore e applica le patch video dopo aver controllato le firme. Non scarica dati commerciali o dipendenze di compilazione. Senza `--destination` usa `work/scummvm`.

Per una copia esistente della stessa revisione:

```text
python tools/install_engine.py D:/ScummVM-Astronomica
```

L'installazione rifiuta sorgenti incompatibili o modifiche locali al motore; usare una nuova cartella per aggiornare una vecchia compilazione. Conserva copie dei file video originali in `.astronomica-core-backups`.

## Compilare

Le patch modificano il layout delle classi video: generare i progetti in una cartella nuova e ricompilare interamente ScummVM, senza oggetti o librerie di versioni precedenti.

Su Windows, seguire le istruzioni della revisione ScummVM fissata per le dipendenze e generare progetti Visual Studio con `devtools/create_project`, abilitando il motore sperimentale `astronomica`. Il [pacchetto Windows](packages/ScummVM-Completo-Astronomica-ReelMagic/README.md) automatizza la compilazione completa con tutti i motori e ReelMagic.

In un ambiente configure/make compatibile:

```text
./configure --disable-all-engines --enable-engine=astronomica
make -j2
```

Questi comandi sono istruzioni di compilazione, non una certificazione per Linux o macOS. Una volta compilato, avviare il nuovo ScummVM e aggiungere i propri file originali del gioco.

## Verifiche

`tools/verify_export.py` controlla le firme dei sorgenti e la corrispondenza tra motore e patch video. Il pacchetto contiene i suoi controlli di integrita e integrazione. Questi controlli non equivalgono a una partita completa su ogni piattaforma.

I registri di ricerca e i vecchi checkpoint sono stati tolti dalla versione corrente del repository. La cronologia Git conserva le revisioni precedenti. I dati originali dei giochi restano necessari per verifiche di esecuzione.
