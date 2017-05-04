A feladatot OpenCover és codecov.io-val oldottuk meg. A codecov.io-ra fel kell tölteni az OpenCover futtatása során generálódott XML fájlt, amit feldolgoz és megjelenít grafikusan a githubról vett forráskóddal együtt.

Az OpenCover futtatásához a következő parancsot használtuk:
```
.\packages\OpenCover.4.6.519\tools\OpenCover.Console.exe -register:user -target:"C:\Program Files (x86)\Microsoft Visual 
Studio 14.0\Common7\IDE\MSTest.exe" -targetargs:"/noresults /noisolation 
/testcontainer:""C:\projects\quickgraph\tests\QuickGraph.Tests\bin\Release\YC.QuickGraph.Tests.dll" -filter:"+
[*.QuickGraph]*  -[*]*.Properties.* -[*.Tests]*" -excludebyattribute:*.ExcludeFromCodeCoverage* -hideskipped:All -
output:.\MyProject_coverage.xml
```
A lefedettségben csak a QuickGraph projekt fájlait nézzűk, és külön ki vannak zárva a tesztfájlok.
Az így generált xml-t egy shell szkripttel fel töltöttük a codecov.io-ra.

A code coverage frissítését integráltuk az AppVeyor buildbe, így minden push frissíti a lefedettséget. Ehhez az appveyor config fájlába a test_script lépésben lefuttatjuk az OpenCover parancsot, majd a pip-pel feltelepítjük a codecov szkriptjét, ami feltölti a lefedettséget.

A tesztírás során 41%-ról 45%-ra bővítettük a lefedettséget.