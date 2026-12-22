# KLM analiza pregleda ponudbe in navigacije

**Avtor:** kavnik123
**ID testa:** TS-N01

## Ocena časa izvedbe
Uporabnik ima na začetku roko na miški.
Uporablja samo miško.
R = 0,47 s (izmerjeno na strani trgovina.html: F12, Network, izklopljen predpomnilnik). Ista vrednost je uporabljena za vse tri klike.

| Korak | Operatorji | Čas |
|---|---|---|
| Klik na »Oglej si kavo >« | M + P + 2B + R | 3,12 s |
| Preverjanje, da je odprta trgovina | M | 1,35 s |
| Iskanje kave Kenija in preverjanje cene | M | 1,35 s |
| Klik na »DOMOV« | M + P + 2B + R | 3,12 s |
| Klik na »TRGOVINA« | M + P + 2B + R | 3,12 s |
| Preverjanje, da je odprta trgovina | M | 1,35 s |
| **Skupaj** | | **13,41 s** |

## Skupni predvideni čas
Skupni predvideni čas izvedbe testnega scenarija je 13,41 sekunde.

## Komentar
Največ časa uporabnik porabi za miselno pripravo (M), saj mora poiskati gumbe in preveriti, kaj se je odprlo (6 × 1,35 s = 8,10 s).

## Predlog izboljšave
Trenutno odprta stran naj bo v meniju označena (npr. podčrtana), da uporabnik hitreje vidi, kje je.
