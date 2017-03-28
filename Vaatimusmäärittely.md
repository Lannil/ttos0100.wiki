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

* Profiili 1
* Profiili 2
* Profiili 3
* Profiili 4
* Profiili 5
* Profiili 6

## Sidosryhmäkuva

![Sidosryhmäkuva](https://www.lucidchart.com/publicSegments/view/ca809f6b-86fb-4527-a5fa-4ba2251fd2f9/image.jpeg)

## Asiakaspolku

![Asiakaspolku](https://www.lucidchart.com/publicSegments/view/928481c0-2fda-4e96-be79-4344641b0903/image.jpeg)

## Tuotteen yleisiä vaatimuksia ja rajoituksia

|**ID**|**Kuvaus**|**Vastuussa**|
|AB01|Sisäänkirjautuminen vaatii tunnistautumisen JAMKin tunnuksilla|Anni Lajunen|
|AB02|Käytettävissä kolmella kielellä|Anni Lajunen|
|AB03|Opiskelijan pitää pystyä kirjautumaan myös vertaisarvioijaksi|Anni Lajunen|
|AB04|Arvioijat pystyvät seuraamaan prosessin etenemistä|Anni Lajunen|
|AB05|Opiskelijalle tulee arvosana omaan tietoonsa kun se on annettu|Anni Lajunen|
|AB06|Ohjaavien opettajien status muuttuu kun opinnäytetyöstä palautetaan versio 1.0|Anni Lajunen|
|AB07|Opinnäytetyötä ei voi aloittaa ennenkuin koulutusvastaava on hyväksynyt aiheen|Anni Lajunen|
|AB08|Kaikki versiot säilyvät palvelussa|Anni Lajunen|
|AB09|Palvelu lähettää automaattisesti opinnäytetyöarvosanaehdotuksen opinnäytetyöryhmälle|Anni Lajunen|
|AB10|Palvelu tekee varmuuskopioita kymmenen minuutin välein työstä|Anni Lajunen|




## Yleiset käyttötapaukset

Käyttötapaus	Linkki	Muuta
Käyttötapaus LOREM IPSUM1	Use Case 1	-
Käyttötapaus LOREM IPSUM2	Use Case 2	-
Käyttötapaus LOREM IPSUM3	Use Case 3	-
Käyttötapaus LOREM IPSUM3	Use Case 4	-
Käyttötapaus LOREM IPSUM3	Use Case 5	-


## Palveluun liittyvät toiminnalliset vaatimukset (Functional Requirements)

Sed ut perspiciatis unde omnis iste natus error sit voluptatem accusantium doloremque laudantium, totam rem aperiam, eaque ipsa quae ab illo inventore veritatis et quasi architecto beatae vitae dicta sunt explicabo. Nemo enim ipsam voluptatem quia voluptas sit aspernatur aut odit aut fugit, sed quia consequuntur magni dolores eos qui ratione voluptatem sequi nesciunt. Neque porro quisquam est, qui dolorem ipsum quia dolor sit amet, consectetur, adipisci velit, sed quia non numquam eius modi tempora incidunt ut labore et dolore magnam aliquam quaerat voluptatem. Ut enim ad minima veniam, quis nostrum exercitationem ullam corporis suscipit laboriosam, nisi ut aliquid ex ea commodi consequatur?

Id	Vaatimuksen kuvaus	kategoria	Vastuullinen
REQ001	Vaatimus?	Mikä osa-alue	Kuka vastaa
REQ002	Vaatimus?	Mikä osa-alue	Kuka vastaa
REQ003	Vaatimus?	Mikä osa-alue	Kuka vastaa
REQ004	Vaatimus?	Mikä osa-alue	Kuka vastaa
REQ005	Vaatimus?	Mikä osa-alue	Kuka vastaa


## Palveluun liittyvät ei-toiminnalliset vaatimukset (Non Functional Requirements)

Sed ut perspiciatis unde omnis iste natus error sit voluptatem accusantium doloremque laudantium, totam rem aperiam, eaque ipsa quae ab illo inventore veritatis et quasi architecto beatae vitae dicta sunt explicabo. Nemo enim ipsam voluptatem quia voluptas sit aspernatur aut odit aut fugit, sed quia consequuntur magni dolores eos qui ratione voluptatem sequi nesciunt. Neque porro quisquam est, qui dolorem ipsum quia dolor sit amet, consectetur, adipisci velit, sed quia non numquam eius modi tempora incidunt ut labore et dolore magnam aliquam quaerat voluptatem. Ut enim ad minima veniam, quis nostrum exercitationem ullam corporis suscipit laboriosam, nisi ut aliquid ex ea commodi consequatur?

## Suorituskyky? (Performance)

qui dolorem ipsum quia dolor sit amet, consectetur, adipisci velit, sed quia non numquam eius modi tempora incidunt ut labore et dolore magnam aliquam quaerat voluptatem. Ut enim ad minima veniam, quis nostrum exercitationem ullam corporis suscipit laboriosam, nisi ut aliquid ex ea commodi consequatur?

Id	Vaatimuksen kuvaus	kategoria	Vastuullinen
REQ00x	Vaatimus?	Suorituskyky	Kuka vastaa
REQ00x	Vaatimus?	Suorituskyky	Kuka vastaa
REQ00x	Vaatimus?	Suorituskyky	Kuka vastaa


## Luotettavuus?

qui dolorem ipsum quia dolor sit amet, consectetur, adipisci velit, sed quia non numquam eius modi tempora incidunt ut labore et dolore magnam aliquam quaerat voluptatem. Ut enim ad minima veniam, quis nostrum exercitationem ullam corporis suscipit laboriosam, nisi ut aliquid ex ea commodi consequatur?

Id	Vaatimuksen kuvaus	kategoria	Vastuullinen
REQ00x	Vaatimus?	Luotettavuus	Kuka vastaa
REQ00x	Vaatimus?	Luotettavuus	Kuka vastaa
REQ00x	Vaatimus?	Luotettavuus	Kuka vastaa


## Tietoturva?

qui dolorem ipsum quia dolor sit amet, consectetur, adipisci velit, sed quia non numquam eius modi tempora incidunt ut labore et dolore magnam aliquam quaerat voluptatem. Ut enim ad minima veniam, quis nostrum exercitationem ullam corporis suscipit laboriosam, nisi ut aliquid ex ea commodi consequatur?

Id	Vaatimuksen kuvaus	kategoria	Vastuullinen
REQ00x	Vaatimus?	Tietoturva	Kuka vastaa
REQ00x	Vaatimus?	Tietoturva	Kuka vastaa
REQ00x	Vaatimus?	Tietoturva	Kuka vastaa
REQ00x	Vaatimus?	Tietoturva	Kuka vastaa
REQ00x	Vaatimus?	Tietoturva	Kuka vastaa
REQ00x	Vaatimus?	Tietoturva	Kuka vastaa


## Käytettävyys

qui dolorem ipsum quia dolor sit amet, consectetur, adipisci velit, sed quia non numquam eius modi tempora incidunt ut labore et dolore magnam aliquam quaerat voluptatem. Ut enim ad minima veniam, quis nostrum exercitationem ullam corporis suscipit laboriosam, nisi ut aliquid ex ea commodi consequatur?

Id	Vaatimuksen kuvaus	kategoria	Vastuullinen
REQ00x	Vaatimus?	Käytettävyys	Kuka vastaa
REQ00x	Vaatimus?	Käytettävyys	Kuka vastaa
REQ00x	Vaatimus?	Käytettävyys	Kuka vastaa
REQ00x	Vaatimus?	Käytettävyys	Kuka vastaa
REQ00x	Vaatimus?	Käytettävyys	Kuka vastaa

## Palvelu MockUp-prototyyppi

qui dolorem ipsum quia dolor sit amet, consectetur, adipisci velit, sed quia non numquam eius modi tempora incidunt ut labore et dolore magnam aliquam quaerat voluptatem. Ut enim ad minima veniam, quis nostrum exercitationem ullam corporis suscipit laboriosam, nisi ut aliquid ex ea commodi consequatur?