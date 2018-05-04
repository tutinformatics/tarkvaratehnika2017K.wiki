Nüüd tekib küsimus registreerumisest. Kui kasutaja on juba User'ina olemas, ei ole probleemi - otsime üles ja leiame e-maili järgi tema user-id. Aga kui kasutajat ei ole? Kõige lihtsam on see User kohe luua ja sisse logida.

Kui te tahate rakenduses küsida mingit lisainfot enne täisõiguste andmist, on lihtne see lahendada UI poolel kui lisada tokenisse vastav lisaväli näiteks. Aga realiseerime selle lihtsa stsenaariumi:

1. UserRepositorysse [loome](https://github.com/tutinformatics/tarkvaratehnika2017K/commit/900371b694dcdc7c8ac6a75d0d886fab1516d8c1) meetodi useri küsimiseks emaili järgi: 
`public Optional<User> findByEmail();`   

2. [Loome](https://github.com/tutinformatics/tarkvaratehnika2017K/commit/28f8af69919e07437232bf449d3dbb5fbbe5e37a) UserServicesse meetodid, mis tagastab eposti järgi olemasoleva Useri või loob uue:
`public User getOrCreateUserByEmail(String email) {`   
`private User addUserByEmail(String email) {`   

3. [AuthService sees](https://github.com/tutinformatics/tarkvaratehnika2017K/commit/97877736cca5c7f037370814112e5eaedfba65bd) küsime UserService käest e-posti järgi useri, edastame Useri ID TokenServicele ja tagastame valmis tokeni, kus ID sees on. Selle saavutamiseks seadsime AuthService sõltvusse UserService'st ja TokenServicest.

4. Nüüd võiks veel kindlustada, et kasutajatel oleks [unikaalsed e-posti aadressid](https://github.com/tutinformatics/tarkvaratehnika2017K/commit/ff323518851a3e671b5c30dd7e07d1ab0961a425)

5. Ja nüüd teeme veel koodis väikese muudatuse - Stringi asemel tagastame objekti, kus sees on "token" väli. AuthResponse sobib hästi nimeks. See garanteerib, et frontendi plugin (aurelia-auth või mõni muu) suudab tokeni automaatselt välja lugeda ja registreerida. [Commit.](https://github.com/tutinformatics/tarkvaratehnika2017K/commit/fb9509a51977050cce94a1fd6fc09af53816b0af)

6. Nii, ja testime! Kasutame aurelia-auth plugina meetodit isAuthenticated() et kontrollida, kas logimine õnnestus! [Commit](https://github.com/tutinformatics/tarkvaratehnika2017K/commit/11268e724b370afe4538e404117c976adcad63fa).

Nüüd peaks lahendus olema nii kaugel, et saate Google abil sisse logida ja UI näitab teile, et olete sisse logitud. Mis veel? Ilmselt tahate sisselogitud kasutaja infot näha ka backendis? Aga vaatame, kuidas seda teha :)