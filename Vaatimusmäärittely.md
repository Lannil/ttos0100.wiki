# Sisältö

* Johdanto
* Palvelukuvaus
* Asiakas
* Vaatimusmäärittelyn toimittaja
* Asiakastarina
* Sidosryhmät ja profiilikuvaukset
* Asiakaspolku
* Yleiset käyttötapaukset
* Touchpoint
* Yleiset toiminnalliset vaatimukset
* Palveluun liittyvät ei-toiminnalliset vaatimukset
* Suorituskyky
* Luotettavuus
* Tietoturva
* Käytettävyys
* Palvelu MockUp-prototyyppi

## Johdanto

Tarkoitus on suunnitella ohjelma, jonka avulla voitaisiin uudistaan opinnäytetöiden arviointiprosessi. Tällä hetkellä prosessi ei kulje kovin automaattisesti. Asiakas on kehittänyt raakaversion ohjelmasta, mutta sitä pitäisi kehittää ja edistää paljon.

## Palvelukuvaus

Opiskelijan opinnäytetyötä arvioi moni ihminen, ja arviointi tapahtuu ennaltamäärätyssä järjestyksessä. Järjestelmää on tarkoitus automatisoida siten, että järjestysketju kulkee automaattisesti lähtien siitä, kun opiskelija kehittää itselleen opinnäytetyön aiheen, aina sinne asti, kun viimeinenkin arvioijista on antanut arvosanansa kyseistä opinnäytetyöstä. Eli opiskelijan kehittäessä opinnäytetyöideansa, opiskelija syöttää aiheensa ohjelmaan, ja ohjelma lähettää aiheen hyväksyttäväksi koulutusvastaavalle. Tässä tilanteessa koulutusvastaava joko hyväksyy tai hylkää aihe-ehdotuksen, jonka jälkeen vaihtoehdosta riippuen opiskelija joko kehittää aiheideaansa tai vaihtaa aihetta, tai koulutusvastaavan hyväksyttyä sen, opinnäytetyö lähtee eteenpäin ohjaaville opettajille, jotka koulutusvastaava nimeää.

Tässä vaiheessa opinnäytetyö tehdään varsinaisesti. Tässä tukena toimii ohjaava opettaja 1. Kun opinnäytetyö on edennyt siihen vaiheeseen, että se alkaa olla viimeisissä versioissa, se lähetetään ohjaavalle opettajalle 2 viimeisiä korjausehdotuksia varten. Tämän jälkeen opinnäytetyöstä tehdään viimein versio 1.0, joka on arvioitava versio. Järjestelmä tunnistaa tämän versionumeron, jolloin se otetaan ohjelmassa arviointivaiheeseen. Jokainen opinnäytetyön arvioijista saa tässä vaiheessa opinnäytetyön arvioitavakseen, ja jokaisen arvioijan antama arvosana kirjataan järjestelmään. Kun jokainen arvioija on antanut arvosanan, järjestelmä huomioi jokaisen arvostelun, sekä yhdistää arvioinnit.

## Asiakas

Karo Saharinen, kyberturvallisuuden koulutusvastaava

## Vaatimusmäärittelyn toimittaja

Vaatimusmäärittelyn toimittaja on Anni Lajunen, toisen vuoden tieto- ja viestintätekniikan opiskelija, suuntautumisena kyberturvallisuus.

## Asiakastarina

Prosessi alkaa siitä, että työn tilaaja, sekä opiskelija, joka opinnäytetyön tekee, esittelevät opinnäytetyöidean koulutusvastaavalle. Kun koulutusvastaava hyväksyy idean, hän määrittää samalla kaksi ohjaavaa opettajaa työlle Samalla hän kirjaa nämä ohjelmaan, jolloin opettajat pääsevät tutustumaan kyseiseen opinnäytetyöhön. Opiskelija päivittää ohjelmaan versiot opinnäytetyöstään, jolloin ohjaava opettaja 1 pystyy seuraamaan ja ohjaamaan opinnäytetyön edistymistä. Kun opinnäytetyö alkaa olla valmis, ohjaava opettaja 2 lukee sen läpi, ja tekee omat korjausehdotuksensa. Tämän jälkeen opinnäytetyö lähtee arvioivaksi. Sen arvioivat opiskelija itse, ohjaavat opettajat sekä vertaisarvioija. Näistä jokaisesta arvosanasta ohjelma muodostaa opinnäytetyön arvosanan, joka lähtee eteenpäin opinnäytetyöryhmälle.O

## Sidosryhmät ja profiilikuvaukset 

Sidosryhmiä on kuusi erilaista:

* **Opiskelija**, joka tekee opinnäytetyön.
* **Vertaisarvioija**, toinen opiskelija
* **Tilaaja**, yleensä yrityksen edustaja, joka tilaa opinnäytetyön
* **Koulutusvastaava**, joka hyväksyy opinnäytetyön aiheen
* **Ohjaaja opettaja 1**, joka ohjaa opiskelijaa opinnäytetyön tekovaiheessa
* **Ohjaava opettaja 2**, joka pysyy hieman sivummalla, ja antaa omat ohjeensa ennen viimeistä versiota.

### Asiakasprofiilit
* [Olli Opiskelija](https://github.com/Lannil/ttos0100/wiki/Asiakasprofiili-%231) Opiskelija 1
* [Teemu Tasavertainen](https://github.com/Lannil/ttos0100/wiki/Asiakasprofiili-%232) Opiskelija 2
* [Arto Avuton](https://github.com/Lannil/ttos0100/wiki/Asiakasprofiili-%233) Opiskelija 3
* [Antti Ammattilainen](https://github.com/Lannil/ttos0100/wiki/Asiakasprofiili-%234)Tilaaja 1
* [Petteri Pihi](https://github.com/Lannil/ttos0100/wiki/Asiakasprofiili-%235) Tilaaja 2
* [Oili Opas](https://github.com/Lannil/ttos0100/wiki/Asiakasprofiili-%236) Opettaja 1

### Sidosryhmäkuva

![Sidosryhmäkuva](https://www.lucidchart.com/publicSegments/view/ca809f6b-86fb-4527-a5fa-4ba2251fd2f9/image.jpeg)

## Asiakaspolku

![Asiakaspolku](https://www.lucidchart.com/publicSegments/view/928481c0-2fda-4e96-be79-4344641b0903/image.jpeg)


## Yleiset käyttötapaukset

### User Case 1

Tässä tapauksessa käsitellään tilannetta, jossa opiskelija saa tunnukset palveluun ja aloittaa opinnäytetyön tekemisen.

![User Case1](https://www.lucidchart.com/publicSegments/view/790154db-573a-4937-9341-88b2bd44115e/image.jpeg)


### User Case 2

Tässä tapauksessa on puolestaan tilanne, jolloin kaikki arvioijat lisätään arvioijiksi kyseiselle opiskelijoille.

![User Case2](https://www.lucidchart.com/publicSegments/view/8376ab95-2e18-4af7-87f2-e0c4e32cb170/image.jpeg)

## Yleiset käyttötapaukset

* [Palveluun liittyminen](https://github.com/Lannil/ttos0100/wiki/K%C3%A4ytt%C3%B6tapaus-1) (Käyttötapaus 1)
* [Arvioijien lisääminen](https://github.com/Lannil/ttos0100/wiki/K%C3%A4ytt%C3%B6tapaus-2) (Käyttötapaus 2)


### Palvelun ominaisuudet
* [Ominaisuus #1](https://github.com/Lannil/ttos0100/wiki/Ominaisuus-%231)
* [Ominaisuus #2](https://github.com/Lannil/ttos0100/wiki/Ominaisuus-%232)
* [Ominaisuus #3](https://github.com/Lannil/ttos0100/wiki/Ominaisuus-%233)

## Touchpoint

![Tounchpoint](https://www.lucidchart.com/publicSegments/view/b5a37667-63e1-487e-9eaf-bda0c413993e/image.jpeg)

## Yleiset toiminnalliset vaatimukset

|**ID**|**Kuvaus**|
|:----:|:----:|
|AB01|Sisäänkirjautuminen vaatii tunnistautumisen JAMKin tunnuksilla|
|AB02|Käytettävissä kolmella kielellä|
|AB03|Opiskelijan pitää pystyä kirjautumaan myös vertaisarvioijaksi|
|AB04|Arvioijat pystyvät seuraamaan prosessin etenemistä|
|AB05|Opiskelijalle tulee arvosanaehdotus omaan tietoonsa kun se on annettu|
|AB06|Ohjaavien opettajien status muuttuu kun opinnäytetyöstä palautetaan versio 1.0|
|AB07|Opinnäytetyötä ei voi aloittaa ennenkuin koulutusvastaava on hyväksynyt aiheen|
|AB08|Tieto täytyy olla hallittavissa ja muokattavissa koko ajan|
|AB09|Palvelu lähettää automaattisesti opinnäytetyöarvosanaehdotuksen opinnäytetyöryhmälle|
|AB010|Työ näkyy vertaisarvioijalle vasta versio 1.0 jälkeen|

## Palveluun liittyvät ei-toiminnalliset vaatimukset

|**ID**|**Vaatimus**|
|:----:|:----:|
|ABF01|Kaikki opinnäytetyön versiot säilyvät palvelussa|
|ABF02|Palvelusta on saatavilla myös mobiili- sekä tabletversio|
|ABF03|Palvelu tekee varmuuskopioita kymmenen minuutin välein työstä|
|ABF04|Palvelun täytyy päästä käsiksi JAMKin verkkoon myös ulkopuolelta|
|ABF05|Järjestelmän ilmoitukset toimivat ilman viivettä|



## Suorituskyky

|**ID**|**Vaatimus**|
|:----:|:----:|
|ABG01|Palvelun täytyy toimia myös hitaammalla netillä|
|ABG02|Ruuhkanhallinta kunnossa|

## Luotettavuus

|**ID**|**Vaatimus**|
|:----:|:----:|
|ABH01|Sertifikaatti kunnossa|
|ABH02|Ei mainoksia|

## Tietoturva

|**ID**|**Vaatimus**|
|:----:|:----:|
|ABK01|Käyttää salattua yhteyttä|
|ABK02|Serveritiloihin rajattu pääsy|
|ABK03|Salaukseen käytettävä vähintään SHA-2|

## Käytettävyys

|**ID**|**Vaatimus**|
|:----:|:----:|
|ABL01|Tekstin kokoa voi muuttaa selaimen asetuksilla|
|ABL02|Värimaailma on mietitty ottaen huomioon värisokeat|

## Palvelu MockUp-prototyyppi

Tähän tulee kuva.

[Linkki prototyyppiin](https://ninjamock.com/s/CGQKL)

## Testitapaukset

* [Testi #1](https://github.com/Lannil/ttos0100/wiki/Testi-%231)
* [Testi #2](https://github.com/Lannil/ttos0100/wiki/Testi-%232)
* [Testi #3](https://github.com/Lannil/ttos0100/wiki/Testi-%233)
* [Testi #4](https://github.com/Lannil/ttos0100/wiki/Testi-%234)
* [Testi #5](https://github.com/Lannil/ttos0100/wiki/Testi-%235)