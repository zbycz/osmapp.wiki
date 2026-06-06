
# experiment - asynchronní load centeru

Mrkni na načítání dat fetchFeature -> fetchFeatureWithCenter -> getElementsAndCenter, pro way a relation fetchujeme osm element (getOsmPromise) a pak ještě z overpassu center.

Chtěl bych prozkoumat možnost asynchroního načtení center pointu. Tedy aby se feature vyrenderovala normálně ve FeaturePanel, a až potom, nebo ideálně nějak paralelně, aby se začal fetchovat ten center. A až bude hotový, aby se vykonalo vycentrování mapy, případný update location.hash a zobrazení featureMarker.

Často tam je tuším memo nebo key přes osm id (getReactKey()), takže to by se muselo nějak předělat, aby se to invalidovalo s donačtením centeru.