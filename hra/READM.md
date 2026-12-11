# Návrh hry: Najdi vetřelce 

Cílem hráče je ze čtyř  obrázků co nejrychleji poznat a kliknout na ten, který do dané skupiny nepatří.

---

## 1. Herní princip a pravidla

- Princip kola: Na obrazovce se vždy objeví 4 obrázky. Tři z nich patří do stejné kategorie (mají společnou vlastnost) a jeden je náhodně vybraný z jiné kategorie.
- Cíl: Hráč musí kliknout na obrázek, který mezi ostatní nezapadá.
- Bodování a životy:
  - Hráč začíná hru se 3 životy (zobrazeny např. jako srdíčka `❤️❤️❤️`) a skóre 0.
  - Správná odpověď: Přičte se +1 bod ke skóre a ihned se vygenerují nové 4 obrázky.
  - Špatná odpověď: Hráči se odečte 1 život, skóre se nemění a hra pokračuje dál.
- Konec hry (Game Over): Jakmile hráči dojdou všechny životy (0 životů)
- Hra se zastaví, zobrazí se dosažené skóre a nabídne se možnost hrát znovu.

---

## 2. Uživatelské rozhraní

Hra bude rozdělena do tří okýnek.

### A) Horní okénko (Menu a nastavení)
- Název hry a krátký návod
- Výběr sady obrázků: Hráč si vybere jedno ze 3 témat, se kterým chce hrát.
- Tlačítko „Spustit hru“: Spustí hru s vybranou sadou.

### B) Hlavní herní okénko
- Horní lišta: Zobrazuje aktuální Skóre a zbývající Životy (`❤️❤️❤️`).
- Text nad obrázky („Klikni na obrázek, který sem nepatří:“).
- Zpětná vazba při kliknutí: Po kliknutí na obrázek se kolem něj na půl vteřiny zobrazí zelený rámeček (správná odpověď) nebo červený rámeček (špatná odpověď), aby hráč hned viděl výsledek, a poté se načtou nové 4 obrázky.
- Herní plocha (4 obrázky): Čtyři klikací karty s obrázky.
  - Na počítači: Všechny 4 obrázky jsou v jedné řadě vedle sebe.
  - Na mobilu: Obrázky se přeskládají do mřížky po dvou.

### Wireframe – desktop

![Wireframe desktop](wireframe-desktop.jpg)

### Wireframe – mobil

![Wireframe mobil](wireframe-mobil.jpg)

### C) Závěrečné vyskakovací okénko (Konec hry)
- Nadpis „Konec hry!“
- Zobrazení celkového získaného skóre.
- Tlačítko „Hrát znovu“: Zavře vyskakovací okénko, vynuluje skóre i životy a umožní vybrat jinou sadu nebo spustit novou hru.

---

## 3. Sady obrázků a kategorie

| Soubor | Co to je | Zdroj |
|---|---|---|
| `img/pes.jpg` | karta hry (Sada Zvířata – Savci) | ještě doplním |
| `img/kocka.jpg` | karta hry (Sada Zvířata – Savci) | ještě doplním |
| `img/orel.jpg` | karta hry (Sada Zvířata – Ptáci) | ještě doplním |
| `img/jablko.jpg` | karta hry (Sada Jídlo – Ovoce) | ještě doplním |

Hráč si na začátku zvolí jednu ze 3 připravených sad:

| Sada 1: Zvířata # Návrh hry: Najdi vetřelce 

Cílem hráče je ze čtyř  obrázků co nejrychleji poznat a kliknout na ten, který do dané skupiny nepatří.

---

## 1. Herní princip a pravidla

- Princip kola: Na obrazovce se vždy objeví 4 obrázky. Tři z nich patří do stejné kategorie (mají společnou vlastnost) a jeden je náhodně vybraný z jiné kategorie.
- Cíl: Hráč musí kliknout na obrázek, který mezi ostatní nezapadá.
- Bodování a životy:
  - Hráč začíná hru se 3 životy (zobrazeny např. jako srdíčka `❤️❤️❤️`) a skóre 0.
  - Správná odpověď: Přičte se +1 bod ke skóre a ihned se vygenerují nové 4 obrázky.
  - Špatná odpověď: Hráči se odečte 1 život, skóre se nemění a hra pokračuje dál.
- Konec hry (Game Over): Jakmile hráči dojdou všechny životy (0 životů), hra se zastaví, zobrazí se dosažené skóre a nabídne se možnost hrát znovu.

---

## 2. Obrazovky a uživatelské rozhraní (UI)

Hra bude rozdělena do tří okýnek.

### A) Horní okénko (Menu a nastavení)
- Název hry a krátký návod (např. „Vyber ze čtyř obrázků ten, který k ostatním nepatří. Máš 3 životy – hodně štěstí!“).
- Výběr sady obrázků (formulář): Hráč si vybere jedno ze 3 témat, se kterým chce hrát.
- Tlačítko „Spustit hru“: Spustí hru s vybranou sadou.

### B) Hlavní herní okénko
- Horní lišta: Zobrazuje aktuální Skóre a zbývající Životy (`❤️❤️❤️`).
- Nápověda: Text nad obrázky („Klikni na obrázek, který sem nepatří:“).
- Zpětná vazba při kliknutí: Po kliknutí na obrázek se kolem něj na půl vteřiny zobrazí zelený rámeček (správná odpověď) nebo červený rámeček (špatná odpověď), aby hráč hned viděl výsledek, a poté se načtou nové 4 obrázky.
- Herní plocha (4 obrázky): Čtyři klikací karty s obrázky.
  - Na počítači: Všechny 4 obrázky jsou v jedné řadě vedle sebe.
  - Na mobilu: Obrázky se přeskládají do mřížky po dvou.

### C) Závěrečné vyskakovací okénko (Konec hry)
- Herní plocha na pozadí zůstává viditelná a přes ni se při ztrátě všech životů zobrazí malé vyskakovací okénko.
- Nadpis „Konec hry!“
- Zobrazení celkového získaného skóre.
- Tlačítko „Hrát znovu“: Zavře vyskakovací okénko, vynuluje skóre i životy a umožní vybrat jinou sadu nebo spustit novou hru.

---

## 3. Sady obrázků a kategorie

Hráč si na začátku zvolí jednu ze 3 připravených sad:

| Sada 1: Zvířata | Sada 2: Jídlo a pití | Sada 3: Věci |
| :--- | :--- | :--- |
| Savci (pes, kočka, kůň, slon, lev) | Ovoce (jablko, banán, jahoda, hrozny) | Dopravní prostředky (auto, vlak, letadlo, kolo) |
| Ptáci (orel, tučňák, slepice, sova) | Zelenina (mrkev, okurka, rajče, brokolice) | Hudební nástroje (kytara, klavír, bubny, housle) |
| Vodní živočichové (žralok, chobotnice, delfín, krab) | Sladkosti (dort, zmrzlina, kobliha, čokoláda) | Oblečení (tričko, kalhoty, čepice, bota) |
| Hmyz (včela, motýl, mravenec, beruška) | Nápoje (káva, čaj, džus, mléko) | Školní potřeby (tužka, sešit, batoh, nůžky) |

(Ještě doplním fotky, bude jich ale opravdu hodně + asi další kategorie a věci v nich.)

## 4. Zdroje

- **Návody, kód:** Materiály z výuky, MDN Web Docs
- **AI nástroje:** Google Gemini – pomoc s návrhem herní logiky (příprava kola, vyhodnocení odpovědi hráče, okno pro konec hry, výběr sady)