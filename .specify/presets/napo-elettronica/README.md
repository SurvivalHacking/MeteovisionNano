# Napo Elettronica — preset Spec Kit v0.1.0

Preset locale sperimentale per riutilizzare la metodologia di ELETTRONICA_GUIDELINES_v1.0.md in repository di elettronica, firmware, embedded e IoT. Destinato alla prova con Specify CLI 1.5.1.

## Contenuto

Il manifest estende, senza sostituire, i template core della Constitution, delle specifiche e del piano. Non modifica i comandi core e non impone framework, hardware o provider. Ogni repository mantiene la propria Constitution, le proprie feature e i propri vincoli; il preset comune non è la fonte delle decisioni specifiche dei progetti.

## Installazione di prova (Windows)

Posizionare questa directory in `myprojects/elettronica/_speckit/napo-elettronica`. Dal root di un repository Git già clonato, dopo aver verificato un baseline pulito e creato un branch di lavoro:

```powershell
specify init --here --integration opencode --script ps
specify preset add --dev ../_speckit/napo-elettronica
specify preset list
specify preset resolve constitution-template
git status --short --branch
```

Controllare i file generati e, nella chat di OpenCode, eseguire `/speckit.constitution` con i vincoli specifici della release e del repository, chiedendo di recepire i principi comuni. Non eseguire implementazioni prima della revisione della Constitution e delle specifiche.

L'installazione del preset copia i contributi nel progetto: modificare la copia sorgente comune non aggiorna automaticamente le installazioni esistenti. La Constitution già materializzata non viene sovrascritta automaticamente dal preset. Ogni aggiornamento va verificato e approvato nel progetto.

Nessun commit, push, merge, tag o release è implicito.

## Stato di verifica

Manifest e riferimenti verificati staticamente rispetto alla documentazione e allo scaffold di Spec Kit 1.5.1. Installazione effettiva, risoluzione dei template e integrazione OpenCode da verificare sul PC Windows durante il pilot.
