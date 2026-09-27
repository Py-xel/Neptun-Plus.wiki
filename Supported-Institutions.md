## Institutions

The extension currently supports 65 higher education institutions that use the new Neptun platform.

Among the currently supported higher education institutions:

- 63 institutions recognized by Hungary
- 2 foreign institutions (Romania)

**The supported institutions are sourced from the following:**

- Institutions recognized by Hungary come from the **Higher Education Information System** database, which you can find [here](https://firgraf.oh.gov.hu/tematikus-lista/magyar-felsooktatasi-intezmenyek).
- Foreign institutions come from the Romanian **Ministry of Education and Research** database, which you can find [here](https://www.edu.ro/universitati_particulare_acreditate).

> [!NOTE]
> If an institution uses the new Neptun platform but is not on the list of supported institutions, you can report it through an issue [here](https://github.com/Py-xel/Neptun-Plus/issues).

## Structure

The extension stores the supported universities in the `universities.json` file in the following format:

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

If a university has multiple web servers, the `website` parameter is a `string[]`:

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

## Server validation and discovery

The institution web server addresses are constantly changing because not every institution is using the new Neptun interface yet. It can also happen that an institution starts a new server due to higher traffic, which the extension has not discovered yet.

The goal of validation and discovery is to identify and store these server addresses.

The project runs a runner via `GitHub Actions`, which validates the already stored servers every three days. For institutions where multiple web servers were known, it also attempts to discover a new one.
