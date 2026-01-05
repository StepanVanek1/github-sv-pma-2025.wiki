# Databáze aplikace (RoomDB)

Aplikace využívá **Room Database** (nadstavba nad SQLite) pro ukládání dat přímo v telefonu.
Databáze nese název `app_database` a aktuální verze schématu je **4**.

Přístup k databázi je řešen přes Singleton `AppDatabaseInstance`.

---

## Vztahy mezi tabulkami

Jedním z nejlepších začátků je navržení struktury databáze. Proto je zde uveden popis struktury databáze, která byla použita v aplikaci.

* **User (Uživatel)**
    * Vytváří **Quiz** (Jeden uživatel může vytvořit více kvízů - 1:N).
    * Hraje **Game** (Jeden uživatel může mít odehráno více her - 1:N).
* **Quiz (Kvíz)**
    * Obsahuje **Question** (Jeden kvíz má více otázek - 1:N).
    * Figuruje v **Game** (Hra se vždy vztahuje ke konkrétnímu kvízu - 1:N).
* **Game (Hra)**
    * Spojuje **User** (N:1) a **Quiz** (N:1) a ukládá výsledek.
* **Question (Otázka v kvízu)**
    * Je obsažena v **Quiz** (N:1)

---

## Entity (Tabulky)

Dále je zde popsána struktura jednotlivých entit v databázi. 

### 1. Tabulka `user`
Reprezentuje uživatele aplikace (hráče i tvůrce).

| Sloupec | Typ | Popis |
| :--- | :--- | :--- |
| `id` | Long | Primární klíč (generován automaticky) |
| `name` | String | Jméno uživatele |

### 2. Tabulka `quiz`
Kvíz je vytvořen konkrétním uživatelem a dále odehrát dalšími uživately.

| Sloupec | Typ | Popis |
| :--- | :--- | :--- |
| `id` | Long | Primární klíč (generován automaticky) |
| `name` | String | Název kvízu |
| `creatorId` | Long | Cizí klíč (odkazuje na User.id) |
| `createdAt` | Long | Čas vytvoření (timestamp) |

### 3. Tabulka `question`
Konkrétní otázky přiřazené ke kvízu.
*Poznámka: Tabulka ukládá pouze správnou odpověď. Špatné odpovědi se generují náhodně z jiných otázek.*

| Sloupec | Typ | Popis |
| :--- | :--- | :--- |
| `id` | Long | Primární klíč (generován automaticky) |
| `quizId` | Long | Cizí klíč (odkazuje na Quiz.id) |
| `question` | String | Znění otázky |
| `correctAnswer` | String | Text správné odpovědi |
| `multipleChoice`| Boolean | Typ otázky (Volná odpověď či výběr) |

### 4. Tabulka `game`
Záznam o odehrané hře (skóre).

| Sloupec | Typ | Popis |
| :--- | :--- | :--- |
| `id` | Long | Primární klíč (generován automaticky) |
| `playerId` | Long | Cizí klíč (odkazuje na User.id) |
| `quizId` | Long | Cizí klíč (odkazuje na Quiz.id) |
| `score` | Int | Dosažené skóre |
| `createdAt` | Long | Kdy byla hra odehrána |

---

## Data Access Objects (DAO) - Funkcionalita

Kromě standardního vytváření, editování a mazání obsahují DAO tyto speciální funkce:

### QuestionDao
**Generování špatných odpovědí:**
* Funkce vybírá náhodně 2 odpovědi z jiných otázek v databázi, aby se použily jako špatné možnosti v kvízu.
SQL dotaz:
`SELECT correctAnswer FROM question WHERE id != :excludeQuestionId ORDER BY RANDOM() LIMIT 2`

### GameDao
**Žebříček a historie:**
* Vrací seznam her seřazený podle skóre.
SQL dotaz:
`SELECT * FROM game ORDER BY score DESC`
* Vrací poslední 3 hry konkrétního hráče.
SQL dotaz:
`SELECT * FROM game WHERE playerId = :id ORDER BY createdAt DESC LIMIT 3`

### QuizDao
**Kvízy tvůrce:**
* Vrací poslední 3 kvízy vytvořené konkrétním uživatelem.
SQL dotaz:
`SELECT * FROM quiz WHERE creatorId = :id ORDER BY createdAt DESC LIMIT 3`

---

## Příklad použití v kódu

Získání instance databáze a vložení nového kvízu:

```kotlin
        binding.btnCreateQuiz.setOnClickListener {
            lifecycleScope.launch {
                val db = AppDatabaseInstance.getDatabase(requireContext())
                val quizId = db.quizDao().insertQuiz(
                    Quiz(
                        name = "Nový kvíz",
                        creatorId = UserManager.getUserId(requireContext()),
                        createdAt = System.currentTimeMillis()
                    )
                )

                val intent = Intent(requireContext(), QuizOverviewActivity::class.java)
                intent.putExtra("QUIZ_ID", quizId)
                startActivity(intent)
            }
        }
```

---

# Kód databáze

Celý kód, který byl použit pro práci s databází této aplikace, je vidět ve složce (Database, https://github.com/StepanVanek1/github-sv-pma-2025/tree/main/QuizGame/app/src/main/java/com/example/quizgame/database)
