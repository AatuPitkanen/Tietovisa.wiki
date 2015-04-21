# Projektin loppudocumentaatio
#### Aatu Pitkänen G3315 IIO12s2 <br>
#### IIM50300 IIZO3030 IIO11100
## Yleiskuvaus ongelmasta

Miten voi tehdä dynaamisen ja täysin toimivan älypää tyyppisen ja palvelinpohjaisen tietokilpailun kyselyineen? Ohjelma on tietovisa, joka ottaa kaiken tarvittavan tiedon tietokannasta. Ohjelma on toteutettu harjoitustyönä kursseille IIM50300, IIZO3030 ja IIO11100 käyttäen php:tä ja mysql:ää.

## Tuntimäärät, työnjako ja vastuut

Työnjako oli helppoa, koska tein tämän harjoitustyön yksin. Tietokannan tekemiseen ja suunnitteluun meni noin 5 tuntia. PHP osuuden suunnittelu ja ohjelman alkuun saaminen vei kohtalaisen paljon aikaa, koska en ole vastaavanlaista ohjelmaa ikinä tehnyt ja myös palvelinohjelmoinnista minulla ei ole kokemusta. Hitaan alun jälkeen pääsin hyvin vauhtiin.  Alla parin tunnin tarkkuudella käytetty aika. 
* Tietokanta 5h
* Testidatan tekeminen 3h
* Sessiot 10h
* Lomakkeen tietojen postaaminen 5h
* Kysymysten/vastausten saaminen dynaamisesti peli ikkunaan 8h
* Pisteiden laskeminen 5h
* Kyselysivu 6h
* documentointi 8h
* kaaviot 10h

###  luokkakaavio *
**muuttunut esityksen jälkeen!**
![](http://student.labranet.jamk.fi/~G3315/php/visa/Tietovisa/luokka.JPG)

### tietokanta

![](http://student.labranet.jamk.fi/~G3315/php/visa/Tietovisa/ERR.JPG)
![](http://student.labranet.jamk.fi/~G3315/php/visa/Tietovisa/test.PNG)
### sekvenssi kaavio
![](http://student.labranet.jamk.fi/~G3315/php/visa/Tietovisa/sequence.JPG)

### usecases *
 **muuttunut esityksen jälkeen!**
![](http://student.labranet.jamk.fi/~G3315/php/visa/Tietovisa/usecase.JPG)

## käyttöliittymä suunnitelma *

![](http://student.labranet.jamk.fi/~G3315/php/visa/Tietovisa/Page1.png)
-----------------------------------------------
![](http://student.labranet.jamk.fi/~G3315/php/visa/Tietovisa/Page2.png)
-----------------------------------------------
![](http://student.labranet.jamk.fi/~G3315/php/visa/Tietovisa/Page4.png)
----------------------------------------------
![](http://student.labranet.jamk.fi/~G3315/php/visa/Tietovisa/Page5.png)
----------------------------------------------
![](http://student.labranet.jamk.fi/~G3315/php/visa/Tietovisa/Page6.png)

## Johtopäätökset ja itsearvio*

Harjoitustyön PHP osuudesta löytyy pääpiirteittäin seuraavat ominaisuudet. Esitellyssä versiossa pystyi luomaan kategorioita, kysymyksiä ja vastauksia sekä poistamaan kaikkia edellä mainittuja tietokannasta. Käyttäjä voi valita kategorian ja syöttää nimensä ennen kuin alkaa pelaamaan peliä. Kysymyksiin vastattuaan käyttäjä näkee kaikkien käyttäjien pisteet ja voi tallentaa omansa tietokantaan, joka näkyy php sivulla taulukossa. 

Käyttäjien tila tallennetaan sessiohin ja datan lähetys toimii http POST metodia käyttämällä. Controller.php:ssä on kaikki sql-kyselyt kuten taulujen yhteen liittämiset LEFT JOIN:llä ja kyselyt joissa on sql-injectio estetty käyttämällä prepare statementtiä. 

Tarkoitus oli tehdä sisään kirjautuminen ja käyttäjä profiilit, mutta koska otin niin paljon kursseja tälle keväälle ei aika yksinkertaisesti riittänyt kaikkien ominaisuuksien toteuttamiseen.
Jos nyt aloittaisin uudestaan tekemään tätä projektia lisäisin käyttäjien rekisteröinnin ja sisään kirjautumisen käyttäen todennäköisesti basic authia.  Lisäisin myös tietokantaan vielä muutaman sarakkeen (salasana, käyttäjäKategoria) sekä tekisin ohjelmasta aidosti oliopohjaisen. Olisin tyytyväinen jos saisin kaikista kolmesta kurssista arvosanaksi 3.

## URL php filuihin
http://student.labranet.jamk.fi/~G3315/php/Tietovisa/TietoVisa/
## zip paketti
http://student.labranet.jamk.fi/~G3315/php/Tietovisa/TietoVisa/Tietovisa.zip
## loppuraportti word
http://student.labranet.jamk.fi/~G3315/php/Tietovisa/TietoVisa/Loppuraportti-Aatu-Pitkanen.docx