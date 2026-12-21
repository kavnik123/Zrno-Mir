# KLM analiza vnosa podatkov za dostavo

**Avtor:** Naj Rejavc  
**ID testa:** TS-K01

## Ocena časa izvedbe

Uporabnik ima na začetku roko na miški.
Podatke vpisuje ročno brez samodejnega izpolnjevanja.

| Korak | Operatorji | Čas |
|---|---|---|
| Klik na polje Ime in priimek | M + P + 2B | 2,65 s |
| Premik roke na tipkovnico | H | 0,40 s |
| Vnos imena in priimka | 9K | 2,52 s |
| Premik na polje Naslov | K | 0,28 s |
| Vnos naslova | M + 12K | 4,71 s |
| Premik na polje Poštna št. | K | 0,28 s |
| Vnos poštne številke | M + 4K | 2,47 s |
| Premik na polje Kraj | K | 0,28 s |
| Vnos kraja | M + 5K | 2,75 s |
| Preverjanje podatkov | M | 1,35 s |
| **Skupaj** | | **17,69 s** |

## Skupni predvideni čas

Skupni predvideni čas izvedbe testnega scenarija je 17,69 sekunde.

## Komentar

Največ časa uporabnik porabi za vnos naslova,
saj mora vnesti največ znakov.

## Predlog izboljšave

Dodali bi lahko samodejno izpolnjevanje kraja glede
na vneseno poštno številko. Tako bi uporabnik porabil
manj časa za vnos podatkov.