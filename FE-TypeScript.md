# TypeScript alkalmazasa a projekten belul

(feltetelezem hogy a JavaScript (JS) / TypeScript (TS) alapjaival tisztaban vagy)

Tapasztalatom szerint a TS egyik fo elonye, hogy a nem megfelelo tipushasznalatbol eredo hibak
tobbseget "forditasi idoben" kepes elkapni, emiatt ritkabban kell runtime hibakat hajkurasznod.
Ezzel sok fejfajast el lehet kerulni.  A statikus tipusossag miatt a kod valamilyen szinten
"ondokumentalo", illetve az IDE-k altal felajanlott segitseg (intellisense, code completion, etc.)
is jobb, mint JS eseten. 

TS-en belul is hasznalhato a JSX syntax React komponensekhez, ilyenkor a fajlok a ".tsx"
kiterjesztest kapjak.

## Pelda: egy React komponens deklaracio fejlece mindket nyelven

```js

export default function SingleInputPopup({
    popupProps,
    label,
    initialValue,
    method,
    action,
    children,
}) {
    // ...
}
```

Ugyanez TS-ben:

```ts
type Props = {
    popupProps: PopupState;
    label: string;
    initialValue: string;
    method: FormMethod;
    action: string;
    children?: React.ReactNode;
};

export default function SingleInputPopup({
    popupProps,
    label,
    initialValue,
    method,
    action,
    children,
}: Props) {
    // ...
}
```

A TS esetben a `Props` tipusnak koszonhetoen ranezesre megallapithato a komponens property-jeinek
tipusai, igy ha ugyanezt a komponenst szeretnenk a kodban mashol ujra felhasznalni, kapasbol
tudjuk, milyen tipusokat kell atadnunk neki. Ha valamelyik tipus kulso konyvtarbol szarmazik (pl.
`PopupState`), az IDE el tud navigalni az adott tipus deklaraciojahoz, amennyiben az adott konyvtar
deklaracioit szolgaltato dependency telepitve van (ez egyebkent a kod mukodesehez alapvetoen nem
szukseges). 

### aside: object tipusdeklaracio syntax


```ts
function foo(obj) {
    console.log(obj.a)
    console.log(obj.b)
    console.log(obj.c)
}

function bar({a, b, c}) {
    console.log(a)
    console.log(b)
    console.log(c)
}
```

A fenti ket JS fuggveny mukodese azonos, a syntax viszont kulonbozo. A `bar` fuggveny eseten az
"object destructuring" syntax lathato akcioban. A fuggvenynek valojaban egyetlen argumentuma van,
viszont ha az egy objektum, megtehetjuk, hogy nem az objektumhoz rendelunk valtozot, hanem az
objektum felsorolt mezoihez egyet-egyet. Emiatt a mezokre valo hivatkozaskor az `obj.` prefix
elhagyhato.

Ha TS-t hasznalunk, az argumentumok tipusat meg kell szabnunk! `foo` eseten egyszeru dolgunk van:

```ts
function foo(obj: {a: number, b: string, c: boolean}) { /* ... */ }
```

Az `obj` egy olyan objektum, melynek harom, meghatarozott nevu es tipusu mezoje van. Ugyanez
alkalmazhato `bar`-ra:

```ts
function bar({a, b, c}: {a: number, b: string, c: boolean}) { /* ... */ }
```

Gondolhatnank hogy a `bar` fuggveny eseteben az alabbi, valemennyivel rovidebb syntax helyes,
viszont ezt a fordito vissza fogja utasitani:

```ts
function foo({a: number, b: string, c: boolean}) { /* ... */ }
```

Itt az objektum minden mezojenek tipusat meghataroztuk, maganak az objektumnak a tipusat viszont
nem!

Vegul a tipusnak type alias-t adhatunk, ezaltal a tipusdeklaracio kihuzhato a fuggveny signature-bol:

```ts
type Something = {
    a: number;
    b: string;
    c: boolean;
}

function bar({a, b, c}: Something) { /* ... */ }
```

### aside: kulso library-k tipusai

Gyakran a library kodjat tartalmazo package tartalmazza a library-hez tartozo TS
tipusdeklaraciokat is, de nem mindig, mint pl. a React eseteben. Ilyenkor a hianyzo tipusdeklaraciok jellemzoen egy kulon
package telepitesevel erhetok el (React eseteben `@types/react` es `@types/react-dom`).

### aside: mi tortenik a TS koddal?

A build folyamat soran a TS kod JS-re kepzodik le. A tipusdeklaraciok a JS kodba nem kerulnek bele,
mivel ezekre csak a fejlesztesi folyamat soran van szuksegunk, a kod futtatasahoz nem kellenek.

A build tool-ok (jelen projekt eseteben a Vite) elrejti elolunk a TS->JS lekepzes
folyamatat, igy ezzel kulonosebben nem kell torodnunk.

## Tipusellenorzes, konfiguracio

A Vite ugyan lekepzi a TS kodot JS-re, de a default config szerint ellenorzest nem vegez (gyorsasag
celjabol), az esetleges TS compiler altal talalt hibakat figyelmen kivul hagyja. A
`package.json`-ban definialt `npm run check` paranccsal manualisan  lefuttathatjuk a
tipusellenorzest. A fordito mukodeset (mit tekintsen hibanak, stb.), a `tsconfig.json` fajlon
keresztul tudjuk konfiguralni.

Erdemes lehet minden commit vagy PR elott lefuttatni a tipusellenorzest, es megbizonyosodni arrol
hogy az output ures (tehat a fordito nem talalt hibakat). Igyekeztem a szabalyokat ugy definialni
hogy csak a jelentosebb hibak vagy code smell-ek jelenjenek meg (pl. unused valtozok meglete
development soran elofordulhat, igy erre nem general hibat). 

Elkepzelheto hogy egy check soran olyan hibat talalunk, ami az "api_client" mappabol ered. Eddigi
tapasztalataim alapjan ezek rendszerint code smell-ek, a futast negativan nem befolyasoljak. Ez a
mappa tartalmazza a `typescript-fetch` OpenAPI generator altal generalt kliens kodot. Ebbe nem
erdemes kezzel belenyulni, mivel a kovetkezo kodgeneralas eredmenye nem fogja tartalmazni a
modositasainkat, azokat ujra kezzel bele kellene patchelni, stb... nem jo otlet. Sajnos nincs sok
beleszolasunk abba, hogy a generator milyen kodot general, mert a konfig lehetosegek elegge
limitaltak. Tudtommal a TS compilernek nem tudjuk azt mondani, hogy egy adott mappat hagyjon ki,
igy csak arra van lehetosegunk, hogy figyelmen kivul hagyjuk a hibakat, vagy lazitunk a
`tsconfig.json` szabalyain.

Elerheto konfig opciok listaja itt talalhato: https://www.typescriptlang.org/tsconfig

## TS-specifikus, "trukkos" kodreszletek

### Enumok

Lasd: https://www.youtube.com/watch?v=0fTdCSH_QEU

### Union tipusok hasznalata

Lasd: https://www.typescriptlang.org/docs/handbook/2/everyday-types.html#union-types

Hasznalatara jo pelda `/src/components/_screens/task/reducer.ts`-bol:

A Task szerkeszto oldal allapotkezeleseert felelos reducer masodik argumentumanak tipusa Action,
melynek deklaracioja az alabbi:

```ts
export type Action =
    | { type: "Initialize"; task: EditedTask }
    | { type: "RenameTask"; name: string }
    | { type: "EditTaskType"; taskType: TaskType }
    | { type: "Select"; selection: Selection | null }
    | ({ type: "NewObject" } & Omit<EditedObject, "id" | "uuid">)
    | ({ type: "EditObject" } & Omit<EditedObject, "id">)
    | { type: "DeleteObject"; uuid: string }
    | ({ type: "NewStep" } & Omit<EditedStep, "id" | "uuid">)
    | ({ type: "EditStep" } & Omit<EditedStep, "id">)
    | { type: "DeleteStep"; uuid: string };
```

Lathato, hogy egy Action tipusu valtozo tulajdonkepp a deklaracion belul felsorolt 10 tipus
valamelyiket veszi fel. Jelen esetben mindegyik tartalmazott tipus olyan objektum, amely
rendelkezik `string` tipusu "type" mezovel, igy a reducer fuggvenytorzsen belul switch-elhetunk a
type-ra:

```ts
function reducer(state: State, action: Action): State {
    switch (action.type) {
        case "Initialize": { /* ... */ }
        case "RenameTask": { /* ... */ }
	// ...
    }
}
```

### Intersection tipusok hasznalata

Lasd: https://www.typescriptlang.org/docs/handbook/unions-and-intersections.html#intersection-types

Egy intersection tipus az alatta felsorolt tipusokat egyetlen tipusba fuzi ossze. Erre egy
megfelelo pelda ugyanabbol a fajlbol:

```ts
// from rc/types.ts ...
type Object = {
    id: number;
    name: string;
    coordinates: Coordinates;
};

type EditedObject = Object & { uuid: string };
```

A Task szerkeszto panelen tarolt `Object`-jeinknek a kliensoldali allapotkovetes miatt szukseguk
van egy tovabbi mezore (ennek okara egy masik doksiban kiterek), ami jelen esetben egy UUID, amely
egy "random" 128 bites ertek, es string-kent reprezentalhato. A fenti kod egy `EditedObject` tipust
hoz letre, mely tartalmazza az `Object` tipus osszes mezojet, illetve egy olyan objektum osszes
mezojet, melynek egyetlen mezoje egy `uuid: string`.

Letrehozhattuk volna az `EditedObject` tipust kezzel is, az `Object` osszes mezojet felsorolva,
majd egy `uuid` mezovel kiegeszitve. Ervelhetunk amellett hogy ez tulajdonkepp a DRY elv
megsertese. Ha az `Object` mezoi a jovoben barmilyen okbol kifolyolag megvaltoznak, az osszes
helyen, ahol az `Object` mezoibol kezzel egy uj tipust kepeztunk le, frissitenunk kell a
letrehozott tipust (ez esetben az `EditedObject`-et), hogy tartalmazzak az `Object` tipuson
eszkozolt valtozasokat.

### Utility tipusok hasznalata ObjectFieldsErrors & Props

Lasd: https://www.typescriptlang.org/docs/handbook/utility-types.html

A TS biztosit "utility" (vagy "helper") tipusokat, amellyekkel konnyeden tudunk meglevo tipusokat
uj tipusokka transzformalni, illetve a sajat utility tipusainkat is letrehozhatjuk. Erdemes ezeket
a tipusokat ismernunk, mert library-k tipusdeklaracioiban eloszeretettel alkalmazzak oket.

#### ObjectFieldsErrors tipus

```ts
type ObjectFieldsErrors = Partial<Record<keyof EditedObjectFields, string>>;
```

A deklaracio az EditedObjectFields tipusra hivatkozik, amely az alabbi:

```ts
export type EditedObjectFields = {
    name: string;
    x: number;
    y: number;
    width: number;
    height: number;
};
```

A `keyof EditedObjectFields` ertelemszeruen az EditedObjectFields tipus kulcsainak (mezok neveinek) halmaza (name,
x, y, width, height).

A `Record<keyof EditedObjectFields, string>>` egy olyan tipust hoz letre, melynek mezoi a fentiek,
es minden mezo tipusa string.

A `Partial` utility tipus megegyezik a parameterul kapott tipussal, azzal a kulonbseggel, hogy
minden mezoje opcionalis.

A vegeredmenyul kapott tipus tehat az alabbi:

```ts
{
    name?: string;
    x?: string;
    y?: string;
    width?: string;
    height?: string;
}
```

Ezt a tipust a Task szerkeszto panelen hasznaljuk. A panel egy form-ot jelenik meg, amelyen az
`EditedObjectFields` minden mezojehez egy beviteli mezot parositunk. A form-on alapveto
kliensoldali validaciot valositottunk meg. Esetunkben barmely beviteli mezo erteke lehet invalid,
igy szuksegunk van valamifele strukturara, amely az adott beviteli mezohoz tartozo uzenetet
tartalmazza.

#### ObjectForm:Props tipus

```ts
type Props = {
    state: { [K in keyof State]: NonNullable<State[K]> };
    dispatch: React.Dispatch<Action>;
};
```

```ts
export type State = {
    task: EditedTask;
    selection: Selection | null;
};
```

Itt leginkabb a `Props` tipus `state` mezoje erdekel minket. A `state` mezo tipusa egy olyan
objektum, melynek kulcsai megegyeznek a `State` tipus kulcsaival. Egy adott kulcshoz tartozo tipus
megegyezik a `State` tipus azonos kulcsanak tipusaval, viszont nem opcionalis.

A kapott tipus:

```ts
{ 
    task: EditedTask;
    selection: Selection;
}
```