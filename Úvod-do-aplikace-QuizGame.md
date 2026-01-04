# Wiki projektu QuizGame

**QuizGame** je mobilní aplikace určená pro vytváření a hraní kvízů. Tato Wiki slouží jako centrální dokumentace pro vývoj a správu projektu.

---

## Technologie

Projekt je postaven na moderním stacku pro Android/Kotlin vývoj:

| Oblast | Technologie | Poznámka |
| :--- | :--- | :--- |
| **Frontend (UI)** | Kotlin Mobile | XML |
| **Logika / Backend** | Kotlin Mobile | Business logika aplikace |
| **Databáze** | RoomDB | Lokální persistence dat |

---

## Spuštění a Vývoj

Tato sekce slouží jako návod, jak dostat aplikaci z repozitáře do telefonu.

### 1. Prerekvizity
Pro vývoj je nezbytný textový editor vhodný k mobilnímu vývoji:
* [Stáhnout Android Studio](https://developer.android.com/studio)

### 2. Stažení projektu
Otevření terminálu (nebo Git Bash) a naklonování repozitáře:

git clone git@github.com:StepanVanek1/github-sv-pma-2025.git

### 3. Otevření a Build
Spustit Android Studio.

Zvolit možnost Open a vybrat složku QuizGame, která by měla být obsažena ve vyklonovaném repozitáři.

Nyní by měl probíhat Gradle Sync, je tedy nutné počkat na jeho dokončení.

### 4. Spuštění
V horní liště Android Studia vybrat v dropdown menu zařízení:

Emulátor: (např. Pixel 4 API 30)

Fyzické zařízení: Připojit svůj telefon přes USB (musí mít zapnuté Developer Options).

Kliknutí na zelené tlačítko Run (nebo stisknutí Shift + F10).