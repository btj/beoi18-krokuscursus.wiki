Animatie
====

Je kan iets herhaaldelijk laten doen, als volgt:
```
let rec teken_bol x y =
  let slaaptijd_in_seconden = 0.5 in
  Lwt.bind (Lwt_js.sleep slaaptijd_in_seconden) (fun () -> fill_circle x y 5; teken_bol (x + 5) (y + 5))
```

Roep nu op: `teken_bol 0 0` en houd het canvas (het vakje rechts) in het oog.

Als je de animatie wilt kunnen stopzetten, moet je het resultaat van `teken_bol 0 0` aan een variabelen toekennen:
```
let animatie = teken_bol 0 0
```
Dan kan je op een later moment de animatie stoppen als volgt:
```
Lwt.cancel animatie
```

**Oefening**:
- Laat een pulserende (groter en kleiner wordende) schijf zien. Minimale grootte: 10. Maximale grootte: 100. Wordt gedurende een seconde groter, dan gedurende een seconde kleiner, enz.

**Oefening**:
- Laat een pulserende schijf zien, die bovendien om de seconde van kleur verandert: eerst groen, dan rood, dan weer groen.

**Oefening**:
- Laat een pulserende schijf zien, die om de seconde van kleur verandert, en waarbij er voor de kleur door een gegeven array van kleuren geroteerd wordt.