# Company Hierarchy kepernyo implementacios reszletei

(tovabbiakban "CH" az egyszeruseg kedveert)

![Company Hierarchy kepernyo](https://github.com/anguaive/plm-ssp/blob/master/docs/ch.png "Company hierarchy kepernyo")

A vallalat gyartasi infrastrukturaja egy hierarchikus strukturaba rendezheto, melynek szintjei:
 
 1. Site (telephely)
 2. OPU (operational unit)
 3. Line (szerelosor)
 4. Station (szereloallomas)
 5. Location (hely a szereloallomason, ahova detektor rogzitheto)

Ilyen hierarchikus strukturat abrazolhatunk egy fajlkezelo-szeru feluleten (macOS Finder volt az
inspiracio). A szinteket oszlopokra (listakra) kepezzuk le. Egy listaelem megnyitasakor a kovetkezo oszlopban
a hierarchiaban a megnyitott listaelem alarendelt elemei jelennek meg. Erre kivetel a legutolso
(Station) szint. Egy Station-re valo kattintashoz az alkalmazas atiranyitja a felhasznalot a
Station-hoz tartozo Dashboard feluletre. Location-ok nem jelennek meg a CH feluleten, a veluk
kapcsolatos muveletek a Dashboard-ra kerultek.

A felhasznalo altal elvegezheto muveletek a kovetkezok:

 - uj elem letrehozasa barmely szinten
 - meglevo elem atnevezese barmely szinten
 - meglevo elem torlese barmely szinten 
 - hierarchia navigalasa

## Komponensek

Mivel a CH feluleten megjelenitett szintek elemeinek strukturaja a szinttol fuggetlenul azonos (id,
name, children), a felulet viszonylag egyertelmuen lekepezheto az alabbi komponensekre:

 - `CompanyHierarchyNode`: a CH egy eleme
 - `CompanyHierarchyLevel`: a CH egy szintje, amely elemeket tartalmaz
 - `CompanyHierarchy`: a root komponens, amely szinteket tartalmaz

Nem lett volna erdemes a kulonbozo szintekhez, illetve a kulonbozo szinteken levo elemekhez
kulon-kulon komponenseket letrehozni (pl. CHLineLevel, CHStationLevel, CHSiteNode, etc.), mert a
tartalmazott kod nagy resze megegyezett volna a kulonbozo szintek kozott.

A routing konfiguracio szerint a `/hierarchy` utvonalra navigalaskor a `CompanyHierarchy` komponens
jelenik meg.

## Implementacio

### Szintek megjelenitese

Mivel kulonbozo szinten elhelyezkedo elemek lekerdezesekor, hozzadasakor, modositasakor es
torlesekor mas-mas API endpointokat kell hivnunk, a Level komponenseknek szukseguk van kiegeszito
informaciora, amelyeket szukseg eseten tovabbithatnak propkent a tartalmazott Node-oknak. Ez
(legalabb) ketfelekepp megoldhato:

 1. A root-on belul "kezzel" hozzuk letre a Level komponenseket, es "kezzel" kotjuk be a megfelelo
    propokat:

```ts
    return (
	<...>
	    <CHLevel label="Site" addFn={...} getFn={...} renameFn={...} deleteFn={...} />
	    <CHLevel label="Site" addFn={...} getFn={...} renameFn={...} deleteFn={...} />
	    <CHLevel label="Site" addFn={...} getFn={...} renameFn={...} deleteFn={...} />
	    <CHLevel label="Site" addFn={...} getFn={...} renameFn={...} deleteFn={...} />
	</...>
    )
```

 2. Letrehozunk egy listat, melynek elemei a CH szinteknek szukseges plusz adatot tartalmazzak,
    majd ezt a listat map-oljuk a root komponensen belul:

```ts
    /* somewhere */
    const descriptors = [
	{ label: "Site", addFn: ..., getFn: ..., renameFn: ..., deleteFn: ... },
	{ ... },
	...
    ]

    /* in the root component */
    
    return (
	<...>
	    {descriptors.map(d => (
		<CHLevel 
		    label={d.label} 
		    addFn={d.addFn} 
		    getFn={d.getFn} 
		    renameFn={d.renameFn} 
		    deleteFn={d.deleteFn} />
	    ))}
	</...>
    )
```

Mindket megoldas tokeletesen megfelel, en a masodikat alkalmaztam. (aside: lehet ervelni amellett
hogy az 1. megkozelites megserti az OCP elvet, mivel a komponens nem egeszitheto ki uj szintekkel
anelkul, hogy a forraskodjat ne modositanank... ebben az esetben ez kulonosebben nem szamit)

### CH Provider

Mielott attertem volna React Router 6.4-re a korabban ismert 4.x verziorol, jelentosen tobb
figyelmet kellett forditanom a CH kepernyon az allapotkezelesre. Az allapot osszetettsege, illetve
az allapotmodosito logika osszetettsege elerte azt a szintet, hogy indokoltnak tartottam az
allapotot reducer-be kiszervezni. Utana az allapotot es a `dispatch` fuggvenyt egy React context-be
helyeztem, hogy a reducer tetszoleges helyrol es melysegbol elerheto legyen.

Ezt a masineriat, plusz az elozo pelda `descriptors` listajat a `companyHierarchyProvider.tsx` fajl
tartalmazza.

A RR 6.4. Data API miatt a manualis allapotkezeles leegyszerusodott, de a reducert megtartottam.

### RR allapotkezeles

Azt, hogy a hierarchia mely szintjein mely elemek vannak kivalasztva, az alabbi modon jelolhetjuk:

```
siteId.opuId.lineId.stationId
```

ahol siteId a jelenleg kivalasztott Site ID-ja, es igy tovabb. Az ID-k pontokkal vannak elvalasztva.
Ha a hierarchia csak reszben van kibontva, az utolso kivalasztott szintnel megallunk (pl. ha nincs
Line kivalasztva, a reprezentacio `siteId.opuId`-ra rovidul).

Ezt a stringet minden navigacio utan ujraszamithatjuk, es elhelyezhetjuk az URL-ben query
stringkent. Ennek koszonhetoen a navigaciok bekerulnek a browser history-ba, es a browser
back/forward nyilaival visszaugorhatunk az elozo/kovetkezo allapotra. 

Ha ez megvalosult, erdemes a konzisztencia kedveert megoldani azt, hogy ha a felhasznalo manualisan
atirja az URL-ben a kivalasztott ID-ket, a komponens mount-olasakor kerdezzuk le a megfelelo ID-ju
szinteket, es jelenitsuk meg az elvart adatokat. Ez lathato a `CompanyHierarchy` `loader`
fuggvenyeben:

```ts
export async function loader({ request }: { request: Request }) {
    const url = new URL(request.url);
    const selectedIdsString = url.searchParams.get("sel");
    let highestShownLevel = 0;

    const nodes = Array(chLevelDescriptors.length).fill([]);

    // We always have to load Sites regardless of what nodes are selected
    nodes[Level.Site] = await chLevelDescriptors[Level.Site]!.getFn();

    let selectedIds = decodeSelectedIds(selectedIdsString);

    if (selectedIds !== null) {
        // Load levels and select nodes below Site according to selectedIds
        for (let i = Level.OPU; i < Level.Location; i++) {
            const id = selectedIds[i - 1];

            if (id === undefined || id === null || isNaN(id)) break;

            try {
                nodes[i] = await chLevelDescriptors[i]!.getFn(id);
                highestShownLevel += 1;
            } catch (ex) {
                // If a node cannot be selected (because it doesn't exist), we need to:
                //  - only select up until the *previous* level
                //  - update the search string to reflect this
                selectedIds = selectedIds.slice(0, i - 1);
                const slicedSelectedIds = encodeSelectedIds(selectedIds);
                return redirect("/hierarchy?sel=" + slicedSelectedIds);
            }
        }
    }

    return { nodes, selectedIds, highestShownLevel };
}
```

A query string a `sel` nevet viseli.

Mivel a Site-okat minden esetben ki szeretnenk listazni, a kivalasztott ID-knek itt nincs
jelentosege.

```ts
// We always have to load Sites regardless of what nodes are selected
nodes[Level.Site] = await chLevelDescriptors[Level.Site]!.getFn();
```

---

Mikor egy elemet kivalasztunk, a `CompanyHierarchyNode` komponens egy `Select` action-t
dispatch-el. Ez az action felelos a query string frissen tartasaert. 

```ts
/* in CompanyHierarchyNode.tsx */

const onClick = () => {
    dispatch({ 
	    type: "Select", 
	    level: level, 
	    id: node.id, 
	    submitFn: submit, 
	    navFn: navigate 
    });
};
```

```ts
/* in companyHierarchyProvider.tsx */

function reducer(state: State, action: Action): State {
    switch (action.type) {
	// ...
        case "Select": {
            const newState = { ...state };

	    // When clicking on a selected node, the node is "deactivated"
            const sameIdSelected =
                state.selectedIds[action.level] === action.id && 
		action.level !== Level.Station;

            newState.highestShownLevel = sameIdSelected
                ? action.level
                : Math.min(action.level + 1, descriptors.length);
            newState.selectedIds[action.level] = sameIdSelected ? null : action.id;

	    // Reset the selections on levels below the level we clicked 
	    (e.g. when clicking on a Site when the tree is fully open)
            for (let i = action.level + 1; i < descriptors.length; i++) {
                newState.selectedIds[i] = null;
            }

            if (action.level < Level.Station) {
                let formData = new FormData();
                formData.append("sel", encodeSelectedIds(newState.selectedIds));
                action.submitFn!(formData);
            } else if (action.level === Level.Station) {
                action.navFn!("/dashboard/" + action.id);
            } else if (action.level === Level.Location) {
                if (sameIdSelected) {
                    action.navFn!("../..", { relative: "path" });
                } else {
                    action.navFn!("location/" + action.id.toString());
                }
            }

            return newState;
        }
	// ...
    }
}
```

(aside: a leirt funkcionalitas nemileg egyszerubb formaban megjelenik a React Router
6.4. hivatalos tutorialjaban; ott egy beviteli mezo erteket kovetik egy query stringben)

### Layout

Szeretnenk, hogy az egyes oszlopok listai kulon-kulon is gorgethetoek legyenek. Ezt nemi styling
fekete magiaval erhetjuk el. Lecsupaszitva:

```ts
/* in CompanyHierarchyLevel.tsx */

<Box sx={{ display: "flex", flexGrow: 1, height: 0 }}>
    <List
	sx={{ height: "100%", overflowY: "auto", flex: 1 }}
	hidden={level > state.highestShownLevel}
    >
	/* individual list items containing CH Nodes */
    </List>
</Box>
```

A `Box` egy vertikalis flexboxban helyezkedik el. Elozo testvere egy `Typography`, amely az oszlop
label-t jeleniti meg. A `Box`-on a `flexGrow: 1`, illetve a `List`-en a `height: '100%'` hatasara a
lista a szulo maradek magassagat ki fogja tolteni. 

Furcsanak tunhet a `Box`-on a `height: 0` attributum. Ez nyilvanvalo suletlenseg, hiszen nem
ha egy element magassaga 0, az azt jelenti, hogy gyakorlatilag lathatatlan lesz, ugye? Ebben az
esetben ez nem igy mukodik. Ha a `height: 0` attributumot elhagyjuk, akkor a `height` erteke
visszaall a default ertekere, ami `auto`. Ez azt jelenti, hogy az element annyi vertikalis helyet
fog elfoglalni, amennyi helyre a gyerekeinek szuksege van. Emiatt maga a root element is novekedni
fog, es nem a lista lesz gorgetheto, hanem az egesz kepernyo.

A `height: 0` az element magassagat 0-ra allitja. A `flexGrow: 1` ezt felulirja, es a listanak
odaadja a szulo rendelkezesre allo vertikalis magassagat. Ezen a ponton azonban a lista `Box`
gyerekeinek osszeadott magassaga nincs hatassal maganak a `Box`-nak a magassagara, igy a root
element nem fog novekedni. Ennek koszonhetoen hasznalhatjuk az `overflow` attributumot a `Box`-on
(vagy a tartalmazott `List`-en), gorgethetove teve a listat.

(nem vagyok benne biztos hogy ez a magyarazat 100% megegyezik a valosaggal - vegeztem nemi
kutatomunkat ezugyben, de nem talaltam semmi hasznalhato informaciot)

### Rejtett gombok

Egy Node-on csak akkor jelennek meg a Rename es Delete gombok, ha fole viszed az egeret (hover).
A gombot megvalosito JSX snippet:

```ts
/* in CompanyHierarchyNode.tsx */

...
<Tooltip title="Rename" followCursor>
    <IconButton
	sx={{ color: "secondary.light", p: 0 }}
	className="hover"
	onClick={(e: React.MouseEvent) => {
	    e.stopPropagation();
	    renamePopup.open(e);
	}}
    >
	<EditIcon />
    </IconButton>
</Tooltip>
...
```

Az `IconButton` egy `className="hover"` attributumot kap, illetve a `Tooltip`-en a `followCursor`
okozza azt, hogy a megjelenitett tooltip a kurzort koveti. Enelkul vizualis bugokat fogunk
tapasztalni a tooltip megjelenesekor - a gombra kattintas hatasara egy popup ablak jelenik meg,
amelyre atkerul a fokusz, es a gomb tobbe nem lesz hovered, tehat eltunik. 

A theme konfiguraciobol a relevans reszlet, amely a gomb elrejteseert felel:

```ts
/* in theme.ts */
MuiListItem: {
    styleOverrides: {
	root: {
	    "& .hover": {
		display: "none",
	    },
	    "&:hover .hover": {
		display: "flex",
	    },
	},
    },
}
```

A `&` szimbolum a `ListItem` komponenst jeloli, a `.hover` osztaly pedig a `ListItem` gyerekenek
`className`-jere utal. Ha a `ListItem`-en a `:hover` pseudoclass aktiv (tehat az eger folotte van),
a gyerek egy flex kontener lesz, ellenkezo esetben pedig nem lesz kirajzolva.

(aside: hasznalhattunk volna a "hover"-tol kulonbozo `className`-t is, a lenyeg hogy mindenhol
konzisztensen ugyanazt hasznaljuk) 
