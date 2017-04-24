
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
    * Robomongo (MongoDB) - lagring av rapportdata
* Authentiserings- och kontotjänst
    * Auth0
* Sociala medier
    * [Adwords](http://www.google.se/adwords/): Klick, CPC, Visningar
    * [Facebook](https://sv-se.facebook.com/): Gilla
    * [Youtube](https://www.youtube.com/): Visningar
    * [Tynt/33across](https://platform.33across.com/): Kopierat innehåll
    * [Addthis](http://www.addthis.com/): Klick
    * [Twitter](https://twitter.com/): Följare
    * [Analytics](https://analytics.google.com/): Visningar, Unika visningar, 4 starkaste ingångskanalerna, 4 mest besökta sidorna, Genomsnittlig tid på sidan, Genomsnittligt antal besökta sidor
    * [LinkedIn](https://www.linkedin.com/): Följare, Interaktioner
    * [Moz](https://moz.com/): Keywords position (de 10 bästa)

För testningen så använder vi följande tekniker:
* Mocha, chai
* Selenium
* gecko webdriver
* Xvfb för headless

Utvecklings- och underhållskommando:
* `npm run` lint presenterar lint-brister
* `npm test` kör testerna
* `npm start` kör igång servern

Vi använder https://github.com/airbnb/javascript som javascript style guide.