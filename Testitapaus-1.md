[Takaisin vaatimusmäärittelyyn tästä](https://github.com/Zentti/Harjoitus/wiki/Vaatimusmaarittely)
### Testitapaus ID  : TCID1234

  * Testitapauksen suunnittelija: Zentti
  * Testitapauksen hyväksyjä: Tarhytti
  * Luontipvm : 23.03.2016

### Päivityshistoria

* versio 0.1 - 23.03.2016 - Zentti - testitapaus luotu

### Testin kuvaus

Tarkista että salasanan palautuksessa lähetettävä sähköposti tulee vähintään kahdessa minuutissa.

### Testin tavoite

Tavoitteena saada salasanan palautuksessa käyttäjälle lähetettävä sähköposti perille ennen kuin salasanan palautuksesta on kulunut 2min. 


### Alkutilanne (Pre-state): 

Käyttäjä unohtaa salasanan ja painaa unohdin salasanan nappia.

### Testiaskeleet (Test Steps)

 1. Syötä oma sähköpostiosoitteesi
 2. Järjestelmä lähettää uuden salasanan käyttäjän sähköpostiin.
 3. Sähköpostin vastaanottamiseen kulunut aika ei saa ylittää 2min.

### Huomioitava testin aikana

esim
 * *Huomioi:* että ilmoitettu sähköposti on sama kuin kirjautumisessa käytetty.
 * *Huomioi:* että sähköpostin saapumiseen ei mene kuin max 2min. 

### Testin lopputilanne (End-State)

Sähköposti tuli alle minuutissa.

### Testin "tuomio"/tulos (Pass/Fail Criteria):

Testi läpäisty

[Takaisin vaatimusmäärittelyyn tästä](https://github.com/Zentti/Harjoitus/wiki/Vaatimusmaarittely)