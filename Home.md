# Raspberry Pi mint megfigyelő kamerarendszer projekt
A projekthez szükséges _hardvert_ internetről rendeltük meg. _Szoftvernek_ a **raspbiant** választottuk a Pi-hez. Az asztali gépen, amin a projekt készül, **Linux** operációs rendszer fut szóval a választás adott volt. A Pi netkábel segítségével jut internethez. A **Python 3** programnyelvet használjuk, hogy egy müködő biztonsági kamerát tudjunk készíteni a **Raspberry**-ből.

Hogy működő kapcsolatot tudjunk létesíteni a gép és az eszköz között, írni kellett 1-1 python programot. Egyiket
a gépen - ez lesz a **szerver** -, másikat - a **kliens**t- a Pi-n kell futtatni.
Először csak kezdetlegesen csak írtuk meg a programokat, hogy a kapcsolat létrejöjjön. Ehhez szükség volt a **Pillow**, ill. a **matplotlib modulok** utólagos telepítésére szerver oldalról.

A **szerver** indításkor létrehoz egy **socketet**, amelyre később a kliens tud csatlakozni. Miután ez megtörtént, fogadja folyamatosan a képek forráskódját byteokban. A Pillow és matplotlib modulok segítenek a megjelenítésben. Előbbi képeket "nyit" meg, utóbbi pedig a kirajzolást és a képek mentését teszi lehetővé.

A **kliens** semmi egyebet nem csinál csatlakozás után, minthogy létrehoz egy _Picamera_ objektumot és ennek segítségével végzi el a műveleteit.
Alapból 640x480 felbontású képet küld és vertikálisan tükröz, hogy könnyebben lehessen szemléltetni a kamera működését. Egy új _io.Bytes_ objektum létrehozása is történik inicializáláskor, amely abban segít, hogy a folyamatosan továbbküldött fényképek forráskódját byte-okká alakítsuk. Ezt a szerver fogja majd magának fogadás után visszaalakítani.
Elrejtettünk egy rejtett időzítőt is, amellyel meg lehet adni, mennyi ideig küldjön képet a kamera a szervernek. (Ezt a részt kikommenteltük)