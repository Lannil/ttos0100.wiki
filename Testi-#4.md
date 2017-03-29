# Testi 4

**Kuvaus:** Testissä testataan versionhallinnan palautuvuutta ja luotettavuutta.

### Alkutilanne
Jotta [versionhallinta-ominaisuus](https://github.com/Lannil/ttos0100/wiki/Ominaisuus-%232) toimii, kuten palvelussa on suunniteltu, sen täytyy olla ehdottoman luotettava.


### Testiaskeleet

* Irrotetaan versionhallintaa säilyttävät palvelimet verkosta esittäen vikatilannetta ja käynnistetään ne uudestaan.
* Tehdään sama siten, että testitunnuksilla on työ auki ja virta katkeaa a) palvelimista ja b) päätteestä. Käynnistetään uudelleen ja testataan hävisikö tietoja.
* Testataan suurilla versiotiedostoilla, sekä maksimimäärällä versioita

### Testin lopputulokset

Kaikki versiot palautuivat kuten pitikin, eikä mitään jäänyt välistä missään tilanteessa.