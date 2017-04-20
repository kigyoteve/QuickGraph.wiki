Mivel a projekt C#-ban íródott, ezért a felsoroltakból csak három eszközzel próbálkoztunk: 
* SonarQube

A SonarQube-ot sikerült beüzemelni és lefuttatni példa projekteken, de nem működött a QuickGraph-on.
* VS Code Analyser

Ezt lefuttatva összesen ~2700 hibát talált, amelyeket tovább szűrtünk.
* Coverity Scan

Sikerült lefuttatni az ellenőrzést, 21 hibát talált. Az eredményeket viszont nem mutatja, amíg nem ellenőrízték a projektet, ezért ezekkel nem tudtunk foglalkozni.

---
A VS Code Analyser által jelzett hibák javítottuk, de előtte a listából kiszűrtük azokat a hibákat, amelyek nem a C#-os alap projektre vonatkoztak, illetve azokat, amelyek nem voltak jelentősek. Ilyenek voltak például a helyesírási hibák, és a rövid változónevek. Ezzel a hibák listáját leszűkítettük 320-ra.

A 320 hibát ketté osztottuk és mindketten kijavítottuk a felét. Sok helyen előfordult olyan, hogy a hibát nem lehetett kijavítani fordítási hiba nélkül, illetve olyan is, hogy nem volt hiba, csak nem érzékelte az ellenőrző. Ilyen volt például a null ellenőrzés, ami a Contract.require(param != null); függvényel volt megoldva.