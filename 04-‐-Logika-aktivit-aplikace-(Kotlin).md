Zatímco fragmenty řeší hlavní navigaci, specifické a komplexní procesy (jako je herní smyčka nebo editor) jsou vyčleněny do samostatných Aktivit.

Tyto třídy dědí od `AppCompatActivity` a využívají `lifecycleScope` pro komunikaci s databází.

---

## 1. MainActivity (Vstupní bod)

Tato aktivita slouží jako kontejner pro celou aplikaci, ale obsahuje jednu klíčovou logiku, která se provede ihned po spuštění (`onCreate`).

**Kontrola existence uživatele:**
1. Aplikace zkontroluje v `SharedPreferences`, zda existuje uložené ID uživatele.
2. Pokud uživatel neexistuje (první spuštění), zobrazí se modální okno (`AlertDialog`).
3. Uživatel **musí** zadat své jméno. Dialog nelze zrušit.
4. Po zadání jména se vytvoří nový záznam v tabulce `User` a získané ID se uloží pro budoucí použití.

Tím je zajištěno, že každá hra a každý kvíz budou mít vždy přiřazeného autora/hráče.

---

## 2. QuestionActivity (Herní logika)

Toto je nejdůležitější část aplikace, kde probíhá samotný kvíz. Aktivita funguje jako "stavový automat".

**Inicializace:**
* Po spuštění přijme `QUIZ_ID`.
* Načte všechny otázky daného kvízu do seznamu.
* Nastaví skóre na 0 a index aktuální otázky na 0.

**Zobrazení otázky (`showQuestion`):**
Aplikace rozlišuje dva typy vykreslení:
1.  **Textová odpověď:** Zobrazí `EditText` a skryje tlačítka.
2.  **Výběr z možností:**
    * Načte správnou odpověď.
    * **Algoritmus generování možností:** Z databáze vybere náhodné "špatné" odpovědi z *jiných* otázek (pomocí `getRandomWrongAnswersGlobal`).
    * Pokud databáze nemá dostatek jiných otázek, doplní seznam o "dummy" hodnotu ("Banan").
    * Možnosti se zamíchají (`shuffle`), aby správná odpověď nebyla vždy na stejném místě.

**Vyhodnocení (`checkAnswer`):**
* Porovná vstup uživatele se správnou odpovědí (ignoruje velikost písmen).
* Pokud je odpověď správná, inkrementuje skóre.
* Zobrazí `Toast` s informací o výsledku.

**Ukončení hry:**
Po zodpovězení poslední otázky se výsledek uloží do tabulky `Game` a aktivita se ukončí.

---

## 3. QuizOverviewActivity (Editor kvízu)

Tato aktivita slouží tvůrci kvízu jako "Dashboard".

**Funkcionalita:**
* **Editace názvu:** Umožňuje přejmenovat kvíz. Změna se ukládá do DB asynchronně po kliknutí na "Uložit".
* **Seznam otázek:** Zobrazuje otázky pomocí `QuizQuestionsAdapter`.
* **CRUD operace:**
    * **Delete:** Callback z adaptéru přímo maže otázku z databáze.
    * **Edit:** Kliknutí na tužku otevře `CreateQuestionActivity` a předá jí ID otázky.
    * **Add:** Plovoucí tlačítko (FAB) otevře `CreateQuestionActivity` (bez ID otázky).
* **Resume:** Metoda `onResume` vždy znovu načte data, aby se seznam aktualizoval po návratu z editace otázky.

---

## 4. CreateQuestionActivity (Formulář)

Tato aktivita slouží univerzálně pro **vytváření** i **úpravu** otázky. Rozhoduje se na základě toho, zda v Intentu obdrží `QUESTION_ID`.

**Logika rozhodování:**
* **Režim Úpravy (ID != -1):**
    * Načte data otázky z databáze.
    * Předvyplní textová pole a nastaví přepínače (RadioButtons).
    * Změní text tlačítka na "Aktualizovat otázku".
    * Při uložení volá `updateQuestion`.
* **Režim Vytváření (ID == -1):**
    * Formulář je prázdný.
    * Při uložení volá `insertQuestion`.

**Validace:**
Před uložením aktivita kontroluje, zda:
1.  Není prázdný text otázky.
2.  Není prázdná odpověď.
3.  Je vybrán typ otázky (přepínač).

---

# Kód Aktivit

Kompletní zdrojové kódy aktivit naleznete ve složce [Activities](https://github.com/StepanVanek1/github-sv-pma-2025/tree/main/QuizGame/app/src/main/java/com/example/quizgame/activities).