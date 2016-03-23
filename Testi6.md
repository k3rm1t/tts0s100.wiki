### Testitapaus ID  : Rekisteröityminen

  * Testitapauksen suunnittelija: peteKidHUB
  * Testitapauksen hyväksyjä: Tarhytti, NarsuMan
  * Luontipvm : 26.06.2015


### Testin kuvaus

Testataan palveluun kirjautumisen toimivuutta.

### Testin tavoite

Testataan pystytäänkö PetCapsule palveluun kirjautumaan niin kuin on haluttu.

### Linkit

  * Ominaisuus [Rekisteröityminen](https://github.com/k3rm1t/tts0s100/wiki/Rekister%C3%B6ityminen) 

### Alkutilanne (Pre-state): 

Testi henkilö haluaa luoda itselleen PetCapsule tunnukset PetCapsulen kotisivujen kautta.

### Testiaskeleet (Test Steps)

1. Painetaan nappia "luo uusi tunnus"
2. Syötetään tarvittavat tiedot (nimi, sähköposti, Petcapsule-ID)
3. Varmistetaan tunnus sähköpostilla (oikealla ja vilpillisellä)
4. Testataan tilin toimivuus "kirjaudu sisään" painikkeella

### Huomioitava testin aikana

* Testihenkilön on suoriuduttava rekisteröitymisestä itsenäisesti
* Kokeillaan testiä eri ikäisillä, sukupuolilla sekä ulkomaalaisilla.
* Varmistus viestin pitää tulla 10 minuutissa (muuten uudelleen lähetys ajastin)

### Testin lopputilanne (End-State)

Testihenkilöllä on nyt kaikilla herkuilla varustettu petCpasule-tili.

### Testin "tuomio"/tulos (Pass/Fail Criteria):

PASS rekisteröityminen onnistuu

FAIL Rekisteröityminen epäonnistuu (tekninen tai inhimilleinen virhe), varmistus viestiä ei saavu