[Use case rekisteröityminen](https://github.com/Zentti/Harjoitus/wiki/USE-CASE-1-%28K%C3%A4ytt%C3%A4j%C3%A4tilin-luominen-ja-aktivointi%29)

[Takaisin vaatimusmäärittelyyn tästä](https://github.com/Zentti/Harjoitus/wiki/Vaatimusmaarittely)
### Testitapaus ID  : TCID1234

  * Testitapauksen suunnittelija: Jomppeli
  * Luontipvm : 23.03.2016

### Päivityshistoria

* versio 0.1 - 23.03.2016 - Jomppeli - testitapaus luotu
* versio 0.2 - 30.03.2016 - Jomppeli - testitapausta muokattu

### Testin kuvaus

Tarkista että rekisteröitymisessä ja sen vahvistuksessa menee max. 2 min. 

### Testin tavoite

Tavoitteena on saada rekisteröitymisen vahvistus tapahtumaan alle 2 minuutissa. 


### Alkutilanne (Pre-state): 

Käyttäjä on ostanut tuotteen ja haluaa luoda tunnukset.

### Testiaskeleet (Test Steps)

 1. Syötä omat rekisteröitymistiedot.
 2. Järjestelmä tallentaa tiedot ja lähettää vahvistusviestin sähköpostiin.
 3. Sähköpostin vastaanottamiseen kulunut aika ja tietojen vahvistus ei saa ylittää 2min.

### Huomioitava testin aikana

esim
 * *Huomioi:* että ilmoitettu sähköposti on validi.
 * *Huomioi:* että sähköpostin saapumiseen ja tietojen hyväksymiseen ei mene kuin max 2min. 

### Testin lopputilanne (End-State)

Sähköposti tuli alle minuutissa ja tiedot hyväksyttiin ja vahvistettiin alle kahdessa minuutissa.

### Testin "tuomio"/tulos (Pass/Fail Criteria):

Testi läpäisty

[Takaisin vaatimusmäärittelyyn tästä](https://github.com/Zentti/Harjoitus/wiki/Vaatimusmaarittely)