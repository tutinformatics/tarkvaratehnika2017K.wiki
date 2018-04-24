Olles nüüd Google juures logimas käinud, saadab Google meile _auth code_'. See ei ole veel päris key, mida hakkama kasutama suhtluses serveriga. See on ühekordne token, mille peame edastama backendile.

1. Front-endis tuleb authConfig.js sees konfigureerida backend url, kuhu logimise auth code saadetakse. Näiteks [nii](https://github.com/tutinformatics/tarkvaratehnika2017K/commit/ee3822b6824181c4ef21b45c91c934de86cf834a)

2. Backendis tuleks luua objekt, mille abil on mugav logimise infot vastu võtta. See peaks sisaldama samu väljasid, mille frontend meile edastab, neist tähtsaim on "code". Näiteks [selline objekt](https://github.com/tutinformatics/tarkvaratehnika2017K/commit/79f7c7b1b4ba6f31677ac58b1e6e6e4abb41c2e2)

3. 