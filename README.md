# Testovanie zliav v e-shopoch (Bookmarklet)

Univerzálny **JavaScript bookmarklet** na rýchle overenie pravdivosti zliav priamo na stránkach slovenských a českých e-shopov. 

Skript zo zvoleného textu automaticky extrahuje pôvodnú cenu, novú cenu a uvádzanú zľavu v percentách. Následne prepočíta reálnu zľavu a upozorní používateľa, ak e-shop uvádza zavádzajúce údaje (s malou toleranciou na zaokrúhľovanie).

## Návod na inštaláciu a spustenie

1. Otvorte súbor [`kontrola-zliav.js`](./kontrola-zliav.js) v tomto repozitári a skopírujte celý jeho obsah.
2. V internetovom prehliadači (Chrome, Edge, Firefox) vytvorte novú záložku (napr. kliknutím pravým tlačidlom na lištu záložiek → *Pridať stránku...*).
3. Do poľa **Názov** zadajte napríklad `Kontrola zľavy`.
4. Do poľa **URL** vložte skopírovaný JavaScript kód a záložku uložte.
5. **Použitie na e-shope:**
   * Na produktovej stránke označte myšou text obsahujúci pôvodnú cenu, zľavu v % a novú cenu.
   * Kliknite na uloženú záložku **Kontrola zľavy**.
   * Zobrazí sa vyskakovacie okno (`alert`) s výsledkom kontroly.
