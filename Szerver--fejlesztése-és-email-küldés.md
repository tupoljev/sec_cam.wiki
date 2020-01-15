# Szerver fejlesztése
Alapjáraton jól működött a szerver, de szerettünk volna hozzátenni egy **felhasználói felületet**, hogy barátságosabban működjön a script. Ehhez a **TKinter** modul segített hozzá. Létre kellett hozni külön osztályokat is. Szálkezelés is megvalósul a szerverben, ugyanis ez biztosítja azt, hogy a szerver indítása után egy gombra kattintás ne "fagyassza meg" az egész programot.
A későbbiekben hozzáadtuk a "_Stop server_" gombot is a felülethez, hogy bármikor leállíthassuk a szervert. Ennek annyi hátránya van, hogy a megállított szál által foglalt memória nem szabadul fel, így újraindítani csak akkor lehet a szervert, ha a programból kilépünk és újraindítjuk.

# Email küldés
Az _indítás_ és a _kilépés_ beprogramozása után hozzáadtunk egy email küldő részt is a szerverhez. Kizárólag csak _gmail_ fiókkal lehet elküldeni a pictures mappa jpg fájljait, amelyhez a program forráskódján belül kell megadni a _felhasználónevet_ és a _jelszót_. A szoftver indítása után csak be kell gépelni azon emailcímet, ahova küldeni szeretnénk a képeket és rányomnia a "_Send Pictures_" gombra.
