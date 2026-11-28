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
