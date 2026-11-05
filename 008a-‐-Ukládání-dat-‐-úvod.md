# Ukládání dat v Androidu (Persistence)

Když uživatel aplikaci zavře, "sestřelí" ji v paměti RAM nebo restartuje telefon, veškerá data, která jsme si drželi pouze v proměnných (nebo ve ViewModelu), nenávratně zmizí. Pokud chceme, aby si aplikace něco pamatovala i po svém dalším spuštění, musíme data uložit trvale (persistentně) do úložiště zařízení.

V Androidu se způsob uložení vybírá podle toho, **jaká data** a v **jakém množství** chceme ukládat.

---

## 1. Malá a jednoduchá data (Klíč – Hodnota)

Tento přístup je ideální pro ukládání uživatelských nastavení, předvoleb (např. zapnutý tmavý režim), uložení jména přihlášeného uživatele nebo nejvyššího dosaženého skóre ve hře. Data se ukládají ve formátu `klíč = hodnota` (např. `"USERNAME" = "Karel"`).

*   **SharedPreferences:** Tradiční a nejjednodušší způsob. Data se na pozadí ukládají do malého XML souboru. Je to velmi rychlé na implementaci, ale z dnešního pohledu už to Google považuje za zastaralou technologii (nemá rádo běh na hlavním vlákně a neumí dobře pracovat se složitějšími datovými typy).
*   **Jetpack DataStore (Preferences):** Moderní náhrada za SharedPreferences. Využívá Kotlin Coroutines (asynchronní programování), takže nikdy nezablokuje uživatelské rozhraní. Je to bezpečnější a robustnější varianta, která je dnes považována za standard pro ukládání jednoduchých dat.

## 2. Strukturovaná data a seznamy (Databáze)

Pokud potřebujete ukládat desítky, stovky nebo tisíce položek (např. seznam úkolů, historii objednávek, katalog produktů), klíč-hodnota už nestačí. Potřebujete plnohodnotnou relační databázi.

*   **SQLite:** Samotný operační systém Android obsahuje zabudovanou databázi SQLite. Psát ale surové SQL dotazy ručně je zdlouhavé a náchylné na chyby.
*   **Jetpack Room:** Moderní a oficiálně doporučovaný způsob práce s databází v Androidu. Room funguje jako "chytrý překladač" (ORM). Místo psaní SQL tabulek si vytvoříte běžnou Kotlin třídu (např. `data class Kolo(...)`) a pomocí speciálních anotací (`@Entity`, `@Dao`, `@Database`) z ní Room automaticky vygeneruje databázi. Poskytuje kontrolu chyb už při kompilaci a skvěle se integruje s ViewModelem a LiveData/Flow.

## 3. Binární data a velké soubory (Souborový systém)

Databáze není vhodná pro ukládání velkých souborů, jako jsou fotografie, natočená videa, stažená PDF nebo zvukové nahrávky. Tyto soubory ukládáme přímo do souborového systému telefonu.

*   **Interní úložiště (Internal Storage):** Soukromý píseček vaší aplikace. Co uložíte sem, to neuvidí žádná jiná aplikace v telefonu ani uživatel přes správce souborů. Ideální pro dočasné soubory (cache) nebo citlivá data. Když uživatel aplikaci odinstaluje, tato data se automaticky smažou.
*   **Externí úložiště (External/Shared Storage):** Veřejný prostor telefonu (složky jako *Downloads*, *Pictures*, *Documents*). K uložení (a čtení) dat sem už aplikace musí žádat uživatele o systémová oprávnění (Permissions). Soubory zde zůstávají i po odinstalování aplikace.

---

## Shrnutí: Co kdy vybrat?

| Typ uložení | Ideální pro | Technologie / Nástroj |
| :--- | :--- | :--- |
| **Klíč – Hodnota** | Nastavení, skóre, filtry, stav aplikace | `DataStore` (příp. `SharedPreferences`) |
| **Lokální databáze** | Strukturovaná data, seznamy, offline režim, cache ze serveru | `Room Database` (nadstavba SQLite) |
| **Soubory** | Fotografie, média, PDF, exporty dat | File I/O (`java.io.File`, `MediaStore`) |