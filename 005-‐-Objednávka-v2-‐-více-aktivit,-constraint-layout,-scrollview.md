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

---

# Oživení formuláře: Výpočet ceny a odeslání dat (Intent)



Když je vizuální část (Layout) hotová, je potřeba obrazovce vdechnout život pomocí kódu v `MainActivity.kt`. Cílem této části je zajistit dvě věci:
1. **Dynamický výpočet ceny:** Kdykoliv uživatel přepne model kola nebo zaklikne příplatek, cena v modrém poli se musí okamžitě přepočítat.
2. **Odeslání objednávky:** Po kliknutí na tlačítko "Objednat" se vybraná data zabalí a odešlou do nové obrazovky (aktivity) pomocí tzv. `Intentu`.

---

## 1. Průběžný výpočet ceny

Aby nebylo nutné psát výpočet ceny pro každé tlačítko zvlášť, je nejlepší vytvořit si univerzální metodu `updatePrice()`. Ta se jednoduše zavolá pokaždé, když uživatel na cokoliv klikne.

### Metoda pro výpočet (vložit do třídy MainActivity, mimo onCreate)
Tato metoda zkontroluje, co je aktuálně vybráno, sečte částky a vypíše výsledek do textového pole `tvTotalPrice`.

```kotlin
private fun updatePrice() {
    var totalPrice = 0

    // 1. Zjištění základní ceny podle vybraného kola
    totalPrice += when (binding.rgBikes.checkedRadioButtonId) {
        binding.rbBike1.id -> 95000 // Oiz M10
        binding.rbBike2.id -> 115000 // Oiz M20
        binding.rbBike3.id -> 135000 // Oiz M30
        else -> 0
    }

    // 2. Přičtení příplatkové výbavy (každý prvek např. +5000 Kč)
    if (binding.cbFork.isChecked) totalPrice += 5000
    if (binding.cbSaddle.isChecked) totalPrice += 5000
    if (binding.cbHandleBar.isChecked) totalPrice += 5000

    // 3. Zobrazení výsledku v modrém poli
    binding.tvTotalPrice.text = "Celkem: $totalPrice Kč"
}
```

### Zprovoznění ViewBindingu a posluchačů (vložit do onCreate)
V metodě `onCreate` se nejprve nastaví View Binding a následně se přidají posluchače na všechny interaktivní prvky.

```kotlin
private lateinit var binding: ActivityMainBinding

override fun onCreate(savedInstanceState: Bundle?) {
    super.onCreate(savedInstanceState)
    binding = ActivityMainBinding.inflate(layoutInflater)
    setContentView(binding.root)

    // Zavoláme výpočet hned po startu, aby se zobrazila výchozí cena (jinak by tam bylo 0 Kč)
    updatePrice()

    // Nastavení posluchačů změn pro RadioGroup (výběr kola)
    binding.rgBikes.setOnCheckedChangeListener { _, _ -> updatePrice() }

    // Nastavení posluchačů kliknutí pro CheckBoxy (příplatky)
    binding.cbFork.setOnClickListener { updatePrice() }
    binding.cbSaddle.setOnClickListener { updatePrice() }
    binding.cbHandleBar.setOnClickListener { updatePrice() }
    
    // ... Logika pro tlačítko Objednat následuje v dalším kroku
}
```

---

## 2. Odeslání dat do druhé aktivity (Intent)

Tlačítko `btnOrder` již nebude vypisovat text na stejnou obrazovku. Místo toho se vytvoří **`Intent`** (úmysl), do kterého se data vloží přes metodu `putExtra` a následně se spustí nová aktivita.

Tento kód se vloží zpět do metody `onCreate` (pod výše uvedené posluchače):

```kotlin
    binding.btnOrder.setOnClickListener {
        // 1. Zjištění názvu vybraného kola
        val bikeName = when (binding.rgBikes.checkedRadioButtonId) {
            binding.rbBike1.id -> binding.rbBike1.text.toString()
            binding.rbBike2.id -> binding.rbBike2.text.toString()
            binding.rbBike3.id -> binding.rbBike3.text.toString()
            else -> "Neznámé kolo"
        }

        // 2. Extrakce výsledné ceny (pro zjednodušení bereme rovnou hotový text z TextView)
        val currentPriceText = binding.tvTotalPrice.text.toString()

        // 3. Vytvoření Intentu směřujícího na novou aktivitu (SummaryActivity)
        val intent = Intent(this, SummaryActivity::class.java)

        // 4. Přibalení dat jako klíč-hodnota
        intent.putExtra("EXTRA_BIKE_NAME", bikeName)
        intent.putExtra("EXTRA_TOTAL_PRICE", currentPriceText)
        
        // Přidání informace o nadstandardní výbavě (boolean hodnoty)
        intent.putExtra("EXTRA_HAS_FORK", binding.cbFork.isChecked)
        intent.putExtra("EXTRA_HAS_SADDLE", binding.cbSaddle.isChecked)
        intent.putExtra("EXTRA_HAS_HANDLEBAR", binding.cbHandleBar.isChecked)

        // 5. Spuštění druhé aktivity
        startActivity(intent)
    }
```

*(Poznámka pro praxi: Nezapomeňte v projektu vytvořit novou Empty Activity s názvem `SummaryActivity`, jinak bude její název v kódu svítit červeně jako neexistující).*
