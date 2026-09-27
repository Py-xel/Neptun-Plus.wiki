# Funkciók és beállítások

> A **Neptun Plus** minden funkciójáról és beállításáról ezen az oldalon tudhatsz meg többet.

> [!TIP]
> A bővítményen belül minden opció mellett található egy tippikon, amely röviden leírja a beállítás célját.

## Állapotjelző

Ha a bővítmény sikeresen telepítve lett, és egy támogatott egyetem Neptun felületén vagyunk, akkor a bejelentkezési oldalon megjelenik egy **állapotjelző**.

![StatusIndicator](assets/docs_status_indicator.png)

A bejelentkezés után ez az **állapotjelző** a jobb felső sarokba kerül, a profil mellé.

## Kezelőfelület

A kezelőfelületi beállítások főként a Neptun felületén lévő felhasználói élmény javítására szolgálnak.

![Interface](assets/docs_popup_interface.png)

### Szalagcím értesítések elrejtése

A szalagcím értesítések a felület legfelső részén jelennek meg, hogy fontos teendőkről tájékoztassák a felhasználót.

Ez a beállítás ezeket az értesítéseket rejti el.

### Üzenet értesítések elrejtése

A Neptun felületén lévő üzenet értesítések, három különböző helyen jelennek meg.

- A jobb felső sarokban, közvetlenül a profil név mellett.
- A profilból nyíló ablakban.
- A főoldalon az `Üzenetek` kártyán.

Ez a beállítás ezeket az üzenetértesítéseket rejti el.

### Összes listaelem megjelenítése

A Neptun felületén a listákban megjelenített elemek száma 10-re van korlátozva. Ez azt jelenti, hogy ha egy lista több mint 10 elemet tartalmaz, akkor a `Továbbiak betöltése` gomb segítségével további 10 elemet tudunk betölteni.

Ez a beállítás automatikusan kinyitja az összes listát, így minden elem egyszerre megjelenik.

### Fájlletöltő

A Neptun általi fájl letöltés több sebből is vérzik. Mikor egy fájl letöltését kezdeményezzük, a Neptun nem ad semmilyen visszajelzést, hogy a letöltés elindult. Ezenkívűl, ha a letöltés ténylegesen elindult, az mind a háttérben történik, ezáltal a felhasználónak fogalma sincs, hogy az éppen hol tart.

A bővítmény a képernyő aljára helyez egy fájlletöltőt. Ennek a letöltőnek három fázisa van:

**Összecsukott:**

![Collapsed](assets/docs_content_script_file_downloader_collapsed.png)

**Félig nyitott:**

![HalfExpanded](assets/docs_content_script_file_downloader_half_expanded.png)

**Teljesen nyitott:**

![Expanded](assets/docs_content_script_file_downloader_full_expanded.png)

A `félig nyitott` fázis az `összecsukott` fázist helyettesíti mikor elindítunk el egy letöltés. Ilyenkor az éppen aktív letöltés jelenik meg. Ez azt eredményezi, hogy a letöltőt nem kell minden alkalommal megnyitni, hogy ha látni szeretnénk egy fájl, letöltési folyamatát.

Mivel a letöltő a képernyő alján, középen helyezkedik el, ezért az ott korábban megjelenő letöltési műveleti elem a jobb oldalra kerül.

### Gyorsgombok

A gyorsgombok funkció a felhasználó által megadott hivatkozásokat listázza egy kinyíló ablakban a képernyő bal oldalán.

![Shortcuts](assets/docs_content_script_shortcuts.png)

A beállításoknál meg kell adni egy tetszőleges ikont, egy nevet és egy hivatkozást.

![Shortcuts](assets/docs_popup_interface_shortcuts.png)

A hivatkozás kétféleképpen adható meg:

- Abszolút forma: `neptun.EGYETEMKÓD.hu/hallgato/calendar` → elvisz a naptárhoz.
- Relatív forma: `calendar` → elvisz a naptárhoz.

> [!CAUTION]
> Ha abszolút formában adjuk meg a hivatkozást, ügyeljünk a cím pontosságára, mert a címgyökerek egyetemenként eltérnek.
>
> Például a `dokumentumtár` két különböző egyetemen:
>
> `https://neptun.uni-obuda.hu/ujhallgato/document-library`
> `https://neptun.gde.hu/hallgato/document-library`
>
> Javasolt a relatív hivatkozás használata, mert ekkor a bővítmény mindig az aktuális címgyökér alapján dolgozik. Így ugyanazok a gyorsgombok más egyetemek Neptun platformján is működnek.

## Rendszer

A rendszerbeállítások a Neptun szerverekkel történő kommunikáció megkönnyítésére szolgálnak.

![System](assets/docs_popup_system.png)

### Végtelen munkamenet

A Neptun meghatározott idő után megszakítja a felhasználók munkamenetét. Ez a funkció meghosszabbítja azt, határozatlan ideig.

![InfiniteSession](assets/docs_content_script_infinite_session.png)

Ehhez a bővítménynek ugyanazokat a személyes adatokat kell továbbítania, amelyeket a felület alapértelmezetten is továbbít, amikor a munkamenetet aktivitás miatt meghosszabbítja.

Adatvédelmi okokból ez a funkció csak akkor aktiválható, ha hozzájárulunk ahhoz, hogy a bővítmény továbbítsa ezeket az adatokat:

- ip cím
- sütik
- accessToken
- user-agent (használt böngésző)
- platform (használt operációs rendszer)

### Bejelentkezési adatok automatikus kitöltése

A bejelentkezési adatok automatikus kitöltéséhez három tényezőt kell megadni:

- Belépési azonosító
- Jelszó
- Egyetem

![AutoLogin_Popup](assets/docs_popup_auto_login.png)

> [!CAUTION]
> A bejelentkezési adatok a böngészőben helyileg mentődnek el, titkosítás nélkül. Ezt a funkciót csak olyan számítógépen használjuk, amelyhez más nem tud hozzáférni.

Ha elmentettük a bejelentkezési adatokat, akkor a bejelentkezési oldalon megjelenik az. Itt a gombra kattintás után a szükséges mezők kitöltődnek, majd a bővítmény automatikusan rákattint a bejelentkezés gombra.

![AutoLogin_ContentScript](assets/docs_content_script_auto_login.png)

### Információ

A bővítmény által támogatott egyetemek listáját itt lehet megtalálni.

![Info](assets/docs_popup_info.png)

Az egyetemek támogatásáról részletesebben [itt](Támogatott-Intézmények) lehet olvasni.

## Beállítások

A bővítménnyel kapcsolatos beállításokat itt találjuk meg.

![Settings](assets/docs_popup_settings.png)

### Beállításokhoz tartozó tippek elrejtése

Ez a beállítás eltünteti a beállítások mellett megjelenő tippikonokat.

### Hibanapló

A bővítmény egy hibanaplóban (`log.txt`) tárolja a felmerülő hibákat. Ennek tartalmát törölhetjük vagy exportálhatjuk.
