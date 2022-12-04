
# Parser felhasználására írt felhasználói felület

## Bevezetés
A rendszer felhasználói eléréséhez egy web alapú kliensoldali alkalmazást készítettünk. A kliensoldali projekt az ASP .NET 6-os technológiát használja, ezen belül az oldalon megjelenített képernyőket a Razor Web Pages technológiával valósítottuk meg.

A kliensoldali kód megírásához C# és Html nyelveket használtunk, továbbá SQL-t az adatbázis kezelésére.

A biztonságos szoftver készítése érdekében https kommunikációt alkalmaztunk, az egyszerű felhasználó és az adminisztrátori jogosultságokat szigorúan elválasztjuk és kezeljük, ezen felül a belépéshez is kétfaktoros autentikációt használunk. Cross-Site Request Forgery ellen is védjük a bejelentkezett felhasználóinkat, form-ok küldésekor Anti-Forgery Token-el látjuk el a műveletet. A .caff fájlok feltöltésének lehetőségekor ellenőrizzük a helyes fájl formátumot és a fájl méretének nagyságát is, túl nagy méretű fájlokat nem engedünk a felhasználónak feltölteni.

A szerver oldali komponensünket egy .dll fájl formátumba adjuk ki és ezt a .dll fájlt érjük el és használjuk a kliensoldali projektünkben. A kliensoldalon a felhasználók által feltöltött .caff kiterjesztésű fájlokat feldolgozzuk a .dll-ként bekötött parser-el. 

A feladaton végzett munkát egyenletesen osztottuk fel, sok közös megbeszélést tartottunk és a pair programming technikát alkalmaztuk a hibamentesebb kód írása érdekében.
<br/><br/>

## A felhasználói felület kinézete
### Új felhasználó regisztrációja
Az egyszerű felhasználói jogosultsággal rendelkező felhasználók a regisztrációs oldalon tudnak bejelentkezni a rendszerbe, egy email címet és egy jelszót megadva. A sikeres regisztrációhoz mindkét mező kitöltése kötelező. Ezen felül, a felhasználó biztonsága érdekében, a megadott jelszót meg is kell ismételni és a két jelszó teljes megegyezése esetén lesz csak sikeres a regisztráció. Így csökkentjük a valószínűségét annak, hogy a beregisztrált felhasználónk elírta a jelszavát és regisztráció után nem tudna belépni.

A felhasználók jelszavát biztonságosan, hash kódolva tároljuk az adatbázisban, így az adatbázis adminisztrátora sem férhet hozzá az egyes felhasználók jelszavaihoz. Bejelentkezéskor az elmentett és a beírt jelszavak hash értéke lesz összehasonlítva, ezek egyezése a jelszavak egyezését is jelenti.

[[https://github.com/tsz99/CAFFEINE/blob/master/Pictures%20For%20The%20Documentation/1_Registration.png|Registration Image]]


Az email-jelszó típusú regisztrációt követően, az alkalmazás használatához szükséges az MFA (Multi-factor Authentication) beállítása is. Amennyiben a felhasználó már megtette az első regisztrációs lépést, de a második lépést még nem, a következő utasítás jelenik meg számára:

[[https://github.com/tsz99/CAFFEINE/blob/master/Pictures%20For%20The%20Documentation/2_RegistrationBeforeMFA.png|Registration Image]]


A felhasználó az utasítást követve, az email címére kattintva elérheti a saját felhasználói profilját, majd ezen belül beállíthatja a telefonos generált token alapú bejelentkezést.
Ugyanitt, a felhasználói profil oldalon lehetőség van az email cím megváltoztatására, telefonszám megadására, jelszó megváltoztatására és a személyes adatok letöltésére vagy végleges törlésére a rendszerből.

[[https://github.com/tsz99/CAFFEINE/blob/master/Pictures%20For%20The%20Documentation/3_AddMFA.png|Add MFA]]


### Bejelentkezés

A már beregisztrált felhasználó a bejelentkezés oldalon tud belépni az alkalmazásba. Bejelentkezéskor meg kell adja az email címét és a jelszavát, amiket eredetileg a regisztrációkor adott meg. A bejelentkezés csak létező felhasználó email-el és a hozzá tartozó jelszó megadásával lehetséges. 
Belépéskor a felhasználónak lehetősége van bejelölni, hogy a rendszer jegyezze meg a belépési adatait és a következő alkalommal már ne kelljen beírni ezeket. Természetesen az alkalmazásból mindig van lehetőség kilépni. Kilépés után a belépési adatok megadása újra kötelező lesz.

[[https://github.com/tsz99/CAFFEINE/blob/master/Pictures%20For%20The%20Documentation/4_Login.png|Login]]


Belépés előtt az alkalmazás tartalma nem elérhető. Ez az üzenet fogadja a felhasználót, ha bejelentkezés vagy még regisztráció előtt a Home menüre kattint. 

[[https://github.com/tsz99/CAFFEINE/blob/master/Pictures%20For%20The%20Documentation/5_NoContentBeforeLogin.png|No Content Shown Before Login Image]]


Az üzenetben megjelölt linkekre kattintva, vagy a navigációs sávban látható Login és Register opciókra kattintva elnavigálhatunk a bejelentkezési, illetve a regisztrációs oldalra.

Azt, hogy az oldalak tartalma megjelenik-e vagy még nem (bejelentkezés előtt), a következő ellenőrző sor elhelyezésével oldjuk meg:

`@if (User.Identity.IsAuthenticated)`

Az ellenőrzést követő definiált tartalmak csak bejelentkezett állapotban lesznek elérhetők (láthatók a felületen). Ezáltal a tartalmak csak a rendszerbe már beregisztrált és sikeresen bejelentkezett felhasználóknak lesznek elérhetők.
Mivel a kétfaktoros autentikációt is kötelezővé tettük, a tartalmakat megjelenítő kódrészek elé, ezt az ellenőrző feltételt is felvettük:

`@if ((AuthorizationService.AuthorizeAsync(User,"TwoFactorEnabled")).Result.Succeeded)`
<br/>

### Home oldal

Sikeres bejelentkezést követően a főoldal lesz látható. Ezen az oldalon látható a CAFF elemek böngészője. Az egyes CAFF elemeknek megtekinthető a tartalma, a létrehozója és a létrehozási dátuma és ideje. A böngészőben egyértelműen keresni is lehet, cím és létrehozó személy neve (email címe) alapján. A keresés eredményében csak azok a CAFF fájlok kerülnek felsorolásra, amelyek címének vagy/és létrehozójának értéke megegyezik a keresési paraméterekkel. A kereső mezőbe beírt érték alapján case insensitive keresés indul. Üres keresési mezők melletti keresés eredménye mindig az összes CAFF fájl lesz.

[[https://github.com/tsz99/CAFFEINE/blob/master/Pictures%20For%20The%20Documentation/6_Home.png|Home page image]]


Az egyes CAFF fájlokhoz megjegyzés fűzhető, az egyes elem ADD COMMENT gombjára kattintva. Egy felugró ablakban adható meg a megjegyzés szövege és az újabb <em>Add Comment</em> szövegű gombbal ténylegesen hozzá is lesz mentve. A <em>Cancel</em> gomb hatására, mellékhatások nélkül bezárul az ablak. Az ablak jobb felső sarkában található X gomb a <em>Cancel</em> gombhoz hasonlóan módosítások nélkül bezárja a felugró ablakot.

[[https://github.com/tsz99/CAFFEINE/blob/master/Pictures%20For%20The%20Documentation/7_AddComment.png|Add comment window image]]


Egy CAFF elem <em>Download</em> gombjára kattintva letölthető a fájl. A fájl bekerül a felhasználó Letöltések mappájába. 

[[https://github.com/tsz99/CAFFEINE/blob/master/Pictures%20For%20The%20Documentation/8_CaffButtons.png|caff buttons image]]


Az egy CAFF elemhez tartozó gombok sötétszürke hátteret kapnak, ha a felhasználó feléjük viszi az egeret, jobb UX céljából.
<br/>

### Új CAFF fájl feltöltése

Szintén a főoldalon lehetőség van új CAFF elem hozzáadásához. A fájl feltöltésére alkalmas felugró ablak megnyitása az <em>Upload new CAff</em> feliratú gombbal lehetséges. Az ablakban kiválasztható a feltöltendő CAFF fájl (a <em>Choose File</em> gombra kattintva). A felhasználó a saját File Explorer-jében keresheti meg a feltölteni kívánt fájlt. A feltöltést az <em>Upload</em> gombbal lehet véglegesíteni. 

[[https://github.com/tsz99/CAFFEINE/blob/master/Pictures%20For%20The%20Documentation/9_UploadWindow.png|upload window image]]


Nem megfelelő kiterjesztésű fájl kiválasztása esetén vagy más hiba előfordulásakor, a felhasználónak jelezzük a feltöltés sikertelenséget

[[https://github.com/tsz99/CAFFEINE/blob/master/Pictures%20For%20The%20Documentation/10_ErrorAtUpload.png|upload window image]]


Sikeres mentés (feltöltés) esetén bezárul a feltöltési ablak.

Az egyszerű felhasználóhoz képest az adminisztrátori joggal rendelkező felhasználók két újabb műveletre jogosulta. Az első, a felhasználók adatainak megtekintése és módosítása, egy külön oldalon található, amely a navigációs sávban megjelenő újabb linkkel érhető el. A második, az egyes CAFF elemek törlése.

[[https://github.com/tsz99/CAFFEINE/blob/master/Pictures%20For%20The%20Documentation/11_HomeAsAdmin.png|Home page from admin view image]]


### CAFF törlése

csak az adminisztrátori jogosultsággal rendelkező felhasználók végezhetik. A nem adminisztrátori joggal rendelkező felhasználóknak meg sem jelenik a felületen a törlésre használható gomb.

A törlési művelethez egy biztonsági megerősítő kérdést is megjelenítünk az adminisztrátornak. Így véletlen kattintással nem törlődnek olyan CAFF fájlok, amiket nem szántak tudatosan törlésre. A törlést megerősítő ablakban a törlés engedélyezhető, ekkor végbemegy a tényleges törlés. A törlés megállítható, a <em>Cancel</em> gombra kattintva vagy az ablak bezárásával.

[[https://github.com/tsz99/CAFFEINE/blob/master/Pictures%20For%20The%20Documentation/12_DeleteWindow.png|delete caff window image]]


### Felhasználói adatok megtekintése

Az adminisztrátorok elérik az összes felhasználónak a következő adatait: email címe, telefonszáma és azt, hogy adminisztrátorok-e vagy egyszerű felhasználók. Az egyes felhasználóknak módosítani tudják a telefonszámát és azt, hogy adminisztrátori joggal rendelkezzen vagy sem. Az oldalon végzett módosításokat, bármelyik felhasználó sorában a SAVE gomb kattintásával mentheti le egységesen az adminisztrátor.

[[https://github.com/tsz99/CAFFEINE/blob/master/Pictures%20For%20The%20Documentation/13_UserData.png|user data page image]]


A csak adminisztrátoroknak szánt műveletek megjelenítését és elvégezhetőségét a következő feltétellel ellenőrizzük:

`@if ((AuthorizationService.AuthorizeAsync(User, "Admin")).Result.Succeeded)`

A feltételt követő tartalom csak akkor kerül megjelenítésre, ha a feltétel igaz és a feltételeket követő függvények csak akkor futnak le, ha a feltétel szintén igaz.

A rendszer a kezdetleges állapotában egy adminisztrátort tartalmaz. Ő a továbbiakban be tud lépni a rendszerbe és az egyes beregisztrált egyszerű felhasználók közül akárhányat szintén adminisztrátorrá tud tenni. Az adminisztrátori jog visszavonható. Az adminisztrátori jog visszavonásával újra egyszerű felhasználó lesz az illető.
<br/>

## Architektúra

A kliensoldali projektet az MVC (Model View Controller) architektúra alapján építettük fel.
A felhasználói felületen megjelenített oldalakat egy-egy Razor Page valósítja meg. Az egyes oldalakhoz tartoznak ViewModel osztályok, amelyek a megjelenítésre kerülő adatok leírását tartalmazzák, lényegében a Model rétegnek feleltethetők meg. A Controller osztály reagál a felhasználók interakciójára a felülettel, meghívva a megfelelő adatbázis műveleteket. Szintén a Controller osztály felelős az egyes logikai műveletek elvégzésére és az adatok begyűjtésére a különböző adatbázis táblákból.

Az adatelérést a Repository osztályunk végzi, amely közvetlenül hívja az adatbázisba írás és olvasásnak megfelelő műveleteket. A Repository osztály eredményeivel tud a Controller, üzleti logikának megfelelő réteg, dolgozni.

### Az adatbázis

Az adatbázis cod-first módszerrel generált. Külön táblák definiáltak a felhasználó és jogkörök számára. Ezen felül a CAFF adatok tárolására négy darab adatbázistáblát generálunk: a CAFF elemeknek, a CIFF elemeknek, a Comment és a Tag elemeknek.
Az adatbázis táblák egy-egy adatmodell leíró osztály alapján jönnek létre.

Példa, a CIFF entitást leíró modell osztályra:

[[https://github.com/tsz99/CAFFEINE/blob/master/Pictures%20For%20The%20Documentation/14_DatabaseModel.png|database entity model class image]]

A kód alapján generált CIFF tábla:

[[https://github.com/tsz99/CAFFEINE/blob/master/Pictures%20For%20The%20Documentation/15_DatabaseTable.png|generated database table image]]
<br/>

## Statikus kódelemzés

A Sonar platform segítségével bugok-at és code smell-eket kerestünk és fedeztünk fel a kódunkban, amelyeket hamar javítani is tudtunk. A Sonar-al való statikus kódelemzés eredménye a legtöbb hiba és warning javítása után: 

[[https://github.com/tsz99/CAFFEINE/blob/master/Pictures%20For%20The%20Documentation/16_SonarReview.png|sonar review image]]


A jelzett problémák folyamatos javításának követése:

[[https://github.com/tsz99/CAFFEINE/blob/master/Pictures%20For%20The%20Documentation/17_SonarFixes.png|sonar fixes timeline image]]
<br/>

## Szerver oldali kód
### Dinamikus tesztelése

A parser szerver oldali kódját dinamikusan teszteltük a Valgrind keretrendszer segítségével. A tesztelés eredménye azt mutatta, hogy nincs memory leak a szerver oldali megvalósításunkban.
<br/>

[[https://github.com/tsz99/CAFFEINE/blob/master/Pictures%20For%20The%20Documentation/valgrind1.png]]
[[https://github.com/tsz99/CAFFEINE/blob/master/Pictures%20For%20The%20Documentation/valgrind2.png]]

<br/>

### Integrációs tesztelése

Az elkészített alkalmazás integrációs tesztelését manuális módon, az alkalmazás fejlesztése közben folyamatosan végeztük. Az egyes tesztekhez a rendszertervben fogalmazott követelményeket vettük alapnak.

### Parser wrapper

A szerver kódjának elérésére wrapper osztályokat készítettünk, a szerver oldali kódban található függvényeket a kliensoldalon a [DllImport(dllPath)] attribútummal hivatkozzuk meg.
A kliensoldali függvény áthív a megfelelő szerver oldali függvényre:

[[https://github.com/tsz99/CAFFEINE/blob/master/Pictures%20For%20The%20Documentation/18_WrapperMethod.png|wrapper method image]]

[[https://github.com/tsz99/CAFFEINE/blob/master/Pictures%20For%20The%20Documentation/19_DllMethod.png|dll method image]]
<br/>

## Logolás

A <em>Controller</em> osztályunk felel a felhasználók által végzett interakciók lereagálásáért és ezek alapján a háttérműveletek (adatbázis műveletek és a parser) meghívásáért. A <em>Controller</em> minden függvényében, egy Logger példány segítségével futás idejű információkat, üzeneteket írunk ki a fejlesztők számára. A logolási folyamat elősegíti a hibák eredetének könnyebb felderítését és így a program futásának esetleges elakadási helyei könnyebben azonosíthatók. Ugyanakkor a helyes futás bizonyítéka is.

Logger példány a Program.cs osztályban:

[[https://github.com/tsz99/CAFFEINE/blob/master/Pictures%20For%20The%20Documentation/20_Logger.png|logger object image]]
<br/>

## Befejezés

A projekt megvalósítása során a komplexitásból adódóan számos technológiával és több fejlesztői eszközzel dolgozhattunk. A projekt megvalósítása mellett, megtapasztaltunk és integráltunk több olyan módszertant és technikát, amelyek az alkalmazás biztonságát növelik. A cél nem csak egy működő szoftver készítése volt, hanem az is, hogy biztonságos legyen. A dokumentációban leírtak alapján mondhatjuk, hogy több lépésben is elértük a célunkat. 

A csapatmunkát jól megszerveztük, a feladatokat nagyjából egységesen felosztottuk. Mindenki sikeresen elvégezte a neki kiadott részfeladatokat, ezért a munka elvégzésének arányai: 20%-20%-20%-20%-20%, minden csapattagnak egyenlő. 















