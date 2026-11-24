---
project_outline: "[[00-project/01-project-outline]]"
---

<!-- @slide Okos parkolóház-kezelő rendszer -->

# Okos parkolóház-kezelő rendszer

<!-- @gap 3 -->

<!-- @set-align center -->

**Rendszerspecifikáció, technikai javaslat és megvalósítási terv**

Microsoft SQL Server • T-SQL • konkurens tranzakciókezelés • teljesítményoptimalizálás

Bata Marcell • WNJFN3 • 2026-LA-04 • Témavezető: Lénárt Anett

---

<!-- @slide A specifikáció összefoglalása -->

# A specifikáció összefoglalása

<!-- @set-align center -->

Adatbázis-központú üzleti logika és biztonságos tranzakciókezelés.

- **Cél:** Legalább 12 táblás, 3NF relációs adatbázis és arra épülő, vékony webes kezelőfelület megvalósítása.
- **Szereplők:** Ügyfél (keresés, foglalás, lemondás), Üzemeltető (foglaltsági és bevételi statisztikák), Menedzser (adatbázis-szintű hibakezelés).
- **Kritikus pont:** A kettős foglalások megbízható megakadályozása egyidejű (konkurens) kérések esetén.
- **Központi elv:** A díjszámítás, az ütközésvizsgálat és az állapotkezelés szigorúan adatbázis-szinten valósul meg.

---

<!-- @slide Fő felhasználói utak és követelmények -->

# Fő felhasználói utak és követelmények

<!-- @set-align center -->

Az adatbázis megbízhatósága áll a felhasználói élmény hátterében.

<!-- @columns 2 5 -->

## Ügyfél útja
1. **Keresés:** Időintervallum megadása.
2. **Lekérdezés:** Szabad parkolóhelyek listázása.
3. **Foglalás:** Hely kiválasztása a webes felületen.
4. **Ütközésvizsgálat:** Tranzakciós újraellenőrzés a háttérben.
5. **Visszajelzés:** Sikeres rögzítés és díjszámítás, vagy rollback.

<!-- @col-break -->

## Fő követelmények
- **Kötelező:** Szabad hely keresése, tranzakciós foglalás és lemondás, saját foglalások kezelése.
- **Kötelező:** Be- és kihajtás, valamint parkolási díjszámítás adatbázis-oldali logikával.
- **Kötelező:** Üzemeltetői statisztikák és többtáblás aggregációk.
- **Kötelező:** Reprodukálható adatgenerálás (min. 100 000 esemény) és lekérdezés-optimalizálás.

<!-- @set-align center -->
*Lehetséges későbbi bővítések: EV-töltőhelyek kezelése, dinamikus tarifaképzés, online fizetés, rendszámfelismerés, parkolóházak felosztása parcellákra.*

---

<!-- @slide Technikai javaslat – Adatbázis és adatmodell -->

# Technikai javaslat – Adatbázis és adatmodell

<!-- @set-align center -->

Az architektúra magja a Microsoft SQL Server alapú, szigorú integritású relációs adatbázis.

<!-- @columns 2 5 -->

## Adatbázis-platform
- **RDBMS:** Microsoft SQL Server
- **Nyelv:** SQL és T-SQL
- **Integritás:** Elsődleges és idegen kulcsok, hivatkozási integritás, egyediségi és ellenőrző megszorítások (`UNIQUE`, `CHECK`)

<!-- @col-break -->

## Adatmodell (min. 12 tábla, 3NF)
- Parkolóházak, szintek, parkolóhelyek, parkolóhely-állapotok
- Ügyfelek, járművek, bérletek, tarifák
- Foglalások, parkolási események, fizetések, karbantartási időszakok

<!-- @set-align center -->
*Minden alapvető üzleti szabály és állapotátmenet az adatbázis-sémához kötve kerül kikényszerítésre.*

---

<!-- @slide Technikai javaslat – Üzleti logika és webes réteg -->

# Technikai javaslat – Üzleti logika és webes réteg

<!-- @set-align center -->

Egyértelmű felelősségmegosztás az adatbázis- és a webes réteg között.

<!-- @columns 2 5 -->

## Adatbázis-oldali logika (T-SQL)
- **Tárolt eljárások és függvények:** Szabad hely keresése, foglalás létrehozása és lemondása
- **Folyamatkezelés:** Be- és kihajtás kezelése, parkolási díj számítása
- **Triggerek:** Állapotváltozások követése és naplózási feladatok indokolt esetben

<!-- @col-break -->

## Webes réteg (demonstráció)
- Korszerű szerver- és kliensoldali webtechnológia (vékony szolgáltatásréteggel)
- Közvetlenül az adatbázis-oldali T-SQL eljárásokat hívja meg
- Korlátozott funkcionális terjedelem; nem helyettesíti és nem kerüli meg az adatbázis szabályait

<!-- @set-align center -->
*A webes felület szerepe az adatbázis-funkciók és az üzemeltetői statisztikák átlátható demonstrálása.*

---

<!-- @slide Konkurencia és teljesítményoptimalizálás -->

# Konkurencia és teljesítményoptimalizálás

<!-- @set-align center -->

Natív SQL Server tranzakciókezelés, mérhető lekérdezési teljesítmény és reprodukálható tesztkörnyezet.

- **Konkurens foglalások:** Legalább két tranzakciós vagy zárolási megközelítés összehasonlítása (pl. pesszimista sorzárolás vs. magasabb izolációs szint) konzisztencia, válaszidő és párhuzamos terhelés szempontjából.
- **Izolációs szintek:** Az SQL Server izolációs szintjeinek (`READ COMMITTED`, `REPEATABLE READ`, `SERIALIZABLE`, `SNAPSHOT`) vizsgálata a kettős foglalás kizárására.
- **Tesztadatok:** Reprodukálható szkript legalább 100 000 foglalási és parkolási esemény generálásához.
- **Összetett lekérdezések (min. 10):** Időintervallum-keresés, foglaltsági és kihasználtsági statisztika, bevételi kimutatás, ügyfél-/járműtörténet, többtáblás aggregáció.
- **Optimalizálás (min. 5 lekérdezés):** Indexelés és lekérdezés-átírás számszerű előtte-utána kiértékeléssel.

*Mérőeszközök: `Actual Execution Plan`, `SET STATISTICS IO` és `SET STATISTICS TIME`.*

---

<!-- @slide A 2. félév megvalósítási terve -->

# A 2. félév megvalósítási terve

<!-- @set-align center -->

Iteratív megvalósítás az adatmodelltől a terheléses mérésekig.

1. **Környezet és adatmodell (M1):** SQL Server fejlesztői környezet, verziókezelt repó, 3NF adatbázis-séma és megszorítások létrehozása.
2. **T-SQL üzleti logika (M2):** Tárolt eljárások, függvények és triggerek implementálása a foglaláshoz, be-/kihajtáshoz és díjszámításhoz.
3. **Konkurencia és adatgenerálás (M3):** Két zárolási/tranzakciós megközelítés terheléses tesztelése, 100 000+ tesztesemény generálása.
4. **Lekérdezések és optimalizálás (M4):** Min. 10 komplex SQL lekérdezés elkészítése, min. 5 lekérdezés optimalizálása végrehajtási tervek alapján.
5. **Webes felület és dokumentáció (M5):** Ügyfél- és üzemeltetői nézet bekötése az eljárásokra, mérési eredmények és hibakezelés dokumentálása.

---

<!-- @slide Nyitott kockázatok és tervezési döntések -->

# Nyitott kockázatok és tervezési döntések

<!-- @set-align center -->

A megvalósítás során kezelendő fő technikai és tervezési kockázatok.

1. **Konkurencia és deadlock-kockázat:** A túlzott zárolás lassíthatja a rendszert vagy holtponthoz vezethet, a gyenge védelem pedig kettős foglalást okozhat. *Kezelés:* Két SQL Server zárolási/izolációs stratégia terheléses összehasonlítása és indokolt kiválasztása.
2. **Teljesítmény 100 000+ rekordnál:** Nagy adatmennyiség mellett az időintervallum-keresések és a többtáblás aggregációk lelassulhatnak. *Kezelés:* Célzott összetett és fedő indexek tervezése `Actual Execution Plan` és `STATISTICS IO/TIME` alapján.
3. **Fókuszvesztés a webes felületen:** A túlbonyolított frontend elvonhatja az időt az adatbázis-fejlesztéstől. *Kezelés:* Korlátozott, funkcionális UI és vékony szolgáltatásréteg fenntartása.
4. **Hibás vagy jogosulatlan műveletek:** Érvénytelen kérések inkonzisztens állapotot okozhatnak. *Kezelés:* Szigorú adatbázis-szintű validáció, tranzakciós rollback és dokumentált hibakezelés.

---

<!-- @slide Következő lépések -->

# Következő lépések

<!-- @set-align center -->

Az azonnali teendők a 2. féléves fejlesztés elindításához.

- **Környezet előkészítése:** Microsoft SQL Server példány és reprodukálható, verziókezelt adatbázis-szkriptek kialakítása.
- **Végleges E-R modell:** A legalább 12 táblás séma, kulcsok, állapotátmenetek és díjszámítási szabályok pontosítása.
- **Zárolási kísérlet:** A párhuzamos foglalások ütközésvizsgálatának prototipizálása két eltérő T-SQL tranzakciós megközelítéssel.
- **Backend választás:** A vékony szolgáltatásréteg technológiájának és az SQL Server kapcsolatkezelésének (driver, connection pooling) véglegesítése.

*A siker kulcsa: adatkonzisztencia, dokumentált tranzakciókezelés és számszerűen igazolt teljesítményjavulás.*
