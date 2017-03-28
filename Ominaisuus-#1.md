# Ominaisuus 1

## Kuvaus
Ominaisuuden tarkoituksena on estää palvelun käyttäjätunnusten varastaminen kalastelemalla. Jos saman käyttäjätunnuksen ja salasanan yhdistelmän syöttää liian monta kertaa väärin, tunnus menee lukkoon tietyksi aikaa.

## Toiminta
* Käyttäjä yrittää syöttää väärän käyttäjätunnus-salasana yhdistelmän kymmenen kertaa peräkkäin väärin
* Tunnus menee lukkoon 30 minuutin ajaksi
* Tämän jälkeen voi yrittää taas uudestaan

Palvelussa on salasana unohtunut -kohta, jolla salasanan voi palauttaa tiliin yhdistettyyn sähköpostiosoitteeseen.
Mikäli tunnus menee lukkoon, näytölle tulee ilmoitus "Kokeilit liian monta kertaa väärää käyttäjätunnusta tai salasanaa! Yritä uudelleen puolen tunnin päästä." Ja sama englanniksi ja ruotsiksi. Lisäksi näytölle ilmestyy kello, joka laskee aikaa, kuinka pitkää tunnus on lukossa. Tänä aikana salasanaa ei voi myöskään palauttaa sähköpostiin, vaan vasta kun kello on hävinnyt ruudulta.