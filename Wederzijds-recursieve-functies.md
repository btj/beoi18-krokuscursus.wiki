Wederzijds recursieve functies
====

Basis
----

Je kan de functie `is_even` en de functie `is_oneven` op een wederzijds recursieve manier definiëren als volgt:
```
let rec is_even n =
  if n = 0 then true else is_oneven (n - 1)
and is_oneven n =
  if n = 0 then false else is_even (n - 1)
```

Tekstvoorstellingen van uitdrukkingen ontleden
----

**Oefening**:
- Definieer de functie `woorden_van` die, gegeven een stuk tekst, een lijst berekent met alle woorden van deze tekst. Woorden worden gescheiden door spaties. Bijvoorbeeld: `woorden_van "Hallo wereld"` evalueert tot `["Hallo"; "wereld"]`.

**Oefening**:
- Definieer de functie `tokens_van` die, gegeven een tekstvoorstelling van een uitdrukking, de lijst van de *tokens* van deze tekstvoorstelling berekent. Bijvoorbeeld: `tokens_van "(42 + 3) * 2"` evalueert tot `["("; "42"; "+"; "3"; ")"; "*"; "2"]`.