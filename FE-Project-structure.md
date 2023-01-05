# A projekt strukturaja

## Mappastruktura

React kornyezetben szabad kezet kapunk a mappastruktura kialakitasat illetoen.

A projekt letrehozasakor a Vite gyari React-TS template-jet alkalmaztam, de mas generatorok, pl.
`create-react-app` eseten is hasonlo a vegeredmeny:

 - `public` mappa a kulonbozo publikus asset-eknek
 - `src` mappa a forrasfajloknak
 - `index.html` a szukseges HTML markupnak
 - `package.json`: `npm`-specifikus fajl, tartalmazza a projekt metaadatait es fuggosegeit
 - `package-lock.json`: `npm`-specifikus fajl, leirja a telepitett fuggosegek pontos verziojat. A
   reprodukalhato buildek szempontjabol fontos
 - `tsconfig.json`: a TypeScript compiler konfiguraciojat tartalmazo fajl
 - `vite.config.js`: a Vite build rendszer konfiguraciojat tartalmazo fajl

A `src` mappa felepitese az alabbi:

 - `api_client`: A `typescript-fetch` OpenAPI generator altal generalt, backend API-val valo
   kommunikaciot megvalosito forrasfajlok halmaza
 - `components`: A sajat React komponenseinket tartalmazo mappa
 - `hooks`: A sajat React hook-jainkat tartalmazo mappa
 - `utils`: A sajat utility/helper osztalyaink, fuggvenyeink osszessege, melyek nem
   React-specifikusak
 - az itt talalhato forrasfajlok kozponti szerepuek, es nem egy-egy adott komponenshez tartoznak,
   pl. altalanos tipusdeklaraciok, theme, api konfiguracio

A `src/components/_screens` mappa a tartalmait az alkalmazas altal megjelenitett fobb kepernyok (company
hierarchy viewer, dashboard, task editor) szerint
csoportositja. Az `_` prefix miatt a szulo mappa listazasakor ez a mappa a lista elejere kerul.

A `src/components/popups` mappa az ujrafelhasznalhato, felugro ablak komponenseinket tartalmazza.

A `src/comoponents` gyokerszintjen elhelyezett forrasfajlok mindannyian olyan React komponensek, amelyeknel meretukbol
adodoan nem tartottam indokoltnak a tobb fajlba valo szetszedesuket, illetve vagy konnyen
ujrafelhasznalhatok, vagy nem tartoznak szorosan egyik fobb kepernyohoz sem.

## "Logikai" elrendezes

Az alkalmazas "belepesi pontja" az `index.tsx` fajlban a `ReactDOM.render` fuggvenyhivas, amely a
parameterkent megadott komponenst a DOM egy meghatarozott elemebe rendereli ki. Az itt megadott
komponens inicializalja az altalunk hasznalt React Context providereket, pl.

 - ThemeProvider: az alkalmazas megjelenesi temajat teszi globalisan elerhetove
 - SnackbarProvider: lehetove teszi felugro notification-ok megjeleniteset az appban tetszoleges
   melysegbol

A megadott komponens legalso szintjen a `RouterProvider` komponens foglal helyet. A projekt a React
Router library-t hasznalja kliensoldali routing-hoz, annak is a 6.4. verziojat, amely elerhetove
teszi az uj "Data API" hasznalatat. A projekt tovabbi felepitese a routing definiciok
ertelmezesebol kinyerheto.

A tovabbiakban feltetelezem, hogy nagyreszt tisztaban vagy React Router 6.4. specifikus
fogalmakkal, es hogy vegigcsinaltad a hivatalos tutorialt
(https://reactrouter.com/en/main/start/tutorial)

### Routing definiciok

Kezdeskepp az egesz applikaciot az `App` komponensbe csomagoljuk, amely egy navbar fejlecet jelenit
meg. Ez egy gyokerszintu route, tehat minden tartalmazott route-on beluli komponens a fejlec alatt
fog helyet foglalni.

```ts
<Route element={<App />} errorElement={<ErrorPage />}>
    ...
</Route>
```

Ezen a route-on belul definialjuk az applikacio fobb kepernyoit, amelyek az alabbiak:

```ts
<Route path="/hierarchy" loader={chLoader} element={<CompanyHierarchy />}>
    ...
</Route>
<Route path="task">
    ...
</Route>
<Route
    id="dashboard-container"
    loader={dashboardLoader}
    path="dashboard/:station_id"
    element={<DashboardContainer />}
    errorElement={<ErrorPage />}
>
    ...
</Route>
```

Az elso route a `CompanyHierarchy` komponenshez tarsul, amellyel egy kulon dokumentumban
reszletesen foglalkozok.

```ts
<Route path="/hierarchy" loader={chLoader} element={<CompanyHierarchy />}>
    <Route path="new" action={newCHNodeAction} />
    <Route path="edit" action={editCHNodeAction} />
    <Route path="delete" action={deleteCHNodeAction} />
</Route>
```

Ez a route tartalmaz tovabbi beagyazott route-okat, amelyek viszont csak action-oket szolgaltatnak,
kompnenseket nem. Erre azert van szukseg, mert a `CompanyHierarchy` komponensnek szamos kulonbozo
action-re van szuksege, azonban egy route definicio csak egyetlen action-t tartalmazhat.

A kovetkezo route a Task letrehozast es szerkesztest lehetove tevo komponensekhez tarsul:

```ts
<Route path="task">
    <Route
	path="new"
	element={<NewTask />}
	loader={newTaskLoader}
	action={newTaskAction}
    >
	<Route path="new_job" action={newJobAction} />
    </Route>
    <Route
	path=":task_id"
	element={<Task />}
	loader={taskLoader}
	action={taskAction}
    />
</Route>
```

A `NewTask` egy uj Task letrehozasat, a `Task` komponens pedig egy meglevo Task adatait jeleniti
meg, es szerkeszteset teszi lehetove. Lathato, hogy a `/task/new` utvonal eseten a `NewTask`,
egyeb esetben (`/task/:task_id`) pedig a `Task` komponens jelenik meg, amelynek loader-e azt a
konkret Task objektumot keri le az API-bol, melynek ID-je megegyezik a `:task_id` route parameter
ertekevel.

Vegul a dashboard felulethez tarsitott route-ok kovetkeznek:

```ts
<Route
    id="dashboard-container"
    loader={dashboardLoader}
    path="dashboard/:station_id"
    element={<DashboardContainer />}
    errorElement={<ErrorPage />}
>
    <Route path="new" action={newLocationAction} />
    <Route path="edit" action={editLocationAction} />
    <Route path="delete" action={deleteLocationAction} />
    <Route
	errorElement={<ErrorPage />}
	loader={dashboardLocationLoader}
	path="location/:location_id"
	element={<Dashboard />}
    >
	<Route path="tasks" loader={locationTasksLoader} />
	<Route path="send_command" action={sendCommandAction} />
    </Route>
</Route>
```

Egy `DashboardContainer` a kepernyo bal oldalan egy keskeny oszlopot jelenit meg, a kepenyo jobb
oldalat pedig szabadon hagyja a `Dashboard` komponensnek. Az utvonalakbol lathato, hogy a
`DashboardContainer` Station-okhoz, a `Dashboard` tartalma pedig komponens Location-okhoz kotott. 

A fobb kepernyok route definicioi ugyanazon szinten foglalnak helyet, viszont a koztuk
megvalositott nagivacios lehetosegek miatt bizonyos ertelemben fuggenek egymastol:

 - a Company Hierarchy kepernyon valasszuk ki, hogy a Dashboard kepernyon melyik Station-t
   szeretnenk megjeleniteni
 - a Dashboard kepernyon valasszuk ki, hogy az adott Location-nek melyik Task-jat szeretnenk
   modositani, illetve melyik Location-hoz szeretnenk uj Task-ot letrehozni (a kivalaszott Station
   Location-jei kozul)
