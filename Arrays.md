Arrays
----

**Opdracht**:
- Tik `[| 1; 2; 3; 4 |]` in.
- OCaml antwoordt met `- : int array = [| 1; 2; 3; 4 |]`.
- Tik `let xs = [| 1; 2; 3; 4 |]` in.
- Tik dan `xs.(0)` in.
- OCaml antwoordt met `- : int = 1`. Arrays zijn zoals lijsten, behalve dat sommige operaties een andere performantie hebben. Het ophalen van het N-de element gebeurt bij arrays in constante tijd, terwijl de tijd die hiervoor nodig is bij lijsten lineair is in het aantal elementen van de lijst.
- Tik dan `Array.length xs` in.
- OCaml antwoordt met `- : int = 4`.

**Oefening**:
- Definieer de functie `positie_van`, die, gegeven een getal en een gesorteerde array, de positie van dit getal in de array teruggeeft, ofwel de positie waar dit getal ingevoegd mag worden zodat de array gesorteerd blijft. Bijvoorbeeld: `positie_van 4 [| 3; 4; 5 |]` evalueert tot `1`, en `positie_van 5 [| 2; 4; 6 |]` evalueert tot `2`. Definieer de functie zó dat ze slechts een aantal opzoekingen doet van elementen in de array dat logaritmisch is in de lengte van de array. Dus: in een array van lengte 32 mag je slechts 5 opzoekingen doen.

Wijzigen van array-elementen
----

**Opdracht**:
- Tik `let xs = [| 0 |]` in.
- Tik dan `xs.(0) <- 3` in.
- Tik dan `xs.(0)` in.
- OCaml antwoordt met `- : int = 3`.

**Oefening**:
- Definieer een functie `sorteer` die, gegeven een array, de elementen van deze array verplaatst zodat de array gesorteerd wordt.
