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

