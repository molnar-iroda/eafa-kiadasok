# MP eÁfa – telepítők és felhasználói leírás

Az **MP eÁfa** asztali program (Windows, Mac) a könyvelőprogramból kapott áfa-analitikából vagy a NAV eÁfa
Excel-sablonjából elkészíti az áfabevallást a NAV eÁFA-rendszeréhez: összeállítja, egyezteti az Online Számla
adataival, és lépésenként, ellenőrző kapun át tölti fel és nyújtja be. Mellette segít a havi munka megszervezésében:
határidők, munkatábla, ügyfélkommunikáció, kimutatások. A program a saját gépeden fut, az adat nem kerül szerverre.

> **Próbaváltozat.** Ez a változat a gépeden futó **helyi próbaszerverrel (KAMU)** és a **NAV tesztrendszerével**
> dolgozik. Éles bevallás benyújtására nem használható: éles NAV-lépést nem végez.

Ebben a tárolóban a program **telepítői** és ez a leírás van. **Forráskód és adat nincs itt.**

<p align="center">
  <a href="https://github.com/molnar-iroda/eafa-kiadasok/releases/download/v0.8/MP-eAfa-0.8-telepito.exe"><img src="kepek/gomb-windows.svg" alt="Letöltés Windowsra (legfrissebb verzió)" width="380"></a>
  &nbsp;
  <a href="https://github.com/molnar-iroda/eafa-kiadasok/releases/download/v0.8/MP-eAfa-0.8.pkg"><img src="kepek/gomb-mac.svg" alt="Letöltés Macre (legfrissebb verzió)" width="380"></a>
</p>

<p align="center">
  <a href="https://github.com/molnar-iroda/eafa-kiadasok/releases/latest">minden fájl, ellenőrzőösszegek és a változások</a>
</p>

**Tartalom**

- [Mi az MP eÁfa?](#mi-az-mp-eáfa)
- [Letöltés](#letöltés)
- [Rendszerkövetelmények](#rendszerkövetelmények)
- [Telepítés Windowsra](#telepítés-windowsra)
- [Telepítés Macre](#telepítés-macre)
- [Első indítás](#első-indítás)
- [A képernyő felépítése](#a-képernyő-felépítése)
- [Próbakör a bemutatóval (15 perc)](#próbakör-a-bemutatóval-15-perc)
- [A saját NAV-teszt beállítása](#a-saját-nav-teszt-beállítása)
- [Új ügyfél felvétele](#új-ügyfél-felvétele)
- [A bemenet: milyen fájlból dolgozik?](#a-bemenet-milyen-fájlból-dolgozik)
- [A havi bevallás öt lépése](#a-havi-bevallás-öt-lépése)
- [Önellenőrzés](#önellenőrzés)
- [Az ügyféllap](#az-ügyféllap)
- [Munkaszervezés](#munkaszervezés)
- [Elemzés és ellenőrzés](#elemzés-és-ellenőrzés)
- [Eszközök](#eszközök)
- [Beállítások, képernyőzár, megjelenés](#beállítások-képernyőzár-megjelenés)
- [Billentyűparancsok](#billentyűparancsok)
- [Frissítés](#frissítés)
- [Biztonsági mentés, másik gép](#biztonsági-mentés-másik-gép)
- [Adatvédelem és biztonság](#adatvédelem-és-biztonság)
- [Gyakori kérdések, hibaelhárítás](#gyakori-kérdések-hibaelhárítás)
- [Eltávolítás](#eltávolítás)
- [Amit a program (még) nem tud](#amit-a-program-még-nem-tud)
- [Verziók](#verziók)
- [Erről a tárolóról](#erről-a-tárolóról)

---

## Mi az MP eÁfa?

A NAV 2024 óta az eÁFA-rendszerben előre kitölti a bevallás-tervezetet, a könyvelőnek pedig a saját analitikájával
kell azt összevetnie és benyújtania. Az MP eÁfa ezt a munkát végzi a könyvelő gépén:

- **Összeállít.** A könyvelőprogram áfa-analitikájából (pl. SAP-export) vagy a NAV eÁfa Excel-sablonjából elkészíti a
  bevallás adatait: soronkénti bontás, fizetendő és levonható adó, az elszámolandó különbözet, NAV-sémaellenőrzés.
- **Ellenőriz.** Minden hibát és figyelmeztetést magyar mondattal jelez (ismeretlen áfakód, hibás adószám, duplikált
  vagy késői számla, kerekítés), a teendővel együtt. Magától semmit nem javít és semmit nem hagy ki.
- **Egyeztet.** Összeveti a bevallást az Online Számla adataival: mi hiányzik a NAV-nál, mi hiányzik a bevallásból,
  hol tér el az összeg vagy a partner. Az eltéréseket okok szerint csoportosítja, levélpiszkozatot ír a partnernek.
- **Feltölt és benyújt, kapun át.** A benyújtás előtt a program egymás mellé teszi a NAV-nál rögzített és a saját
  összesítőt, és csak akkor enged tovább, ha a bevallás azonosítóját (hash) kézzel visszagépeled, eltérésnél az
  `ELFOGADOM` szóval is megerősítesz.
- **Szervez.** Határidőnaptár, munkatábla, emlékeztetők, ügyfélkommunikáció (bekérő levelek), irodai kimutatások.
- **Emlékszik.** Ügyfelenként megjegyzi az adókód-táblát, a korábbi időszakokat, a lezárt eltéréseket, a jegyzeteket.

A program a böngészőablakban (külön alkalmazásablakban) jelenik meg, de **a saját gépeden fut**: a felület csak a
`127.0.0.1` címen érhető el, és internetre csak a NAV tesztrendszeréhez fordul, ha te kéred.

---

## Letöltés

A legegyszerűbb a lap tetején lévő két nagy gomb. A többi fájl (ellenőrzőösszegek, a zipes csomag)
**[a legújabb kiadásnál](https://github.com/molnar-iroda/eafa-kiadasok/releases/latest)** van, a lap alján, az
*Assets* részben.

| Gép | Melyik fájl kell? |
|---|---|
| Windows 10 vagy 11 | `MP-eAfa-<verzió>-telepito.exe` |
| Mac (Apple-processzorral vagy Intellel is) | `MP-eAfa-<verzió>.pkg` |
| Windows, a régi zipes út (Python kell hozzá) | `MP-eAfa-proba-<változat>.zip` |

Minden fájl mellett ott van egy azonos nevű **`.sha256`** fájl (ellenőrzőösszeg). Ha biztos akarsz lenni benne, hogy
a letöltés hibátlan, vesd össze:

- Windowson PowerShellben: `Get-FileHash .\MP-eAfa-0.8-telepito.exe`
- Macen a Terminálban: `shasum -a 256 ~/Downloads/MP-eAfa-0.8.pkg`

A kiírt hosszú számsornak egyeznie kell a `.sha256` fájl tartalmával.

---

## Rendszerkövetelmények

| | Windows | Mac |
|---|---|---|
| Rendszer | Windows 10 vagy 11, 64 bites | macOS 11 (Big Sur) vagy újabb |
| Processzor | bármely 64 bites | Apple (M1, M2, M3, M4…) vagy Intel |
| Jogosultság | rendszergazdai jog nem kell | rendszergazdai jelszó nem kell |
| Hely | kb. 300 MB | kb. 400 MB |
| Python | nem kell, a telepítő hozza | nem kell, a telepítő hozza |
| Böngésző | Edge vagy Chrome (alkalmazásablaknak), de bármelyik jó | Chrome vagy Edge ajánlott, Safari is jó |
| Internet | a telepítéshez nem kell; a NAV-teszthez igen | ugyanígy |

A NAV-teszthez saját **teszt technikai felhasználó** kell (lásd
[A saját NAV-teszt beállítása](#a-saját-nav-teszt-beállítása)).

---

## Telepítés Windowsra

1. Töltsd le az **`MP-eAfa-….-telepito.exe`** fájlt (a lap tetején a kék gomb), és kattints rá duplán.
2. Ha kék ablak jelenik meg **„A Windows megvédte a számítógépet”** felirattal:
   - kattints a **További információ** feliratra,
   - majd a **Futtatás mindenképp** gombra.

   (Ez azért jelenik meg, mert a telepítő nincs drága kódaláíró tanúsítvánnyal ellátva. A programot az irodánk
   készítette; ha bizonytalan vagy, vesd össze az ellenőrzőösszeget, lásd fent.)
3. A telepítő magyarul végigvezet. A helyet nem kérdezi: a saját felhasználói mappádba települ
   (`%LOCALAPPDATA%\MP-eAfa-proba`). Választhatod, hogy az **Asztalra** is kerüljenek ikonok (alapból igen).
4. A végén egy fekete ablakban a program beállítja magát: Python-környezet, bemutató- és »Saját próba« munkatér.
   Ez 1–2 perc, várd meg a végét.
5. Kész. A Start menü **MP eÁfa** mappájában és az Asztalon ezeket találod:

   | Ikon | Mire való? |
   |---|---|
   | **MP eÁfa – próba** | a program indítása (ezt használod minden nap) |
   | **MP eÁfa – NAV-teszt beállítása** | a saját NAV-teszt hozzáférésed felvétele (egyszer) |
   | **MP eÁfa – frissítés** | frissítés a frissítési mappából |
   | Telepítési leírás, MP eÁfa eltávolítása | csak a Start menüben |

Ha korábban a zipes csomagból telepítetted a programot, a telepítő azt **átveszi és frissíti**: a munkatereid, a
beállításaid és a NAV-teszt kulcsod megmaradnak.

---

## Telepítés Macre

1. Töltsd le az **`MP-eAfa-….pkg`** fájlt (a lap tetején a fekete gomb). Ugyanaz a fájl jó Apple- és
   Intel-processzoros Macre is.
2. Kattints rá duplán a Letöltések mappában.
3. Ha a Mac azt írja, hogy a csomagot **nem tudja ellenőrizni** („Apple could not verify…”, „nem ellenőrzött
   fejlesztő”): ez azért van, mert a program még nincs az Apple-nél regisztrálva. Ilyenkor:
   - kattints a **Kész** (vagy **Mégse**) gombra,
   - nyisd meg: **Apple-menü ()** → **Rendszerbeállítások** → **Adatvédelem és biztonság**,
   - görgess le a **Biztonság** részig: ott látod, hogy az „MP-eAfa…” le lett tiltva,
   - kattints a **Megnyitás mindenképp** gombra, és add meg a Mac jelszavadat,
   - a megjelenő ablakban kattints a **Megnyitás** gombra.

   Régebbi macOS-en elég: Finderben jobb klikk (Ctrl+kattintás) a fájlra → **Megnyitás** → **Megnyitás**.
4. A telepítő végigvezet. **Csak a saját mappádba** telepít (`~/Applications/MP eÁfa.app`), rendszergazdai jelszó
   nem kell. Ha a telepítő a célhelyet kérdezi, válaszd a **„Csak nekem”** (Install for me only) lehetőséget.
5. Indítás: **Finder** → a saját mappád **Alkalmazások** mappája → **MP eÁfa**, vagy a Spotlightban (Cmd+Szóköz):
   „MP eÁfa”. Ha az első indításkor a Mac ismét figyelmeztet, engedélyezd ugyanúgy, mint a 3. pontban. Ezt csak
   egyszer kell megcsinálni.
6. Egy **Terminál-ablak** nyílik, és benne a program elkészíti a helyét (első alkalommal 1–2 perc). Ezt az ablakot
   **hagyd nyitva**, amíg dolgozol: a NAV-teszt megerősítő kódjai is ide íródnak. Leállítás: az ablak bezárása vagy
   Ctrl+C.
7. Tipp: a Dockban jobb klikk az ikonra → **Beállítások** → **Megtartás a Dockban**.

Ha a Mac a fenti lépések után is azt írja, hogy az alkalmazás **„sérült”**, nyisd meg a **Terminál** programot
(Alkalmazások → Segédprogramok), másold be ezt a sort, és nyomj Entert:

```bash
xattr -dr com.apple.quarantine ~/Applications/MP\ eÁfa.app
```

Ha ebben bizonytalan vagy, kérd meg a gépeket kezelő kollégát.

**Helyek Macen:** a program `~/Library/Application Support/MP-eAfa-proba`, a bemutató `~/MP eAfa proba`, a saját
munkatér `~/MP eAfa sajat proba`. Ezek szándékosan nincsenek a Dokumentumok vagy az Asztal mappában, mert azokat az
iCloud felhőbe szinkronizálhatja.

---

## Első indítás

Indítsd el a programot (Windowson: **MP eÁfa – próba**, Macen: **MP eÁfa**). Két dolog történik:

1. Megnyílik egy **ablak** (Windowson fekete parancsablak, Macen Terminál). Ez a program „motorja”: **hagyd nyitva**,
   amíg dolgozol, legfeljebb tedd le a tálcára / a Dockba. Ha bezárod, a program is leáll.
2. Pár másodperc múlva megnyílik a **felület** egy külön alkalmazásablakban (Edge vagy Chrome), vagy ha ezek
   nincsenek, a szokásos böngésződben.

Az első indításkor a Napindítón egy **Első lépések** csempe vár. Ez négy lépésben végigvezet:

1. **Munkatér és első ügyfél** – melyik munkatérben dolgozol, és felveszed az első ügyfelet.
2. **A te neved** – ez kerül a naplóba és a jegyzetekhez „felelős könyvelőként”.
3. **NAV-teszt** – leírja, hogyan veheted fel a saját teszt-hozzáférésedet (kihagyható).
4. **Bemutató** – a kitalált ügyfelekkel végigjátszhatod a teljes folyamatot.

**Két munkatér** települ, a bal felső **Munkatér** választóval váltasz köztük:

- **„MP eÁfa – bemutató (kitalált adatok)”** – hat kitalált ügyfél, csak a helyi próbaszerverhez (KAMU). Bátran
  próbálgass benne, semmi nem megy ki a gépről.
- **„Saját próba”** – üres, a saját adataidhoz és a NAV-teszthez.

Ha a programot másodszor is elindítod ugyanazzal a munkatérrel, nem nyílik második példány: a már futó ablak kerül
előre.

---

## A képernyő felépítése

**Bal oldalt az oldalsáv**, csoportokban:

| Csoport | Menüpontok |
|---|---|
| (fent) | **Napindító**, **Ügyfelek**, **Új ügyfél**, **Munkaszervezés** |
| **Munka** | **Munkatábla**, **Ügyfélkommunikáció**, **Műveletnapló** |
| **Elemzés és ellenőrzés** | **Irodai kimutatások**, **Ellenőrzés és kockázat**, **NAV-követés**, **Keresés minden ügyfélnél**, **Kalkulátorok** |
| **Eszközök** | **Bemeneti eszközök**, **Adatcsere**, **Megbízhatóság**, **Első lépések** |
| (lent) | **Beállítások**, Billentyűparancsok, Súgó, Újdonságok, Frissítés; világos / sötét mód |

Kis képernyőn (1280 pont alatt) az oldalsáv összecsukva indul: a bal alsó nyíllal nyitható ki, vagy a `[` billentyűvel.

**Az oldalsáv alján** látod, melyik környezet érhető el: „KAMU elérhető” és/vagy „NAV-TESZT elérhető”, valamint a
**Felelős könyvelő** mezőt.

**Fent a morzsamenü** mutatja, hol vagy (pl. Ügyfelek › Minta Kereskedelmi Kft. › Elemzés), és a böngésző **Vissza** /
**Előre** gombja is működik.

**Napindító** (a kezdőlap): nagy számok – lejárt, 8 napon belül esedékes, később esedékes, kész, nyitott feltöltés.
Rájuk kattintva a lista szűr. Alatta a határidők sürgősség szerint, soronként **Új bevallás** / **Megnyitás** gombbal,
a nyitott (még be nem nyújtott) feltöltések, és az **Állapotok frissítése** gomb, amely egy lépésben lekérdezi a nyitott
feltöltések NAV-állapotát.

**Minden táblázatban** (ez 0.8-tól mindenhol így van):

- az oszlopfejre kattintva **rendezel**,
- az eszközsáv **gyorsszűrő** mezőjével szűrsz,
- az **oszlopok** ikonnal elrejthetsz és átrendezhetsz oszlopokat (a program megjegyzi),
- a **sűrűség** ikonnal (vagy `T`) tömörebb vagy levegősebb sorokat kapsz,
- a fontosabb táblák **CSV-be** is menthetők.

**Hibaüzenet** mindig magyar mondattal jelenik meg, alatta a **„Mit tegyek?”** résszel. A kis betűs kód (pl.
`ADOKOD_ISMERETLEN`) a Súgóban kereshető.

---

## Próbakör a bemutatóval (15 perc)

A bemutató-munkatérben minden kitalált, és csak a helyi próbaszerverrel (KAMU) dolgozik. Javasolt út:

1. **Napindító:** nézd meg a lejárt és a közeli határidőket, és a nyitott feltöltést (Példa Logisztika Kft.).
2. **Minta Kereskedelmi Kft.** → **Új bevallás**:
   - környezet **KAMU**, bemenet `2026-10 SAP áfa-analitika.csv`, időszak `2026-10` → **Összeállítás**;
   - **Egyeztetés**: szándékosan elhelyezett Online Számla-eltérések, nézd meg az okok szerinti csoportosítást;
   - **Feltöltés** → **Benyújtás**: a kapun a hash első 8 karakterét és az `ELFOGADOM` szót kézzel kell begépelni.
3. Ugyanott **Önellenőrzés** a javított exportból (`2026-10 SAP áfa-analitika – javított.csv`).
4. **Próba Gyártó Zrt.** → Új bevallás → a **HIBÁS** export: a program jelzi az ismeretlen `V27B` áfakódot → rendeld
   hozzá a NAV-kódot (keresés: `MD66`, levonható). A hozzárendelés az ügyfél adókód-táblájába kerül.
5. **Példa Logisztika Kft.** → ügyféllap → a már feltöltött 2026-10 → **Benyújtás…**. Nézz bele a **Műveletnaplóba** is.
6. Próbáld ki a **Munkatáblát**, az **Irodai kimutatásokat** és a **Ctrl+K** keresőt.

---

## A saját NAV-teszt beállítása

A NAV külön **tesztrendszert** üzemeltet. Ami oda kerül, az nem bevallás és nem adatszolgáltatás, nem kerül át az
éles rendszerbe, de a NAV tesztrendszere megkapja és tárolja. **Csak annak az adózónak az adatát töltsd oda, amelyhez
saját teszt technikai felhasználód van.** Időigény kb. 15 perc, ügyfélkapus (KAÜ) belépés kell hozzá.

### 1. Technikai felhasználó a NAV-nál

1. Nyisd meg: **https://uam-test.nav.gov.hu** (a bal szélen piros „Teszt környezet” felirat jelzi, hogy jó helyen vagy).
   **Bejelentkezés** → **Bejelentkezés KAÜ-vel**. Első belépéskor töltsd ki a Beállításokat (e-mail, nyelv,
   adatkezelési tájékoztató); ha több adózót képviselsz, a megfelelőnél **Megnyitás**.
2. **Felhasználók** → **Új felhasználó** → a **Technikai felhasználó** kártyán **Létrehozás**:
   - **Jelszó:** legalább 8 karakter, ékezet nélküli betűk és számok, kis- és nagybetűvel. Jegyezd meg.
   - **Megjegyzés:** pl. `eÁFA M2M – teszt`.
   - **Jogosultság:** az eÁFA résznél **„Hozzáférés eÁFA-rendszer interfészhez”**.
   - **Mentés.**
3. A **Részletek** oldalon lesz a **Felhasználónév** (15 karakter) és az **XML aláírókulcs**. (A cserekulcs nem kell.
   A „Kulcsgenerálás” gombot ne nyomd meg, mert a régi kulcs azonnal érvénytelen lesz.)
4. Lépj át az eÁFA tesztrendszerbe (**https://eafa-test.nav.gov.hu**, KAÜ) → ☰ → **Felhasználók** → az új technikai
   felhasználónál **Szerkesztés** → pipáld be mindhárom jogot: **bevallás kezelés**, **bevallás jóváhagyás**,
   **kényelmi szolgáltatások, lekérdezések** → mentés.

### 2. Felvétel az MP eÁfába

- **Windows:** dupla kattintás az **MP eÁfa – NAV-teszt beállítása** ikonon.
- **Mac:** a programban az **Első lépések** → **NAV-teszt** lépése megmutatja a parancsot, amelyet a Terminálba kell
  bemásolni.

A beállító:

1. kéri az adózó **adószámát** (8 jegy vagy `12345678-1-23`), és hogy `IGEN`-nel jóváhagyd;
2. kéri a **felhasználónevet**, a **jelszót** és az **aláírókulcsot**. Mindhármat a NAV „Részletek” oldaláról
   **Másolás**-sal vidd át, egyenként, és illeszd be (jobb klikk vagy Ctrl+V / Cmd+V). A jelszó és a kulcs gépelés
   közben nem látszik. A véletlen szóközt és sortörést a program kiveszi;
3. **rögtön ellenőrzi** az adatokat egy csak olvasó lekérdezéssel, és megmondja, mi a helyzet:

| Üzenet | Teendő |
|---|---|
| **KAPCSOLAT RENDBEN** | kész |
| hibás felhasználónév vagy jelszó / hibás aláírókulcs | a program felajánlja az újbóli megadást; az **aláírókulcsot** másold, ne a cserekulcsot |
| a felhasználó nem ehhez az adószámhoz tartozik / nincs eÁFA-joga | nézd meg az 1/4. pont három jogát, és hogy jó adózónál hoztad-e létre |
| a géped órája eltér | állítsd be a pontos időt, utána újra |
| a NAV nem érhető el | internet, tűzfal, VPN; később újra (az adatokat nem kell újra megadni) |

A program a jelszóból csak a NAV-nak küldendő kivonatot tárolja, a kulccsal együtt titkosítva (Windowson a Windows
saját titkosításával, Macen a Kulcskarikában), csak a te felhasználódnak. Egyszerre egy saját tesztadózó lehet.
Később az ügyféllapon a **Kapcsolat ellenőrzése** gombbal bármikor újraellenőrizheted.

### 3. Megerősítő kód a NAV-tesztben

NAV-teszt környezetben a **Feltöltés** és a **Benyújtás** előtt a felületen **Kód kérése** gomb van. A kódot a program
**abba az ablakba írja ki, amelyik a program indításakor nyílt** (Windowson a fekete ablak, Macen a Terminál), például:

```
  NAV-TESZT — megerősítő kód (a felületen kell begépelni)
  Művelet:   FELTÖLTÉS a NAV-tesztbe
  Adózó:     12345678 — Minta Kft.
  Időszak:   2026-10-01 – 2026-10-31 · v1
  KÓD:       K7Q-F3M     (2 percig érvényes, egyszer használható)
```

Nézd meg, hogy a kód fölötti sorok arra a lépésre szólnak-e, amelyet te indítottál, és csak akkor gépeld be. A kód
2 percig érvényes, egyszer használható, 3 próbálkozásod van; 10 hibás kód után a programot újra kell indítani. A
benyújtásnál a kódot a hash és az `ELFOGADOM` begépelése **után** kérd. A KAMU környezetben nincs kód.

**Ne indítsd a programot** a Claude asztali app Terminál paneljéből vagy fejlesztői környezet (VS Code, Cursor,
JetBrains) termináljából, mert azokat más program is olvashatja; ilyenkor a NAV-tesztbe író lépést a program meg is
tagadja. A parancsikont vagy egy önálló terminálablakot használj.

---

## Új ügyfél felvétele

**Oldalsáv → Új ügyfél** (vagy az Ügyfelek nézetben). Kitöltendő:

| Mező | Mit írj? |
|---|---|
| **Név** | az ügyfél neve |
| **Adószám** | 8 jegy vagy teljes alak; NAV-teszthez a saját tesztadózód adószáma |
| **Gyakoriság** | havi, negyedéves vagy éves bevalló |
| **Forrás** | *SAP-export* vagy *NAV-sablon* (lásd a következő fejezetet) |
| **Környezet** | *KAMU* az első körhöz, utána *NAV-TESZT* |
| **Adókód-tábla** | „minta adókód-tábla” – később bővíthető |
| **Felelős**, címkék, csoport | a munkaszervezéshez (nem kötelező) |

Sok ügyfelet egyszerre is felvehetsz Excelből: **Adatcsere → Ügyféllista importja** (előbb előnézetet mutat, csak
jóváhagyás után ír).

**Ügyfélcsoport-sablonok:** ha több hasonló ügyfeled van (pl. „havi SAP-os kereskedők”), a csoport beállításait egy
lépésben adhatod az új ügyfélnek.

---

## A bemenet: milyen fájlból dolgozik?

**(a) SAP áfa-analitika export** (CSV, `;` elválasztó, UTF-8, első sor a fejléc). Összeg ezres ponttal és
tizedesvesszővel, negatív záró mínusszal (`10.000,00-`); dátum `NN.HH.ÉÉÉÉ`, `ÉÉÉÉ.HH.NN` vagy `ÉÉÉÉ-HH-NN`. Oszlopok:

`Bizonylatszám; Referencia (számlaszám); Bizonylatfajta; Bizonylatdátum; Könyvelési dátum; Teljesítés dátuma;
Főkönyvi számla; Áfakód; Partner neve; Partner adószáma; Közösségi adószám; Külföldi adóazonosító; Magánszemély;
Ország; Irányítószám; Város; Cím; Adóalap HUF; Adó HUF; Módosító/sztornó`

A saját áfakódjaidat (pl. `A27`, `V27B`) az ügyfél **adókód-táblája** rendeli a NAV standard adókódjaihoz. Ha a
program ismeretlen kódot talál, megáll, és a NAV-katalógusból keresve hozzárendelheted (0.8-tól **javaslatot** is ad
a hasonló kódok alapján; a döntés a tiéd).

**(b) Kitöltött NAV eÁfa Excel-sablon** – a NAV saját sablonja, bármely könyvelőprogram adataiból kitölthető. Az üres
sablon és a NAV kitöltési segédlete a »Saját próba« munkatér **Minták** mappájában van.

**Más könyvelőprogram exportja:** egyedi **exportprofil** írható (oszlopnevek, elválasztó, dátumformátum). A
**Bemeneti eszközök → Export-előnézet és exportprofil-vázlat** segít elkészíteni, az **Adatcsere → Exportprofil-könyvtár**
pedig a kollégák között megosztani.

**Hová tedd a fájlt?** Bárhonnan feltöltheted (Új bevallás → *Új fájl feltöltése*), de ha az ügyfél mappájában a
`02` kezdetű mappába teszed, a program **magától megtalálja** a legfrissebbet, és felajánlja.

**Előellenőrzés:** az összeállítás előtt a **Bemenet** lépésben a program egyszerre kilistáz minden akadályt (hiányzó
oszlop, hibás dátum, ismeretlen kód), a pontos cellával és a teendővel.

---

## A havi bevallás öt lépése

**Ügyfelek → az ügyfél → Új bevallás** (vagy a Napindítón a határidő sorában). A lépésjelző végig mutatja, hol tartasz.
Ha frissíted az oldalt (F5), ugyanott folytatod. Billentyűvel: `Alt+Enter` a következő lépés, `Alt+1` … `Alt+5`
ugrás egy lépésre.

**Gyorsítás – „Mint múlt hónapban”:** egy gombbal átveszi az előző időszak beállításait (környezet, bemenet helye,
bevallás fajtája), csak az időszakot lépteti.

### 1. Bemenet

- **Környezet:** KAMU (helyi próba) vagy NAV-TESZT.
- **Fájl:** feltöltés vagy választás (a 02-es mappából felajánlott fájl).
- **Időszak:** pl. `2026-11`, negyedévesnél `2026-Q4`.
- **Fajta:** alapbevallás vagy önellenőrzés; visszaigénylés kérése.
- **Adókódok:** ismeretlen kódnál itt rendeled hozzá a NAV-kódot.
- **Export-különbség:** ha ugyanarra az időszakra már futott összeállítás, a program megmutatja, mi változott az előző
  exporthoz képest (új, törölt, módosult tételek).

### 2. Összeállítás

- **Három nagy szám:** fizetendő adó (36. sor), levonható adó (76. sor) és az elszámolandó különbözet, színnel és
  szöveggel: **befizetendő**, **visszaigényelhető** vagy **átvihető**.
- **Mi történt:** forrásfájl → sorok → tételek → bevallás, az állomány azonosítójával (hash).
- **Bontás bevallási soronként** (tétel, adóalap, adó), a teljes **Sortábla** az ügyféllapon.
- **Hibák és figyelmeztetések** magyar mondattal. Hiba esetén nem lehet továbblépni; figyelmeztetésnél igen, de
  érdemes elolvasni (pl. hibás partner-adószám, duplikált bizonylat, késői számla, kerekítési különbözet a 36./76.
  sorban).
- **Tételszintű megjegyzés:** egy-egy tételhez belső megjegyzést fűzhetsz (pl. „ügyféllel egyeztetve, rendben”).
- **Négy szem:** egy kolléga a benyújtás előtt helyben jóváhagyhatja a munkádat. Ez tájékoztató jelzés, a kaput nem
  helyettesíti.
- A **jelentés** (PDF / HTML) és a bevallás állománya itt nyitható meg.

### 3. Egyeztetés (Online Számla)

A program összeveti a bevallás tételeit a NAV Online Számla adataival:

- **Okok szerint csoportosítva** (diagrammal): hiányzik a NAV-nál, hiányzik a bevallásból, összegeltérés,
  partnereltérés, nem ellenőrizhető.
- **Értékhatár-szűrő:** „Eltérés legalább … Ft” – a kis eltérések elrejthetők.
- **Felvételi javaslat:** ha egy tétel a NAV-nál van, nálad nincs, a program javasolja a felvételt; két árva tételt
  **elírás-javaslatként** párba állíthat (pl. elgépelt számlaszám). Ezek csak javaslatok.
- **Lezárás:** egy eltérést indoklással lezárhatsz („ügyféllel egyeztetve”). A más hónapban már tisztázott bizonylatot a
  program jelöli.
- **Partnernek szóló hiányzó-számla lista és levélpiszkozat** szállítónként.
- **Egyoldalas PDF** az ügyfélnek az egyeztetés eredményéről.
- A NAV **várható figyelmeztetései** a benyújtásnál.

Az eltérés a benyújtást nem akadályozza, de a kapunál külön meg kell erősítened (`ELFOGADOM`).

### 4. Feltöltés

Folyamatjelzővel. Eredmény: feldolgozási azonosító, NAV-állapot, a NAV üzenetei (érthető magyarázattal).
NAV-TESZT-ben előbb **Kód kérése**, és a megerősítő kód begépelése (lásd fent). Ha az időszakra a NAV-nál már van
benyújtott bevallás, a program megáll, és önellenőrzést javasol.

### 5. Benyújtás – a kapu

A **kapu** a program legfontosabb biztonsági eleme:

- egymás mellett a **NAV-nál rögzített** és a **saját összesítő**, a határidő és a NAV figyelmeztetései;
- Online Számla-eltérésnél a tételszám és a NAV szövege kódonként;
- a bevallás **hash-ének első 8 karakterét kézzel** kell begépelned, eltérésnél az **`ELFOGADOM`** szót is;
- a **Benyújtható** jelzés csak ezek után lesz zöld (NAV-TESZT-ben a megerősítő kód is kell).

Utána: **Benyújtva**, benyújtási napló, a NAV feldolgozási eredménye. A benyújtás előtt a **benyújtás előtti
ellenőrzőlista** (tájékoztató) és a **kockázati pontszám** is megjelenik.

**Benyújtás után:** a **befizetési tájékoztató** (melyik NAV-számlára, mennyit, milyen határidővel), a bevallás
**nyomtatványa PDF-ben és Excelben** (ÁNYK-szerű elrendezésben), és az **ügyfél-jóváhagyó összesítő**.

---

## Önellenőrzés

Ha egy már benyújtott időszakot módosítani kell: az ügyféllapon az időszak sorában **Önellenőrzés**, vagy az Új
bevallás első lépésében a **fajta: önellenőrzés**. A program a javított exportból összeállítja a 04-es lapot, kiszámolja
a különbözetet és az **önellenőrzési pótlékot** a jegybanki alapkamat-táblájából.

Az alapkamat-tábla a csomag készítésének napjáig igazolt. Későbbi napra a Napindító **Alapkamat megerősítése** gombjával
erősítsd meg (a program összeveti az MNB nyilvános oldalával – ehhez internet kell). Ha az MNB azóta kamatot
változtatott, a program megáll: ilyenkor frissíteni kell.

A **Kalkulátorok** között önellenőrzés előtti becslés is van, amely a bevallást nem módosítja.

---

## Az ügyféllap

**Ügyfelek → az ügyfél neve.** Fent a profil (adószám, gyakoriság, környezet, felelős), a határidők és a
**Kapcsolat ellenőrzése** gomb (NAV-teszt). Fülek:

| Fül | Mit látsz? |
|---|---|
| **Időszakok története** | időszakonként az összeállítások, feltöltések, benyújtások, önellenőrzések idővonallal (ki, mikor, melyik verzió), **Folytatás** / **Benyújtás…** / **Önellenőrzés** gombokkal; 12 havi egyenleg-grafikon |
| **Sortábla** | a bevallás teljes sortáblája, sorról sorra |
| **Összehasonlítás** | az időszak az előzőhöz képest, a kiugró változások jelölve |
| **Elemzés** | sor-levezetés (melyik tételekből jön egy sor), gyanús tételek (duplikált, késői), hiba- és eltéréslista Excelbe, trend |
| **Tételkereső** | keresés bizonylatszámra, partnerre (név, adószám) vagy összegre az ügyfél összes összeállításában |
| **Ügyféliratok** | ügyfél-jóváhagyó összesítő, exportminta, az adókód-tábla Excelbe, befizetési tájékoztató, nyomtatvány |
| **Jegyzetek** | belső megjegyzés az időszakhoz (címzettel, lezárással) és a kipipálható zárási ellenőrzőlista |
| **Jegyzetfüzet** | időbélyeges szabad jegyzetek az ügyfélről |
| **Fájlok** | az ügyfél fájljai: megnyitás, letöltés |

A kedvenc ügyfeleket csillaggal jelölheted: ezek a lista tetején és a Ctrl+K keresőben elöl vannak. A legutóbb
megnyitott ügyfelek is gyorsan elérhetők.

---

## Munkaszervezés

### Munkaszervezés (nézet)

- **Állapotmátrix:** ügyfél × időszak táblázat 3, 6 vagy 12 hónapra – egy pillantással látod, hol tart minden bevallás.
- **Terhelés felelősönként:** ki hány bevallással áll.
- **Naptárexport (.ics):** a határidők a saját naptáradba (Outlook, Google, Apple). A fájl ügyfélneveket tartalmaz,
  ezért a program előtte figyelmeztet. Feliratkozható, állandó naptár is készíthető.
- **Hó eleji tömeges előkészítés:** az összes ügyfél új időszakának előkészítése egy lépésben.
- Munkanaptár (áthelyezett munkanapok), címkék, archiválás, **helyettesítés**, heti összefoglaló, időráfordítás.

### Munkatábla

- **Kanban-tábla** a bevallásokról (teendő → folyamatban → feltöltve → benyújtva), húzással vagy gombbal léptethető.
- **Havi naptár** a határidőkkel.
- **Emlékeztetők** ügyfelenként (pl. „hétfőn hívd fel a bérszámfejtés miatt”).
- **Terhelés-előrejelzés 30 napra** és **ügyfél-egészségpontszám** (késések, hibák, eltérések alapján; tájékoztató).
- **Átadólap a helyettesnek:** egy kattintással összefoglaló a nyitott munkákról, ha szabadságra mész.

### Ügyfélkommunikáció

- **Bekérő** és **befizetési emlékeztető** e-mail-piszkozat (`.eml`) egy gombbal. A program semmit nem küld el: a
  levelet a levelezőprogramodban te nézed át és küldöd. A sablonok az iroda saját szövegére cserélhetők.
- Az ügyfél **dokumentumlistája**, a **jóváhagyás állapota** és a **kommunikációs napló**.

### Műveletnapló

Ki, mikor, mit, milyen eredménnyel csinált. Szűrhető ügyfélre, felelősre, lépésre, napra és hibakódra (`barmi`: minden
nem sikeres lépés), kereshető, és **CSV-be** letölthető. A régebbi sorok archiválhatók, az „Archívummal” jelölővel
azok is látszanak.

---

## Elemzés és ellenőrzés

### Irodai kimutatások

- **Havi irodai összesítő:** az összes ügyfél egy táblában (befizetendő, visszaigényelhető, állapot).
- **12 havi egyenleg** minden ügyfélre, **szezonális** és **adókulcs-összetétel** változásának jelzése,
  **partnerkoncentráció**.
- **Visszaigénylések követése** a várható kiutalási dátummal.
- **Áfa-pozíció előrejelzés** (tájékoztató).
- **Ügyfél-jövedelmezőség** az időráfordításból és az óradíjból.
- **Mentett nézetek** és a grafikonok mentése **képként (PNG / SVG)**.

### Ellenőrzés és kockázat

Bevallásonként **kockázati pontszám** indoklással: kerek összegek, hétvégi teljesítés, több név egy adószámon,
stornók, előlegek, fordított adózás teljessége, belföldi és közösségi adószám ellentmondása, nagy eltérés a számla
kelte és a teljesítés között. Mellette a **benyújtás előtti tájékoztató lista** és a határidő-túllépés tudnivalói.
**Mind tájékoztató:** a benyújtást nem akadályozza.

### NAV-követés

Egy helyen az egész irodára: mi ragadt be a feltöltés után (benyújtatlan tervezet, megszakadt feldolgozás), mi a
teendő a benyújtás után (befizetés), és melyek a leggyakoribb NAV-üzenetek. A NAV-üzenetekhez az iroda saját
megjegyzést írhat, ezt a következő alkalommal az üzenet mellett látod. Mindez a helyi naplókból, a NAV-hoz nem fordul.

### Keresés minden ügyfélnél

Bizonylatszámra, partnerre vagy összegre keres **az összes ügyfél** összeállításaiban. A találatok csak a képernyőn
jelennek meg, a keresés semmit nem ír.

### Kalkulátorok

Önellenőrzés előtti becslés, késedelmi pótlék, visszaigénylési feltételek, „mi lenne, ha” tételkizárás, arányosítás,
átvihető követelés lánca és gyakoriság-javaslat. Csak számolnak: a bevallást nem módosítják, és jelzik, mit nem
vizsgálnak.

---

## Eszközök

### Bemeneti eszközök

- Az **adókód-tábla** ellentmondásainak ellenőrzése, összevetés egy korábbi mentéssel.
- Az **eÁfa-sablon** hiányzó celláinak listája a beolvasás előtt.
- **Export-előnézet** és **exportprofil-vázlat** szerkesztése.

### Adatcsere

| Funkció | Mire jó? |
|---|---|
| **Exportprofil-könyvtár** | exportprofilok cseréje a kollégák között |
| **Online Számla-lista fájlból** | egyeztetés a NAV Online Számla felületéről letöltött fájlból |
| **Vegyes napló T/K-javaslat** | az áfa-elszámolás könyvelési tételének javaslata |
| **Kézi korrekciók Excelből** | korrekciós tételek naplózva, a bevallásban megjelölve |
| **Dokumentumhivatkozások** | az ügyfélhez csatolt fájlok, linkek |
| **Teendők exportja** | teendők Outlookba / naptárba |
| **Ügyféllista importja** | sok ügyfél egyszerre Excelből |
| **Bankkivonat-párosítás** | a befizetendő áfa párosítása a bankkivonat tételeivel |
| **Analitika-XML fanézetben** | az állomány áttekinthető fában |
| **Adókód-szerkesztő** | az adókód-tábla szerkesztése változatkövetéssel |

Ami ír, az előbb **előnézetet** mutat, és csak jóváhagyás után módosít.

### Megbízhatóság

- **Mentés-visszaállító varázsló** előnézettel.
- A kimenetek **utólagos módosításának észlelése** (ha valaki kézzel átírt egy kész bevallást).
- **Indítási önteszt** és a munkatér **állapotellenőrzése** javaslatokkal.
- **Diagnosztikai csomag** személyes adat nélkül, ha hibát kell bejelenteni (oldalsáv → **Frissítés** →
  **Diagnosztika**).

---

## Beállítások, képernyőzár, megjelenés

**Oldalsáv → Beállítások:**

- **Felelős könyvelő** neve, alapfelelős.
- **Képernyőzár és adatvédelem:** a program tétlenség után zárol (soha / 5 / 10 / **15** / 30 / 60 perc). Kézi zárolás:
  `Ctrl+Shift+L`. **Képernyőmegosztási mód** (`Ctrl+Shift+M`): az adószámok és nevek elmaszkolva, ha kivetítesz vagy
  Teamsen megosztod a képernyőt.
- **Megjelenés:** világos / sötét / rendszer szerinti mód, **betűméret-nagyítás** (négy fokozat), táblasűrűség,
  kezdőnézet.
- **Automatikus munkatér-mentés** induláskor (bekapcsolva; szinkronizált OneDrive / SharePoint mappába nem ment).
- **Karbantartás:** állapotellenőrzés, hibanapló, a műveletnapló archiválása, a beállítások átvitele másik gépre.
- **Értesítések:** a jobb felső harang a határidőkről és a befejezett műveletekről.

---

## Billentyűparancsok

| Billentyű | Mit csinál? |
|---|---|
| `Ctrl+K` (Macen `Cmd+K`) | **parancspaletta**: ugrás bármely ügyfélre (névre vagy adószámra is), nézetre, műveletre; elírástűrő |
| `/` | keresés (az ügyféllapon a tételkereső, máshol az ügyfelek keresője) |
| `N` | Napindító |
| `U` | Új bevallás |
| `M` | Munkaszervezés |
| `L` | Műveletnapló |
| `H` | Súgó (hibakódok) |
| `,` | Beállítások |
| `F` | az oldal első táblázatának gyorsszűrője |
| `T` | táblasűrűség váltása |
| `[` | oldalsáv összecsukása / kinyitása |
| `Alt+←` / `Alt+→` | vissza az előző nézetre / előre |
| `Alt+Enter` | a bevallási varázslóban: tovább (ha a lépés kész); `Alt+Shift+Enter`: vissza |
| `Alt+1` … `Alt+5` | a bevallási varázslóban: ugrás az adott lépésre |
| `Ctrl+Shift+L` | a felület zárolása |
| `Ctrl+Shift+M` | képernyőmegosztási mód |
| `?` | a billentyűparancsok kereshető listája |
| `Esc` | ablak bezárása |

Beviteli mezőben gépelve és nyitott ablaknál a betűs parancsok nem lépnek működésbe.

---

## Frissítés

Ha új változat van, a program szól: az indító ablakában **„FRISSÍTÉS ELÉRHETŐ”**, a felület bal alsó sarkában
**„Frissítés elérhető”**. Három út van, mindegyik ugyanoda vezet:

1. **A programon belül:** oldalsáv → **Frissítés** → a megjelenő ablakban a frissítés indítása. A program kiírja, miről
   mire frissít, és a csomag ellenőrzőösszegét.
2. **Az „MP eÁfa – frissítés” ikonnal** (Windows): zárd be a programot, dupla kattintás az ikonon, `IGEN`.
3. **Új telepítővel:** töltsd le ebből a tárolóból az új `.exe`-t vagy `.pkg`-t, és futtasd (a program legyen bezárva).
   Macen az új `.pkg` után indítsd el a programot: az első indításkor átvált az új változatra.

**Mi marad meg:** a munkatereid, a beállításaid, a NAV-teszt kulcsod és **az előző változat** is. Ha az új változattal
gond van, visszaállhatsz az előzőre: Windowson a program mappájában `frissites.cmd -Visszaallit`.

**Honnan frissít a program?** Alapból egy **frissítési mappából** (tipikusan az iroda SharePoint-mappája, amelyet a
OneDrive szinkronizál), ahová a zip és a mellé tartozó `.sha256` kerül. A telepítővel való frissítéshez elég ez a
tároló.

---

## Biztonsági mentés, másik gép

- **Automatikus mentés:** a program induláskor menti a munkateret (Beállítások → Karbantartás; a Napindító megmutatja,
  hová).
- **Kézi mentés és visszaállítás:** **Megbízhatóság → Mentés-visszaállító varázsló**. A mentés a teljes munkatér
  (ügyfelek, bevallások, naplók), ezért **ne tedd felhőbe** és ne küldd e-mailben.
- **Másik gépre költözés:** telepítsd ott is a programot, állítsd vissza a munkatér mentését, és vidd át a
  beállításokat (Beállítások → Karbantartás → Beállítások átvitele). A **NAV-teszt kulcsot nem lehet átvinni**
  (szándékosan): az új gépen a NAV-teszt beállítását meg kell ismételni.

---

## Adatvédelem és biztonság

- **Minden adat a te gépeden marad.** A program a fejlesztőnek, felhőbe vagy statisztikának semmit nem küld. Hálózatra
  csak a NAV tesztrendszeréhez fordul (ha te kéred), és az alapkamat megerősítéséhez az MNB nyilvános oldalához.
- **A felület csak a te gépedről érhető el** (`127.0.0.1`), egyszer használatos munkamenet-tokennel.
- **A NAV-teszt kulcs titkosítva** tárolódik, csak a te felhasználódnak. **Éles kulcsot a program nem tárol**, és éles
  NAV-lépést ez a változat nem végez.
- **A NAV tesztrendszerébe csak az az adózó** mehet, akinek a teszt-hozzáférését beállítottad; más adószámot a program
  nem enged oda. Harmadik fél (pl. ügyfél) adatát csak az ő hozzájárulásával és az ő teszt-hozzáférésével töltsd fel.
- **Ne tedd a munkatereket OneDrive-, SharePoint- vagy iCloud-mappába**: a program ezt nem is engedi.
- **A program fájljai írásvédettek**, és minden indításkor ellenőrzőösszeggel ellenőrzi őket; ha valami módosult, nem
  indul el, és megmondja, mi tér el (javítás: újratelepítés vagy `frissites.cmd -Javit`).
- A NAV felé menő kérésekben a program azonosítója és fejlesztőjének kapcsolattartási adatai mennek (a NAV ezt minden
  kérésben előírja).

---

## Gyakori kérdések, hibaelhárítás

| Jelenség | Teendő |
|---|---|
| Windows: „A Windows megvédte a számítógépet” | **További információ** → **Futtatás mindenképp** (a telepítő nincs kódaláírással ellátva) |
| Mac: „nem ellenőrzött fejlesztő” / nem nyílik meg | Rendszerbeállítások → Adatvédelem és biztonság → **Megnyitás mindenképp** (lásd [Telepítés Macre](#telepítés-macre)) |
| Mac: „sérült az alkalmazás” | a Terminálban: `xattr -dr com.apple.quarantine ~/Applications/MP\ eÁfa.app` |
| Nem nyílik meg a felület | a fekete ablakban / Terminálban kiírt `http://127.0.0.1:…/#token=…` címet másold a böngészőbe |
| „Nincs kapcsolat a háttérrel” / „A munkamenet lejárt” | bezártad az indító ablakot: indítsd újra a programot, majd **Újracsatlakozás** |
| „Hiányzik a munkamenet-token” | a programot az ikonnal indítsd, ne könyvjelzőből (a token minden indításkor új) |
| A NAV-TESZT nem választható | még nincs beállítva a NAV-teszt hozzáférés, vagy nem az ikonnal indítottad; a felület megmondja, mi hiányzik |
| Nem látom a megerősítő kódot | az indító ablakban van (`KÓD:` sor), nem a böngészőben |
| „A megerősítő kód nem egyezik / lejárt” | **Új kód kérése**: a kód 2 percig és egyszer jó |
| „Túl sok hibás megerősítő kód” | zárd be az indító ablakot, és indítsd újra a programot; nézd meg a Műveletnaplót |
| „Az időszakra már van benyújtott bevallás” | alapbevallás nem tölthető fel újra: válaszd az **Önellenőrzést** |
| `FORBIDDEN` az első feltöltésnél / benyújtásnál | a technikai felhasználónak hiányzik valamelyik eÁFA-jog (bevallás kezelés / jóváhagyás) |
| Ismeretlen áfakód (`ADOKOD_ISMERETLEN`) | rendeld hozzá a NAV-kódot a Bemenet lépésben (a program javasol) |
| „A program fájljai módosultak”, nem indul | telepítsd újra ugyanazt a változatot, vagy `frissites.cmd -Javit` |
| A képernyő lezárt | a feloldó kód az indító ablakban jelenik meg (vagy a beállított módon oldható fel) |
| Bármely hiba | a hibaüzenet alatt: **„Mit tegyek?”**; a teljes, kereshető kódlista a **Súgóban** (`?`) |

**Hibabejelentés:** a hibakódot és a magyar leírását írd meg, képernyőképpel; ha kérik, a **diagnosztikai csomagot**
(oldalsáv → Frissítés → Diagnosztika; személyes adat nélkül). Adatot (exportot, bevallást, kulcsot) ne küldj.

---

## Eltávolítás

**Windows:** *Beállítások → Alkalmazások → Telepített alkalmazások* (vagy *Vezérlőpult → Programok és szolgáltatások*) →
**MP eÁfa – próbaváltozat** → *Eltávolítás*. Előtte zárd be a programot.

**Mac:** húzd a Kukába a `~/Applications/MP eÁfa.app`-ot.

**Mi marad meg:** a munkatereid és a tárolt NAV-teszt kulcs **nem törlődnek** (az eltávolító kiírja, hol vannak).
Egy újratelepítés ezeket átveszi. Ha végleg nincs rájuk szükséged, töröld kézzel:

| | Windows | Mac |
|---|---|---|
| Munkaterek | `%USERPROFILE%\MP eAfa proba`, `%USERPROFILE%\MP eAfa sajat proba` | `~/MP eAfa proba`, `~/MP eAfa sajat proba` |
| Program, kulcs | `%LOCALAPPDATA%\MP-eAfa-proba` | `~/Library/Application Support/MP-eAfa-proba`, és a Kulcskarikában a `szemeti-eafa` bejegyzések |

A NAV tesztfelületén létrehozott technikai felhasználót a NAV felületén törölheted.

---

## Amit a program (még) nem tud

- **Éles bevallás benyújtása** ebből a próbaváltozatból nem lehetséges.
- A helyi próbaszerver (KAMU) a NAV üzleti szabályait nem futtatja: azt csak a NAV-teszt mutatja meg.
- Kísérleti, csak parancssorból: javítás NAV-értesítésre, helyesbítés, átvezetés más adónemre, melléklapok.
- Nem támogatott: A60 összesítő nyilatkozat, csatolmány, külföldi vagy postai kiutalás.
- Más könyvelőprogram exportjához nincs kész profil (egyedi profil írható, lásd fent).
- A telepítők nincsenek kódaláírással ellátva (Windows) és az Apple-nél hitelesítve (Mac).
- A macOS-változatot és a NAV-teszt kulcs Macen való tárolását valódi Macen még kevesen próbálták: kérjük, jelezz
  minden furcsaságot.

---
## Verziók

| Verzió | Mi újság? |
|---|---|
| **0.8** | Telepítő Windowsra és Macre, beépített Pythonnal; Mac-támogatás; munkatábla és határidő-naptár; egyeztetési elemző; irodai kimutatások; adatcsere (exportprofilok, bankkivonat-párosítás, ügyféllista-import); kockázati jelzések; képernyőzár és képernyőmegosztási mód; kényelmesebb felület (rendezés, szűrés, keresés minden ügyfélnél). |

Az egyes kiadások részletei a [kiadások oldalán](https://github.com/molnar-iroda/eafa-kiadasok/releases) vannak, a
programon belül pedig az **Újdonságok** panelen.

## Erről a tárolóról

- Ide csak a kész telepítők és a leírás kerül. Forráskód, ügyféladat, tesztadat nincs és nem is lesz itt.
- A telepítők nincsenek kódaláírással ellátva (Windows) és az Apple-nél hitelesítve (Mac), ezért figyelmeztet az
  első megnyitáskor a rendszer. Ez a fenti lépésekkel engedélyezhető.
- Kérdés, hibabejelentés: a program fejlesztőjének.
