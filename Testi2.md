### Testitapaus ID  : TCID Ruokinta-automaatin toiminta

  * Testitapauksen suunnittelija: samijussinmaki
  * Testitapauksen hyväksyjä: Tarhytti, NarsuMan
  * Luontipvm : 23.03.2016


### Testin kuvaus

Testataan ruokinta-automaatin toiminnan tarkastus.

### Testin tavoite

Varmistetaan että lupaamamme ruokinta-automaatti toimii (kesto 5 min)

### Linkit

  * Vaatimus: [REQID10202](https://github.com/k3rm1t/tts0s100/wiki/Ruokinta-automaatin-k%C3%A4ytt%C3%B6-1) Asiakkaan kirjautumispyyntö palveluun saa kestää normaalisti korkeintaan (5) sekuntia   
  * Käyttötapaus: [UC Ruokinta-automaatin toiminta](https://github.com/k3rm1t/tts0s100/wiki/Ruokinta-automaatin-k%C3%A4ytt%C3%B6-1)
  * Ominaisuus: [XXXXX]()

### Alkutilanne (Pre-state): 

Kuvitteellinen asiakas on jättänyt lemmikkinsä kotiin ja lähtenyt Turkuun. Hänelle tulee ikävä Miisua ja päättää ruokkia lemmikkinsä.

### Testiaskeleet (Test Steps)

1. Avataan sovellus
2. Kirjaudutaan sisään
3. Valitaan ruokinta
4. Varmistetaan että ruokinta menee perille 
5. Suljetaan yhteys


### Huomioitava testin aikana


 * *Huomioi:* esim. Kirjautumisen aikana näyttö ei välky
 * *Huomioi:* esim. Ruoka-automaatti on tyhjä
 * *Huomioi:* esim. Ruoka-automaatti on on jumissa, tee uusi yritys
 * *Huomioi:* esim. Lokalisaatio ja kellon aika ovat samat kuin käyttäjän aiemin valitsemat.
 * *Huomioi:* esim. Tervetuloviesti ilmestyy välittömästi (alle 1s)

### Testin lopputilanne (End-State)


 - Jokainen ruokinta onnistui
 - Ruokinta-automaatti jumittui
 - Yhteys katkeisi

### Testin "tuomio"/tulos (Pass/Fail Criteria):

PASS Kirjaantumiseen kului aikaa =< 3 sekuntia
FAIL Kirjaantumiseen kului aikaa  > 3 sekuntia

PASS ruuan annosteluun kului aikaa =< 180 sekuntia
FAIL ruuan annosteluun kului aikaa  > 180 sekuntia