# Testi 1

**Kuvaus:** Testissä testataan sisäänkirjautuminen järjestelmään.

### Alkutilanne

Järjestelmään tehdyillä tunnuksilla pystyy kirjautumaan järjestelmään. Sisäänkirjautuminen vaatii kuitenkin oikeat tunnukset. [Lukitusominaisuudella](https://github.com/Lannil/ttos0100/wiki/Ominaisuus-%231) pyritään estämään murtaminen yrittämällä liian monesti.

### Testiaskeleet

Ensin testataan toimivilla tunnuksilla, että päästään sisälle.
Seuraavaksi testataan oikealla tunnuksella, mutta väärällä salasanalla, että saadaan tunnus lukkoon.
Viimeisenä yritetään väärällä tunnuksella, jonka ei pitäisi johtaa mihinkään.

### Testin lopputulokset

Ohjelma toimi juuri niinkuin pitikin, testitunnus saatiin lukkoon. 