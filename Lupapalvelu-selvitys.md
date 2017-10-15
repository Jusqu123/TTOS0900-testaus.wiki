# Johdanto
Tämä on selvitys Lupapiste.fi sivuston testausjärjestelyistä. Tämän selvityksen teossa ollaan käytetty apuna sivuston avointa lähdekoodia, mikä löytyy osoitteesta https://github.com/lupapiste/lupapiste. Tämä on minulle ensimmäinen kerta, kun tutkin valmista lähdekoodia testauksen näkökulmasta. Selvityksen on tehnyt Juuso Jokio.
## Testiympäristö 
Päätoiminen palvelin, jota testauksessa käytetty on http://localhost:8000. Lisäksi päätoiminen selain, millä testit ovat ajettu on Mozilla firefox. Testauksessa käytetyt työvälineet ovat olleet Robot Framework, sekä clojure ohjelmistokieli käyttäen niiden omaa testikirjastoa.

## Robot framework

Lupapiste.fi –sivuston testauksessa on käytetty robot framework nimistä automaatio testaustyökalua. Tällä työkalulla on saatu tehtyä testitapauksia 44 kappaletta. Näissä testeissä on myös käytetty Selenium2Library- nimistä kirjastoa. common_resource.robot tiedostosta näkyy, että testauksessa käytetty selain on ollut Mozilla Firefox, sekä palvelin on toiminnassa osoitteessa http://localhost:8000. Tämän voimme päätellä muuttujista mitkä ovat kirjattu tiedostossa ensimmäisenä. Tämä tiedosto on yksi tärkeimmistä tiedostoista automaatiotestauksessa, sillä tänne tehdyt avainsanat toimivat kaikissa testeissä, kunhan niihin viitataan tiedoston alussa. Avainsanat kirjoitetaan resource tiedostoon, josta jokaiselle avainsanalle tehdään oma toiminnallisuus. Tämän ansiosta testaus nopeutuu, kun samoja asioita ei tarvitse kirjoittaa moneen kertaan, vaan pystyy suorittamaan halutun testin pelkän avainsanan avulla.


## Testitapaus Login ja Logout
 Robot kansioon sisällä on eritelty testitapauksia eri kansioihin. Esimerkiksi login kansion sisällä on kaksi eri yksikkötestiä, jotka on koottu login nimiseen testitapaukseen. Login-kansio sisältää login ja logout testit, sekä wordpressin kautta kirjautumisen. Näissä testeissä testataan, miten kirjautuminen tapahtuu ja robot frameworkin ansiosta sitä ei tarvitse manuaalisesti itse testata vaan tämä tapahtuu automaattisesti. Testissä myös kokeillaan laittamaan vääriä arvoja salasana ja käyttäjä -kenttiin. Testin lopussa tapahtuu teardown. Testin lopussa siivotaan kaikki tehdyt muutokset ja palautetaan sivu siihen tilaan mikä se oli ennen testaamisen alkua. Testin suorittamisen jälkeen robot framework tekee tiedoston, mihin on kirjattu testien tulokset. Testit kirjataan yksikkötestien mukaan joko hyväksytty tai hylätty leimalla. Testin lopussa testitapaus hyväksytään tai hylätään. Testitapaus voidaan hyväksyä, vaikka jotkut yksikkötestit olisivat saaneet arvosanan hylätty. Onkin tavallista, että kaikki yksikkötestit eivät menisi läpi ja testitapaus menee silti läpi.

## Testiympäristö
Tiedostonhallinnasta voimme nähdä kansiossa lupapiste/robot/common/, että robot frameworkille on tehty omat teardown ja initialize nimiset tiedostot. initialize-tiedostolla saamme testiympäristön rakennettua valmiiksi jokaiseen testiin, jotta jokainen testi alkaisi samasta pisteestä eikä sitä tarvitse tehdä itse joka kerta uudestaan. Teardown- tiedostolla saamme purettua testiympäristön turvallisesti alas muuttamatta mitään. Teardown on todella tärkeä ja se pitää muistaa tehdä jokaisen testin jälkeen, muuten se voi vaikuttaa jopa muiden testien tuloksiin.



### initialize.robot

`Initialize`
	  `[Tags]  ie8`
	  `Open browser to login page`
	  `#Set integration proxy off`

Tämä avaa selaimen ja ohjaa sen lupapisteen kirjautumis-sivulle.

### Teardown.robot

`Kill all browsers`
	  `[Tags]  ie8`
	  `Close all browsers`

Tämä sulkee kaikki mahdolliset avoimet selaimet.

Tämänlainen tiedostonhallinta missä testikansiot ovat nimetty testinimillä selkeyttää projektia niin, että ihminen joka ei ole ollut projektissa mukana pystyy selkeästi navigoimaan tiedostoissa.
tiedostosta lupapiste/test/lupapalvelu/security_test.clj voimme huomata, että kyseessä on ei toiminnallinen turvallisuustesti. Tässä testissä on testattu salasanan tarkistamista. Testissä on testattu voiko kirjautua laittamatta mitään salasanakenttään.


## Vetuma
Tiedosto vetuma_failure_itest.clj on myös todella tärkeä turvallisuuden kannalta. Tässä voimme nähdä sen mitä pitäisi tapahtua silloin kun kirjautumistiedot ovat viallisia. Tiedosto sisältää myös kohdat joilla voi palata takaisin edelliselle sivulle tai jos on tapahtunut jonkinlainen virhe.

`(facts "Vetuma reject"`
	  `(let [[params trid] (create-base-context)`
	        `resp (vetuma-fake-respose params {"TRID" trid, "STATUS" "REJECTED"})]`
	    `(fact "Redirects to error URL"`
	      `resp => (partial redirects-to (get-in token-query [:query-params :error])))))`

Tässä voimme nähdä mitä tapahtuu, jos salasana tai tunnus on ollut väärin. Sivu uudelleenohjaa käyttäjän error sivulle.


## Clojure
Sivuston yksikkötestauksessa on myös käytetty pääosin clojure-nimistä ohjelmointikieltä. En ollut koskaan käyttänyt clojurea, joten en oikein tiennyt miten sitä käytetään. Internetistä löytyi sivusto, josta pystyi kokeilemaan clojurea ohjeiden kanssa http://www.tryclj.com/. 
Kyseisellä sivulla sinua neuvotaan miten clojurea käytetään.

`Give me some Clojure:`
`> next`
`> next`
`> (+ 3 3)`
`6`
`> (/ 10 3)`
`10/3`

Clojuresta löytyvä clojure.test kirjasto mahdollistaa käyttää cljurea yksikkötestauksessa. Yksi kirjaston käytetyimmistä ominaisuuksista on ”is” niminen makro. Clojurea on myös käytetty yleisesti tietokantojen testaamisessa. Itse en löytänyt ollenkaan tietokantojen testaamista lupapisteen tiedostoista, vaikka yritin etsiä myös hakusanaa käyttäen.
Esimerkiksi alhaalla olevassa testissä näemme, miten helppoa is makroa on käyttää testaamiseen. Ajettaessa koodin tulostaa se vastaukseksi true tai false. Kuten esimerkissä näkyy, on ohjelma käynyt läpi tämän todella pienen yksikkötestin ja tulokseksi on tullut false, joka tässä tapauksessa on oikein.

` user> (is (= 5 (+ 2 2)))`

    `FAIL in  (:1)`
    `expected: (= 5 (+ 2 2))`
      `actual: (not (= 5 4))`
    `false`


## Selvitystehtävän tiivistelmä

Lupapiste.fi sivuston selvityksessä selvisi, että testausta on tehty projektin teon ohessa. Ehdottomasti suurin osa dokumentoidusta testauksesta sisältää pelkästään robot frameworkkia. Robot frameworkin dokumentointi oli todella hyvä ja selkeä. Koulussa olemme käyneet yksikkötestausta testlinkin kautta. Näin ollen nämä Clojurella tehdyt testaukset olivat alussa todella epäselvät.  Perehdyin kyseessä olevaan testaustyökaluun demon kautta. Tutkimisen jälkeen ohjelmistokieli aukesi minulle paremmin. Tämän jälkeen pystyin kirjoittamaan projektissa käytetystä ohjelmistokielestä selkeämmin. Minkäänlaista hyväksyntätestausta en tiedostoista kuitenkaan löytänyt. Hyväksyntätestaus on kuitenkin todella tärkeässä osassa sivuston julkaisua. Tämän vuoksi sen tulisikin löytyä testauskansiosta ilman ongelmia.  Myöskään vikatietokantoja ei tiedostojen seasta löytynyt. Testien etsiminen muiden tiedostojen seasta oli sekavaa ja aiheutti kirjoittamisen ongelmalliseksi. Toki etsiminen githubin sisällä oli selkeää vain robot frameworkin kohdalla. Muiden tiedostojen kanssa vaikutti, että kaikki muut testaukseen liittyvät olivat vain tungettu yhteen kansioon. Selvitys olisi ollut sujuvampi tehdä, jos ei olisi tarvinnut etsiä tiedostoja lähdekoodin seasta.



