02 ‐ UI a UX aplikace (XML layouts)
Uživatelské rozhraní aplikace je postaveno na klasických XML layoutech s využitím komponent Material Design. Aplikace klade důraz na přehlednost, konzistentní barevné schéma (Cyan/Teal) a intuitivní navigaci.

🧭 Navigace a Struktura
Navigace v aplikaci je řešená pomocí Android Navigation Component (Single Activity Architecture). MainActivity slouží jako kontejner, který hostuje navigační graf a spodní lištu.

1. Navigační graf (navigation.xml)
Definuje všechny fragmenty aplikace a určuje welcomeFragment jako startovní bod.

XML

<navigation xmlns:android="http://schemas.android.com/apk/res/android"
    xmlns:app="http://schemas.android.com/apk/res-auto"
    android:id="@+id/navigation"
    app:startDestination="@id/welcomeFragment">

    <fragment
        android:id="@+id/welcomeFragment"
        android:name="com.example.quizgame.fragments.WelcomeFragment" />

    <fragment
        android:id="@+id/quizzesOverviewFragment"
        android:name="com.example.quizgame.fragments.QuizzesOverviewFragment" />

    <fragment
        android:id="@+id/profileFragment"
        android:name="com.example.quizgame.fragments.ProfileFragment" />

    <fragment
        android:id="@+id/leaderboardFragment"
        android:name="com.example.quizgame.fragments.LeaderboardFragment" />
</navigation>
2. Menu spodní lišty (bottom_menu.xml)
Definuje položky pro BottomNavigationView.

XML

<menu xmlns:android="http://schemas.android.com/apk/res/android">
    <item
        android:id="@+id/welcomeFragment"
        android:icon="@drawable/welcome"
        android:title="@string/welcome_page" />
    <item
        android:id="@+id/quizzesOverviewFragment"
        android:icon="@drawable/game"
        android:title="@string/quizzes" />
    <item
        android:id="@+id/leaderboardFragment"
        android:icon="@drawable/leaderboard"
        android:title="@string/leaderboard" />
    <item
        android:id="@+id/profileFragment"
        android:icon="@drawable/account"
        android:title="@string/profile" />
</menu>
3. Hlavní kontejner (activity_main.xml)
Rozložení hlavní aktivity, která obsahuje NavHostFragment (měnící se obsah) a BottomNavigationView (fixní spodní menu).

XML

<androidx.constraintlayout.widget.ConstraintLayout ...>
    <androidx.fragment.app.FragmentContainerView
        android:id="@+id/nav_host_fragment"
        android:name="androidx.navigation.fragment.NavHostFragment"
        ...
        app:navGraph="@navigation/navigation" />

    <com.google.android.material.bottomnavigation.BottomNavigationView
        android:id="@+id/bottomNav"
        ...
        app:menu="@menu/bottom_menu" />
</androidx.constraintlayout.widget.ConstraintLayout>
🎨 Design System a Zdroje (Resources)
Aplikace využívá vlastní paletu barev a custom drawable soubory pro tlačítka a pozadí.

Barvy (colors.xml)
Hlavní akcentovou barvou je cyan (#0DD2C2).

XML

<resources>
    <color name="black">#FF000000</color>
    <color name="white">#FFFFFFFF</color>
    <color name="cyan">#0DD2C2</color>
    <color name="light_blue_400">#FF29B6F6</color>
    <color name="light_blue_600">#FF039BE5</color>
    <color name="gray_400">#FFBDBDBD</color>
    <color name="gray_600">#FF757575</color>
    <color name="gray">#7E7A7A</color>
    <color name="dark_cyan">#08A29D</color>
</resources>
Vlastní styly prvků (Drawables)
Radio Button Selector (selector_radio_background.xml): Mění vzhled tlačítka podle toho, zda je vybráno (plná barva) nebo ne (pouze obrys).

Gradient Background (gradient_background.xml): Lineární přechod používaný jako pozadí karet (Cards).

Ikona Aplikace (ic_launcher_foreground.xml): Vektorová grafika loga.

📱 Layouty Obrazovek (Screens)
Rozložení jednotlivých obrazovek aplikace.

Onboarding
fragment_welcome.xml: Jednoduchá úvodní obrazovka s uvítacím textem a tlačítkem "Vytvořit kvíz" (ConstraintLayout).

Kvízy a Hraní
fragment_quizes_overview.xml: Obsahuje RecyclerView pro seznam dostupných kvízů. Pokud žádné nejsou, zobrazí TextView s informací "No quiz exists".

activity_quiz_overview.xml: Detail kvízu. Umožňuje editaci názvu kvízu a zobrazuje seznam jeho otázek. Obsahuje také FAB (Floating Action Button) pro přidání nové otázky.

activity_question.xml: Obrazovka pro samotné hraní/odpovídání. Zobrazuje text otázky, vstupní pole (nebo RadioGroup pro výběr možností) a tlačítko pro potvrzení.

Tvorba obsahu
activity_create_question.xml: Formulář pro vytvoření nové otázky. Uživatel zadá text otázky, správnou odpověď a zvolí typ otázky (RadioGroup přepínač mezi "Možnosti" a "Textový vstup").

Profil a Statistiky
fragment_profile.xml: Profil uživatele. Umožňuje změnu jména a vylistovává historii her a vytvořené kvízy pomocí dvou oddělených RecyclerView.

fragment_leaderboard.xml: Žebříček nejlepších výsledků.

🧩 Komponenty (List Items)
Znovupoužitelné prvky (items) pro RecyclerView adaptéry. Všechny využívají MaterialCardView pro jednotný vzhled.

quiz_component.xml: Karta reprezentující jeden kvíz v seznamu. Zobrazuje název, autora a tlačítka pro akce (Hrát, Editovat, Smazat).

question_component.xml: Karta otázky v přehledu kvízu. Zobrazuje znění otázky a správnou odpověď (šedou barvou).

past_game_component.xml: Řádek v historii her. Zobrazuje název hry, jméno hráče a čas odehrání.

quiz_results_component.xml: Komponenta pro zobrazení výsledků konkrétního kvízu.