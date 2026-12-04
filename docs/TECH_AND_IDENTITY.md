# Mountain & Valley: tehnologije i identitet sajta

Dva cilja ovog fajla:

1. Da objasni koje tehnologije sajt koristi i na koji način, kao recept za buduće sajtove ovog nivoa.
2. Da opiše šta je ovaj sajt po konceptu i izgledu, da se sledeći ne napravi sličan.

Tačne verzije paketa su u `CLAUDE.md` i `package.json`. Ovaj fajl je namerno na srpskom
(izuzetak od pravila da je sve u repozitorijumu na engleskom) jer ga čita vlasnik.

Stanje: napisano posle faze 6 (doterivanje). Sajt je po `PROMPT.md` završen.

## 1. Glavna ideja arhitekture

Sajt je jedna stranica sa dva sloja koja se ne mešaju:

- **DOM sloj** nosi sav stvarni sadržaj (naslovi, tekst, koraci, klizač, navigacija, kontakt).
  Renderuje ga server kao običan semantički HTML, pa je čitljiv i bez JavaScripta, WebGL-a i
  animacija.
- **WebGL sloj** je jedan fiksiran, providan canvas iza DOM-a. Čisto je dekorativan
  (`aria-hidden`) i prikazuje jednu neprekidnu 3D scenu: jedan list papira koji se savija dok
  korisnik skroluje.

Dva sloja povezuje jedan deljeni objekat (`lib/store.ts`). GSAP i DOM kontrole u njega upisuju
položaj u priči, brzinu skrola, pokazivač, vrednost klizača i trenutak bacanja aviona, a 3D
scena ga čita u svakom frejmu. Veza ide i u drugom smeru: scena u `store.anchors` upisuje
ekranske koordinate imenovanih tačaka lista (na svodu: teme, podnožje i otvor), a u
`store.sheet` stvarne dimenzije Miura lista, pa DOM elementi mogu da ih prate i ispisuju.
Nema React state-a po frejmu i nema ponovnih renderovanja pri skrolu. To je najvažniji obrazac
celog projekta.

Položaj u priči (`store.story`) je jedan broj: indeks poglavlja + napredak unutar njega, od 0
do 5. Scena je čista funkcija tog broja, vremena, pokazivača i kontrola, pa osvežavanje usred
stranice, skok linkom i smanjeno kretanje uvek pokazuju tačno stanje. Brojevi koje dele oba
sloja (dužine poglavlja, zadržane poze, prozor tagova, raspon širine naslova) stoje u
`lib/beats.ts`, a sav tajming scene u `scene/direction.ts`.

## 2. Tehnologije i kako su korišćene

### Next.js (App Router) i React

- **Uloga:** okvir aplikacije, statički render, fontovi, metadata.
- **Ovde:** jedna ruta (`app/page.tsx`), sve je statički prerenderovano; uključeni su React
  Compiler i strict mode (`next.config.ts`). Pet poglavlja su serverske komponente
  (`components/chapters/`) nad zajedničkim `components/Chapter.tsx`, koji daje sekciju,
  naslov (`h1` samo u prvom poglavlju), kolonu teksta i rezervni crtež. Klijentske komponente
  su male i dodaju samo pokret i interakciju; neke nemaju nikakav markup (`Reveals.tsx`,
  `HeadlineWidth.tsx`), samo pokreću GSAP nad HTML-om koji je server već poslao.
- **Obrazac vredan ponavljanja:** sve što dira `three` živi u `scene/` i učitava se kroz
  `next/dynamic` sa `ssr: false` (`components/SceneLoader.tsx`), pa 3D kod nije u početnom
  paketu i tekst se vidi odmah. Učitavanje tog paketa je ujedno i jedna faza preloadera.
- **Dodatno:**
  - OG slika (`app/opengraph-image.tsx`) je polu-spakovan Miura list na fern stranici,
    nacrtan iz istog modela savijanja kao rezervni crtež (`lib/drawing.ts`). Ime i slogan su
    u fontu Anybody: pri build-u se sa Google Fonts preuzmu dve statičke TrueType instance
    (širina 62,5 i težina 800 za ime, širina 125 i težina 500 za slogan), samo sa slovima koja
    su na slici, jer `next/og` ne može da koristi `next/font` i ne čita WOFF2. Ako preuzimanje
    ne uspe, koristi se ugrađeni font i build ne puca.
  - Ikona (`app/icon.tsx`) je ručno nacrtan list sa jednim savijenim uglom (dva poligona),
    ne iz modela.
  - Metadata je statički `metadata` objekat; `metadataBase` dolazi iz `site.url`, koji je za
    sada privremena vrednost u `lib/content.ts`.

### TypeScript (strict) i ESLint

- **Uloga:** hvatanje grešaka pre pokretanja.
- **Ovde:** bez `any`, bez tipskih zaobilaženja i bez gašenja pravila. Lint sadrži pravila
  React Compilera, koja zabranjuju menjanje memoizovanih vrednosti; zato su materijali klase
  sa metodama za uniforme (`PaperMaterial.setFold()`, `setColors()`, `setBacklight()`), a
  objekti koji se menjaju u svakom frejmu prave se jednom, kroz `useState(() => new ...)`.

### Tailwind CSS 4

- **Uloga:** stilovi kroz dizajn tokene.
- **Ovde:** sve boje, fontovi, veličine fonta, razmaci slova i krive animacije su CSS
  promenljive u `app/globals.css` (`@theme`). Podrazumevana Tailwind paleta je isključena
  (`--color-*: initial`), pa komponenta ne može da upotrebi boju van palete. Boje za scenu i
  generisane slike preslikane su u `lib/palette.ts`. Nema dodatnih CSS fajlova.
- **Obrasci vredni ponavljanja:**
  - boja po poglavlju kroz par promenljivih: `stock-fern` … `stock-lilac` postavljaju `--page`
    i `--ink`, a komponente koriste samo `bg-page` i `text-ink`, pa isti markup radi na svakoj
    stranici;
  - boja stranice je jedna fiksna pozadina (`--backdrop`) koju menja skrol; poglavlja boje
    sopstvenu pozadinu samo bez JavaScripta (`noscript:bg-page`);
  - složene tipografske klase (`type-hero`, `type-display`, `type-title`, `type-body`,
    `type-label`) koje odjednom postavljaju font, veličinu, prored, razmak slova i osu
    širine; osa čita promenljivu `--wdth`, pa JavaScript menja samo jedan broj;
  - fluidne veličine sa `clamp()`, ograničene i visinom ekrana (npr. `min(17vw, 22svh)`), pa
    nema posebnih veličina po breakpointu;
  - jedna mreža stranice (`page-grid`: 4 kolone na telefonu, 12 od 768 px);
  - sopstvene varijante za stanje umesto pravila u `@layer base`: `wide:` / `narrow:` (odnos
    strana bar 5:4 i širina bar 768 px), `pinned:`, `loaded:`, `scene-live:`, `scene-off:`,
    `fine:` / `coarse:` (miš ili prst), `motion-full:` / `motion-reduced:`, `facts-tags:`, uz
    ugrađenu `noscript:`;
  - `halo`, oreol u boji stranice iza tekućeg teksta preko scene (naslovi ga nemaju, jer se
    razmaže na belom listu);
  - `paper-tag`, papirna etiketa kojoj je odsečeni gornji desni ugao pregib;
  - `touch-target`, nevidljiva zona od 44 px za prst oko malih kontrola, bez promene izgleda.

### three.js i React Three Fiber

- **Uloga:** 3D render (WebGL 2 + GLSL), React omotač.
- **Ovde:** jedan `<Canvas>` (`scene/Stage.tsx`): proziran, `flat` (bez tone mappinga, pa su
  boje tokena tačne), kamera sa vidnim uglom od 30°. Sve je proceduralno: nema modela,
  tekstura ni slika. Bez WebGL 2 scena se ne pravi (`html[data-scene="none"]`).
- **Delovi scene:**
  - **Modeli savijanja (`lib/fold/`, bez `three` uvoza):** zatvorene formule, bez opšteg
    solvera i bez detekcije sudara. List je 3,4 × 2,4 (otprilike proporcija A formata).
    - `miura.ts`: Miura-ori od 10 × 6 ćelija sa uglom paralelograma od 72°, iz jednog
      pokretača (ugao savijanja, po Schenku i Guestu). Staje na 86,5°, kratko pre pravog
      ugla, da se složene ploče ne dodirnu.
    - `yoshimura.ts`: Yoshimura svod od 8 × 6. Svaki red temena leži na mnogouglu upisanom u
      krug `R = b / (2 sin(φ/2))`, a redovi se primiču po `h² = h0² − (b²/4) tan²(φ/4)`, pa
      svaka dijagonala zadržava ravnu dužinu.
    - `sequence.ts`: niz prostih savijanja (sve s jedne strane prave rotira oko nje), odigran
      jednom unapred u ravnim koordinatama: lica se seku po pregibima, a slojevi se prate i
      razmiču za 0,006, pa ne trepere. Polovine i četvrtine su dva koraka; avion je pet
      koraka (uglovi unutra, ivice unutra, na pola, pa dva krila koja staju na 82°).
    - `triangles.ts`: zajednička obrada za modele od trouglova (svod).
  - **Isti model na CPU i GPU:** temena se računaju na procesoru i svaki frejm šalju na
    grafičku (`scene/SheetGeometry.ts` umotava nizove modela bez kopiranja). List ima malo
    temena, pa je to jeftino, a DOM etikete čitaju ista temena od kojih je slika nacrtana.
    Ovo je namerno odstupanje od recepta sa generisanim GLSL konstantama; konstante se
    generišu samo za blede linije ranijih uzoraka, iz istih brojeva kao modeli.
  - **Papir (`scene/PaperMaterial.ts`):** sopstveni shader sa three-ovim delovima za senke.
    Dve strane u dve boje (lice je papirno belo, poleđina nosi boju sledeće stranice,
    `scene/stock.ts`); mat svetlo sa malo „obavijanja“ i odbijenim svetlom u boji stranice;
    svetlo koje prolazi kroz papir i slabi sa svakim slojem; senka u džepovima dolina; vlakna
    papira iz formule. Tragovi pregiba: pregibi trenutnog uzorka ostaju kad se list ispravi,
    a pregibi ranijih uzoraka ostaju kao blede linije. Oba se računaju iz režije, nikad iz
    istorije skrola. U 4. poglavlju list je osvetljen od pozadi, pa slojevi postaju stepeni
    tona. Režim „čiste boje“ daje tačan ton tokena, da 3D list preuzme ekran od preloadera
    bez reza.
  - **Senke:** jedna mapa senki (512 ili 1024 px) na dva gornja nivoa kvaliteta, koja pada na
    nevidljivu ravan stranice (`scene/Page.tsx`); na nižim nivoima meka alfa mrlja ispod
    lista (`scene/ContactMaterial.ts`), postavljena po istom svetlu. Senka je u boji mastila
    trenutne stranice. Stranica je sto gledan odozgo, a list lebdi iznad njega.
  - **List (`scene/Sheet.tsx`):** sva četiri uzorka prave se jednom. Svaki frejm `direct()`
    kaže koji je uzorak, koliko je savijen i gde stoji; model se poza, geometrija se ponovo
    pošalje, a tačke za DOM projektuju se na ekran.
  - **Poze:** poza je niz pokretača savijanja, nikad položaji temena. Uzorak se menja samo kad
    se to ne vidi: dok je list ravan ili okrenut ivicom ka kameri usred okretanja.
  - **Režija:** `scene/direction.ts` je lista kadrova: trake ključeva za pomeranje sočiva,
    udaljenost, nagib, rotaciju, okretanje, visinu, savijanje svakog uzorka, pozadinsko svetlo
    i let aviona, posebno za širok i za portretni ekran. Pregibi su stepenaste trake (strm
    deo, pa plato) sa krivom šarke: brz početak, tvrd kraj, mali povratak. `scene/Director.tsx`
    ih uzorkuje iz položaja u priči i kameru pomera samo pomeranjem sočiva (`setViewOffset`).
    `direction.ts` nema `three` uvoz, pa ga koriste i rezervni crtež, OG slika i širina
    naslova.
- **Iz Drei-a:** samo `PerformanceMonitor`.

### Bez postprocessinga

- **Odluka:** nema WebGL prolaza posle rendera. Canvas je providan preko CSS boje stranice,
  uz MSAA za oštre ivice faseta (na svim nivoima kvaliteta osim najnižeg).
- **Zašto je vredno ponavljanja:** nema šava između scene i stranice, boja stranice se menja
  samo u CSS-u, a slab uređaj ne plaća efekte.

### GSAP (ScrollTrigger, ScrollSmoother, SplitText) i `@gsap/react`

- **Uloga:** sve DOM animacije i skrol.
- **Ovde:**
  - `lib/gsap.ts` registruje pluginove jednom (uz `CustomEase`) i definiše motion jezik:
    krive `crease` (brz početak, tvrdo zaustavljanje), `spring` (tvrdo zaustavljanje sa malim
    prebačajem) i `flat` (linearna, za vrednosti vođene skrolom), trajanja `snap` 0,25 s,
    `fold` 0,6 s i `turn` 1,1 s. Iste dve krive postoje i kao CSS tokeni, za hover;
  - ScrollSmoother daje glatki skrol (na ekranima na dodir skrol ostaje prirodan); fiksirani
    slojevi (canvas, preklop stranice, zaglavlje, tagovi, kursor, preloader) stoje van
    njegovog omotača;
  - ScrollTrigger pinuje svih pet poglavlja (`components/ScrollRig.tsx`; dužine 2, 4, 4, 4 i
    4 ekrana, ukupno 18) i iz njihovog napretka računa položaj u priči;
  - isti ticker crta i preklop stranice: dva `clip-path` oblika (deo sledeće stranice koji se
    već vidi i preklop, njegov odraz preko dijagonale) u poslednjoj četvrtini poglavlja;
  - SplitText otvara tekst red po red na šarki: red se rasklapa od gornje ivice kad priča
    pređe njegov prag (`data-at`), a sklapa se kad poglavlje počne da odlazi
    (`components/Reveals.tsx`). Dok je preloader gore, ništa se ne otvara; deo teksta u kom je
    fokus tastature uvek je otvoren;
  - `gsap.matchMedia()` daje mirnu varijantu za `prefers-reduced-motion` i za ekrane niže od
    600 px: bez pinova, glatkog skrola i šarki, a svako poglavlje pokazuje svoju zadržanu pozu.
- **Obrasci vredni ponavljanja:**
  - poglavlje je običan vertikalni tok u HTML-u, a klijentska komponenta postavi
    `data-pinned` kad je pokret dozvoljen; varijanta `pinned:` pretvara tok u jedan ekran;
  - položaj u priči je „indeks + lokalni napredak“, pa ključevi režije ostaju isti i kad se
    promeni dužina nekog pina;
  - sajt sam vraća položaj posle osvežavanja (`sessionStorage`), tek kad pinovi postoje;
  - pin i poglavlje koje ga sadrži počinju na istom mestu, pa pin nosi `refreshPriority: 1`,
    inače se poglavlje meri bez prostora pina;
  - ScrollSmoother skroluje do fokusiranog elementa po njegovom mestu pre pinovanja; zato
    mete linkova u zaglavlju (`tabindex="-1"`) skroluje `JumpLink` sam, na početak ili kraj
    stranice;
  - mobilne adresne trake menjaju visinu ekrana dok se skroluje, pa
    `ScrollTrigger.config({ ignoreMobileResize: true })` sprečava da pinovi skaču.

### Web Audio API

- **Uloga:** zvuk bez audio fajlova.
- **Ovde:** `lib/audio.ts`: papir je filtrirani šum iz jednog bafera od dve sekunde. Tihi ton
  sobe po poglavlju (niskopropusni filter, druga boja u svakom poglavlju), šuštanje koje prati
  brzinu skrola i brzinu savijanja, i kratak pojasno filtriran prasak za pregib: na svaki
  korak klizača, pri uključivanju zvuka i sam od sebe kad pregib u sceni krene brzo. Kontekst
  se pravi tek na prvi klik i suspenduje se kad je zvuk isključen ili je kartica skrivena.

### React Icons, next/font

- Ikone isključivo iz `react-icons`: samo zvučnik na prekidaču zvuka, iz kompleta Lucide.
- Fontovi kroz `next/font/google` (bez spoljnih CSS-ova): Anybody sa osom širine i Literata sa
  osom optičke veličine. Jedini izuzetak je OG slika (vidi gore).

### Playwright (samo za razvoj)

- **Uloga:** provera izgleda i toka bez pravog browsera, uvek nad produkcionim build-om.
  `scripts/serve.sh` napravi build i ponovo pokrene server, jer stari server na nove fajlove
  odgovara greškom 500.
- **Ovde:**
  - `node scripts/flow.mjs checks`: 25 provera ponašanja (preloader, jedan `h1`, fokus
    tastature, zvuk, kursor, pinovi i dužina stranice, preklop stranice, klizač sa
    tastature, tagovi, izgubljen kontekst, osvežavanje usred stranice, link za kontakt,
    zaglavljeno učitavanje, smanjeno kretanje, bez JavaScripta, bez WebGL-a, i telefon sa
    dodirom: niži nivo, pinovi, bez kursora, zone od 44 px, klizač na dodir);
  - `node scripts/flow.mjs layout`: na 10 veličina ekrana (od 320 × 568 do 1920 × 1080)
    proverava da tekst staje u svoj ekran (sa scenom i bez nje), da naslovi ne izlaze iz
    margina i da stranica nikad ne skroluje u stranu;
  - snimci: `flow.mjs shots` (više tačaka priče na jednoj veličini, a sa `REDUCED=1` uz
    smanjeno kretanje), `shots.mjs` (jedno poglavlje, jedna širina), `fallback.mjs` (bez
    JavaScripta ili bez WebGL-a), `intro.mjs` (preloader i predaja sceni), `cursor.mjs`, i
    `sheet.mjs`, koji slaže više snimaka u jednu sliku.
- **Pouka:** u oblaku scena radi na procesoru, oko jedan kadar u sekundi, a i GSAP vreme teče
  sporo. Skripte čekaju stanje na `<html>` (`data-scene`, `data-loaded`, `data-motion`,
  `data-pinned`, `data-tier`) ili da skrol stane, nikad fiksno vreme. Nivo kvaliteta za
  snimke zadaje se kroz `?tier=`.

## 3. Obrasci koji čine razliku

- **Adaptivni kvalitet:** četiri nivoa (`lib/quality.ts`): DPR do 1 / 1,5 / 1,75 / 2, MSAA na
  svim osim najnižeg, mapa senki od 512 ili 1024 px samo na dva gornja. Nivo se bira po
  uređaju (jezgra, memorija, prst ili miš, veličina ekrana) i spušta kad frame rate padne.
  Telefon dobija isti sajt na nižem nivou: bez mape senki, a jak telefon sa manjom (512 px).
  Da li canvas uopšte ima senke odlučuje se jednom, po početnom nivou; ako nivo kasnije
  padne, mapa se smanji ili je zameni alfa mrlja.
- **Preloader vezan za stvarno učitavanje:** `lib/loadClock.ts` prati pet faza (fontovi, kod
  scene, WebGL kontekst, shaderi, prvi kadar). Preloader je sam list: ekran u papirno beloj
  boji sa fazama kao koracima uputstva („Step 0. Unwrap“, pa „Set the type.“ … „Lay it
  flat.“). Kad sve faze prođu, redovi se sklope na šarki; iza njih je 3D list iste boje preko
  celog ekrana, koji se za 1,8 s povuče u prvo poglavlje i usput dobije senčenje. Ako
  učitavanje zaglavi, preloader se sam oslobodi posle 12 s.
- **Otpornost:** bez WebGL-a, bez JavaScripta ili dok je kontekst izgubljen, svako poglavlje
  pokazuje svoju zadržanu pozu kao ravne SVG fasete (`components/SheetDrawing.tsx`, renderuje
  ih server). Fasete su projektovane iz istih modela i iste režije, osvetljene istim svetlom,
  sa senkom u boji mastila (`lib/drawing.ts`).
- **Kadriranje po obliku ekrana:** kamera pomera list pomeranjem sočiva, a ne okretanjem. Na
  širokom ekranu tekst je levo, a list desno u poglavljima 1, 3 i 5, obrnuto u 2 i 4, i list
  menja stranu dok poglavlje odlazi. Na portretnom list stoji ispod teksta: meri se dokle
  tekst svakog poglavlja seže, pa se list pomeri i smanji u preostali prostor (nikad ispod
  0,65 svoje veličine). Na širokim ekranima kockastijim od 16:10 kamera se odmiče.
- **DOM koji prati 3D:** tri papirne etikete stoje uz teme, podnožje i otvor svoda, preko
  `store.anchors`. Otvaraju se na šarki od donje ivice i guraju se od teksta i jedna od druge.
  Bez scene, kad ništa nije pinovano, ili kad na uskom ekranu ispod teksta ostane manje od
  30% visine, iste činjenice stoje kao statičan red etiketa u samom poglavlju.
- **Pravi DOM element upravlja scenom:** `<input type="range">` pakuje Miura list, samo u 2.
  poglavlju; ista vrednost menja oblik, širinu naslova, zvuk pregiba i očitavanje dimenzija
  izračunato iz modela („3.40 × 2.40 × 0.00 m“).
- **Širina naslova prati list:** naslov svakog poglavlja ide od `wdth` 70 (ravan list) do 50
  (presavijen), iz iste vrednosti savijanja koju scena prikazuje
  (`components/HeadlineWidth.tsx`). Gde ravan naslov ne bi stao do margine, njegova najveća
  širina se smanji na onoliko koliko staje.
- **Bacanje aviona:** link za kontakt, osim što otvara mejl, baci složeni avion: izleti duž
  nosa, trenutak prazne stranice, pa se vrati otpozadi (ukupno 3,4 s). Senka nestane pre
  aviona.
- **Preklop stranice:** boja sledeće stranice ulazi kao dijagonalni pregib iz donjeg desnog
  ugla (CSS `clip-path`), sa preklopom jedan ton tamnijim; scena menja boju senke u istom
  rasponu.
- **Mali fiksni slojevi:** kursor savijenog ugla (samo za miš; pravi kursor ostaje) prati
  pokazivač i rasklopi se preko svega što je interaktivno. Kao i preklop stranice, košta samo
  svoj mali sloj, ne ceo ekran.
- **Sadržaj na jednom mestu:** sav tekst u `lib/content.ts`, boje u `app/globals.css` i
  `lib/palette.ts`, pravila izgleda u `docs/ART_DIRECTION.md`.

## 4. Recept za sledeći sajt ovog tipa

1. Izaberi nišu koja daje jedan jak centralni 3D subjekat sa više stanja.
2. Napiši art direkciju i motion jezik pre koda (paleta, fontovi, vizuelni potpis).
3. Postavi temelj: tokeni, store, skrol, canvas, nivoi kvaliteta.
4. Napravi scenu i režiju kamere sa privremenim DOM-om; prvo jedno stanje do kraja, pa ostala.
5. Dodaj poglavlja kao semantički HTML, pa pokret preko njih.
6. Tek onda preloader, kursor, zvuk, rezervni crtež.
7. Na kraju pregledaj svako poglavlje na pet širina i na više visina telefona, sa smanjenim
   kretanjem i dodirom, pa proveri na pravim uređajima.

Pouke sa ovog sajta:

- Glavni tehnički rizik teme biraj tako da ima zatvorenu formulu. Ovde je to bila matematika
  savijanja: samo prosta savijanja i jednoparametarske teselacije, bez solvera.
- Sve što zavisi od skrola neka bude čista funkcija položaja, pa i „pamćenje“: tragovi
  pregiba su tekući maksimum trake savijanja, ne istorija skrola.
- Promenu koja ne sme da se vidi (zamena uzorka, boja poleđine) radi dok je taj deo skriven.
- Kadriranje i raspored teksta rade se zajedno od početka; na portretu neka scena meri gde se
  tekst završava.
- Pinovan ekran ima donju granicu visine: ispod 600 px tekst ne staje, pa je mirna varijanta
  bolja od odsečenog teksta. Proveravaj visine, ne samo širine: 320 × 568 i 375 × 667 su
  otkrili ono što 375 × 812 nije.
- Jedno svojstvo, jedan pisac: `--wdth` naslova piše samo `HeadlineWidth.tsx`, pa se klizač i
  skrol nikad ne sudaraju.

Radi po fazama, jedna faza po sesiji, sa kratkim `docs/SESSION_SUMMARY.md` za primopredaju.

## 5. Identitet ovog sajta: šta sledeći ne sme da ponovi

### Koncept

- **Niša:** origami i papirni inženjering: fiktivni studio koji projektuje šeme pregiba za
  konstrukcije koje putuju ravne, a na mestu se otvaraju u strukturu (skloništa, solarni
  paneli, ambalaža).
- **Brend:** Mountain & Valley (skraćeno M&V), „a folding office“. Ime su dva osnovna pregiba,
  planinski i dolinski. Piše se velikim početnim slovima, nikad samo velikim slovima. Namerno
  lomi formulu prethodna dva brenda (kratka, retka jednosložna imenica velikim slovima).
- **Priča:** ništa se ne dodaje i ništa se ne oduzima; struktura nastaje samo od pregiba.
  Papir pamti: pregib, jednom napravljen, ostaje.
- **Poglavlja:** Start Flat, Pack Small, Stand Up, Stay Creased, Let Go (ravan list prelazi u
  plitak Miura reljef; pakuje se u blok veličine knjige i otvara se; okreće se i diže u
  Yoshimura svod; rasklapa se sa sećanjem na pregibe, savija na pola i na četvrtine i
  osvetljava od pozadi; pet stakato pregiba u papirni avion koji odleti).
- **Glas teksta:** uputstvo za savijanje: drugo lice, imperativ, kratki koraci, suv humor,
  konkretno, nikad prodajno. Na primer: „Take one sheet. Do not cut it. Do not glue it. We
  will know.“ Numerisani koraci su ovde iskreni, jer savijanje zaista jeste niz (i preloader
  je „Step 0“).

### Vizuelni identitet

- **Vizuelni potpis:** ravni, fasete i mat boja. Pregib se vidi kao promena tona preko ravni,
  nikad kao tanka linija. Dve strane lista u dve boje, meke stvarne senke, svetlo kroz papir.
  Bez sjaja, odsjaja, ogledala i tankih linija kao motiva. DOM oblici su pune ravne površine
  oštrih uglova; savijeni ugao je jedini ukras.
- **Paleta:** stranica je list obojenog kartona, a svako poglavlje ima svoj zasićen srednji
  ton. Nema crne: tekst je boja stranice odštampana tamnije, uz kontrast 7:1 ili bolji. Parovi
  stranica / mastilo: fern `#4fbe8a` / `#072315`, mustard `#e3b23c` / `#3a2a05`, rosa
  `#ee9fb6` / `#4a1026`, pulp `#b9b2a4` / `#27221b`, lilac `#b99ae6` / `#25103f`. Lice lista je
  papirno belo `#f6f1e4`, a poleđina nosi boju sledeće stranice.
- **Tipografija:** Anybody (promenljive ose širine 50–150 i težine) za naslove, natpis i sitne
  oznake: naslovi visoki, teški i sabijeni kao nabori (`wdth` 50–70), oznake široke (`wdth`
  125), srednje težine, pisane kao rečenica. Literata (optička veličina) za tekući tekst, kao
  štampano uputstvo. Bez monospace fonta, bez oznaka velikim slovima i bez jedne naglašene
  reči u naslovu.
- **Raspored:** levo poravnato; naslovi veliki i sabijeni preko mreže, tekući tekst u uskoj
  koloni (50–75 znakova). Na širokom ekranu tekst i list dele ekran naizmenično levo-desno; na
  portretu list stoji ispod teksta. Naslovi smeju preko lista, tekući tekst ima oreol. Na
  niskim ekranima i uz smanjeno kretanje tekst klizi preko nepomičnog lista, a zaglavlje
  dobija traku u boji stranice.
- **Centralni objekat:** jedan list papira koji se savija kroz pet stanja (Miura reljef,
  spakovan blok, Yoshimura svod, polovine i četvrtine, papirni avion).
- **Svetlo i render:** sto gledan odozgo, bez postprocessinga: mat papir, meke senke u boji
  mastila, svetlo kroz slojeve, vlakna papira; u 4. poglavlju list protiv svetla.
- **Pokret:** oštar, na šarki. Pregib počinje brzo, staje odlučno i vrati se nekoliko stepeni.
  Nizovi su stakato: pregib, pauza, pregib. Tekst se otvara na šarki od gornje ivice, ne diže
  se iz maske.
- **Potpisni momenti:** preloader je list; klizač koji pakuje list i sabija naslov; papirne
  etikete uz svod; kursor savijenog ugla koji se rasklopi preko linka; boja stranice se menja
  kao dijagonalni pregib preko ekrana; pet pregiba u avion, koji kontakt dugme baci sa
  stranice i vrati.
- **Zvuk:** papir, ne muzika: šum, šuštanje, pregib.

### Prethodni sajtovi, da se ni oni ne ponove

- **SKEIN:** fuzija i stelarator; skoro crna stranica (`#050506`), tekst boje kosti,
  narandžasto-crveni akcenat (`#ff5a1f`) i hladno plava za hladne delove; užarene niti i
  hairline linije; Fraunces (najtanji, sa kurzivom), Instrument Sans i Martian Mono (labele
  velikim slovima); urednička mreža sa mnogo praznog prostora; zrno, vinjeta i bloom; rečnik
  tkanja; poglavlja Thread, Tension, Winding, Ignition, Inside, Yield, Tie-in.
- **TARN:** ferofluid; svetla hladna porcelanska stranica (`#edeff1`), čisto crna i
  ultramarin akcenat (`#2433ff`); ogledalno crna kap (raymarching) i zrnca polja; Archivo i
  Instrument Sans; viskozan pokret, tekst iz maske; kap koja raste, klizač polja koji deblja
  slova, kursor-kap; poglavlja Still, Reach, Crown, Part, Hold, Settle.

Sledeći sajt treba da se razlikuje od sva tri u svemu navedenom: druga niša i priča, drugi
centralni objekat, drugi ton stranice i paleta, drugi fontovi, drugi vizuelni potpis, pokret,
potpisni momenti i glas teksta. Tehnologije i obrasci iz odeljaka 1 do 4 mogu da ostanu isti.
