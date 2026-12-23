# KLM ocena: Vnos podatkov za dostavo v košarici

**Avtor:** Ožbi Fric

**ID testnega scenarija:** TS-K01

## Uporabljeni operatorji in časi

| Operator | Pomen | Čas (s) |
|---|---|---|
| K | pritisk tipke na tipkovnici | 0,20 |
| P | premik kazalca miške na cilj | 1,10 |
| B | pritisk ali spust gumba miške (klik = BB) | 0,10 |
| H | premik roke med miško in tipkovnico | 0,40 |
| M | miselna priprava | 1,35 |

**Predpostavke:** uporabnik ima podatke za vnos pripravljene (ne išče jih), povprečno hitro tipka in na začetku drži roko na miški.

## Tabela

| Št. | Korak | Operatorji | Čas (s) |
|---|---|---|---|
| 1 | Klik na polje "Ime in priimek" | M + P + BB | 1,35 + 1,10 + 0,20 = 2,65 |
| 2 | Vpis "ana novak" (9 znakov) | H + 9K | 0,40 + 1,80 = 2,20 |
| 3 | Tab na polje "Naslov" | K | 0,20 |
| 4 | Vpis "testna pot 1" (12 znakov) | 12K | 2,40 |
| 5 | Tab na polje "Poštna št." | K | 0,20 |
| 6 | Vpis "6000" (4 znaki) | 4K | 0,80 |
| 7 | Tab na polje "Kraj" | K | 0,20 |
| 8 | Vpis "koper" (5 znakov) | 5K | 1,00 |
| 9 | Preverjanje vnesenih podatkov | M | 1,35 |

## Skupni predvideni čas

**11,0 sekund** (2,65 + 2,20 + 0,20 + 2,40 + 0,20 + 0,80 + 0,20 + 1,00 + 1,35).

## Komentar

Največ časa vzame vpisovanje besedila (koraki 2, 4, 6 in 8): 30 pritiskov tipk, kar je 6,0 s ali okoli 55 % celotnega časa. Med posameznimi koraki je najdaljši začetni klik na prvo polje (2,65 s), ker vključuje miselno pripravo in premik miške.

**Predlog izboljšave:** polje "Kraj" naj se samodejno izpolni glede na vneseno poštno številko (6000 = Koper). Uporabnik bi preskočil korake 7 in 8 in prihranil 1,2 s (tipka Tab in 5 znakov). Poleg tega bi bilo dobro poljem dodati atribut `autocomplete`, da brskalnik predlaga že shranjene podatke, trenutna polja ga nimajo.
