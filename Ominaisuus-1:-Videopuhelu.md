# Ominaisuus 1: videopuhelu

* Ominaisuuden vastuuhenkilö: Niko Poutanen
* Status hyväksytty 

### Kuvaus

Käyttäjä pystyy ottamaan videoyhteyden omaan Pet Capsule koppaansa ja katselemaan lemmikkiään reaaliajassa kamerasta, joka löytyy PetCapsule kopasta.


### Käyttötapaukset 

Ominaisuuden käyttötapaus

* [Use Case](https://github.com/Zentti/Harjoitus/wiki/Ominaisuus-1:-USE-CASE-%28Videopuhelu%29)


### Alustavat käyttäjätarinat 
[Asiakasprofiili 1](https://github.com/Zentti/Harjoitus/wiki/Asiakasprofiili-1) haluaa ottaa lomakohteestaan videopuhelun kissoillensa. Jarnon puhelimen nettiliittymä ei toimi lomakohteessa, mutta hän huomaa että hotellissa on ilmainen wifi. Jarmo käynnistää PetCapsule-sovelluksen, kirjautuu sisään ja valitsee **Video** päänäkymästä. Laite ja PetCapsule-häkki yhdistää ja videopuhelu on käynnissä. Jarno näkee videopuhelusta rakkaat kissansa ja huomaa että ne voivat hyvin. Jarnolle tuli hyvä mieli ja voi olla nyt hetken taas rauhassa. Hän lopettaa videopuhelun **Back** näppäimestä ja sammuttaa sovelluksen.




### Käyttöliittymänäkymä/mock

![](http://student.labranet.jamk.fi/~K2438/petcapsule/video1.PNG)![](http://student.labranet.jamk.fi/~K2438/petcapsule/video2.PNG)


### Ominaisuuteen liittyvät toiminnalliset vaatimukset


Internetyhteys, joka pystyy toistamaan videota, kamera, laite jolla videota katsoo, sovellukseen kohta josta videota voi katsoa.



| Vaatimus ID | Kuvaus | 
|:-----:|:-----:|
|VT0001| Palvelun täytyy toimia Android versiosssa 4.0 alkaen | 
|VT0002| Palvelun täytyy toimia Windows Phonessa | 
|VT0003| Palvelun täytyy toimia IOS:ssä |
|VT0004| Palvelun täytyy toimia Windows Vistassa ja siitä uudemmissa |
|VT0005| Palvelun täytyy toimia vähintään Ubuntu ja Debian Linux versioissa |
|VT0006| Palvelun täytyy toimia toimia OS X:ssä |
|VT0007| Palvelun täytyy toimia puhelimessa vaikka siinä ei olisi omaa kameraa |
|VT0008| Käyttäjän täytyy pystyä pysäyttämään ja jatkamaan videota |
|VT0009| Palvelun täytyy toimia sekä wifi, että mobiiliyhteydellä |
|VT0010| Palvelun täytyy ilmoittaa virhe-viesti, mikäli yhteyteen tulee ongelmia |


### Testauksessa huomioitavaa:

[Testitapaus](https://github.com/Zentti/Harjoitus/wiki/Testitapaus-2:-Videopuhelu)

Tietoturva, kirjautuminen toimii, video näkyy päätelaitteella. Videon toisto oikealla kuvalaadulla.

### Status

Valmis

[Testitapaus](https://github.com/Zentti/Harjoitus/wiki/Testitapaus-2:-Videopuhelu)


* [Takaisin vaatimusmäärittelyyn](https://github.com/Zentti/Harjoitus/wiki/Vaatimusm%C3%A4%C3%A4rittely)
