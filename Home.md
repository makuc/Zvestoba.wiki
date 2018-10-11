# Zvestoba
Implementacija aplikacije **_Zvestoba_**, ki bo uporabnikom omogočila zbiranje __točk zvestobe__ ob uporabi _storitev_.
Uporabniku se število _zbranih točk_ __pri uporabi posamezne storitve samodejno poveča__ skladno z vrednostjo podano v entiteti Storitev. _Zbrane točke_ lahko nato uporabnik uporabi za __koriščenje ugodnosti__ pri posameznih ponudnikih.

## Kazalo
* [Zgodovina sprememb](zgodovina "Zgodovina sprememb projekta Zvestoba")
* [Entiteta Uporabnik](entiteta-uporabnik "Kratka predstavitev entitete Uporabnik in njenih javnih metod")
* [Entiteta Storitev](entiteta-storitev "Kratka predstavitev entitete Storitev in njenih javnih metod")
* [Entiteta ZbraneTocke](entiteta-zbranetocke "Kratka predstavitev entitete ZbraneTocke in njenih javnih metod")

## Mikrostoritev: ponudniki-storitev
* Kreirali smo mikrostoritev "ponudniki-storitev", od katere naš glavni projekt, "zvestoba", prejme podrobnosti o ponudnikih storitev, za katere smo pripravili zbiratelja točk zvestobe.