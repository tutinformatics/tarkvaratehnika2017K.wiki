Olles nüüd Google juures logimas käinud, saadab Google meile _auth code_'. See ei ole veel päris key, mida hakkama kasutama suhtluses serveriga. See on ühekordne token, mille peame edastama backendile. [Siin on google näide, mida auth code abil teha.](https://developers.google.com/identity/sign-in/web/server-side-flow)

1. Front-endis tuleb authConfig.js sees konfigureerida backend url, kuhu logimise auth code saadetakse. Näiteks [nii](https://github.com/tutinformatics/tarkvaratehnika2017K/commit/ee3822b6824181c4ef21b45c91c934de86cf834a)

2. Backendis tuleks luua objekt, mille abil on mugav logimise infot vastu võtta. See peaks sisaldama samu väljasid, mille frontend meile edastab, neist tähtsaim on "code". Näiteks [selline objekt](https://github.com/tutinformatics/tarkvaratehnika2017K/commit/79f7c7b1b4ba6f31677ac58b1e6e6e4abb41c2e2)

3. Looge kontroller, mis võtab front-endi poolse päringu vastu. Soovitav on autentimisega seonduv panna eraldi paketti. [Näidiskontroller.](https://github.com/tutinformatics/tarkvaratehnika2017K/commit/3b2889c8cdfc7b5d1030bf267ed8564929aa5ee8). Näites toodud kontroller võtab vastu päringu ja tagastab sealt sees debugimise mõttes client id. Kui nüüd front-end kaudu sisse logite, siis peaksite brauseri Network tabis nägema edukat päringut /auth/google teenuse vastu.

4. Looge AuthService, et hallata autentimist backend poolele. [Näiteks nii](https://github.com/tutinformatics/tarkvaratehnika2017K/commit/ca84dead0a3ec0d47e024a4d367479fa6e65c60a).

5. Nüüd vajame tööriistu, et valideerida Googlelt saadud auth code. Selleks kasutame [Google API Client libraryt](https://developers.google.com/api-client-library/java/) ja kuivõrd me tahame frontendile tagastada tokeni, siis on meil vaja ka [web tokeni libraryt](https://github.com/jwtk/jjwt). Vaata [commiti.](https://github.com/tutinformatics/tarkvaratehnika2017K/commit/67c624fb3246747231fc1a9e06b0a50fc51ba852)

6. Nüüd salvestage Google konsoolist (kus enne ennast registreerisite ja võtme saite) võtmete info JSON formaadis ja laadige oma arvutisse. NB! See fail sisaldab infot, ärge seda git'i pange.

7. Selle [commiti](https://github.com/tutinformatics/tarkvaratehnika2017K/commit/9de46a6d46c91a5f492338fdcac96a1f6e801d09) ridadel 23-44 teeme lisatud google API-t kasutades päringu Google teenusele ja vahetame access code päris tokeni vastu, millega tuleb kaasa ka meile vajalik kasutajainfo (nimi, email jms). Trükime selle debugimiseks konsooli.

Nüüd peaks teil olema rakendus, kus saab UI kaudu sisse logida ning server suudab saadud access code vahetada kasutaja info vastu. Seega üks oluline pool on tehtud. Enne logimise säilitamise juurde asumist valideerime veel tokeni.

8. [Selle commiti](https://github.com/tutinformatics/tarkvaratehnika2017K/commit/1acda01eaa2276c65066405bfd37ff6918179b59) ridadel 49-52 kontrollime, kas tegu on ehtsa Google poolt väljastatud tokeniga (või on pahalaste käpp vahel näiteks) ning ridadel 58-60 kontrollime, kas email, millega kasutaja sisse logib, on google poolt kinnitatud (see ei ole toimimiseks vajalik nõue, aga mõistlik).

Siit edasi võiksime teoreetiliselt kasutada google poolt antud tokenit ka UI ja backend vahel, kuid mõistlik oleks siiski väljastada enda token UI ja backend suhtluseks. Kasvõi seepärast, et selle valideerimine on lihtsam ja kogu token on siis meie vastutada. Teiseks, kui tahame hiljem lisada teisi autentimise võimalusi (nt facebook, github, parool), siis läheb meil niikuinii oma tokenit vaja. Seega järgnevalt vaatame, kuidas luua oma token ja selle abil logimisstaatust UI ja backend vahel saata.

Testimiseks käivitage logimine oma frontend rakendusest (jooksma peavad nii frontend kui backend) ja kontrollige, et järgnev programmikood:
`			System.out.println(payload.getSubject());`   
			`System.out.println(payload.get("name"));`   
			`System.out.println(payload.get("email"));`   
			`System.out.println(payload);`   

väljastab teie konsooli midagi sellist:

`110441905046330510980`   
`Martin Rebane`   
`martin@tarkvaratehnika.ee`   
`{"at_hash":"Mtera0wX4gP ... jne`   

9. Nüüd oleme kasutaja Google abil tuvastanud. Enne kui jätkame oma tokeni väljastamise ja selle autentimisega, [korrastame](https://github.com/tutinformatics/tarkvaratehnika2017K/commit/ff851317cb3689a5e7f46ef3664c3435142662c3) loodud meetodi - teeme koodi loetavaks, et edasistel kasutajatel oleks võimalik aru saada, mis toimub.

Jätkame [oma tokeni loomisega](https://github.com/tutinformatics/tarkvaratehnika2017K/wiki/Oma-tokeni-loomine).