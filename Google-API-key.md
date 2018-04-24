1. Minge [Google API lehele](https://console.developers.google.com/) ja vasakult menüüst "Credentials" looge omale uus projekt ja uus **OAuth** võti:

![Google OAuth võtme loomine](https://github.com/tutinformatics/tarkvaratehnika2017K/blob/login/docs/img/credentials.png)

2. Lisage väljadele "Authorized JavaScript origins" ja "Authorized redirect URIs" väärtuseks domeenid, millelt soovite ligipääsu teenusele. Aurelia puhul tuleks lisada siis _http://localhost:9000_

"Authorized JavaScript origins" näitab domeenid, mille alt on logimine lubatud (teie Aurelia äpi URL). "Authorized redirect URIs" määrab URL-id, kuhu peale logimist suunata. Aga kuna meil ei ole tavaline serveripõhine lahendus, vaid eraldi UI ja backend, siis me reaalselt "Authorized redirect URIs" väärtust ei kasuta. Kuna see on aga OAuth2 protokolli osa, tuleb see määrata. Seetõttu panemegi Aurelia UI URL-i.

3. Nüüd peaksite saama oma logimisnupuga sisse logida. Kui klikite nupul, avaneb popup, logite oma Google kontoga sisse ja popup sulgub ning konsooli tulevad mõned veateated (kuna me ei ole veel tegelenud autentimise korraldamisega).

Nüüd [jätkame auth code töötlemisega](https://github.com/tutinformatics/tarkvaratehnika2017K/wiki/Auth-code-t%C3%B6%C3%B6tlemine)