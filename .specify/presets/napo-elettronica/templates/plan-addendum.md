
## Verifiche tecniche Napo Elettronica

Derivare i controlli pertinenti dalla Constitution, dalla specifica approvata e dalla complessità del cambiamento. Per ciascun controllo indicare evidenza disponibile, verifica prevista e limitazioni; usare "N/A" con breve motivazione se non applicabile.

- Perimetro, issue/release e compatibilità esistenti: rispettare le esclusioni; evitare rifacimenti o dipendenze non necessari.
- Piattaforma e toolchain effettive: modello/revisione, framework e librerie da confermare quando rilevanti.
- Elettronica e meccanica (solo se in perimetro): livelli, correnti, pin, avvio, bus, protezioni, dissipazione, quote e tolleranze reali.
- Firmware e rete: errori, timeout, stato, recupero, persistenza, consumo, latenza, sicurezza e failsafe nelle parti interessate.
- Validazione: definire regressioni, compilazione, test riproducibili e collaudo su dispositivo quando necessario; distinguere prove previste da quelle realmente eseguite.
- Governance: nessun segreto, nessuna operazione Git remota o ampliamento dello scope senza autorizzazione esplicita.

Le verifiche non fanno entrare automaticamente attività hardware, CAD, RF o AI in un progetto che le esclude.
