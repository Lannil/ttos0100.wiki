# Ominaisuus 2 Versionhallinta

* Ominaisuuden vastuuhenkilö: Anni Lajunen
* Status _Ehdotus_

### Kuvaus

* Hallitsee opinnäytetyön versionhallintaa
* Työn edetessä versiohistoriaa voi seurata opiskelijanäkymästä
* Edelliseen versioon voi aina palata, mutta sen päälle ei voi tallentaa

## Toiminta

* Versionumerointi on juokseva välillä 0.0-0.9999999999... (riittävän monta versiovaihtoehtoa)
* Versioon voi palata aina, ja siitä voi kopioida edellisen version asioita ja tietoja, mutta version päälle ei voi tallentaa
* Versiot säilyvät palvelussa 30 kalenteripäivää, kunnes ne poistetaan.
* Versiot voi halutessaan kopioida itselleen fyysisesti talteen.
* Kun opiskelija päivittää versionumeron 1.0 työstä, ohjelma tarjoaa kopioitavaksi aiempia versioita. Tämän jälkeen ne poistetaan sovelluksesta.

### Mahdolliset käyttäjätarinat

* _Olli Opiskelija huomaa vahingossa poistaneensa kokonaisen kappaleen tekstiä viimeisimmästä versiosta, joten sen voi noutaa edellisestä_


### Ominaisuuteen liittyvät toiminnalliset vaatimukset

* Tieto täytyy olla hallittavissa ja muokattavissa koko ajan
* Arvioijat pystyvät seuraamaan prosessin etenemistä

### Ominaisuuteen liittävät ei-toiminnalliset vaatimukset

* Kaikki opinnäytetyön versiot säilyvät palvelussa
* Palvelu tekee varmuuskopioita kymmenen minuutin välein työstä


### Ominaisuuuteen liittyävät testitapaukset

| Testi  | Testin lähde  | Kuka vastaa  |
|:-: | :-:|:-:|
| [Testitapaus 1](https://github.com/JAMK-IT/TTOS0100-Ohjelmistosuunnittelu-ja-testaus/blob/master/pohja-testitapaus.md)  | Use Case 1  |  |



###  Aikataulu

| Status | |
|:----:|:----:|
| Hyväksytty/ Hylätty | - |

