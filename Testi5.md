### Testitapaus ID  : TCIDkuvakaappaus

  * Testitapauksen suunnittelija:k3rm1t
  * Testitapauksen hyväksyjä: Tarhytti, NarsuMan
  * Luontipvm : 23.03.2016

### Testin kuvaus

Testataan toimiiko kuvan ottaminen viedopuhelun aikana

### Testin tavoite

Varmistetaan että lupaamamme kuvakaappaus ominaisuus toimii oikealla tavalla 
### Linkit

  * Vaatimus: [REQIDkuvakaapaus](https://github.com/k3rm1t/tts0s100/wiki/kuvagalleria)
  * Käyttötapaus: [UC12345]()
  * Ominaisuus: [XXXXX](https://github.com/k3rm1t/tts0s100/wiki/Mokki%201)

### Alkutilanne (Pre-state): 

Kuvitteellinen asiakas on muodostanut videoyhteyden laiteellaa ja haluaa ottaa kuvankaappauksen.

### Testiaskeleet (Test Steps)

1. Soitetaan Miisulle video puhelu
2. Varmistetaan että puhelun aikana voidaan ottaa kuvankaappaus
3. Varmistetaan että kuva/kuvat voidaan tallentaa 

### Huomioitava testin aikana

esim
 * *Huomioi:* esim. Videopuhelun toimittava
 * *Huomioi:* esim. Lokalisaatio ja kellon aika ovat samat kuin käyttäjän aiemin valitsemat.
 * *Huomioi:* esim. Tervetuloviesti ilmestyy välittömästi (alle 1s)

### Testin lopputilanne (End-State)

esim.
 - Kuvakaappaus onnistuu ja haluttu/halutut kuvat saadaan tallennettua

### Testin "tuomio"/tulos (Pass/Fail Criteria):

PASS Kuvan ottaminen onnistuu ja kuva saadaan tallenettua
FAIL Kuvan ottaminen epäonnistuu tai kuvaa/kuvia ei saada tallennettua