# Entiteta ZbraneTocke #

[Domov](home "Vrni se na prvo stran Wiki")

## Privatne spremenljivke ##

* Uporabnik uporabnik - hrani za katerega uporabnika se tukaj zbirajo točke
* Storitev storitev - hrani za katero storitev uporabnika veljajo spodnje točke
* Integer st_tock - hrani število točk uporabnika za določeno storitev

## Javne metode ##

* Uporabnik getUporabnik() - vrne Uporabnik, za katerega se tukaj zbirajo točke
* void setUporabnik(Uporabnik uporabnik) - spremeni uporabnika, za katerega se tukaj seštevajo točke storitve, na podan Uporabnik
* Storitev getStoritevid() - vrne Storitev, za katero se tukaj seštevajo točke za uporabnika
* void setStoritevid(Storitev storitev) - spremeni storitev, za katero se za tega uporabnika tu seštevajo točke, na podano Storitev
* Integer getSt_tock() - vrne število pridobljenih točk uporabnika pri določeni storitvi
* void setSt_tock(Integer st_tock) - popravi število točk na podano vrednost Integer
* String toString() - vrne vse podatke entitete kot enoten String za lažje preverjanje podatkov