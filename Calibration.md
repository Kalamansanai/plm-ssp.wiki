(ez most magyar lesz mert igy egyszerubb)

## Mi ez

A kalibracio a detektor kamerakepen vegzett osszetett linearis transzformacio. 

[https://docs.opencv.org/4.x/da/d6e/tutorial_py_geometric_transformations.html](https://docs.opencv.org/4.x/da/d6e/tutorial_py_geometric_transformations.html), Affine Transformation

3 db kulcspontot / koordinatat kap bemenetkent. Minden kulcsponthoz hozzarendelunk egy koordinatat a kimeno kepen. Jelen esetben a hozzarendelt ertek a kep valamelyik sarka.

Pl. egy 640x480 kep eseten:
KP1: (229, 140) -> (0, 0)
KP2: (58, 380) -> (0, 480)
KP3: (540, 18) -> (640, 0)
Ennek eredmenyekepp a KP1 a bal felso sarokba kerul, KP2 a jobb felsobe, KP3 a bal alsoba (a 4. pontra nincs szukseg).

A kulcspontokbol egy transzformacios matrix (tovabbiakban TFM) keszul. 

A kulcspontok jellemzoen a talca sarkai lesznek, a jobb also sarok kivetelevel. A kulcspontokat eloszor a felhasznalo jeloli ki a FE kalibracios feluleten.

Valojaban nem huzzuk ki a talca sarkait a kimeneti kep sarkaiba, mert ez elrontana a keparanyt. Ehelyett a keparanyt megtartjuk. Ehhez egy megfelelo meretu oszlopot a kep jobb oldalan, vagy egy sort a kep aljan kitoltunk feketevel.

A detekcio is a kalibralt kamera kimeneten fut, es a stream is innen szarmazik. A template-eket a kalibralt kepen jeloljuk ki.

A tovabbiakban szukseg lehet a kijelolesek modositasara, ha a talca kamerahoz relativ pozicioja megvaltozik. Erre 2 lehetosegunk van:
 - manualis rekalibracio
 - automatikus rekalibracio

### Auto kalibracio


Auto kalibracio egy QR kod segitsegevel tortenik. A QR kod jellemzoen a talca alatt van elhelyezve. A QR kod pozicioja a talca poziciojahoz kepest NEM valtozhat, ellenkezo esetben az auto kalibracio eredmenye helytelen lesz.

Elofeltetel, hogy a detektor legalabb egyszer beolvassa a QR kodjat, peldaul az elso felhelyezeskor. A DB minden Location-re eltarolja az adott Location-hoz tartozo QR 3 sarkanak kulcspontjain (jobb also kivetelevel), valamint a talca kulcspontjait, ha meg vannak hatarozva. 

Rekalibracio eseten ismet detektaljuk a QR kodot, ezaltal megkapjuk a kulcspontjait. Meghatarozzuk a TFM-et, ami a regi kulcspontokat az uj kulcspontokba transzformalja. Ha a talca eltarolt kulcspontjait matrixszorozzuk a TFM-mel, megkapjuk a talca transzformalt kulcspontjait.

Ez a modszer tamogatja az elfordulast, eltolast, stb., egy bizonyos mertekig (a terbeliseg miatt elofordulhatnak pontatlansagok). 













## Regi implementacio

TODO