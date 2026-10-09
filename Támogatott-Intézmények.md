## Intézmények

A bővítmény jelenleg 65 felsőoktatási intézményt támogat, amelyek az új Neptun platformot használják.

A jelenleg támogatott felsőoktatási intézmények közül:

- 63 magyarország által elismert intézmény
- 2 külföldi intézmény (Románia)

**A támogatott intézmények az alábbi forrásokból származnak:**

- A magyarország által elismert intézmények a **Felsőoktatási Információs Rendszer** adatbázisából származnak, melyet [itt](https://firgraf.oh.gov.hu/tematikus-lista/magyar-felsooktatasi-intezmenyek) találsz.
- A külföldi intézmények a román **Oktatási és Kutatási Minisztérium** adatbázisából származnak, melyet [itt](https://www.edu.ro/universitati_particulare_acreditate) találsz.

> [!NOTE]
> Ha egy intézmény az új Neptun platformot használja, de nincs a támogatott intézmények listáján, jelezheted azt egy `issue`-n keresztül [itt](https://github.com/Py-xel/Neptun-Plus/issues).

## Struktúra

A bővítmény a `universities.json` fájlban tárolja a támogatott egyetemeket az alábbi formában:

```JSON
{
  "Budapesti Műszaki és Gazdaságtudományi Egyetem": {
    "website": "https://neptun.bme.hu/hallgatoi/",
    "supported": true,
    "en_name": "Budapest University of Technology and Economics",
    "id": "FI23344"
  }
}
```

Abban az esetben, ha egy egyetemnek több webszervere is van, akkor a `website` paraméter `string[]` képez:

```JSON
{
  "Pécsi Tudományegyetem": {
    "website": [
      "https://neptun-web1.tr.pte.hu/hallgato/",
      "https://neptun-web2.tr.pte.hu/hallgato/",
      "https://neptun-web3.tr.pte.hu/hallgato/",
      "https://neptun-web4.tr.pte.hu/hallgato/",
      "https://neptun-web5.tr.pte.hu/hallgato/"
    ],
    "supported": true,
    "en_name": "University of Pécs",
    "id": "FI58544"
  }
}
```

## Szerver hitelesítés és felfedezés

Az intézmények webeszerver-címei folyamatosan változnak, mert nem minden intézmény használja még az új Neptun felületet. Előfordulhat az is, hogy egy intézmény nagyobb forgalom miatt új szervert indít, amelyet a bővítmény még nem fedezett fel.

A hitelesítés és a felfedezés célja ezeknek a szervercímeknek a feltérképezése és tárolása.

A projekt a egy runner-t futtat a `Github Actions`-ön amely minden harmadik nap ellenőrzi a már tárolt szervereket, és azoknál az intézményeknél, ahol több webszerver is ismert, megpróbál újat felfedezni.

Az ezért felelős script (`check-universities.mjs`) helyileg is futtatható **NodeJS** segítségével.

> [!IMPORTANT]
> A **`playwright chromium`** telepítése az első futtatás előtt szükséges.

```bash
npx playwright install chromium
```

### Szerver hitelesítés

```bash
node src/scripts/check-universities.mjs
```

Lehetséges argumentumok (`--validate` vagy `--target` kötelező):

- Minden ismert webszerver hitelesítése: `--validate`
- Egyetlen webszerver hitelesítése: `--target=`
- Eredmények JSON fájlba írása: `--json-output=true`
  - Az elkészített fálj: `validate-results.json`

Példa:

```bash
node src/scripts/check-universities.mjs --validate --json-output=true
```

vagy

```bash
node src/scripts/check-universities.mjs --target=https://neptun.egyetemkod.hu/hallgato/ --json-output=true
```

---

### Szerver felfedezés

```bash
node src/scripts/check-universities.mjs
```

Lehetséges argumentumok (`--discover` kötelező):

- Többszerveres egyetemek további felfedezése: `--discover`
- Eredmények JSON fájlba írása: `--json-output=true`
  - Az elkészített fálj: `discovery-results.json`

Példa:

```bash
node src/scripts/check-universities.mjs --discover --json-output=true
```
