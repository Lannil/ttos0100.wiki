# Testi 5

**Kuvaus:** Testissä testataan, ettei suunniteltu kommentointijärjestelmä estä työn etenemistä ja eteenpäin viemistä.

### Alkutilanne

[Kommentointi-ominaisuudella](https://github.com/Lannil/ttos0100/wiki/Ominaisuus-%233) halutaan ohjaajien itse voivan vaikuttaa kommenttiensa näkyvyyteen. Ne eivät kuitenkaan saa estää jouhevaa työntekoa.

### Testiaskeleet

* Kokeillaan jokaista mahdollista variaatiota kommenttilapuista. Niin ajan, kuin rajauksen ja näkyvyyden suhteen.
* Kokeillaan kommenttien suuren määrän vaikuttus työn tekemiseen.

### Testin lopputulokset

Kommentointi toimi muuten, mutta kommenttien mennessä yli sadan kappaleen, kaikkia ei saanut enää piiloon, vaan osa jäi väkisinkin haittaamaan työntekoa. Tämä voidaan korjata rajaamalla enimmäiskommenttimäärä 99 kappaleeseen, joka toimi vielä moitteetta, ja on melko varmasti riittävä määrä.