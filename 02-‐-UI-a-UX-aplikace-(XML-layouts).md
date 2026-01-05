Uživatelské rozhraní aplikace je postaveno na klasických **XML layoutech** s využitím komponent **Material Design**. Aplikace klade důraz na přehlednost, konzistentní barevné schéma (Azurové) a intuitivní navigaci.

---

## Navigace a struktura

Základem pohybu v aplikaci je **Navigation Component**. Aplikace využívá architekturu "Single Activity", kde `MainActivity` slouží jako kontejner pro vyměnitelné obrazovky (fragmenty).

* **MainActivity (Kontejner)**
    * Slouží jako obálka pro celou aplikaci.
    * Obsahuje spodní navigační lištu (**Bottom Navigation View**), která je viditelná na všech hlavních obrazovkách.
* **Navigační graf**
    * Definuje logické cesty mezi obrazovkami a určuje startovní bod aplikace (Uvítací obrazovka).
* **Spodní menu**
    * Umožňuje uživateli rychlý přístup k hlavním sekcím: **Kvízy**, **Žebříček**, **Profil** a **Uvítací stránka**, kde se vytvářejí kvízy.

---

## Design System a Zdroje

Pro zajištění vizuální konzistence napříč celou aplikací jsou definovány vlastní styly a barevná paleta.

### 1. Barevné schéma
Aplikace využívá primárně svěží odstíny **Cyan**.
* **Primární barva:** Cyan (#0DD2C2) - používá se pro tlačítka, aktivní prvky a zvýraznění.
* **Sekundární barvy:** Odstíny šedé pro texty a neaktivní prvky.
* **Pozadí:** Světlé, čisté pozadí pro dobrou čitelnost.

### 2. Vizuální styly (Drawables)
Prvky uživatelského rozhraní mají definované specifické chování:
* **Tlačítka výběru (Radio Buttons):** Mění svůj vzhled (barvu výplně a obrysu) podle toho, zda jsou vybrána či nikoliv.
* **Karty a Kontejnery:** Využívají jemný lineární gradient (přechod z Cyan do bílé), což dodává aplikaci moderní vzhled.
* **Ikony:** Aplikace využívá vektorovou grafiku pro ostré zobrazení na všech typech displejů.

---

## Layouty (Obrazovky)

Zde je přehled hlavních obrazovek aplikace a jejich účel.

### 1. Hlavní obrazovky

| Název layoutu | Typ | Popis |
| :--- | :--- | :--- |
| `fragment_welcome` | ConstraintLayout | Úvodní obrazovka s uvítacím textem a hlavním tlačítkem pro rychlé vytvoření kvízu. |
| `fragment_quizes_overview` | FrameLayout | Hlavní seznam všech dostupných kvízů. Obsahuje logiku pro zobrazení zprávy, pokud je seznam prázdný. |
| `fragment_profile` | LinearLayout | Osobní profil uživatele. Zobrazuje historii odehraných her a seznam vytvořených kvízů. |
| `fragment_leaderboard` | FrameLayout | Globální žebříček nejlepších hráčů seřazený podle skóre. |
| `activity_quiz_overview` | LinearLayout | Detail kvízu z pohledu tvůrce. Umožňuje editaci názvu kvízu a správu jeho otázek. |
| `activity_question` | LinearLayout | Herní obrazovka. Dynamicky zobrazuje otázku a odpovídající vstupní pole (výběr z možností nebo textové pole). |
| `activity_create_question` | LinearLayout | Formulář pro přidání nové otázky. Uživatel zde volí typ otázky a zadává správnou odpověď. |

### 2. Komponenty (Položky seznamů)

Pro seznamy (RecyclerView) jsou využívány opakovaně použitelné komponenty postavené na **Material Cards**.

| Komponenta | Použití | Popis |
| :--- | :--- | :--- |
| `quiz_component` | Seznam kvízů | Karta reprezentující jeden kvíz. Obsahuje název, jméno autora a akční tlačítka (Hrát, Upravit, Smazat). |
| `question_component` | Detail kvízu | Karta otázky v editoru. Zobrazuje znění otázky a zvýrazněnou správnou odpověď. |
| `past_game_component` | Historie/Profil | Řádek historie zobrazující výsledek hry, jméno hráče a čas odehrání. |
| `quiz_results_component` | Konec hry | Souhrnná karta, která se zobrazuje na stránce s žebříčkem a sdružuje výsledky her po dané kvízy. |

---

# Kód UI

Veškeré layouty a grafické zdroje naleznete v následujících složkách: 
[Layout](https://github.com/StepanVanek1/github-sv-pma-2025/tree/main/QuizGame/app/src/main/res/layout)
[Drawable (Ikonky a komplexnější barvy/vizuály)](https://github.com/StepanVanek1/github-sv-pma-2025/tree/main/QuizGame/app/src/main/res/drawable)
[Menu](https://github.com/StepanVanek1/github-sv-pma-2025/tree/main/QuizGame/app/src/main/res/menu) a [Navigation](https://github.com/StepanVanek1/github-sv-pma-2025/tree/main/QuizGame/app/src/main/res/navigation)
[Values (Barvy a texty)](https://github.com/StepanVanek1/github-sv-pma-2025/tree/main/QuizGame/app/src/main/res/values)