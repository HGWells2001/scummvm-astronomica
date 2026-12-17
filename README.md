# Astronomica per ScummVM

Motore sperimentale per **Astronomica: The Quest for the Edge of the Universe**, con riconoscimento delle edizioni inglese e italiana.

## Compilazione per Windows

1. Scaricare questo repository con **Code → Download ZIP** ed estrarlo.
2. Aprire `packages/ScummVM-Completo-Astronomica-ReelMagic`.
3. Seguire il [README del pacchetto](packages/ScummVM-Completo-Astronomica-ReelMagic/README.md) e avviare **BUILD.cmd**.

Il pacchetto compila Astronomica, Return to Zork ReelMagic e tutti i motori Windows disponibili nella revisione ScummVM fissata. Richiede Git, Python e Visual Studio con C++. Per usare un disco con spazio sufficiente si puo specificare `-WorkRoot D:\ScummVM-Lavoro`; i requisiti e le opzioni sono nel README del pacchetto.

## Solo il motore Astronomica

I sorgenti sono in [engines/astronomica](engines/astronomica). Le tre patch video richieste sono in [framework-overlay](framework-overlay). Vedere [BUILDING.md](BUILDING.md) per preparare e compilare la coppia corretta.

La musica continua durante effetti e parlato; durante le voci il volume si dimezza e poi torna al livello precedente. I formati dei salvataggi non cambiano con queste correzioni audio. Il supporto resta sperimentale; il riconoscimento della lingua italiana non certifica la correzione di tutti i problemi della sua edizione originale.

Il repository contiene sorgenti, strumenti di compilazione e controlli necessari. Non include giochi, salvataggi, dipendenze compilate o un eseguibile pronto. Dopo la compilazione usare **Aggiungi gioco** in ScummVM per scegliere i propri dati originali.

Licenza [GPL-3.0-or-later](COPYING). Le revisioni e le firme dei sorgenti sono in [SCUMMVM_BASE.json](SCUMMVM_BASE.json); `python tools/verify_export.py` ne verifica l'integrita.
