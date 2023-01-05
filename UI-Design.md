# UI Design

Megprobalok kiterni arra, milyen dontesek vezettek a jelenlegi UI kialakitasahoz.

## Regi UI-jal kapcsolatos eszrevetelek

A regi UI egy kezdeti UI specifikacio szerint keszult el, azon kivul nem keszult hozza semmilyen
dokumentacio amire tudnek hivatkozni, ezt bepotolni pedig mar keso. Technikai ertelemben
(szerintem) kulonosebb problema nem volt a technikai megvalositassal, felhasznaloi szempontbol
viszont nem volt kifejezetten logikus a kialakitasa.

Az UI tobb kulonbozo kepernyore volt bontva, amelyek kozott egy kozponti menun keresztul tudtunk
navigalni. Ezzel alapveto problema nincs, viszont a leggyakoribb workflow-k eseten (pl. Task
futtatasa adott Location-on, majd az eredmenyek megjelenitese) az alabbi muveletekre volt
szukseg:
     
1. Locations kepernyo: company hierarchia lenyitasa, megfelelo Line kivasztasa
2. CAA emulator kepernyo: Location kivalasztasa, melynek Task-jat szeretnenk futtatni, majd a
    Task elinditasa
3. Devices kepernyo: Location-hoz tartozo detektortol erkezo stream megjelenitese
4. Events kepernyo: Task lefutasa utan az eredmenyek megjelenitese

Osszesen 4 kulonbozo fokepernyore kellett elnavigalnunk, hogy egy nem kifejezetten osszetett
muveletet veghezvigyunk. Az volt a tapasztalatom hogy felhasznaloi oldalrol ez akadalyt jelentett.

Emellett a fobb entitasok (Event, Task, Detector) tipusuk szerint kulon-kulon tablazatokba voltak
gyujtve, amik egy-egy fokepernyon foglaltak helyet (Events, Tasks, Detectors). A tablazatok
rendezhetok voltak az entitasok egyes parameterei szerint, de az entitasok egymasrautaltsaga nem
volt kihasznalva, pl. egy Task adott lefutasahoz kapcsolodo Event-ek nem voltak kilistazhatok.

## Uj UI tervezesenek szempontjai

A legfobb szempont az volt, hogy a gyakori workflow-k altal tartalmazott muveletek elvegzese a
leheto legkevesebb koztes navigaciot igenyelje, es az egymashoz szorosan kapcsolodo adatok legyenek
egymashoz a leheto legkozelebb. 

A fenti pelda lefutasa a kovetkezokeppen alakulna az uj UI-on:

1. Company Hierarchy kepernyo: company hierarchia lenyitasa, megfelelo Station kivalasztasa
    - atiranyitas a Dashboard kepernyore
2. Dashboard kepernyo:
    - Location kivalasztasa
    - Task kivalasztasa, elinditasa egy legordulo menubol (idokozben az adatmodell nemileg valtozott, immar egy
      Location nem csak 1, hanem tetszoleges szamu Task-ot ismerhet)
    - Stream megjelenitese
    - eredmenyek megjelenitese

Mivel a 2. lepesben ugyanazon a kepernyon maradhatunk, lehetosegunk van parhuzamosan megjeleniteni
a streamet es a Task futasa soran keletkezett esemenyeket, anelkul hogy a felhasznalonak kulonbozo
fokepernyok kozott kellene ugralnia. 

Felismerheto, hogy a fenti szituacioban a dashboard kepernyon megjelenitett adatok kozott szoros a
kapcsolat:
 - Location, illetve a hozza csatlakoztatott Detector adatai
 - Location altal ismert Task-ok listaja + Task futtatashoz szukseges kezelofelulet
 - Location stream kimenete + kezelesehez szukseges kezelofelulet
 - Task futasa soran a kovetkezo lepes(ek) indikalasa, es az adott Task futtatas soran letrejott esemenyek listaja
