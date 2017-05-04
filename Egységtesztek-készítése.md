EquateGraphs:
A teszt minden lehetséges elágazásán végig mentem, és az elvárt eredményt kaptam.
100%-os kód lefedettséggel nem találtam hibát.

EdgeListGraph:
Az osztály propertyjei helyesen működnek.
Ha Edge az él, akkor az osztály úgy működik mintha allowParalelEdges üzemmódban lenne, kivétel ha ugyan azzon referenciájó edge-t akarnánk berakni.
EquateablEdgenél úgy működik mintha nem lehetne párhuzamos éleket berakni.
Az allowParalelEdges paraméter nem csinál semmit, csak a clone függvényben van olvasva.
A Contains függvény EquatableEdge-nél az elvárt módon működik, míg Edge-nél referencia szerint nézi.
Ezen felül a GetVertexCounts függvény hibát dobott, ezt sikerült kijavítani.
Az osztály további tesztelését föladtam, így is rengeteg hibát találtam amit nem bírok kijavítani.

STaggedEdgeTest:
Minden property helyesen működik, a tag változtató event tényleg csak akkor fut le, amikor megváltozik a tag, a property felül írása ugyan azzal nem váltja ki az eventet. 