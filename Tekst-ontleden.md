Tekst ontleden
=====

Basis
----

Een waarde van type `string` is gelijkaardig aan een array: je kan er de lengte van opvragen met `String.length` en je kan het teken op positie N van een tekst `s` opvragen met `s.[N]`.

**Oefening**:
- Definieer de functie `tekens_van` die, gegeven een stuk tekst, de lijst van de tekens van deze tekst berekent. Bijvoorbeeld: `tekens_van "Hallo"` evalueert tot `['H'; 'a'; 'l'; 'l'; 'o']`. Je hebt hiervoor een hulpfunctie `tekens_van_vanaf` nodig, die de lijst van de tekens van een gegeven tekst vanaf een gegeven positie berekent.

De `match`-uitdrukking kan toegepast worden op tekens. De volgende functie berekent bijvoorbeeld of een gegeven letter een hoofdletter is:
```
let is_hoofdletter letter =
  match letter with
    'A'..'Z' -> true
  | _ -> false
```
Het patroon `_` matcht eender welke waarde. Een `match`-uitdrukking mag meerdere clausules hebben die eenzelfde waarde matchen. De eerste clausule waarvan het patroon de gegeven waarde matcht, bepaalt de waarde van de `match`-uitdrukking.

**Oefening**:
- Definieer de functie `allemaal_hoofdletters` die, gegeven een stuk tekst, `true` teruggeeft als en slechts als de tekst volledig uit hoofdletters bestaat.

Een lijst van tekens omzetten naar een stuk tekst is nogal complex:
```
let string_of_chars cs =
  let a = Array.of_list cs in
  String.init (Array.length a) (fun i -> a.(i))
```

**Oefening**:
- Definieer de functie `zonder_spaties_vooraan` die het gegeven stuk tekst teruggeeft, maar dan zonder de spaties vooraan. Bijvoorbeeld: `zonder_spaties_vooraan "  Hallo"` evalueert tot `"Hallo"` en `zonder_spaties_vooraan "Daag"` evalueert tot `"Daag"`.

Tekstvoorstellingen van uitdrukkingen ontleden
----

**Oefening**:
- Definieer de functie `eerste_woord_van` die, gegeven een lijst van tekens, een lijst met de tekens van het eerste woord van deze tekst teruggeeft. Woorden worden gescheiden door spaties. Bijvoorbeeld: `eerste_woord_van ['I'; 'k'; ' '; 'b'; 'e'; 'n']` evalueert tot `['I'; 'k']`.

**Oefening**:
- Definieer de functie `splits_eerste_woord_van` die, gegeven een lijst van tekens, een paar teruggeeft met daarin de lijst met de tekens van het eerste woord van deze tekst en de lijst met de tekens van de rest van de tekst. Woorden worden gescheiden door spaties. Bijvoorbeeld: `splits_eerste_woord_van ['I'; 'k'; ' '; 'b'; 'e'; 'n']` evalueert tot `(['I'; 'k'], [' '; 'b'; 'e'; 'n'])`.

**Oefening**:
- Definieer de functie `woorden_van` die, gegeven een lijst van tekens, een lijst berekent met alle woorden van deze tekst. Woorden worden gescheiden door spaties. Bijvoorbeeld: `woorden_van ['I'; 'k'; ' '; 'b'; 'e'; 'n']` evalueert tot `["Ik"; "ben"]`.

**Oefening**:
- Definieer de functie `tokens_van` die, gegeven een tekstvoorstelling van een uitdrukking, de lijst van de *tokens* van deze tekstvoorstelling berekent. Bijvoorbeeld: `tokens_van "(42 + 3) * 2"` evalueert tot `["("; "42"; "+"; "3"; ")"; "*"; "2"]`.