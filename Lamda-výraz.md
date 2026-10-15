## 6. Co je to Lambda výraz (a k čemu jsou ta podtržítka?)

Při programování logiky naší aplikace jsme u výběru kola narazili na tento zápis:

```kotlin
binding.rgBikes.setOnCheckedChangeListener { _, _ -> updatePrice() }
```

Tento kousek kódu využívá jednu z nejmocnějších a nejoblíbenějších vlastností jazyka Kotlin – **Lambda výrazy** (neboli zkráceně *lambdy*).

### Co je to Lambda?
Zjednodušeně řečeno, lambda je **krátká, bezejmenná funkce**, kterou můžete vzít a předat ji jako parametr jiné funkci. Místo toho, abychom složitě definovali celou novou třídu a metodu pro "posluchače kliknutí" (jak se to dělávalo ve starší Javě), Kotlin nám umožňuje napsat jen to nejdůležitější: *co se má stát, když akce nastane*.

Všechny lambda výrazy v Kotlinu jsou vždy obaleny do **složených závorek `{}`**.

### Rozbor našeho kódu

Obecná struktura lambdy vypadá takto:
`{ parametry -> tělo funkce }`

Když u `RadioGroup` zavoláme `setOnCheckedChangeListener`, Android nám do naší lambdy automaticky pošle dva parametry (dvě informace):
1. **Skupinu (`RadioGroup`)**, ve které došlo ke změně.
2. **ID tlačítka (`Int`)**, které uživatel právě vybral.

Pokud bychom tyto informace chtěli použít, kód by vypadal takto:

```kotlin
binding.rgBikes.setOnCheckedChangeListener { group, checkedId -> 
    // Tady bychom mohli zjišťovat, jaké konkrétní ID bylo nakliknuto
    updatePrice() 
}
```

### Proč tam tedy máme podtržítka `_, _` ?
V naší aplikaci jsme zvolili jiný přístup. Funkce `updatePrice()` je natolik chytrá, že si aktuálně vybrané kolo zjistí sama. My jí nepotřebujeme říkat, jaké ID uživatel zrovna vybral. Potřebujeme jen, aby se **spustila pokaždé, když se výběr změní**.

Pokud v Kotlinu nějaký parametr dostanete, ale v kódu ho nepoužijete, kompilátor vás na to začne upozorňovat (bude ho podtrhávat nebo hlásit varování o nevyužité proměnné). 

**Podtržítko `_` je elegantní způsob, jak Kotlinu říct:** 
> *"Vím, že mi sem posíláš nějaký parametr, ale já ho k ničemu nepotřebuji a nebudu ho používat. Ignoruj ho."*

Náš zápis `{ _, _ -> updatePrice() }` se tedy dá přeložit do lidské řeči takto:
*Až se změní výběr v `rgBikes`, ignoruj informace o tom, co přesně se zakliklo, a prostě jen znovu spočítej cenu pomocí `updatePrice()`.*

### Další příklad: Tlačítko a skryté slůvko `it`

Další typický příklad lambdy, se kterým se v Androidu setkáte neustále, je obyčejná obsluha kliknutí na tlačítko. V naší aplikaci jsme použili toto:

```kotlin
binding.btnBack.setOnClickListener {
    finish()
}
```

Možná se ptáte: *"Kde jsou tady ty parametry a šipka `->`?"*

Když má lambda **pouze jeden jediný parametr** (v tomto případě to je komponenta `View`, na kterou se kliklo), Kotlin nám usnadňuje život a umožňuje nám zápis parametru a šipky úplně vynechat. Nemusíme zbytečně psát `{ view -> finish() }`.

Pokud bychom ten jeden parametr uvnitř lambdy náhodou potřebovali použít (například bychom chtěli tlačítku po kliknutí změnit barvu), Kotlin si ho pro nás automaticky pojmenuje speciálním klíčovým slovem **`it`** (anglicky "to").

Tady je ukázka toho, jak `it` funguje v praxi, například při procházení seznamu:

```kotlin
val seznamJmen = listOf("Petr", "Jana", "Karel")

// forEach nám postupně pošle každé jméno do lambdy.
// Místo psaní { jmeno -> println(jmeno) } můžeme použít "it":
seznamJmen.forEach { 
    println("Ahoj, jmenuje se $it") 
}
```

V naší aplikaci jsme u `btnBack` parametr `it` nepotřebovali (chtěli jsme prostě jen zavřít obrazovku pomocí `finish()`), takže tam není nikde napsaný, ale na pozadí tam pro nás byl tajně připravený.