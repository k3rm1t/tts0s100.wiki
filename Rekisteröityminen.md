# Ominaisuus Rekisteröityminen

* Ominaisuuden vastuuhenkilö: k3rm1t
* Status (_**Ehdotus**_/Hyväksytty/Hylätty)

### Kuvaus

Sed non nisi id ligula interdum mattis. Fusce vel ullamcorper nunc. Nulla pharetra dui ut enim semper semper. Aenean ut leo tortor. Fusce felis nibh, malesuada vitae nibh at, rhoncus feugiat leo. Nam vehicula vitae ligula vitae condimentum. Ut maximus metus nec lorem ultrices elementum.


### Käyttötapaukset (Use Cases)

Täitä käyttötapauksia voidaan tarvittaessa käyttää hyväksyntätesteinä tai pohjana niille.

* [Use Case 1](https://github.com/JAMK-IT/TT0S0100-software-desing-and-testing/blob/master/pohja-kayttotapauskuvaus.md)
* [Use Case 2](https://github.com/JAMK-IT/TT0S0100-software-desing-and-testing/blob/master/pohja-kayttotapauskuvaus.md)


### Alustavat käyttäjätarinat (User Storys)






* Asiakkaana haluan ottaa yhteyttä palveluun koska haluan.
* Asiakkaana haluan käyttää palvelua windows-laitteilla.
* Asiakkaana haluan käyttää palvelua Linux-laitteilla.

### Käyttöliittymänäkymä/mock


![rekisteröityminen](https://raw.githubusercontent.com/k3rm1t/tts0s100/master/Capture.PNG)

### Ominaisuuteen liittyvät toiminnalliset vaatimukset

* Käyttäjä näkee jatkuvasti ruudulla "Lorem Ipsum"-viestin
* Tervehdysviesti on pääkäyttäjän muokattavissa

### Ominaisuuteen liittävät ei-toiminnalliset vaatimukset

* Uuden tervehdysviestin generointi saa kestää < 0.5 s
* 

### Ominaisuuteen liittyvät rajaukset

* Tervehdysviestin muodon on noudatettava standardia ZZZ123.1


### Testauksessa huomioitavaa:

* Käyttäjäpalaute on otettava huomioon mahdollisimman aikaisessa vaiheessa
* 


### Status/Aikataulu/Roadmap

| Status | |
|:----:|:----:|
| Hyväksytty/ Hylätty | - |






### Rekisteröityminen :recycle: 

  * Appin latauksen yhteydessä käyttäjä luo itselleen PetCapsule-tilin (personalisoi käyttökoemuksen)
  * Vaatimukset: Vahvistus sähköpostin pitää saapua 15 min sisällä (uudelleen lähetys ajstin), Tiedot eivät saa kadota bittiavaruuteen (varmuuskopiointi), rekisteröityminen mahdollistettava 100 yhtäaikaiselle käyttäjälle.
  * Testauksessa huomioitavaa: Pommitetaan kirjautumis palvelinta, paineistetaan vahvistus-sähköpostipalvelinta.

| Vaatimus ID | Kuvaus | Tyyppi | Osa-alue | Vastuullinen | Prioriteetti | 
|:-----:|:-----:|:-----:|:-----:|:-----:|:-----:|
|YVA0001| Palvelun täytyy toimia Android versiosssa 4.x alkaen | Tekninen | Kuka jaksaa? | P1 |
|YVA0002| Palvelun täytyy toimia Windows Phonessa | totetutus |  "ASAP"-tuotantotiimi | P2 |
|YVA0003| Palvelun täytyy toimia Windows 95:ssa | totetuts |  "ASAP"-tuotantotiimi | P5 |
|YVA0004| Palvelussa täytyy voida vaihtaa unohtunut salasana| 
|YVA0005| Kirjautumislinkin täytyyy löytyä halposti etusivulta|PeteKidHub|PeteKidHub|
|YVA0006| Kirjautumisen täytyy olla mahdollista Edgellä, Firefoxilla, Chromella, Safarillaelaimella|
|YVA0007| Palvelun täytyy toimia IPhonessa| toteutus|samijussinmaki|PeteKidHub|
