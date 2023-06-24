| AS A PLAYER |  |  |
|-------------|--|--|
| VÁRAKOZÁS | GIVEN | az előző kör befejeződött (ami x mp – es volt) |
|  | WHEN | a játékos a „VÁRAKOZÁS” gombra kattint, vagy a játékos a kör első x mp-e alatt nem választ ki semmilyen opciót |
|  | THEN | az adott körben a robot már nem csinál semmit |
| MOZGÁS | GIVEN | az előző kör befejeződött (ami x mp – es volt) |
|  | WHEN | a játékos a kör első x mp – ben a „MOZGÁS \_ FELÉ” gombra kattint, ahol _\__ helyén lehet É, D, K, NY |
|  | THEN | ha a robot és csatolmányának minden tagja az adott irányba mozogva üres mezőre érkezne, továbbá, amennyiben a robot csatolmányára más robot is rá van csatlakozva, és ő is ugyanabba az irányba szeretne menni (ezt ő is megadta a kör első x mp – ben), és ő is üres mezőre érkezne, abban az esetben a mozgás megtörténik, különben nem történik semmi |
| RÁKAPCSOLÓDÁS EGY KOCKÁRA | GIVEN | az előző kör befejeződött (ami x mp – es volt) |
|  | WHEN | a játékos a kör első x mp – ben a „RÁKAPCSOLÓDÁS \_ - I KOCKÁRA” gombra kattint, ahol \_ helyén lehet É, D, K, NY |
|  | THEN | amennyiben egy mezővel arrébb, a megadott irányban, van kocka, és a robot még nem kapcsolódott rá erre, a robot rákapcsolódik a kockára, különben nem történik semmi |
| LEKAPCSOLÓDÁS EGY KOCKÁRÓL | GIVEN | az előző kör befejeződött (ami x mp – es volt) |
|  | WHEN | a játékos a kör első x mp – ben a „LEKAPCSOLÓDÁS _\__ - I KOCKÁRA” gombra kattint, ahol \_ helyén lehet É, D, K, NY |
|  | THEN | amennyiben egy mezővel arrébb, a megadott irányban, van olyan kocka, amivel a robot össze van kapcsolva, a robot lekapcsolódik erről, különben nem történik semmi |
| KÉT KOCKA ÖSSZEKAPCSOLÁSA | GIVEN | az előző kör befejeződött (ami x mp – es volt) |
|  | WHEN | a ját ékos a kör első x mp – ben az „ÖSSZEKAPCSOLÁS - \_ - I KOCKA” gombra kattint, ahol \_ helyén lehet É, D, K, NY |
|  | THEN | amennyiben a robot a 2 relatív koordinátával megadott kockát össze akarja kapcsolni, és egy ugyanabban a csapatban lévő játékos robotja is összeakar kapcsolni egy, ezen kockával élszomszédos mezőn lévő kockát, továbbá a kockák összekapcsolásának igényét mindkét játékos a kör első x mp – ben jelzi, abban az esetben az összekapcsolás megtörténik, különben nem történik semmi |
| KÉT KOCKA SZÉTKAPCSOLÁSA | GIVEN | az előző kör befejeződött (ami x mp – es volt) |
|  | WHEN | a ját ékos a kör első x mp – ben a „SZÉTKAPCSOLÁS - \_ - I KOCKA” gombra kattint, ahol \_ helyén lehet É, D, K, NY |
|  | THEN | amennyiben a robot egy 2 relatív koordinátával megadott kockát le akar választani egy másik kockáról , és egy vele egy csapatban lévő robot is ugyanezt akarja tenni, ahol az általuk kiválasztott kockák élszomszédosak, és össze vannak kapcsolva, akkor a két kocka szétkapcsolódik, különben nem történik semmi |
| TISZTÍTÁS | GIVEN | az előző kör befejeződött (ami x mp – es volt) |
|  | WHEN | a játékos a kör első x mp – ben a „TISZTÍTÁS - \_ _-_ I MEZŐ” gombra kattint, ahol _\_ helyén lehet É, D, K, NY |
|  | THEN | amennyiben az adott helyen van akadály, abban az esetben annak életereje eggyel csökken, és ha életereje 0 lett, akkor az akadály eltűnik a pályáról |
| FORGÁS | GIVEN | az előző kör befejeződött (ami x mp – es volt) |
|  | WHEN | a játékos a kör első x mp – ben a „FORGÁS \_” gombra kattint, ahol  \_ helyén lehet BALRA, JOBBRA |
|  | THEN | a robot az adott irányba forog, ha nincs csatolmánya, amennyiben van, csak akkor forog az adott irányba, ha a csatolmányai a forgás után üres mezőre érkeznének – a forgás közben a csatolmányok úgy forognak, mintha nem a pályán, hanem a pálya fölött forognának |
| LEVELEZÉS A CSAPATTÁRSAKKAL | GIVEN | a játék elkezdődött |
|  | WHEN | a játékos levelezőfalán elhelyezett chatboxra küldünk valamit |
|  | THEN | a levél megjelenik a csapat levelezőfalán |

| AS A COACH |  |  |
|------------|--|--|
| FELADATOT KÜLD AZ ÖSSZES CSAPATNAK | GIVEN | egy kör befejeződött, másik kör kezdődik / játék elkezdődik |
|  | WHEN | egy randomgenerátor egy olyan számot generál, hogy a játékvezetőnek ki kell küldenie az összes csapatnak egy feladatot – ugyanazt a feladatot |
|  | THEN | a játékvezető kiválaszt egy feladatot a játék feladatbázisából, és elküldi minden játékosnak, a feladatmegjelenítő panelükre |
| TELJESÍTETT FELADATRA MEGADJA A PONTOT | GIVEN | egy kör befejeződött |
|  | WHEN | egy csapat – elsőként – teljesített egy feladatot |
|  | THEN | a játékvezető megnöveli a csapat pontszámát, a feladat pontszámának értékével |

