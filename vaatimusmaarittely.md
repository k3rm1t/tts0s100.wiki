[Etusivulle](Home)
# Dokumentista



PetCapsule on hieno idea lemmikkien hoitoon helpottavasta asiasta. Se mahdollistaa eläimen hoitamisen osittain etänä sekä mahdollisuuden nähdä eläin vaikka olet matkoilla. Tämän dokumentin tarkoituksena on kerätä C1-ryhmän ajatuksia ja idepoita tämän jo valmiiksi pitkällevietyyn yritysideaan liittyen, ja jatko jalostaa sitä parhaan kykymme mukaan. Olemme taustaltamme Kyberturvallisuus opiskelijoita, joten pyrimme tuomaan kehitysprosessiin oman mausteemme persoonamme ja sielumme muodossa. Toivomme, että kurssin lopussa ryhmällämme on käsissään laaja kokonaisuus ideoita, jotka voimme hyvillä mielin lynkata Narsulle .__________________________________________________________________________.  


## PetCapsule-palvelun/ohjelmiston vaatimusmäärittely

Dokumentin versionumero 12.C

### Materiaalin luokittelu

Julkinen - Dokumentin sisältöä saa käyttää lupaa vastaan.

### Oikeudet

Tämän dokumentin oikeuksia hallitsee seuraavat henkilöt:

k3rm1t the :frog: 

peteKidHUB :dolphin:  

samijussinmaki :poodle:

## Johdatus

  * Mikä on tämän dokumentin tehtävä?
     * Tässä dokumentissa käsitellään PetcapsuleOy:n tulevaisuutta 
  * Mihin se liittyy? 
     * Avainsanoja: Pet, Capsule, Vaatimusmäärittely, Palvelumuotoilu, Kermit
  * Tärkeätä tietää
     * Ensimmäinen palautus 6.4.2016 | Deathline 13.4.2016 !!!
  * Oleellista lukijalle ?
     * Käyttö kielletty muilta Kyberiläisiltä!!! Sekä kailta muilta ilman lupaa...

### Lyhyt tuote/palvelukuvaus/asiakastarina

[Asiakas Tarinat 1/3](petrin tarinat)

[Asiakas Tarinat 2/3](teemun tarinat)

[Asiakas Tarinat 3/3](samin tarinat)

### Tilaaja

  * NarsuMan ja kumppanit
  
### Toimittaja

  * PST Corp.
  

## Palvelun/ohjelmiston tunnistetut sidosryhmät ja asiakkaat (Stakeholders and customers)
### Kuvan henkilöt on koordinoitu oheiseen asiakasprofilli-välilehdelle! 
[Linkki asiakasprofiileihin](https://github.com/k3rm1t/tts0s100/wiki/asiakasprofiilit)

![](https://www.lucidchart.com/publicSegments/view/f6e732ef-6684-4f89-a6a0-fc9535e34473/image.png)

 
[Sidosryhmäkartta](Stakeholdermap)

[Tapaus: Tuote ostetaan marketista](tapaus_market)

[Tapaus: Videopuhelu](tapaus_vipuh)

[Tapaus: Lisälaitteen etähallinta](lisalaite_eta)




## Tärkeimmät asiakaspolut (Customer Journey Maps) valituiden asiakasprofiilien näkökulmasta

  * Tähän ne tärkeimmät?

### Asiakaspolku käytöönotto [asiakasprofiili_1] näkökulmasta




### Asiakaspolku tuotteen takuukorjaus [asiakasprofiili_2] näkökulmasta



### Asiakaspolku tuotten uudelleenasennus [asiakasprofiili_3] näkökulmasta



## Ominaisuudet :game_die: 

[Rekisteröityminen](Rekisteröityminen)

[Ruokinta-automaatin etäohjaus](ruokintamaatti)

[Videopuhelu](videopuhominaisuus)

[Pilvipalvelu](pilvessä)

[Screen Shot](kuvagalleria)

[Puhelinluoettelo](puhluettelo)

## (S)Mokkeja

[Videopuhelu Mokki](Mokki 1)

[Kirjautuminen](moc2)

## Käyttötapaukset

### Käyttötapaus 1

   * [Ruokinta tapaus](Ruokinta automaatin käyttö 1)
   * [Pilveen kirjautuminen](Kirjautuminen pilveen)
   * [Pilveen tallentaminen](Pilveen tallentaminen)
   * [Sekvenssikaavio](Sekvenssikaavio)

### Käyttötapaus 2

   * [Osto Marketista](Käyttööotto1)
   * [Tuotteen Kasaus](Käyttööotto2)
   * [Appin Lataus](Käyttööotto3)
   * [Segvenssikaavio](Segvenssikaavio)

### Käyttötapaus 3

   * [Videopuhelu](videopuhelu)
   * [Puhelun muodostaminen](Puhelun muodostaminen)
   * [Puhelun ylläpitäminen](Puhelun ylläpitäminen)
## Käyttötapaukset

## Riskit  (Risks)
* Tuotanto ryhmän jäsenet sairastuvat
* Särjemme GitHubin
* Luemme ohjeet liian nopeasti
 

## Yleiset vaatimukset (Functional Requirements) Tänne ne kaikki vaatimukset, kiitos!

  * Tässä osiossa voidaan nostaa esiin huomioitavia tärkeitä vaatimuksia, jotka on hyvä pitää mielessä!

| Vaatimus ID | Kuvaus | Tyyppi | Osa-alue | Vastuullinen | Prioriteetti | 
|:-----:|:-----:|:-----:|:-----:|:-----:|:-----:|
|YVA0001| Palvelun täytyy toimia Android versiosssa 4.x alkaen | Tekninen | "ASAP"-tuotantotiimi | P1 |
|YVA0002| Palvelun täytyy toimia Windows Phonessa | totetutus |  "ASAP"-tuotantotiimi | P2 |
|YVA0003| Palvelun täytyy toimia Windows 95:ssa, koska johtajalla on moinen koneessaan! | totetuts |  "ASAP"-tuotantotiimi | P5 |

## Tunnistetut toiminnnalliset vaatimukset (Functional Requirements)

| Vaatimus ID | Kuvaus | Tyyppi | Osa-alue | Vastuullinen | Prioriteetti | 
|:-----:|:-----:|:-----:|:-----:|:-----:|:-----:|
|VAT0001| Videoyhteys pitää pystyä muodostamaan pöytätietokoneella | Toiminnnallinen | "ASAP"-tuotantotiimi | peteKidHUB |
|VAT0002| Videoyhteys pitää pystyä muodostamaan läppärillä | Toiminnnallinen |  "ASAP"-tuotantotiimi | peteKidHUB |
|VAT0003| Videoyhteys pitää pystyä muodostamaan älyluurilla | Toiminnnallinen |  "ASAP"-tuotantotiimi | peteKidHUB |
|VAT0003| Video puhelu voidaan muodostaa Tablettia käyttäen | Toiminnnallinen |  "ASAP"-tuotantotiimi | peteKidHUB |
|VAT0003| Asiakas pystyy ottamaan valo/still-kuvia | Toiminnnallinen |  "ASAP"-tuotantotiimi | peteKidHUB |
|VAT0003| Asiakas pystyy valitsemaan kuvakulman | Toiminnnallinen |  "ASAP"-tuotantotiimi | peteKidHUB |
|VAT0003| Asiakas pystyy jakamaan kuviaan Facebookiin | Toiminnnallinen |  "ASAP"-tuotantotiimi | peteKidHUB |
|VAT0003| Kopsaa tästä ja laita lisää! | Toiminnnallinen |  "ASAP"-tuotantotiimi | Kuka? |

 

  * Miten taulukoita luetaan: P1 = Erittäin tärkeä, P3 = Oleellinen, P5 = Triviaali


## Tunnistetut laadulliset /ei-toiminnalliset vaatimukset (Non-Functional Requirements)

  * [Esimerkkejä tietoturvavaatimuksista](https://confluence.csc.fi/display/oppija/10.+Tietoturvavaatimukset)

| Vaatimus ID | Kuvaus | Tyyppi | Osa-alue | Vastuullinen | Prioriteetti | 
|:-----:|:-----:|:-----:|:-----:|:-----:|:-----:|
|VAL0201| Kuvan laatu pitää pysyä vakiona | laatu | "ASAP"-tuotantotiimi | peteKidHUB |
|VAL0202| yhteys pitää olla tietoturvallinen/luottamuksellinen | Tietoturva |  "ASAP"-tuotantotiimi | peteKidHUB |
|VAL0203|Yhteys ei saa katketa keskenkaiken | Luotettavuus |  "ASAP"-tuotantotiimi | peteKidHUB |
|VAL0203|Yhteys muodostetaan uudelleen, jos se katkeaa | Luotettavuus |  "ASAP"-tuotantotiimi | peteKidHUB |
|VAL0203|Yhteys alkaa heikolla resoluutiolla ja paranee 20 sekunnissa | laatu |  "ASAP"-tuotantotiimi | peteKidHUB |
|VAL0203|Tästä lisää | Tietoturva |  "ASAP"-tuotantotiimi | Kuka? |
|VAL0203| Tähän kans | Tietoturva |  "ASAP"-tuotantotiimi | Kuka? |

* 
* 

  * Miten taulukoita luetaan: P1 = Erittäin tärkeä, P3 = Oleellinen, P5 = Triviaali


# Käyttöliittymä prototyyppit tännekin kans mokkeja jos haluutte!


### Prototyypin esittely

   * Linkit prototyyppi ympäristöön
   * Tarvittavat tiedot prototyypin tarkasteluun



## Riskiperustainen esi-testaussuunnitelma

[Testi1](Testi1)
[Testi2](Testi2)
[Testi3](Testi3)
[Testi4](Testi4)
[Testi5](Testi5)
[Testi6](Testi6)

### Tunnistetut riskit ja testikohtee

  * Riski -> Testaustarve
  * Vaatimus -> Testaustarve