# Hur tar jag ackordet?

Ett undervisningsverktyg för musiklektionen: välj ett ackord och se direkt hur du tar det på **gitarr**, **piano** och **ukulele i D-stämning** (A–D–F♯–B).

## Så använder du det

1. **Snabbval överst** – de vanligaste elevackorden (C, G, D, A, E, Am, Em, Dm, F) och ackorden i tonarterna G-dur, C-dur, D-dur och A-moll, där eleverna spelar mest med öppna ackord.
2. Eller välj **grundton** (alla tolv) och **ackordtyp**: dur, moll, 7, maj7, m7, sus2, sus4, add9, 6, m6, dim, aug, m7♭5, 9, m9, 11, 13 och 5 (powerchord).
3. Se ackordets **toner och intervall** (t.ex. C–E–G: grundton, stor ters, ren kvint).
4. **Gitarr** (E–A–D–G–B–E): ackorddiagram med fingersättning, barré-markering och öppna/dämpade strängar. Öppna grepp visas först när sådana finns – bläddra för fler varianter i andra lägen.
5. **Ukulele** i D-stämning (A–D–F♯–B, ett helt tonsteg högre än vanlig G–C–E–A): samma typ av diagram med varianter.
6. **Piano**: klaviatur över tre oktaver med markerade toner, grundtonen i lila, fingersättning som förslag och omvändningar (grundläge, 1:a, 2:a och 3:e omvändningen).
7. Tryck på **Spela** för att höra ackordet – varje instrument har sin egen klang (plockad gitarr, piano, ljus ukulele).

Obs om namn: B på engelska heter **H** på svenska, och B♭ heter **B** på svenska. Verktyget använder internationell notation och påminner om det vid de tonerna.

## Teknik

- En enda `index.html` med inline CSS och JavaScript – inga externa beroenden, ingen spårning, inga persondata.
- Greppen för gitarr och ukulele **räknas fram algoritmiskt**: alla tänkbara grepp upp till 12:e respektive 10:e bandet prövas och poängsätts efter spelbarhet (grundton i basen, öppna strängar, fingerspann, antal fingrar, läge). Därför fungerar alla 12 grundtoner × 18 ackordtyper på båda instrumenten.
- Ljudet skapas med Web Audio API: varm pianoliknande syntes med övertoner och genererat rumsreverb, samma stil som kvintcirkelverktyget. Inga ljudfiler behövs.
- Responsiv design – fungerar på Chromebook och mobil.

## Publicering

Lägg `index.html` i ett GitHub-repo och slå på GitHub Pages (Settings → Pages → Deploy from a branch → main), så får eleverna en länk de kan öppna direkt i webbläsaren.
