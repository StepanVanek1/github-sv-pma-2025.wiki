Aby byl kód fragmentů a aktivit přehledný, je opakovaná logika vyčleněna do pomocných tříd. Jedná se především o **Adapters** (pro vykreslování seznamů v RecyclerView) a **Utils** (pomocné nástroje).

---

## 1. Adapters (Zobrazování seznamů)

Aplikace intenzivně využívá komponentu `RecyclerView`. Pro každý typ seznamu existuje specifický adaptér, který propojuje data (z databáze) s vizuální podobou (XML layoutem).

Všechny adaptéry využívají **ViewBinding** pro efektivní přístup k prvkům layoutu a systém **Callbacků** (funkcí předávaných v konstruktoru) pro reakci na kliknutí.

### Přehled adaptérů

| Adaptér | Účel a Funkcionalita |
| :--- | :--- |
| **QuizAdapter** | **Seznam dostupných kvízů.**<br>Zobrazuje název kvízu a jméno autora. Obsahuje logiku pro skrytí tlačítek "Editovat" a "Smazat", pokud přihlášený uživatel není autorem kvízu. |
| **QuizQuestionsAdapter** | **Seznam otázek v editoru.**<br>Používá se v `QuizOverviewActivity`. Umožňuje tvůrci vidět seznam otázek a provádět jejich úpravu nebo smazání. |
| **PastGameAdapter** | **Historie her (Profil).**<br>Zobrazuje jednoduchý seznam odehraných her. Formátuje datum a čas (pomocí `SimpleDateFormat`) a zobrazuje dosažené skóre. |

### Složený adaptér pro Žebříček (Leaderboard)

Pro zobrazení žebříčku aplikace využívá pokročilejší techniku **vnořených adaptérů** (List within a List). Data jsou nejprve seskupena podle kvízů a následně zobrazena.

* **LeaderboardSection (Data Class):**
  Jednoduchá přepravka na data, která drží název kvízu a seznam her, které k němu patří.
* **LeaderboardSectionAdapter (Vnější adaptér):**
  Vykresluje jednotlivé sekce (karty kvízů). Pro každou sekci vytvoří a nastaví vnitřní `RecyclerView`.
* **PastGameLeaderboardAdapter (Vnitřní adaptér):**
  Vykresluje konkrétní výsledky hráčů uvnitř dané sekce. Zobrazuje jméno hráče, skóre a datum.

---

## 2. Utils (Pomocné nástroje)

Ve složce `utils` se nachází soubory, které řeší globální funkce aplikace.

### UserManager (Správa relace)
Protože aplikace nemá klasický backend s přihlašováním, využívá pro identifikaci uživatele lokální úložiště `SharedPreferences`.

`UserManager` je implementován jako **Singleton (object)**, což umožňuje přistupovat k němu odkudkoliv z aplikace.

**Hlavní funkce:**
* **getUserId:** Vrátí ID aktuálně "přihlášeného" uživatele. Pokud uživatel ještě neexistuje, vrátí -1.
* **saveUserId:** Uloží ID nově vytvořeného uživatele do paměti telefonu. Díky tomu si aplikace i po restartu pamatuje, kdo ji používá.

### KeyboardHelper (UI Extension)
Soubor obsahuje tzv. **Extension function** pro třídu `View`.

* **hideKeyboard():**
  Zjednodušuje práci se systémovou službou `InputMethodManager`. Umožňuje v kódu fragmentů zavolat jednoduše `view.hideKeyboard()` (např. po uložení jména v profilu nebo po vytvoření otázky), aniž by bylo nutné pokaždé vypisovat složitý systémový kód pro skrytí klávesnice.

---

# Kód pomocných tříd

Kompletní zdrojové kódy adaptérů a utilit naleznete ve složkách [Adapters](https://github.com/StepanVanek1/github-sv-pma-2025/tree/main/QuizGame/app/src/main/java/com/example/quizgame/adapters) a [Utils](https://github.com/StepanVanek1/github-sv-pma-2025/tree/main/QuizGame/app/src/main/java/com/example/quizgame/utils).