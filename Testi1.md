### Testitapaus ID  : Videopuhelun muodostaminen

  * Testitapauksen suunnittelija: peteKidHUB
  * Testitapauksen hyväksyjä: Tarhytti, NarsuMan
  * Luontipvm : 23.03.2016

### Tässä testitapauksessa tutkaillaan seuraavia vaatimuksia:
* Videoyhteys pitää pystyä muodostamaan pöytätietokoneella
* Asiakas pystyy ottamaan valo/still-kuvia
* Asiakas pystyy valitsemaan kuvakulman
* Asiakas pystyy ottamaan valo/still-kuvia
* Asiakas pystyy valitsemaan kuvakulman
* Yhteys alkaa heikolla resoluutiolla ja paranee 20 sekunnissa

### Testin kuvaus

Testataan toimiiko videoyhteys lemmikkiin moitteettomasti.

### Testin tavoite

Varmistetaan että lupaamamme katkeamaton/laadukas videoyhteys säilyy läpi videopuhelun (kesto 5 min)

### Linkit

  * Videopuhelun muodostaminen [Tästä videpuheluun!](https://github.com/k3rm1t/tts0s100/wiki/videopuhominaisuus)
  * [Aiheeseen liittyvä mokki](https://github.com/k3rm1t/tts0s100/wiki/Mokki-1)

### Alkutilanne (Pre-state): 

Kuvitteellinen asiakas on jättänyt lemmikkinsä kotiin ja lähtenyt Turkuun. Hänelle tulee ikävä Miisua ja päättää sourittaa videopuhelun HP:n läppärillään.

### Testiaskeleet (Test Steps)

1. Soitetaan Miisulle
2. Varmistetaan että yhteys muodostuu 30 sekunnin kuluessa
3. Varmistetaan että yhteys pysyy laadukkaana 5 min
4. Suljetaan yhteys oikeaoppisesti

### Huomioitava testin aikana

* Kuva ei saa häröillä
* Miisu pitää olla tunnistettavissa
* Yhteyden pitää pysyä salassa
* Yhteys käynnistyy/sulkeutuu oikein

### Testin lopputilanne (End-State)

Asiakas on saanut kerrottua asiansa Miisulle, ja on tyytyväinen kuvanlaatuun

### Testin "tuomio"/tulos (Pass/Fail Criteria):

PASS Kuvanlaatu säilyy hyvänä koko 5 min ajan
FAIL Kuvanlaadussa on ongelmia tai palvelu ei toimi oikealla tavalla