Selleks, et sisselogitud kasutaja infot backendis näha, on mõistlik kasutada Spring Security lahendust. Kuidas see toimib?

1. Kui kasutaja on sisse loginud, siis frontend rakendus (meil Aurelia) paneb igale päringule päisesse kaasa selle tokeni, mis me lõime ja kasutajale andsime. See token sisaldab kasutaja ID-d.

2. Spring peab selle headerist välja lugema, tokeni valideerima ja leidma vastava ID-ga kasutaja

3. Nüüd saame igas Springi rakenduses vajadusel küsida, kas ja kes on hetkel sisse loginud