# Hjernebyggesettet designdokumentasjon

Noenlunde detaljert dokumentasjon av prosjektet og koden.

Ved spørsmål til koden, ikke nøl med på kontakte meg på e-post (<trym@snelt.net>) eller lignende. 

## Kravspesifikasjon

Det skal bygges en webapplikasjon som lar en bruker bygge opp og modifisere enkle modeller av nevrale nettverk.

- Det nevrale nettverket må kunne simuleres.
- Membranpotensialene skal modelleres som RC (resistor-kondensator) ledd.
- Brukeren må kunne legge til nevroner til det nevrale nettverket.
- Brukeren må kunne fjerne nevroner fra det nevrale nettverket.
- Brukeren må kunne legge til synapser mellom nevroner.
- Brukeren må kunne fjerne synapser mellom nevroner.
- Brukeren må kunne endre parametre på individelle nevroner.


## Prosjektstruktur

Prosjektet har følgende mappestuktur:
- / - _Div. konfigurasjonsfiler._
- src/ - _Kildekoden._
- node_modules/ - _npm-pakker, skal ikke være på git._
- dist/ - _Distribution, ferdigbygd kildekode. Skal ikke være med på git._
- .cache/ - _Mappe som brukes av parcel, bundleren. Skal ikke være med på git._

### Filene på toppnivå

- README.md - _Intro til prosjektet med instruksjoner til å komme i gang._
- package.json - _npm-config. Inneholder listen over dependencies og scripts som forenkler utviklingsprosessen._
- package-lock.json - _En mer detaljert dependency-oversikt, brukes bare av npm og skal ikke endres på manuelt._
- .travis.yml - _Konfigurasjonsfil for CI/CD pipeline. Travis CI kjører tester, bygger koden og plasserer den på Github Pages._

### Kildekode

- src/index.html - _Entrypoint for webappen. Laster bare inn javascript som gjør alt arbeidet._
- src/style.css - _Stilark for webappen. Lastes inn av index.html._
- src/js/app.js - _Entrypoint for javascript. Setter opp hele webappen._
- src/js/game-timer.js - _Enkel timer-modul. Splitter oppdatering av det nevrale nettet og oppdatering av skjermen. På den måten blir ikke webappens funksjonalitet påvirket av oppdatringsraten til nettleseren._
- src/js/models.js - _Modellen av det nevrale nettet, nevroner og synapser. Inneholder koden som oppdaterer membranpotensialet til nevronene, flytter akjsonspotensialer osv._
- src/js/view.js - _Koden som rendrer det nevrale nettverket til skjermen. Holder også styr på hvor musepekeren er o.l._
- src/js/tool-menu.js - _Koden som styrer verktøy-menyen. Den er DOM-basert istedenfor canvas-basert, så ble plassert i sin egen fil._
- src/js/adjustments.js - _Koden som styrer justeringsmenyen (som lar oss endre parametrene på nevronene). Også DOM-basert._
- src/js/utilities.js - _Generelle funksjoner som kan brukes av forskjellige filer/moduler._


## Membranmodell

Membranet til et nevron kan modelleres som et enkelt RC-ledd. Kondensatoren holder på ladning og gjør det mulig å "lade" opp membranet, mens resistoren sørger for at membranet sakte tappes om nevronet ikke mottar aksjonspotensialer hyppig nok. Man kan lese mer om nevronmodeller [her](https://en.wikipedia.org/wiki/Biological_neuron_model).


