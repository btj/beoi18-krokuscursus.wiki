Animatie
====

Je kan iets herhaaldelijk laten doen, als volgt:
```
let rec teken_bol x y =
  let slaaptijd_in_seconden = 0.5 in
  Lwt.bind (Lwt_js.sleep slaaptijd_in_seconden) (fun () -> fill_circle x y 5; teken_bol (x + 5) (y + 5))
```

Roep nu op: `teken_bol 0 0` en houd het canvas (het vakje rechts) in het oog.