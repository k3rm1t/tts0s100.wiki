### Testitapaus ID  : Ostomarketista

  * Testitapauksen suunnittelija: peteKidHUB
  * Testitapauksen hyväksyjä: Tarhytti, NarsuMan
  * Luontipvm : 26.06.2015


### Testin kuvaus

Testataan löytääkö asiakas PetCapsule osaston MustinMegaMarketista.

### Testin tavoite

Haluamme tuoteperheellemme Marketin parhaan paikan, niin että asiakas löytää tuotteen ja ne ovat hyvin esillä.

### Linkit

  * Käyttötapaus [Osto marketista](https://github.com/k3rm1t/tts0s100/wiki/K%C3%A4ytt%C3%B6%C3%B6otto2)

### Alkutilanne (Pre-state): 

Randomilla valitut vapaaehtoiset laitetaan markettiin ostamaan lemmieläin tuotteita - heille ei ole kerrottu PetCapsulesta ja katsotaan tarttuuko niitä asiakkaiden mukaan - budjetti 500 €

### Testiaskeleet (Test Steps)

1. Koehenkilöt päästetään kauppaan (20 kpl, kuitenkin marketissa vain 5 kpl kerrallaan)
2. Heitä seurataan gyro-koptereilla ja GPS:llä
3. Asikas poimii kärryynsä parhaaksi katsomiaan tuotteita
4. Lopuksi tarkastetaan mitä kärrystä löytyy

### Huomioitava testin aikana

* Asiakkaita ei saa ohjata, vaan heidän on toimittava itsenäisesti
* PetCapsule-tuotteista saa pisteitä: 
alle 20 € tuote = 10 p | 20-50 € tuote = 20 p | 50-100€ tuote 50 p | yli 100 € = 75 p | muu tuote 0 p | Pahin kilpailija -10 p

### Testin lopputilanne (End-State)

Asiakkaiden kärryssä on 500 € edestä elukkatilpehööriä ja toivottavasti kalliita PetCapsuleita. Lisäksi kysellään vapaaehtoisten mielipiteitä ja perudsteluja ostopäätöksille.

### Testin "tuomio"/tulos (Pass/Fail Criteria):

PASS Jos piste keskiarvo on yli 150 p

FAIL Jso piste keskiarvo jää alle 150 p