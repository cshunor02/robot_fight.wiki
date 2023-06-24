## Játék lényege

A játék célja röviden, hogy robotokkal kockákból minél több építményt kell összeállítani meghatározott formában, és a pályáról eltávolítani. A robotok csapatban dolgoznak. Egyszerre egy vagy több robotcsapat is lehet a pályán. A robotok felismerik, hogy egy csapatban vannak (pl. azonos megjelenés/szín), és felismerik, hogy a saját csapatbéli robot a csapat melyik tagja (pl. sorszám). A robotokat emberi játékosok irányítják, tipikusan egy ember egy robotot.

**A robotok egy n × m méretű négyzethálóba szervezett cellákból álló pályán dolgoznak**. A pályán egy cella tartalma lehet vagy valamilyen színű kocka, vagy egy akadály, vagy egy robot, vagy kijárat, vagy pedig üres lehet. A kijárat olyan, mint az üres cella, de csak a pálya valamelyik szélső cellájában lehet. A játék diszkrét lépésekben történik.

A robotoknak s másodperc áll rendelkezésre ahhoz, hogy valamilyen művelet végzését kezdeményezzék, ami az s másodperc eltelte után végrehajtódik. Ha egy robot az s másodperc alatt nem kezdeményez műveletet, akkor abban a körben nem csinál semmit.

## Robotok

A robotok nem ismerik a teljes pályát, és mindig csak a tőlük r Manhattan távolságon belül levő cellák tartalmát érzékelik. A robotok a kockákat akkor tudják mozgatni, ha előtte rákapcsolódtak. Rákapcsolódás után a robotok akkor tudnak a kockától függetlenül mozogni, ha előtte lekapcsolódnak a kockáról. A kockákat egymáshoz is lehet kapcsolni, és akkor az összekapcsolt kockák együtt mozgathatóak.

Ha egy kockára, vagy kockacsoportra több robot is rákapcsolódott, és mindegyik rákacsolódott robot ugyanabba az irányba akar menni, és nem ütközik akadályba, akkor az egész „karaván” együtt mozog az adott irányba. Ha az így összekapcsolódott robotok különböző irányokba akarnak menni, akkor a „karaván” nem mozdul.

## Pálya

A pálya széle zárt, csak néhány helyen van rajta kijárat, ahol a robotok ki tudnak vinni kockákat, de a robotok maguk nem tudnak kimenni. Ha a robot egy kijárat cellára áll úgy, hogy a kockákat a pályán kívülre viszi, majd lekapcsolódik a kockákról, akkor a kockák „eltűnnek” és utána nem akadályozzák a kijáratot. A kockák „eltüntetéséért” jutalompontok járnak a lentebbiekben meghatározott módon.

## Akadályok / kockák

Az akadályokon és a kockákon a robotok nem tudnak átmenni, de egy cellából az akadályt vagy a kockát el tudják takarítani, ha egymás után c alkalommal tisztítási műveletet hajtanak végre rajta. Ekkor a cella üres lesz, és a robot oda tud lépni. Ha egy robothoz hozzá van kapcsolva valami, akkor a hozzá kapcsolt dolgoknak is üres cellákon kell mozogni.

## Játékbeli feladatok

Időnként feladatok jelennek meg egy hirdetőtáblán, amit minden robot lát. A feladatnak van neve, határideje, jutalompontja, és specifikációja. A határidő az a játékkör, ameddig teljesíteni lehet a feladatot, akár többször is. Határidőn belüli teljesítésért a robotcsapat megkapja a jutalompontokat. A feladat specifikációja egy maximum k darab kockából álló kockaépítmény: milyen színű kockáknak a robothoz képest milyen relatív pozícióban kell összekapcsolva lennie.

A feladatot akkor teljesíti egy robot, ha egy specifikáció szerint összeállított kockaépítményt a pályán kívülre visz egy kijáraton állva, és ott lekapcsolódik róluk. A fenti példa szerinti feladatot csak a pálya alsó szélén lehet teljesíteni, mert csak ott tudja a robot ilyen állásban a pályán kívülre tenni ilyen elhelyezkedésben. A feladatok a határidőig végig láthatóak a hirdetőtáblán, utána eltűnnek onnan.

## Kommunikáció

A robotok minden műveletvégzés után észlelik a környezetüket. A robotok és a robotokat irányító játékosok tudnak egymásnak üzenetet küldeni. Mondjuk úgy, hogymindenki látja az üzeneteket, de valamelyik csapattársat is megszólíthatják pl. sorszáma alapján. De lehet, hogy a lentebbiekben szereplő részfeladat leírások szerint kommunikálnak.

## Pálya felépítése / elhelyezkedés

A játék kezdetén a robotok valamilyen véletlenszerű elhelyezkedésben vannak, és a robotok nem tudják hol vannak, és mindvégig csak az észlelésük alapján kapnak információt. A kijáratok, a kockák és az akadályok is valamilyen véletlenszerű elhelyezkedésben vannak az induláskor. A játék x lépésig tart.

A robotokat irányító játékosok sem látják a teljes pályát, csak azt látják, amit a saját robotjuk észlel, illetve esetleg azt, amit a robotjuk a korábbi észlelései alapján eltárolt, ha eltárolt. A robotok a csapattársaik pozícióját sem tudják mindaddig, amíg nem észlelik egymást, és utána is csak akkor tudhatják a látott csapattársak relatív pozícióját, ha folyamatosan tájékoztatják egymást a relatív mozgásaikról.

## Irányítás / szerepek

A robotokat irányító játékosok valamilyen ügyes, könnyen használható (grafikus) interfészen keresztül tudják a robotjukat irányítani.

A teljes pályát csak a „játékvezető” és a „közönség” láthatja, ha akarja. A teljes játékot esetleg lehet naplózni későbbi visszanézés céljából.

## Bónusz feladatok

- **Egyszerű térkép megjelenítés a játékosok számára**: A robot eltárolja a már felfedezett részeket, és azokat mutatja egy térképen a játokosnak. Ha a korábban észlelt részen változás történt időközben, akkor azt újabb észleléskor frissíti.
- **Közös térkép megjelenítés a játékosok számára**: A robot az egyszerű térképet kiegészíti a már beazonosított csapattársak által észlelt információkkal. A pálya határainak felismerése és megjelenítése
- **Kommunikációs módszer**: Egy chat ablakon keresztül tudnak kommunikálni, ahol meg tudod adni, hogy a te robotod jelenleg melyik feladatot csinálja és milyen színű kockára lenne szükséged az elvégzéséhez.
- **Hálózati megvalósítás**: Van lehetőség a játékot két kliens számítógépen hálózaton játszani. A játéklogikát valamelyik kliens biztosítja.
- **Képességek**: Véletlenszerű időközönként 2 esemény szokott bekövetkezni a pályán:
  * **Shuffle**: A dobozok és az akadályok véletlenszerűen áthelyeződnek a pálya területén
  * **When the rain begins to fall**: a pálya 10%-án véletlenszerűen akadályok fognak megjelenni
  * Illetve van egy képesség, amit a pályán tudsz felvenni és ezt a robot kapja meg felszedés után. ez a **Freeze** nevezetű képesség, ami x ideig leblokkolja egy robot mozgását/cselekvését a kommunikáción kívül 1 távolságon belül.