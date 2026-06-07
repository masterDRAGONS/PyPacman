# PyPacman — Documentazione tecnica

## Introduzione

PyPacman è una ricreazione del classico videogioco arcade Pac-Man, sviluppata in Python utilizzando la libreria **Pygame** per la gestione della grafica e degli eventi, e **NumPy** per la lettura e la manipolazione dei dati del labirinto. Il progetto è strutturato in moduli separati, ognuno con una responsabilità ben definita, seguendo i principi della programmazione orientata agli oggetti.

---

## Struttura del progetto

```
PyPacman/
├── run.py          # Entry point e game loop principale
├── entity.py       # Classe base per tutte le entità di gioco
├── pacman.py       # Logica del personaggio controllato dal giocatore
├── ghost.py        # Intelligenza artificiale dei fantasmi
├── nodes.py        # Sistema di navigazione a grafo per il labirinto
├── pellets.py      # Gestione dei pallini e delle power pellet
├── modes.py        # Macchina a stati per le modalità di gioco
├── vector.py       # Classe vettore 2D personalizzata
├── constants.py    # Costanti globali (dimensioni, colori, stati)
└── maze1.txt       # File di testo che definisce il layout del labirinto
```

---

## Moduli principali

### `constants.py` — Costanti globali

Contiene tutte le costanti condivise tra i moduli: dimensioni della schermata (28×36 tile, ciascuno 16×16 pixel), codici numerici per le direzioni (`UP=1`, `DOWN=-1`, `LEFT=2`, `RIGHT=-2`), identificatori delle entità, stati dei fantasmi e colori RGB. L'uso di costanti centralizzate evita numeri "magici" sparsi nel codice.

---

### `vector.py` — Vettore 2D

Implementa una classe `Vector2` con operazioni matematiche di base (addizione, sottrazione, moltiplicazione scalare, magnitudine). Viene usata in tutto il progetto per rappresentare posizioni, direzioni e goal dei fantasmi. Il metodo `magnitudeSquared()` è preferito alla radice quadrata per ragioni di efficienza nei calcoli di distanza e collisione.

---

### `nodes.py` — Sistema a grafo

Il labirinto non viene rappresentato come una griglia bitmap, ma come un **grafo di nodi**. Ogni nodo (`Node`) è un incrocio nel labirinto e conosce i suoi vicini nelle quattro direzioni, oltre a un eventuale collegamento `PORTAL` per i tunnel laterali.

La classe `NodeGroup` costruisce il grafo leggendo `maze1.txt` tramite `np.loadtxt()`. I simboli nel file determinano la struttura:

- `+`, `P`, `n` → nodi (incroci)
- `.`, `-`, `|`, `p` → percorsi tra nodi
- Qualsiasi altro carattere → muro (interrompe la connessione)

Le connessioni vengono costruite scansionando il file riga per riga (orizzontali) e colonna per colonna tramite trasposizione NumPy (verticali). La **ghost house** (la base dei fantasmi) viene aggiunta programmaticamente con `createHomeNodes()`, che inietta una sotto-griglia hardcoded e la connette al grafo principale.

---

### `entity.py` — Classe base Entity

Tutte le entità di gioco (Pac-Man e i fantasmi) ereditano da `Entity`. Questa classe gestisce:

- **Movimento** tra nodi: ogni entità si muove da un nodo `node` verso un nodo `target`. Il metodo `overshotTarget()` verifica, tramite confronto di distanze al quadrato, se l'entità ha superato il target.
- **Direzioni valide**: `validDirections()` filtra le direzioni percorribili escludendo i vicini assenti e la direzione opposta a quella corrente (non si può tornare indietro).
- **Metodo di scelta direzione**: `directionMethod` è un riferimento a funzione sostituibile — di default `randomDirection()`, ma sostituito con `goalDirection()` per l'IA. Questo permette di cambiare comportamento a runtime senza subclassi.
- **Portal**: se il nodo corrente ha un vicino `PORTAL`, l'entità vi viene teletrasportata automaticamente.
- **Collisioni**: calcolate con `magnitudeSquared()` confrontando la somma dei raggi al quadrato, senza radice quadrata.

---

### `pacman.py` — Il giocatore

`Pacman` estende `Entity`. Ad ogni frame, `getValidKey()` legge i tasti freccia tramite `pygame.key.get_pressed()` e restituisce la direzione desiderata. Il movimento avviene in modo fluido: la direzione viene applicata subito solo se è opposta a quella corrente (`reverseDirection()`), altrimenti viene memorizzata e applicata al prossimo nodo raggiunto. Questo riproduce fedelmente il comportamento del Pac-Man originale, dove il cambio di direzione avviene solo agli incroci.

---

### `ghost.py` — Intelligenza artificiale

`Ghost` estende `Entity` e utilizza `ModeController` per decidere il comportamento. I due metodi chiave sono:

- `scatter()` → il goal è impostato a `Vector2(0,0)` (angolo in alto a sinistra), facendo allontanare il fantasma.
- `chase()` → il goal è la posizione attuale di Pac-Man.

`goalDirection()` (ereditato da `Entity`) sceglie la direzione che minimizza la distanza euclidea al quadrato dal goal, simulando un pathfinding greedy.

Le sottoclassi dimostrano il polimorfismo:

| Classe | `scatter()` | `chase()` |
|--------|-------------|-----------|
| `Ghost` (base) | angolo (0,0) | posizione di Pac-Man |
| `Blinky` | eredita | eredita |
| `Pinky` | angolo opposto | 4 tile davanti a Pac-Man |

Quando Pac-Man mangia una power pellet, `startFreight()` riduce la velocità del fantasma a 50 px/s e imposta `directionMethod = randomDirection`, rendendo il movimento caotico. Se colpito in modalità freight, `startSpawn()` porta la velocità a 150 px/s e il goal al nodo di spawn (la ghost house), dopodiché il fantasma torna alla normalità.

---

### `modes.py` — Macchina a stati

`MainMode` alterna automaticamente tra `SCATTER` (7 secondi) e `CHASE` (20 secondi) tramite un timer. `ModeController` sovrappone gli stati speciali `FREIGHT` e `SPAWN` a questa alternanza, ripristinando lo stato principale al termine del loro timer o al raggiungimento dello spawn node.

---

### `run.py` — Game loop

`GameController` inizializza Pygame, costruisce la scena e gestisce il loop principale a **30 fps**:

1. `update(dt)` aggiorna tutte le entità con il delta time
2. Controlla eventi di collisione pellet/fantasma
3. Ridisegna la scena (`render()`)

Il delta time (`dt`) è calcolato con `pygame.Clock.tick(30) / 1000.0` e passato a tutti i sistemi, rendendo il movimento indipendente dal framerate reale.

---

## Tecnologie utilizzate

| Libreria | Utilizzo |
|----------|----------|
| **Pygame** | Finestra, rendering, input, clock |
| **NumPy** | Lettura del file labirinto, trasposizione matrice |
| **Python stdlib** | `random` per il movimento casuale dei fantasmi |

---

## Miglioramenti futuri

Il progetto è funzionante ma rappresenta una base da cui partire. Le principali aree di sviluppo pianificate sono:

- **Grafica**: sostituire i cerchi colorati con sprite animati per Pac-Man e i fantasmi (bocca animata, occhi dei fantasmi)
- **Labirinto**: aggiungere il rendering grafico delle pareti al posto della griglia di nodi visibili
- **Tutti e 4 i fantasmi**: implementare `Inky` e `Clyde` con i loro comportamenti originali (Inky usa la posizione di Blinky per calcolare il goal, Clyde alterna tra chase e scatter in base alla distanza)
- **Sistema di punteggio**: contatore punti, vite, schermata di game over e vittoria
- **Audio**: effetti sonori e musica di sottofondo
- **Livelli multipli**: progressione tra livelli con difficoltà crescente
- **Menu**: schermata iniziale e di pausa
