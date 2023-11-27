Shapesge umožňuje konfiguračne nastavovať:
* vlastností okna (rozmer, titulok, fullscreen support, ...)
* max FPS
* farbu pozadia
* ukončenie aplikácie krížikom
* časovač (default sprava `tik` 250ms)/pridanie nových časovačov
* akcie na stlačenie kláves na klávesnici / myši
* vlastnú farebnú paletu

Základné nastavenie sú totožné ako v projekte Tvary. Konfigurácia sa edituje v súbore `sbge.ini`, ktorý musí byť umiestnený v koreňovom adresári projektu. V súbor `sbge.ini` je formátu [ini](https://en.wikipedia.org/wiki/INI_file) a je možné v ňom editovať nasledovné sekcie:
* [Window]
* [Shapes]
* [Colors]
* [Timers]
* [Keyboard]
* [Mouse]

Súbor potrebujete vytvoriť len v prípade, ak chcete zmeniť [východzie hodnoty](https://github.com/infjava/shapesge/blob/master/src/main-sk/resources/fri/shapesge/engine/sbge-defaults.ini).
> __Upozornenie:__ V prípade že vo svojom súbore `sbge.ini` uvediete niektorú z podporovaných sekcií, tak táto sekcia kompletne prepíše východzie nastavenia, tj. ak si napríklad definujete sekciu `[Timers]` tak Vám Manažér prestane posielať spravu tik() ak si ju nezadefinujete vo svojej konfigurácii tiež.

## Sekcia `[Window]`
> __Východzie hodnoty:__
> ```ini
> [Window]
> Width = 300
> Height = 300
> Title = Shapes Game Engine Demo
> Background = white
> FPS = 100
> ShowInfo = true
> Fullscreen = false
> OnClose = hide
> ```
Táto sekcia slúži na nastavenie celej aplikácie / okna aplikácie. Jednotlivé parametre:
* `Width`: šírka plátna v pixeloch.
* `Height`: výška plátna v pixeloch.
* `Title`: titulok okna.
* `Background`: farba pozadia plátna, v pomenovaných farbách ([sekcia [Colors]](#sekcia-colors)) alebo vo formáte [#RRGGBB](https://www.w3schools.com/colors/colors_hexadecimal.asp).
* `FPS`: maximálny počet prekreslení plátna za sekundu.
* `ShowInfo`: zobrazí informáciu o fps a počte aktuálne vykresľovaných objektov v ľavom hornom rohu plátna. Možné hodnoty `true` alebo `false`.
* `Fullscreen`: zobrazí okno na celú obrazovku. Možné hodnoty `true` alebo `false`.
> __Upozornenie:__ Aj pri zobrazení okna na celú obrazovku bude mať okno stále rozmery, zadané pomocou `Width` a `Height`, tým pádom nieje potrebné prepočítavať rozmery objektov a ich pozície na základe veľkosti obrazovky.
* `OnClose`: Definuje správanie aplikácie po zatvorení okna tlačidlom "X".
Možné hodnoty: 

| Hodnota            | Význam 
|--------------------|-
| `hide`             | Zatvorí okno, aplikácia stále beží, po zmene parametrov ľubovolného objektu sa okno zobrazí znovu. Východzia hodnota, princíp podobný ako v originálnych tvaroch.
| `exit`             | Po zatvorení okna tlačidlom "X" sa aplikácia ukončí.
| `nothing`          | Po stlačení tlačidla "X" sa nič nestane.
| `send nazovSpravy` | Aplikácia sa po stlačení tlačidla "X" neukončí ani okno sa nezatvorí ale Manažér pošle správu, definovanú za voľbou `send`, v tomto prípade `nazovSpravy()`, ktorej úlohou je vyriešiť korektné ukončenie aplikácie.

## Sekcia `[Shapes]`
> __Východzie hodnoty:__
> ```ini
> [Shapes]
> ImageSource = file
> ```
Táto sekcia slúži na nastavenie vlastností tvarov. Aktuálne má možnosť nastaviť pomocou `ImageSource` zdroj obrázkov. Obrázky môžu byť zabalené v projektovom `.jar` súbore (hodnota `resource`) alebo môžu byť distribuované oddelene od `.jar` súboru (hodnota `file`).


## Sekcia `[Colors]`
> __Východzie hodnoty:__
> ```ini
> [Colors]
> red = #FF0000
> blue = #0000FF
> yellow = #FFFF00
> green = #00FF00
> magenta = #FF00FF
> white = #FFFFFF
> brown = #663300
> black = #000000
> ```
Definuje pomenované farby používané pri metódach `zmenFarbu(String)` a nastavení pozadia plátna. Je možnosť zadefinovať ľubovolne pomenované farby. Každý riadok definuje novú farbu, formát riadku: 

> nazovFarby = [#RRGGBB](https://www.w3schools.com/colors/colors_hexadecimal.asp) kód farby.

## Sekcia `[Timers]`
> __Východzie hodnoty:__
> ```ini
> [Timers]
> tik = 250
> ```
Táto sekcia definuje zoznam správ, ktoré posiela manažér v rôznych časových intervaloch. Je možné definovať viacero rôznych časovačov. Každý riadok definuje jeden časovač. Formát riadku je nasledovný:

> nazovSpravy = časový interval v milisekundách, v ktorom posiela manažér definovanú správu. 

> __Príklad:__
> ```ini
> [Timers]
> tik1 = 250
> tik2 = 1000
> ```
> Takto definované časovače zabezpečia, že manažér bude posielať každých 250ms správu `tik1()` a každú sekundu správu `tik2()`

## Sekcia `[Keyboard]`
> __Východzie hodnoty:__
> ```ini
> [Keyboard]
> posunDole = pressed DOWN
> posunHore = pressed UP
> posunVlavo = pressed LEFT
> posunVpravo = pressed RIGHT
> aktivuj = pressed SPACE, pressed ENTER
> zrus = pressed ESCAPE
> ```
Sekcia definuje obsluhu stlačených kláves na klávesnici. Každý riadok definuje jednu správu, ktorú manažér posiela spolu so zoznamom kláves, na ktoré sa správa posiela.
Formát riadku je nasledovný:

> nazovSpravy = klávesa[, klávesa[, ...]]. 

Konfigurácia umožňuje definovať viacero kláves, na ktoré sa bude posielať rovnaká správa.
Definícia klávesy sa skladá z dvoch častí oddelených medzerou, prvý parameter je typ eventu `pressed/released/typed` a druhým parametrom je názov klávesy podľa konštánt `VK_` zo [štandardnej knižnice](https://docs.oracle.com/javase/7/docs/api/java/awt/event/KeyEvent.html).
Prvá časť (typ eventu) definuje kedy sa daná správa pošle:
* `pressed`: správa sa posiela vtedy keď je klávesa stlačená.
* `released`: správa sa posiela vtedy, keď klávesa prestane byť stlačená, používateľ pustí klávesu.
* `typed`: správa sa pošle keď používateľ napíše znak - tj stlačí a pustí klávesu.

Názov podporovaných kláves je možné získať z konštánt definovaných v [KeyEvent](https://docs.oracle.com/javase/7/docs/api/java/awt/event/KeyEvent.html) triede. Konštanty sa do konfigurácie zapisujú bez `VK_` predpony. 

**Príklad:** definícia `posunDole = pressed DOWN` znamená že Manažér bude posielať správu `posunDole()` po stlačení "šípky dole".

## Sekcia `[Mouse]`
> __Východzie hodnoty:__
> ```ini
> [Mouse]
> vyberSuradnice = clicked LEFT
> ```
Sekcia umožní definovať správy, ktoré Manažér posiela ako reakcie na akcie myšky. Každý riadok definuje jednu správu, ktorú manažér posiela spolu s akciami myši, na ktoré sa správa posiela. Konfigurácia umožňuje definovať viacero akcií, na ktoré sa bude posielať rovnaká správa.
Formát riadku je nasledovný:

> nazovSpravy = myš[, myš[, ...]]. 

Definícia akcie myši sa skladá dvoch častí: prvým je typ akcie `pressed/released/clicked` a druhým názov tlačidla myši `LEFT/RIGHT/MIDDLE` alebo `BUTTONx`, kde `x` je [číslo tlačidla](https://docs.oracle.com/javase/7/docs/api/java/awt/event/MouseEvent.html).

Prvá časť (typ akcie) definuje kedy sa daná správa pošle:
* `pressed`: správa sa posiela vtedy keď je tlačidlo myši stlačene.
* `released`: správa sa posiela vtedy, keď  tlačidlo myši prestane byť stlačené, používateľ pustí tlačidlo.
* `clicked`: správa sa pošle keď používateľ "klikne" - tj stlačí a pustí tlačidlo.

Definícia myši ešte umožňuje namiesto dvojice typ akcie, tlačidlo použiť `move`. Toto nastavenie zabezpečí posielanie danej správy v prípade, že používateľ bude "hýbať" myšou.

> __Upozornenie:__ Manažér posiela ako parametere správ, ktoré sú definované v časti Mouse `int x` a `int y` súradnice, na ktorých daná akcia nastala.


> __Príklad:__
> ```ini
> [Mouse]
> chooseCoordinates = pressed LEFT
> mouseMove = move
> ```
> Manažér bude posielať dve správy:
> * `chooseCoordinates(x, y)` keď používateľ stlačí ľavé tlačidlo myši spolu zo súradnicami, na ktorých sa myš v tom momente nachádzala.
> * `move(x, y)` keď používateľ pohne myšou nad plátnom.
