## Funkcionális követelmények

## Játékot megelőzően:
- Robot nevének megadása
- Robotcsapatok száma
- Pálya méretének megadása (Szélesség * Magasság)
- 1 Tick hossza (s másodperc)
- Látómező(r hossz)
- Kijáratok száma
- Akadályok száma
- Akadályok eltűntetésének száma (c alkalom)
- Feladatok száma aktívan
- Játék hossza

## Játék közben:
- Térképen a felfedezett részek megjelenítése
- Játékpályán az aktuális játékállás megtekintése
- Cselekvés végrehajtása a megfelelő gombra kattintással
- Csapatok pontjainak megjelenítése
- Aktív feladatok mutatása a hirdetőtáblán
- Az idő lejáratával a játék végének felismerése
- A játék végén új játék indítása vagy kilépés az alkalmazásból
- Kommunikáció leadása csapattársaknak

## Általános:
- Új játék indítása
- Kilépés a játékból
- Adott játék statisztikájának megtekintése
- Szabályok megjelenítése


## Nem funkcionális követelmények

## Termék követelmények:
- Megfelelően implementált algoritmusok alkalmazása, a hardver erőforrásokra való támaszkodás minimális: 
  alacsony memóriaigény, kis tárhelyű alkalmazás
- a szoftver által biztosított funkciók működésének biztosítása, garantált működése. Fellépett hibák esetén 
  azok kezelése és visszajelzés csatolása
- a szoftver által tárolt adatok megfelelő védelme (programoktól és felhasználóktól egyaránt)
- Számítógépes alkalmazás
- Könnyen áttekinthető, barátságos felület

## Menedzselési követelmények:
- A rendszer által igényelt hardver erőforrása minimum, külső alkalmazás 
  használata nem szükséges
- Különleges tudás igénye nélkül is üzemeltethető, mindenki számára 
  üzemeltethető, 6-8 felhasználó számára egyszerre
## Fejlesztési:
- Gitlab használata
- Tesztesetek
- Clean Code
- Megfelelően írt dokumentáció
- C# nyelv, Windows Forms .NET keretrendszer, MVP architektúra
- Objektumorientált paradigma, programtervezési minták

## Külső követelmények:
jogszabályoknak történő megfelelés
etikai kérdések a felhasználók adataival, és azok továbbadásával
szemben
