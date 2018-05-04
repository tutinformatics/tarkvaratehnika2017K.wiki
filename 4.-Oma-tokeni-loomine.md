Nüüd oleme valmis oma tokenit looma ja kasutajale väljastama. Meie plaan:
* Loome uue teenuse, et iga klass tegeleks oma asjadega
* teenuses loome meetodi tokeni loomiseks
* teenuses loome meetodi tokeni valideerimiseks
Hetkel loome dünaamilise võtme, mis hävib iga käivitamise järel. Hiljem muudame selle staatiliseks, et Java rakenduse taaskäivitamine võtme kehtivust ei hävitaks.

[Service ise  on selline](https://github.com/tutinformatics/tarkvaratehnika2017K/commit/ea154a3033524b849c71957703cb800cdfe57554) - vaatame, mida see teeb:

1. Loome võtme, mille abil tokeneid allkirjastada. See võti peab olema salajane, muidu saaks igaüks neid allkirjastada. Kuivõrd me hetkel genereerime selle jooksvalt, siis on OK! Realiseeritud meetodis generateSecretKeyToSignTokens():   
`this.JWTS_KEY = MacProvider.generateKey(SignatureAlgorithm.HS256);`

2. generateToken() meetod teeb meile omaenda tokeni, kasutades io.jsonwebtoken tööriistu, mille me enne Gradle seadistuses lisasime.
* setSubjecti sisse paneme kasutaja ID - see on tokeni kõige olulisem osa. Kui kasutaja hiljem tokeni meile tagasi saadab, siis kontrollime allkirja õigust ja kui see on OK, loeme, et selle ID-ga kasutaja on parasjagu sisse loginud
* ülejäänud read on loodetavasti iseennast seletavad - tokeni väljastamise aeg, aegumise aeg ja signeerimine.

Edasi vaatame, kuidas need see kood eelnevaga ühendada.

[Järgmine: Kuidas siduda User'iga?](https://github.com/tutinformatics/tarkvaratehnika2017K/wiki/Kuidas-siduda-logimise-andmed-kasutajaga)
