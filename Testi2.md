### Testitapaus ID  : TCID4123

  * Testitapauksen suunnittelija: samijussinmaki
  * Testitapauksen hyväksyjä: Tarhytti, NarsuMan
  * Luontipvm : 23.03.2016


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

1. Soitetaan Miisulle
2. Varmistetaan että yhteys muodostuu 30 sekunnin kuluessa
3. Varmistetaan että yhteys pysyy 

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