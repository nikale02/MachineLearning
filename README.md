# RWTH Machine Learning Hub — WS 2026/27

Portale di studio dedicato esclusivamente al corso **Machine Learning** della RWTH Aachen.

## Avvio rapido
- Apri `index.html` nel browser per usare il portale in locale.
- Per pubblicarlo, crea un repository GitHub (ad es. `machine-learning-rwth`), carica il contenuto di questa cartella nella root e abilita **Settings → Pages → Deploy from a branch → main → /(root)**.

## Contenuti inclusi
- 11 moduli collegati alle 11 dispense caricate (`Lecture/Part 1–11`).
- Percorso didattico, obiettivi, note di studio in italiano, formule/concetti chiave, esempi e domande di autoverifica per modulo.
- Quiz a scelta multipla con correzione e spiegazione.
- Ripasso finale interattivo con punteggio.
- Tracciamento del completamento salvato nel browser tramite `localStorage`.
- PDF originali inclusi in `materials/machine-learning/`.

## Indice delle dispense
1. `ml26-part01-intro.pdf` — Introduzione
2. `ml26-part02-bayes-decision-theory.pdf` — Bayes Decision Theory
3. `ml26-part03-pde1.pdf` — Probability Density Estimation I
4. `ml26-part04-pde2.pdf` — Probability Density Estimation II
5. `ml26-part05-pde3.pdf` — Probability Density Estimation III
6. `ml26-part06-linear-discriminants.pdf` — Linear Discriminants
7. `ml26-part07-linear-regression.pdf` — Linear Regression
8. `ml26-part08-logistic-regression.pdf` — Logistic Regression
9. `ml26-part09-svms1.pdf` — Support Vector Machines I
10. `ml26-part10-svms2.pdf` — Support Vector Machines II
11. `ml26-part11-neural-networks.pdf` — Neural Networks I

## Trasparenza sulla copertura
Questa versione è organizzata sulle **11 dispense effettivamente disponibili**. Non sono stati forniti fogli di esercizi ufficiali separati per Machine Learning: perciò il portale non presenta esercizi inventati come materiale RWTH né attribuisce soluzioni non ufficiali al docente. I quiz integrati sono domande di ripasso originali, non prove d'esame ufficiali.

La dispensa 11 è intitolata **Neural Networks I**: il portale non presume che il PDF copra da solo l'intero programma di reti neurali. Per formule, ipotesi, dimostrazioni e notazione precise, il PDF originale del corso resta la fonte primaria.

## Struttura
- `index.html` — dashboard e lezioni interattive.
- `study-guide.html` — guida estesa in 11 capitoli, con formule, esempi svolti e domande d’esame.
- `study-guide/` — sorgenti Markdown dei capitoli.
- `materials/machine-learning/` — le 11 dispense PDF originali.

## Nota tecnica
Il progresso viene salvato nel browser/dispositivo corrente e non si sincronizza automaticamente tra dispositivi. Il sito è statico: non richiede server, database o chiavi API.
