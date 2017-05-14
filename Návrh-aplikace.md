V rámci projektu bude vytvořena XML databáze s makroekonomickými údaji, API rozhraní a klientská aplikace. Koncovým uživatelům bude určena klientská aplikace, která bude vizualizovat makroekonomické údaje na interaktivní mapě s možností filtrování. Klientská aplikace bude přistupovat k datům pomocí API rozhraní, které je bude číst z XML databáze.

## XML databáze

XML databáze bude běžet na engine [BaseX](http://basex.org/) a bude vygenerována pomocí Java aplikace z veřejně dostupných zdrojů na webových stránkách:

- http://datacatalog.worldbank.org/
- http://bigmacindex.org/

Data na webu datacatalog.worldbank.org lze stáhnout ve formátu CSV. Pro vygenerování XML zde bude použito Java API for XML Processing.

Web bigmacindex.org obsahuje data ve formátu HTML. Pro konverzi dat z formátu HTML do XML bude použita XSLT transformace.

Formát XML databáze je dán jejím [XML schématem](https://github.com/fabik/pb138-project/blob/master/data/Makro_Data_Schema.xsd).

## API rozhraní

REST API bude implementováno v Javě pomocí Spring Frameworku. Formát REST API je popsán v [dokumentaci na Apiary](http://docs.pb138macrodataapi.apiary.io/).

API bude umožňovat:

- vypsat seznam makroekonomických ukazatelů (`GET /indicators`),
- vypsat seznam regionů (`GET /regions`),
- vypsat seznam států (`GET /countries`),
- položit dotaz na databázi makroekonomických údajů (`GET /search`).

Pro každou z těchto operací bude v aplikaci existovat Controller, který ji bude obsluhovat:

- IndicatorsController
- RegionsController
- CountriesController
- SearchController

API se bude dotazovat na XML databázi pomocí jazyka XQuery a na HTTP požadavek vrátí odpověď ve formátu XML.

## Klientská aplikace

Klientská aplikace poběží v internetovém prohlížeči. Při otevření aplikace se uživateli nejprve zobrazí statická HTML stránka, která následně načte styly a skripty (knihovny a logiku aplikace).

Logika aplikace bude implementována v JavaScriptu, konkrétně v [ECMAScript 6](http://es6-features.org/) s využitím syntaxe [JSX](https://facebook.github.io/jsx/). Pro kompilaci JavaScriptových souborů bude použit [Webpack](https://webpack.github.io/). Pro zajištění kompatibility se staršími prohlížeči budou skripty [transpilovány](https://en.wikipedia.org/wiki/Source-to-source_compiler) pomocí knihovny [Babel](https://babeljs.io/) do starší verze JavaScriptu a budou doplněny o [polyfilly](https://en.wikipedia.org/wiki/Polyfill).

Uživatelské rozhraní bude rozčleněno do komponent s využitím knihovny [React](https://facebook.github.io/react/). Pro manipulaci se stavem aplikace bude použita knihovna [Redux](http://redux.js.org/). Aplikace bude komunikovat s REST API rozhraním pomocí [Fetch API](https://developer.mozilla.org/en-US/docs/Web/API/Fetch_API).

Při přepnutí filtru v aplikaci se data načtou asynchronně na pozadí. Během načítání se bude uživateli zobrazovat animace. Jakmile do prohlížeče dorazí odpověď na dotaz na API, překreslí se jednotlivé komponenty bez nutnosti obnovení celé stránky. Aplikace tak bude působit svižnějším dojmem, než kdyby došlo ke klasickému odeslání formuláře a následnému překreslení celé stránky.

Styly budou postaveny na frameworku [Bootstrap 3](http://getbootstrap.com/) a open source šabloně [Gentelella](https://github.com/puikinsh/gentelella).
