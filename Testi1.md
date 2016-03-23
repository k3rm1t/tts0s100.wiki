### Testitapaus ID  : TCID1234

  * Testitapauksen suunnittelija: peteKidHUB
  * Testitapauksen hyväksyjä: Tarhytti, NarsuMan
  * Luontipvm : 26.06.2015


### Testin kuvaus

Testataan toimiiko videoyhteys lemmikkiin moitteettomasti.

### Testin tavoite

Varmistetaan että lupaamamme katkeamaton/laadukas videoyhteys säilyy läpi videopuhelun (kesto 5 min)

### Linkit

  * Vaatimus: [REQID10202]() Asiakkaan kirjautumispyyntö palveluun saa kestää normaalisti korkeintaan (3) sekuntia   
  * Käyttötapaus: [UC12345]()
  * Ominaisuus: [XXXXX]()

### Alkutilanne (Pre-state): 

Kuvitteellinen asiakas on jättänyt lemmikkinsä kotiin ja lähtenyt Turkuun. Hänelle tulee ikävä Miisua ja päättää sourittaa videopuhelun HP:n läppärillään.

### Testiaskeleet (Test Steps)

esim
Toista seuraavat testiaskeleet palvelun kuormitusasteilla 30%, 50% ja 80%
 1. Aseta palvelun kuormitus
 2. Mittaa kirjaantumiseen kuluva aika
 3. Kirjaudu ulos palvelusta

### Huomioitava testin aikana

esim
 * *Huomioi:* esim. Kirjautumisen aikana näyttö ei välky
 * *Huomioi:* esim. Lokalisaatio ja kellon aika ovat samat kuin käyttäjän aiemin valitsemat.
 * *Huomioi:* esim. Tervetuloviesti ilmestyy välittömästi (alle 1s)

### Testin lopputilanne (End-State)

esim.
 - Jokainen kirjaantuminen onnistui

### Testin "tuomio"/tulos (Pass/Fail Criteria):

PASS Kirjaantumiseen kului aikaa =< 3 sekuntia
FAIL Kirjaantumiseen kului aikaa  > 3 sekuntia