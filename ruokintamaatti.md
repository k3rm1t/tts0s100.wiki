### Ruokintamaatin etäohjaus :hamburger: 

  * Älylaitteen sovelluksella voidaan ruokkia Miisu tai Murre etänä.
  * Vaatimukset: Muonamaatti ei saa jumittua (stright yhteys tukee, jos näin käy), Yhteys muodostetaan uudelleen jos se katkeaa keskenkaiken.
  * Testauksessa huomioitavaa: Automaattia koekäytetään 20 eri taloudessa.

[FluidUI linkki](https://www.fluidui.com/editor/live/preview/p_oldudIr1b5oiQlZPVA0TmnGS0iveHg25.1458126350270)

![](https://github.com/k3rm1t/tts0s100/blob/master/petcapsuleSami.PNG)

### Testitapaus
[Testitapaus(Ruokinta-automaatin etäohjaus)](Testi2)

# Ominaisuus Rekisteröityminen

* Ominaisuuden vastuuhenkilö: k3rm1t
* Status (_**Ehdotus**_/Hyväksytty/Hylätty)

### Kuvaus

### Rekisteröityminen :recycle: 

  * Appin latauksen yhteydessä käyttäjä luo itselleen PetCapsule-tilin (personalisoi käyttökokemuksen)
  * Vaatimukset: Vahvistus sähköpostin pitää saapua 15 min sisällä (uudelleen lähetys ajstin), Tiedot eivät saa kadota bittiavaruuteen (varmuuskopiointi), rekisteröityminen mahdollistettava 100 yhtäaikaiselle käyttäjälle.
  * Testauksessa huomioitavaa: Pommitetaan kirjautumis palvelinta, paineistetaan vahvistus-sähköpostipalvelinta.


### Käyttötapaukset (Use Cases)

Täitä käyttötapauksia voidaan tarvittaessa käyttää hyväksyntätesteinä tai pohjana niille.

* [Use Case 1](Kirjautuminen pilveen)



### Alustavat käyttäjätarinat (User Storys)

* Asiakkaana haluan ottaa yhteyttä palveluun koska haluan.
* Asiakkaana haluan käyttää palvelua windows-laitteilla.
* Asiakkaana haluan käyttää palvelua Linux-laitteilla.

### Käyttöliittymänäkymä/mock


![rekisteröityminen](https://raw.githubusercontent.com/k3rm1t/tts0s100/master/Capture.PNG)

### Ominaisuuteen liittyvät toiminnalliset vaatimukset

* Käyttäjä pystyy rekisteröitymään facebook/gmail-tunnuksilla
* Käyttäjä voi vaihtaa salasanan
* Salasanan vaihtuessa ei tarvitse kirjautua uudelleen
* Käyttäjä voi kirjautua monella laitteella yhtäaikaa
* Käyttäjä voi kirjautua eri käyttöjärjestelmillä
* Käyttäjä voi määrittää tervehdysviestin   
* Käyttäjä voi vaihtaa tunnustaan


### Ominaisuuteen liittävät ei-toiminnalliset vaatimukset

* Kirjautuminen ei saa kestää 10 sekuntia pidempään
* Rekisteröityminen ei saa kestää 5 minuuttia pidempään
* Kapasiteettia täytyy olla tarpeeksi 1000 yhtäaikaiselle käyttäjälle
* Kapasiteettia täytyy olla tarpeeksi 100 yhtäaikaiselle kirjautujalle
* Rekisteröinnin onnistuessa lähetetään vahvistus viesti
* 

### Ominaisuuteen liittyvät rajaukset

* Tervehdysviestin muodon on noudatettava standardia ZZZ123.1

### Testitapaukset
[Testitapaus 1(Käyttöönotto)](Testi4)

[Testitapaus 2(Rekisteröityminen)](Testi6)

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
