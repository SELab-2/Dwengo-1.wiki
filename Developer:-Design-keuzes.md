## Architectuur

### RESTful API

Dit project implementeert een RESTful API. Hoewel dit een vereiste was van de klant, gaan wij akkoord met deze beslissing om volgende redenen:

- :white_check_mark: RESTful API's zijn *stateless*, waardoor het project beter schaalt, doordat er geen staat moet opgeslagen worden voor elke client.
- :white_check_mark: Door voor een RESTful API te kiezen kan er tijdens de ontwikkeling van de API teruggevallen worden op een bestaande set aan regels en richtlijnen.
- :white_check_mark: REST API's zijn een standaard.

Een alternatief zou bv. [GraphQL](https://graphql.org/) kunnen zijn.

### Object Relational Mapping (ORM) Patroon: Data Mapper

**Data Mapper Patroon in plaats van Active Record Patroon**

Dit project maakt gebruik van het Data Mapper Patroon.

- :white_check_mark: De backend is zo meer ontkoppeld van de database, waardoor die in de toekomst eenvoudiger uitgewisseld kan worden.
- :white_check_mark: Gebruik maken van het Data Mapper Patroon biedt meer flexibiliteit tijdens het ontwerpen van de database.

Zie ook [deze vergelijking](https://www.thoughtfulcode.com/orm-active-record-vs-data-mapper/).

## Technologie stack

### Programmeertaal: TS

**TS in plaats van JS**

Dit project wordt geschreven in TypeScript (TS). De klant vroeg een project in JavaScript (JS) of TS. Er werden de volgende overwegingen gemaakt:

- :white_check_mark: Statische typering laat toe om typegerelateerde fouten *at compile time* op te vangen ("type safety").
- :white_check_mark: (Meer) ondersteunende tooling zorgt voor een fijnere developer-ervaring.
- :white_check_mark: Door een future-proof programmeertaal te kiezen is het project klaar voor de toekomst.
- :negative_squared_cross_mark: Het team heeft een kleine leercurve te gaan, doordat niet iedereen evenveel ervaring heeft met TS.

Uiteindelijk wogen de voordelen zwaarder door dan de nadelen en werd er voor TS gekozen.

**ECMAScript Modules (ESM) in plaats van CommonJS (CJS)**

Dit project maakt gebruik van ESCMAScript Modules (ESM). Er wordt geen gebruik gemaakt van CommonJS (CJS) omdat:

- :white_check_mark: ESM wordt als (meer) future-proof gezien dan CJS. Zo kan dit project langer ontwikkeld worden zonder ernstig *refactoring*.
- :white_check_mark: ESM is deel van [de ECMAScript specificatie](https://262.ecma-international.org/), waardoor er tijdens de ontwikkeling teruggevallen kan worden op bestaande specificaties als dat nodig is.

### Identity Provider (IDP): Keycloak

Dwengo-1 maakt gebruik van [OpenID Connect](https://openid.net/developers/how-connect-works/) om gebruikers in te loggen. Het is daarom voldoende om een compatibele provider te gebruiken.

Voorlopig werd enkel Keycloak getest, en die wordt ook gebruikt in de voorbeelden. Een overzicht van gekende OpenID Connect providers kunnen [hier](https://docs.nginx.com/nginx/admin-guide/security-controls/configuring-oidc/#deployment-guildes) teruggevonden worden.

Heb je een provider getest? [Laat het ons weten](https://github.com/SELab-2/Dwengo-1/blob/dev/CONTRIBUTING.md).

### Caching: Memcached

Om herhalingen van dezelfde request naar de (langzame) dwengo.org API sneller te laten verlopen, maakt Dwengo-1 gebruik van caching. De twee meest gekende manieren om dat te doen zijn [Redis](https://redis.io/) en [Memcached](https://github.com/memcached/memcached). Dit project gebruikt Memcached.

| Functionaliteit         | Redis                                                                         | Memcached                               |
|-------------------------|-------------------------------------------------------------------------------|-----------------------------------------|
| Licentie                | :negative_squared_cross_mark: [Tri-license](https://redis.io/legal/licenses/) | :white_check_mark: BSD 3-Clause         |
| Persistent na herstart  | :white_check_mark: Ja                                                         | :negative_squared_cross_mark: Nee       |
| Maximale sleutelgrootte | :white_check_mark: 2G                                                         | :negative_squared_cross_mark: 250 bytes |

De licentieveranderingen bij Redis waren uiteindelijk de dealbreaker. We besloten om met de *écht* open source Memcached te gaan.

## Frameworks

### Frontend: Vue.js

De frontend van dit project is een Vue.js frontend met Vuetify componenten.

Het [Vue.js framework](https://vuejs.org/) werd gekozen omdat het team daar simpelweg de meeste ervaring in had.

**Composition API in plaats van Options API**

Vue biedt ondersteuning voor [twee workflows](https://vuejs.org/guide/introduction.html#api-styles). De volgende overwegingen werden gemaakt:

- :white_check_mark: Composition API biedt meer mogelijkheden tot herbruikbare code en is flexibeler.
- :white_check_mark: Bij Composition API staat alle logica relevant voor één stuk bij elkaar, in tegenstelling tot bij Options API. Zie de afbeelding hieronder als voorbeeld.
- :white_check_mark: Composition API wordt aangeraden voor grotere, complexe applicaties.
- :negative_squared_cross_mark: Composition API vergt meer inzicht dan de Options API.

<p align="center">
<a href="https://vuejs.org/guide/extras/composition-api-faq.html#why-composition-api">
<img src="https://github.com/user-attachments/assets/de914503-7a00-4bae-840d-c0e8c892c37f" alt="Options API vs. Composition API" width="400"/>
</a></p>

Uiteindelijk werd Composition API verkozen boven Options API. Er kan ook gebruik gemaakt worden van [`src` imports](https://vuejs.org/api/sfc-spec.html#src-imports) voor [Single-File Components](https://vuejs.org/guide/scaling-up/sfc.html) indien ultieme afsplitsing van HTML, CSS en JS gewenst is.

**Vuetify in plaats van Bootstrap Vue**

Voor Vue bestaan er twee grote componenten-frameworks: [Bootstrap Vue](https://bootstrap-vue.org/) en [Vuetify](https://vuetifyjs.com/en/). De keuze ging naar Vuetify omdat het modern is en hoog-level componenten aanbiedt. We geloven dat het een fijne development-workflow biedt en dat er voldoende documentatie bestaat om ons vlot te helpen tijdens de ontwikkeling van het project.

**Tanstack**

De frontend maakt gebruik van [Tanstack](https://tanstack.com/) om frontend state bij te houden. Meer specifiek wordt er gebruik gemaakt van Tanstack's queries en stores.

Er werden voorlopig geen alternatieven in acht genomen. Heb je een suggestie? [Laat het ons weten](https://github.com/SELab-2/Dwengo-1/blob/dev/CONTRIBUTING.md).

### Backend: ExpressJS

De backend maakt gebruik van [ExpressJS](https://expressjs.com/).

- :white_check_mark: Het team heeft veruit de meeste ervaring met ExpressJS in vergelijking met elk ander framework.
- :white_check_mark: De documentatie van ExpressJS is uitgebreid.
- :white_check_mark: Ondersteuning voor eenvoudig routeren en verschillende HTTP methoden ondersteunen.
- :white_check_mark: Ondersteuning voor middlewares (`app.use(...)`), bv. voor logging.
- :white_check_mark: Aan de hand van [tools](https://openapi-generator.tech/docs/generators/nodejs-express-server/) kan een Express server gegenereerd worden, vertrekkende van een [OpenAPI spec](https://swagger.io/docs/specification/v3_0/about/), of omgekeerd.

Een mogelijk alternatief zou bv. [fastify](https://fastify.dev/) zijn.

### Object-Relational-Mapping (ORM): MikroORM

**MikroORM in plaats van TypeORM**

Na onderzoek waren de twee kandidaten voor ORM [MikroORM](https://mikro-orm.io/) en [TypeORM](http://typeorm.io/). De volgende overwegingen werden gemaakt:

- :white_check_mark: MikroORM concentreert zich op simpliciteit en developer-ervaring.
- :negative_squared_cross_mark: MikroORM heeft minder (geavanceerde) functies dan TypeORM. Dit kan als positief gezien worden als je de bijhorende leercurve in acht neemt.
- :negative_squared_cross_mark: TypeORM is meer robuust dan MikroORM, doordat het ouder is. TypeORM accepteert geen nieuwe feature requests en focust zich enkel nog op stabiliteit.

Uiteindelijk werd MikroORM boven TypeORM verkozen, omdat MikroROM als moderner aangezien werd en de documentatie uitgebreid genoeg is.

Andere alternatieven maken ofwel geen gebruik van Data Mapper Patroon, of ondersteunen bijvoorbeeld moeilijker ESM.

### Testing: Vitest + Playwright

**Unit testing: Vitest in plaats van Jest**

Dit project maakt gebruik van [Vitest](https://vitest.dev/) voor unit testing. Vitest werd vergeleken met [Jest](https://jestjs.io/) en [Mocha](https://mochajs.org/):

| Vitest | Jest | Mocha |
| :--: | :--: | :--: |
| :white_check_mark: Simpel op te zetten | Extra configuratie vereist | Modulair, veel extra configuratie vereist |
| :white_check_mark: Simpel en snel | Simpel | Complex |
| :white_check_mark: Biedt integratie met frontend framework Vue.js | | |
| :white_check_mark: Ondersteunt ESM | ESM ondersteuning is experimenteel | |
| :negative_squared_cross_mark: Minder documentatie | Uitgebreide documentatie, wordt al gebruikt in [Learning Object Repository](https://github.com/dwengovzw/Learning-Object-Repository) | |

Hieruit werd besloten om Vitest te gebruiken om zowel de frontend als de backend te testen.

Zie ook [deze vergelijking](https://saucelabs.com/resources/blog/vitest-vs-jest-comparison).

**Integration testing: Playwright**

Voor het schrijven van integratietesten maakt dit project gebruik van [Playwright](https://playwright.dev/), om de volgende redenen:

- :white_check_mark: Playwright ondersteunt TS natively en maakt het eenvoudig om meerdere browsers te testen.
- :white_check_mark: Uitgebreide documentatie.
- :white_check_mark: Zij die ervaring hebben met integratietesten in Node/JavaScript hebben de meest ervaring met Playwright.
