# mki x es.EDU Mixer — Moritz Klein

**Stato:** studio e prototipazione — non approvato per fabbricazione  
**Alimentazione prevista:** ±12 V DC, comune 0 V. La rail +5 V non è utilizzata.

## Obiettivo

Realizzare e documentare il mixer educativo a tre canali di Moritz Klein, con:
- tre ingressi audio con attenuatore di livello individuale;
- uscita MIX;
- uscita INV (versione invertita del mix);
- uscita CLP (mix passato attraverso clipping a diodi e stadio di guadagno).

Il circuito è volutamente caratterizzato: CLP non è un'uscita hi-fi pulita.

## Riferimento e attribuzione

Progetto originale: **mki x es.EDU Mixer**, schema di Moritz Klein, PCB del kit educativo Erica Synths.  
Video introduttivo: https://www.youtube.com/watch?v=q8tmUgaXrEQ  
Manuale di montaggio e teoria: https://www.bhphotovideo.com/lit_files/1001197.pdf  
Guida definitiva dell'autore: https://www.patreon.com/moritzklein/posts/definitive-mixer-67974578

Questa cartella documenta studio, riproduzione e verifiche. Non dichiara che il progetto originale sia rilasciato con una licenza open hardware: verificare i termini prima di redistribuire derivati, layout PCB o file originali. Non copiare qui il PDF o i disegni protetti; conservare i link e attribuire l'autore.

## Architettura

1. Tre controlli B100K attenuano i segnali d'ingresso.
2. Primo stadio TL072: sommatore invertente con rete di ingresso/feedback da 100 kΩ.
3. Secondo stadio TL072: recupera la polarità e pilota MIX e INV attraverso resistenze da 1 kΩ.
4. Ramo CLP: resistenza serie, coppia di diodi antiparallelo (1N4148), trimmer da 20 kΩ e terzo amplificatore operazionale configurato con guadagno definito da 100 kΩ/27 kΩ.

Consultare lo schema originale nel manuale per i collegamenti esatti, la numerazione dei componenti e la piedinatura. La descrizione qui sopra è funzionale, non sostituisce lo schema.

## Alimentazione e compatibilità

- Usare le rail +12 V, 0 V e −12 V.
- +5 V: non collegare al circuito.
- Verificare il pinout del connettore del modulo e la polarità prima di collegare la scheda.
- Il manuale prevede disaccoppiamento locale (100 nF) e condensatori elettrolitici da 47 µF.
- Verificare che il modulo PSU abbia massa comune con gli strumenti audio.
- Non alimentare o cablare la scheda con il PSU acceso.

## Sequenza di lavoro

1. Studiare manuale e video; ricopiare lo schema in KiCad come schema di studio, con fonte e revisione.
2. Verificare tutti i valori e la piedinatura TL072 sul datasheet del produttore scelto.
3. Fare inventario e ordinare i componenti della BOM.
4. Assemblare prima su breadboard il sommatore e verificare MIX/INV; aggiungere poi CLP.
5. Misurare offset, guadagno, headroom, clipping e interazione tra canali.
6. Solo dopo i test, disegnare PCB/pannello propri e sottoporli a ERC/DRC.
7. Assemblare una revisione prototipo e registrare risultati e fotografie.

## File

- [BOM.csv](BOM.csv) — distinta preliminare ricavata dal manuale.
- [BUILD_GUIDE.md](BUILD_GUIDE.md) — piano di assemblaggio e collaudo.
- [TEST_PLAN.md](TEST_PLAN.md) — prove e criteri di accettazione.
- [sources/moritz-klein-mixer.md](../../sources/moritz-klein-mixer.md) — fonti annotate.

## Stato della distinta

La BOM riprende la distinta del kit/manuale originale, non un BOM verificato per uno specifico footprint o fornitore. I codici produttore, package, potenziometri, jack e connettore PSU vanno confermati in base alla variante PCB che realizzeremo. Quantità e valori sono da controllare sullo schema completo prima dell'ordine.
