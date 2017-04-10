
Vi kan tänka på lösningen som bestående av fem delar:
* Klienten
    * Javascript (ECMAScript 5)
    * Nodejs
    * Handlebars
    * Express.js
    * Chart.js
    * HTML5/CSS3
    * Bootstrap
* Servern
    * Javascript (ECMAScript 5)
    * Nodejs
    * Handlebars
    * Express.js
    * Passport
* Databasen
    * Firebase - lagring av rapportdata
* Authentiserings- och kontotjänst
    * Auth0
* Sociala medier

För testningen så använder vi följande tekniker:
* Mocha, chai
* Selenium
* gecko webdriver
* Xvfb för headless

Utvecklings- och underhållskommando:
* `npm run` lint presenterar lint-brister
* `npm test` kör testerna
* `npm start` kör igång servern