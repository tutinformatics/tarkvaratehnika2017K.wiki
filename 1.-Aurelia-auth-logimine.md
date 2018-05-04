Esiteks tehke endale selgeks [täpsed sammud](https://github.com/sahat/satellizer/#-login-with-oauth-20), mida on logimise saavutamiseks vaja. Kuivõrd kasutame OAuth 2 protokolli, siis siin on mõned nüansid, mida ma videos välja jätsin (nt Google ei tagasta meile kohe lõplikku key'd, vaid auth code ja selle auth code vahetame siis enda serveris key vastu).

1. Installeerige aurelia-auth (Aurelia juurkataloogis olles). See peaks teil muutma package.json faili 

`cd path/to/aurelia`   
`npm install aurelia-auth --save`

2.  Muutke aurelia_project/aurelia.json faili ja lisage sinna dependencies osasse aurelia-auth sõltuvus, samuti aurelia-auth poolt vajatav aurelia-http-client. Vajalikke muudatusi näete [siit commitist](https://github.com/tutinformatics/tarkvaratehnika2017K/commit/956bdf29e50e4b03fd3d2020a359a209ab3f4fc8).

3. Lisage esialgne src/authConfig.js nagu näha samast commitist. Märkate ilmselt, et seal on eraldi konfigutasioon localhost ja production keskkonna tarvis.

4. src/main.js sees tuleb aurelia-auth plugin aktiveerida, et see oleks igal pool kättesaadav, ka samas commitis olemas

5. Viimaks tuleb src/app.js ehk aurelia api peafailis aurelia-auth sisse tuua ja konfiguratsioon käivitada. Selleks importige fetchConfig, mis lisab teie äppi aktiivse konfiguratsiooni. [Näidisfail](https://github.com/tutinformatics/tarkvaratehnika2017K/blob/9763b29f89118d278e5b4bbc1cdfab6a2ae79d5d/adPortal/src/app.js). Konfiguratsiooni sisestate konstruktoris ja käivitate configureRouter meetodis - see teeb ka routerile autentimise info kättesaadavaks ja lubab hiljem nt menüüsid vastavalt sisselogimisele peita või mitte.

6. Käivitage Aurelia ja kontrollige, et programm töötab ja vigu ei ole.

7. Nüüd looge sisselogimise/regamise nupp vastavalt [aurelia-auth näitele](https://github.com/paulvanbladel/aurelia-auth#provide-a-ui-for-a-login-signup-and-profile). Mina tegin selle [nii](https://github.com/tutinformatics/tarkvaratehnika2017K/commit/4c588337bb163c72ec726cefeb7f9234ff43bd88) NB! _url_ seadmine ridadel 13-16 pole vajalik, vt [parandust](https://github.com/tutinformatics/tarkvaratehnika2017K/commit/c277dd522f6331165ad935e2a65bafd0437724d7)

Nüüd jätatake [Google APi key seadistamisega](https://github.com/tutinformatics/tarkvaratehnika2017K/wiki/Google-API-key)