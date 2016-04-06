# Ominaisuus Ruokinta-auotomaatti :hamburger: 

  * Älylaitteen sovelluksella voidaan ruokkia Miisu tai Murre etänä.
  * Vaatimukset: Muonamaatti ei saa jumittua (stright yhteys tukee, jos näin käy), Yhteys muodostetaan uudelleen jos se katkeaa keskenkaiken.
  * Testauksessa huomioitavaa: Automaattia koekäytetään 20 eri taloudessa.



### Testitapaus
[Testitapaus(Ruokinta-automaatin etäohjaus)](Testi2)



* Ominaisuuden vastuuhenkilö: k3rm1t
* Status (_**Ehdotus**_/Hyväksytty/Hylätty)

### Kuvaus

### Ruokinta-automaatti :recycle: 

  * Ruokinta-automaatio mahdollistaa ruokinnan etänä
  * Vaatimukset: Vahvistus sähköpostin pitää saapua 15 min sisällä (uudelleen lähetys ajstin), Tiedot eivät saa kadota bittiavaruuteen (varmuuskopiointi), rekisteröityminen mahdollistettava 100 yhtäaikaiselle käyttäjälle.
  * Testauksessa huomioitavaa: 


### Käyttötapaukset (Use Cases)

Täitä käyttötapauksia voidaan tarvittaessa käyttää hyväksyntätesteinä tai pohjana niille.

* [Use Case ](Ruokinta automaatin käyttö 1)



### Alustavat käyttäjätarinat (User Storys)

* Asiakkaana haluan ruokkia lemmikkini etänä
* Asiakkaana haluan käyttää palvelua windows-laitteilla.
* Asiakkaana haluan käyttää palvelua Linux-laitteilla.

### Käyttöliittymänäkymä/mock


[FluidUI linkki](https://www.fluidui.com/editor/live/preview/p_oldudIr1b5oiQlZPVA0TmnGS0iveHg25.1458126350270)

![](https://github.com/k3rm1t/tts0s100/blob/master/petcapsuleSami.PNG)

### Ominaisuuteen liittyvät toiminnalliset vaatimukset

* Käyttäjä pystyy ruokkimaan lemmikin älypuhelimella
* Käyttäjä voi asettaa rajoituksia ruokinnalle
* Täytyy toimia windows-laitteilla
* Täytyy toimia UNIX- laitteilla



### Ominaisuuteen liittävät ei-toiminnalliset vaatimukset

* ruokinnan epäonnistuessa omistajan täytyy saada siitä tieto
* Ruokinnan onnistuessa vahvistus viesti omistajalle
* Kapasiteettia täytyy olla tarpeeksi 1000 yhtäaikaiselle käyttäjälle

 

### Ominaisuuteen liittyvät rajaukset

* Ruokinnan toimittava ulkomailta

### Testitapaukset
[Testitapaus 1()](Testi2)



### Testauksessa huomioitavaa:

* Käyttäjäpalaute on otettava huomioon mahdollisimman aikaisessa vaiheessa
* 


### Status/Aikataulu/Roadmap

| Status | |
|:----:|:----:|
| Hyväksytty/ Hylätty | - |








| Vaatimus ID | Kuvaus | Tyyppi | Osa-alue | Vastuullinen | Prioriteetti | 
|:-----:|:-----:|:-----:|:-----:|:-----:|:-----:|
|YVA0001| Palvelun täytyy toimia Android versiosssa 4.x alkaen | Tekninen | Kuka jaksaa? | P1 |
|YVA0002| Palvelun täytyy toimia Windows Phonessa | totetutus |  "ASAP"-tuotantotiimi | P2 |
|YVA0003| Palvelun täytyy toimia Windows 95:ssa | totetuts |  "ASAP"-tuotantotiimi | P5 |
|YVA0004| Palvelussa täytyy voida vaihtaa unohtunut salasana| 
|YVA0005| Kirjautumislinkin täytyyy löytyä halposti etusivulta|PeteKidHub|PeteKidHub|
|YVA0006| Kirjautumisen täytyy olla mahdollista Edgellä, Firefoxilla, Chromella, Safarillaelaimella|
|YVA0007| Palvelun täytyy toimia IPhonessa| toteutus|samijussinmaki|PeteKidHub|
