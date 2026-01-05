Veškerá logika pro zobrazování jednotlivých obrazovek je umístěna v balíčku `com.example.quizgame.fragments`.
Aplikace využívá moderní přístupy jako **ViewBinding** pro bezpečný přístup k UI prvkům a **Kotlin Coroutines** (`lifecycleScope`) pro asynchronní operace s databází, aby nedocházelo k zasekávání uživatelského rozhraní.

---

## Přehled fragmentů

Logika je rozdělena do 4 hlavních fragmentů, které odpovídají navigačnímu grafu.

### 1. WelcomeFragment
**Účel:** Vstupní brána do aplikace (Landing page).

Tento fragment obsahuje logiku pro **rychlé vytvoření nového kvízu**. Celý proces po kliknutí na tlačítko probíhá v několika krocích:
1.  **Vytvoření záznamu:** Aplikace asynchronně vloží do databáze nový kvíz s výchozím názvem "Nový kvíz", aktuálním časem vytvoření a id uživatele.
2.  **Získání ID:** Databáze vrátí unikátní ID tohoto nového kvízu.
3.  **Přesměrování:** Uživatel je okamžitě přesměrován do editoru (QuizOverviewActivity), kam je předáno získané ID, aby mohl začít kvíz upravovat.

### 2. QuizzesOverviewFragment
**Účel:** Zobrazení seznamu všech veřejných kvízů.

Tento fragment slouží jako hlavní rozcestník pro hráče a obsahuje následující logiku:
* **Načítání dat:** Při spuštění se načte seznam všech dostupných kvízů a seznam všech uživatelů.
* **Párování autorů:** Aby seznam vypadal přehledně, aplikace si vytvoří "mapu" uživatelů. Díky tomu dokáže ke každému kvízu přiřadit konkrétní jméno autora namísto pouhého číselného ID.
* **Obsluha akcí:** Fragment předává adaptéru instrukce, co se má stát po kliknutí na tlačítka:
    * **Play:** Spustí aktivitu pro hraní hry.
    * **Edit:** Spustí editor (pouze pokud je uživatel autorem).
    * **Delete:** Smaže kvíz z databáze a okamžitě aktualizuje seznam na obrazovce (opět pouze pokud je uživatel autorem).

### 3. LeaderboardFragment
**Účel:** Globální žebříček výsledků.

Zde se nachází komplexnější logika pro zpracování dat, protože fragment nezobrazuje jen prostý seznam, ale **seskupuje výsledky podle kvízů**.

**Postup zpracování dat:**
1.  Aplikace načte historii všech odehraných her seřazené podle nejvyššího skóre.
2.  Zároveň načte informace o kvízech, aby mohla zobrazit jejich názvy.
3.  Výsledky jsou následně programově rozděleny do sekcí. Každá sekce představuje jeden kvíz a obsahuje seznam hráčů, kteří jej hráli, seřazený od nejlepšího po nejhoršího.
4.  Pokud zatím nebyla odehrána žádná hra, zobrazí se informace o prázdném žebříčku.

### 4. ProfileFragment
**Účel:** Správa uživatelského účtu a osobní historie.

Tento fragment má na starosti dvě hlavní oblasti:

**A. Editace profilu**
* Umožňuje uživateli změnit své zobrazované jméno.
* Obsahuje validaci, která nedovolí uložit prázdné jméno.
* Po úspěšném uložení se aktualizuje záznam v databázi a aplikace automaticky skryje klávesnici.

**B. Historie a Moje kvízy**
Fragment načítá a zobrazuje dva nezávislé seznamy:
* **Historie her:** Filtruje databázi her a zobrazuje pouze ty, které odehrál aktuálně přihlášený uživatel.
* **Vytvořené kvízy:** Filtruje databázi kvízů a zobrazuje pouze ty, jejichž autorem je přihlášený uživatel. Zde je také implementována logika pro dodatečnou editaci nebo smazání vlastních kvízů.

---

## Společné vzory v kódu

Napříč všemi fragmenty jsou dodržovány tyto architektonické principy:

* **Asynchronní přístup (Coroutines):**
    Veškerá komunikace s databází probíhá na pozadí v rámci `lifecycleScope`. To zajišťuje plynulý chod aplikace.
* **Řešení prázdných stavů:**
    Každý fragment inteligentně kontroluje, zda jsou načtená data prázdná. Pokud ano, skryje seznam a zobrazí uživateli informativní text (např. "Žádný kvíz neexistuje"), aby obrazovka nebyla prázdná.
* **Navigace pomocí Intentů:**
    Pro přechody mezi fragmenty a novými aktivitami (např. spuštění hry) se využívá systémových Intentů, pomocí kterých se předávají potřebná data (např. ID kvízu).

---

# Kód Fragmentů

Kompletní logiku fragmentů naleznete ve složce [Fragments](https://github.com/StepanVanek1/github-sv-pma-2025/tree/main/QuizGame/app/src/main/java/com/example/quizgame/fragments).