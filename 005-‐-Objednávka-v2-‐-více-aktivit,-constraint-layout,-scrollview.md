Budeme pokračovat s objednávkou... ale víceméně začneme znovu....

`MyApp005ObjednavkaV2`


# Tvorba ConstraintLayoutu od nuly: Krok za krokem

Při tvorbě moderního uživatelského rozhraní v Androidu je doporučeno využívat `ConstraintLayout`. Následující návod popisuje, jak krok za krokem vystavět obrazovku z prázdného rozvržení a jak správně definovat vazby (constraints) mezi jednotlivými prvky.

---

## 1. Příprava projektu (Zkopírování zdrojů)

Než se začne se samotnou tvorbou vizuální části, je nutné do nového projektu přenést zdroje (resources) z předchozích úkolů:
* **Obrázky:** Soubory (např. fotografie kol) jsou zkopírovány do složky `res/drawable`.
* **Texty a barvy:** Je přenesen obsah souborů `strings.xml` a `colors.xml`.
* **Logika aplikace:** Je připraven kód s posluchači událostí (`setOnClickListener`) z předchozího `MainActivity.kt`.

---

## 2. Postup skládání prvků na obrazovku

Při vkládání komponent na plochu se v Android Studiu (v záložce Design) uplatňují následující pravidla a postupy.

### A. Chybějící vazba (Červená chyba)
* **Situace:** Na prázdnou plochu je přetažen první prvek (např. `TextView` pro nadpis).
* **Problém:** Prvek sice na ploše zůstane, ale ve stromu komponent (Component Tree) je signalizována červená chyba.
* **Vysvětlení:** Systém nezná pozici prvku. Pokud není definována alespoň jedna vodorovná a jedna svislá vazba, prvek je při spuštění na reálném zařízení automaticky přesunut do levého horního rohu (na souřadnice `[0,0]`).

### B. Vytvoření prvních vazeb (Kotevní body a centrování)
* **Postup:** Kotevní body (kolečka) na hranách prvku jsou tažením myši připojeny k hornímu, levému a pravému okraji obrazovky.
* **Výsledek:** V zobrazení kódu (Split) jsou automaticky vygenerovány atributy jako `app:layout_constraintTop_toTopOf="parent"`. Nastavením protichůdných vazeb (tahem zleva i zprava k okrajům displeje) je dosaženo automatického vycentrování prvku.

### C. Zlaté pravidlo ConstraintLayoutu: Použití `0dp`
* **Postup:** Na plochu je vložen obrázek kola (`ImageView`) a je ukotven k okrajům.
* **Zásada:** Pokud je vyžadováno dynamické roztažení prvku mezi dvěma kotevními body, **nesmí být použita hodnota `match_parent`**. Namísto toho je šířka (nebo výška) nastavena na hodnotu **`0dp`** (v grafickém editoru označováno jako *Match Constraint*). Prvek se následně chová elasticky a přesně vyplní vymezený prostor.

### D. Vazby mezi prvky navzájem (Řazení pod sebe)
* **Postup:** Pod nadpis je vložen prvek `RadioGroup` pro výběr kola.
* **Princip:** Horní hrana bloku s přepínači není vázána na okraj obrazovky, ale **na spodní hranu nadpisu** (v kódu zapsáno jako `app:layout_constraintTop_toBottomOf="@id/tvOrderTitle"`). Tím je zajištěno, že při změně velikosti nebo posunutí nadpisu jsou přepínače automaticky posunuty spolu s ním.

### E. Plochá struktura (Umístění prvků vedle sebe)
* **Postup:** Obrázek kola je umístěn vizuálně napravo od přepínačů.
* **Princip:** Tohoto rozložení je dosaženo pouhým definováním levé vazby obrázku na pravou hranu prvku `RadioGroup` (atribut `app:layout_constraintStart_toEndOf="@id/rgBikes"`). 
* **Výhoda:** Na rozdíl od staršího `LinearLayoutu`, kde by bylo nutné vytvářet další obalující kontejnery, je v `ConstraintLayoutu` veškeré rozložení řešeno v jedné rovině (tzv. plochá hierarchie). To eliminuje složité vnořování a výrazně zrychluje vykreslování uživatelského rozhraní.