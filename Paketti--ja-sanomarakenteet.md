### **Sanomanvälitys**
Asiakas-palvelin-sovelluksissa (Client-Server Application) asiakas ja pavelin keskustelevat verkon kautta käyttäen erilaisia sanomarakenteita.

## Vakiomittainen sanoma
Yksinkertaisin rakenne on vakiomittainen sanoma. Siinä on aina tietty määrä merkkejä, esim, 30 merkkiä. Jos lähetettävän tiedon eli ns. hyötykuorman pituus on lyhyempi, sen perään lisätään täytemerkkejä (padding). Käytettävä täytemerkki määritellään. Se voi olla esim. NULL-merkki, välilyönti tai jokin erikoismerkki

![Vakiomittainen sanoma](https://github.com/ClausHofman/VarastonhallintaProjekti/blob/main/docs/pictures/1.drawio.png)


## Alku- ja loppumerkillä rajoitettu sanoma
Sanoman alussa on sovittu alkumerkki, yleensä jokin erikoismerkki. Sanoman viimeisenä merkkinä toinen sovittu merkki. Joissakin tapauksissa käytetään samaa erikoismerkkiä sekä alku- että loppumerkkinä

![Alku- ja loppumerkeillä rajoitettu sanoma](https://github.com/ClausHofman/VarastonhallintaProjekti/blob/main/docs/pictures/2.png)

## Otsikoitu sanoma
Useita eri tietoja sisältävä sanoma luodaan usein käyttämällä otsikko-data-rakennetta (header-data). Jos otsikon jälkeen tulevan tiedon pituus on etukäteen tiedossa ei tarvita erillistä pituustietoa. Esim. kyseessä on vaikkapa 32 bittinen kokonaisluku, silloin ei tarvitse erikseen kertoa datan pituutta. Jos taas tietoon esim. merkkijono Etunimi, pituus ilmoitetaan otsikon jälkeen: Etunimi 4 Mari. Etunimi on otsikko, 4 merkkijonon pituus, ja varsinainen data on "Mari"

![Otsikko ja data -rakenne](https://github.com/ClausHofman/VarastonhallintaProjekti/blob/main/docs/pictures/3.png)

## Tarkisteet
Sanoma voi vioittua siirettäessä. Tästä käytetään yleisesti termiä korruptoitua (corrupt). Sen havaitsemiseksi läheteettävästä datasta, otsikoist ja mahdollisista alku- ja loppumerkeistä lasketaan sovitun algoritmin mukaan tarkiste. Yksinkertaisen tarkisteen perusteella voidaan havaita sanoman muuttuminen. Monimutkaisemman tarkisteen avulla voidaan myös korjata pieniä virheitä (ns. bittivirheet).

![](https://github.com/ClausHofman/VarastonhallintaProjekti/blob/main/docs/pictures/4.png)

## Kapselointi
Sanoman sisälle voi sijoittaa toisen sanoman. Tätä kutsutaan kapseloinniksi (Encapsulation). Esimerkiksi lähiverkon sanoma, jota kutsutaan Ethernet-kehykseksi (frame), kuljettaa sisällään IP-pakettia (tarkkaan ottaen IP-tietosähke eli datagrammi engl. (datagram). Tämä puolestan pitää sisällään TCP-paketin, jota kutsutaan segmentiksi (segment). Kullekin tasolle kirjoitetaan oma ohjelma, joka saa tutkia vain siihen tasoon kuuluvia otsakkeita ja dataa.

![](https://github.com/ClausHofman/VarastonhallintaProjekti/blob/main/docs/pictures/5.png)