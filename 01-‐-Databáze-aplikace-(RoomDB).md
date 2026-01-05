# Databáze aplikace (RoomDB)

Aplikace využívá **Room Database** (nadstavba nad SQLite) pro ukládání dat přímo v telefonu.
Databáze nese název `app_database` a aktuální verze schématu je **4**.

Přístup k databázi je řešen přes Singleton `AppDatabaseInstance`.

---

## Vztahy mezi tabulkami

Místo diagramu zde je textový popis vazeb:

* **User (Uživatel)**
    * Vytváří **Quiz** (Jeden uživatel může vytvořit více kvízů).
    * Hraje **Game** (Jeden uživatel může mít odehráno více her).
* **Quiz (Kvíz)**
    * Obsahuje **Question** (Jeden kvíz má více otázek).
    * Figuruje v **Game** (Hra se vždy vztahuje ke konkrétnímu kvízu).
* **Game (Hra)**
    * Spojuje **User** a **Quiz** a ukládá výsledek.

---

## Entity (Tabulky)

### 1. Tabulka `user`
Reprezentuje uživatele aplikace (hráče i tvůrce).

| Sloupec | Typ | Popis |
| :--- | :--- | :--- |
| `id` | Long | Primární klíč (generován automaticky) |
| `name` | String | Jméno uživatele |

### 2. Tabulka `quiz`
Hlavička kvízu. Kvíz je vytvořen konkrétním uživatelem.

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
| `multipleChoice`| Boolean | Typ otázky (Ano/Ne nebo výběr) |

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

Kromě standardního ukládání a mazání obsahují DAO tyto speciální funkce:

### QuestionDao
**Generování špatných odpovědí (Distraktory):**
Funkce vybírá náhodně 2 odpovědi z jiných otázek v databázi, aby se použily jako špatné možnosti v kvízu.
SQL dotaz:
`SELECT correctAnswer FROM question WHERE id != :excludeQuestionId ORDER BY RANDOM() LIMIT 2`

### GameDao
**Žebříček a historie:**
* Vrací seznam her seřazený podle skóre (`ORDER BY score DESC`).
* Vrací poslední 3 hry konkrétního hráče.

### QuizDao
**Kvízy tvůrce:**
* Vrací poslední 3 kvízy vytvořené konkrétním uživatelem (`ORDER BY createdAt DESC LIMIT 3`).

---

## Příklad použití v kódu

Získání instance databáze a vložení nového kvízu:

```kotlin
val db = AppDatabaseInstance.getDatabase(context)
val quizDao = db.quizDao()

// Příklad vložení
val newQuiz = Quiz(
    name = "Můj první kvíz",
    creatorId = currentUserId,
    createdAt = System.currentTimeMillis()
)
val newQuizId = quizDao.insertQuiz(newQuiz)