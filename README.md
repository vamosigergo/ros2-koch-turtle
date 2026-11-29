# Koch-görbe rajzolása ROS 2 Turtlesimben - Féléves feladat közepes szint
A projektben én a Turtlesim-es feladatot csináltam meg, az arányos szabályzóval és a Koch görbével. Amit én megértettem a feladatból: Az arányos szabályzó azért kell, hogy a megjelölt pontokhoz elérjen a teknős. Honnan derülnek ki ezek a pontok? A geometriai logikából, amiben meghatározzuk a fraktál pontjait. Alapvetően ez egy rekurzív algoritmus. 
## A projekt felépítése

| Fájl vagy könyvtár | Feladat |
|---|---|
| `koch_turtle/koch_geometry.py` | A Koch-görbe pontjainak rekurzív előállítása. |
| `koch_turtle/koch_controller.py` | A hópehely célpontjainak összeállítása és a teknős vezérlése. |
| `koch_turtle/__init__.py` | A Python-csomag inicializáló fájlja. |
| `launch/koch.launch.py` | A Turtlesim és a vezérlő közös indítása. |
| `resource/koch_turtle` | A ROS 2 csomagregisztrációhoz használt jelölőfájl. |
| `package.xml` | A csomag adatai és ROS-függőségei. |
| `setup.py` | A Python-csomag telepítési beállításai és belépési pontja. |
| `setup.cfg` | A futtatható belépési pont telepítési helye. |
| `README.md` | A program dokumentációja. |
| `LICENSE` | A projekt licence. |

## Telepítés és build
A `koch_turtle` csomagot a ROS 2 workspace `src` könyvtárába kell
elhelyezni.
A ROS 2 alapkörnyezetének betöltése után be kell lépni a workspace
gyökérkönyvtárába, és építsd fel a csomagot:

```bash
cd ~/ros2_ws
colcon build --packages-select koch_turtle --symlink-install
source install/setup.bash
```
Új terminál megnyitásakor a futtatás előtt ismét be kell tölteni
a szükséges ROS 2 környezetet és a workspace `install/setup.bash`
fájlját.

## Futtatás
A futtatáskor meg kell adni a rendjét a hópehelynek, pl: 
Másodrendű hópehely indítása:

```bash
ros2 launch koch_turtle koch.launch.py order:=2
```

A rendek: 
| Rend | Alakzat | Követendő célpontok száma |
|---|---|---:|
| `0` | Egyenlő oldalú háromszög | 3 |
| `1` | Elsőrendű Koch-hópehely | 12 |
| `2` | Másodrendű Koch-hópehely | 48 |
| `3` | Harmadrendű Koch-hópehely | 192 |
### Geometriai pontok előállítása
A `koch_points(start, end, order)` függvény a megadott kezdőpont
és végpont között állítja elő a Koch-görbe pontjait, bejárási sorrendben.
Nulladik rendnél a függvény csak a szakasz két végpontját adja vissza.
Nagyobb rend esetén a szakaszt három egyenlő részre osztja,
majd a középső harmadot egy egyenlő oldalú háromszög két oldalával
helyettesíti. Az így kapott négy részszakaszra a függvény eggyel kisebb renddel
újra meghívja önmagát. A rekurzió a nulladik rend elérésekor áll meg.
A vezérlő egy 4 koordinátaegység oldalhosszúságú, egyenlő oldalú
háromszög mindhárom oldalára alkalmazza ezt az eljárást.
A követendő célpontok száma `3 × 4^order`.

### A pálya elhelyezése
A vezérlő az első beérkező pozícióüzenet alapján készíti el a pályát.
A teknős aktuális helyzete lesz a háromszög első csúcsa.

Az első oldal a világ pozitív x irányába mutat,
a harmadik csúcs pedig ez alatt helyezkedik el.
Az alakzatot a teknős kezdeti orientációja nem forgatja el.

A célpontlista egyszer készül el. A későbbi pozícióüzenetek
a teknős aktuális helyzetét frissítik.
### A teknős vezérlése
Minden vezérlési lépésben a program:

1. Kiszámítja az aktuális célponttól mért távolságot.
2. Ellenőrzi, hogy a teknős elérte-e a célpontot.
3. Ha még nem érte el, kiszámítja a kívánt haladási irányt és a szöghibát.
4. A hibákból sebességparancsot állít elő.
5. Elért célpont esetén a következő célpontra vált.

A teknős mozgás közben vonalat húz, így a célpontok sorozatos
követésével kirajzolódik a hópehely.
### Arányos szabályozás
A P-szabályozás a `koch_controller.py` fájl `control_step()`
függvényében található.

Az előrehaladási sebesség alapja:

```python
self.k_linear * distance
```
A szögsebesség alapja:

```python
self.k_angular * angle_error
```

A sebességparancsok a pillanatnyi hibával arányosak:
kisebb hibához kisebb sebesség tartozik.
Mindkét parancs maximális sebességgel korlátozott.

Nagy szöghiba esetén a teknős csak fordul.
Előrehaladást akkor engedélyez a vezérlő, ha a szöghiba
abszolút értéke legfeljebb 0,05 radián, körülbelül 2,9 fok.

A szöghiba normalizálása biztosítja, hogy a teknős a rövidebb
fordulási irányt válassza.
## ROS 2 kommunikáció
Az irányok a vezérlő node szempontjából értendők.

| Topic | Üzenettípus | Irány | Szerep |
|---|---|---|---|
| `/turtle1/pose` | `turtlesim/msg/Pose` | Fogadás | A teknős aktuális pozíciója és orientációja. |
| `/turtle1/cmd_vel` | `geometry_msgs/msg/Twist` | Küldés | Előrehaladási és fordulási sebességparancs. |

A vezérlő a `Twist` üzenet `linear.x` és `angular.z` mezőit használja.
