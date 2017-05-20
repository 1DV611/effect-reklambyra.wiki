I detta dokument finner ni beskrivning kring de beroenden av externa tjänster som finns i applikationen, vad man behöver från dessa och hur de aktiveras.

## .env och Environment variabler

För att hålla reda på alla credentials som krävs används [dotenv](https://www.npmjs.com/package/dotenv)

Filen med credentials finns i repot och är listad i .gitignore. Detta ska vara en fil namngiven som ".env" i projektets root. Denna innehåller alla credentials för externatjänster. Förslagsvis editeras den med nano direkt på servern. Den ska skapas som en textfil och innehålla följande:

BASE_URL=

SESSION_SECRET=

AUTH0_CLIENT_ID=

AUTH0_DOMAIN=

AUTH0_CLIENT_SECRET=

AUTH0_MGMT_API_AT=

AUTH0_CALLBACK_URL=

GOOGLE_CLIENT_SECRET=

GOOGLE_CLIENT_ID=

INSTAGRAM_CLIENT_ID=

INSTAGRAM_CLIENT_SECRET=

LINKEDIN_CLIENT_ID=

LINKEDIN_CLIENT_SECRET=

TWITTER_CONSUMER_KEY=

TWITTER_CONSUMER_SECRET=

TWITTER_ACCESS_TOKEN_KEY=

TWITTER_ACCESS_TOKEN_SECRET=

TWITTER_OWNER=

TWITTER_OWNER_ID=

FACEBOOK_APP_ID=

FACEBOOK_APP_SECRET=

MOZ_ACCESS_ID=

MOZ_SECRET_KEY=

MLAB_CREDENTIAL_STRING=

Efter varje = skriver man alltså direkt det värde man fått från resp. beroende utan ". 

###BASE_URL
För att köra appen lokalt kan denna vara BASE_URL=http://localhost:3000. Vid produktion behöver denna alltså innehålla live server ip eller domän. 

###SESSION_SECRET
Används för att kryptera session cookies. Generera valfri string, längre är bättre. 

###AUTH_CALLBACK_URL
För development: AUTH0_CALLBACK_URL=http://localhost:3000/callback. Tänk på att denna måste ha fullständigt url vid live. 

###MLAB_CREDENTIAL_STRING
Url inklusive användarnamn och lösenord. Du får ditt unika mlab url för varje databas du skapar och kan se det i ditt mlab interface enligt denna bild:
![mlab cred string](https://github.com/1DV611/effect-reklambyra/blob/master/documentation/images/mlabCredString.png)
För detta exempel om ditt lösen är password och användarnamn är user och databasnamn apitest skriver du alltså MLAB_CREDENTIAL_STRING=mongodb://user:password@ds147069.mlab.com:47069/apitest






### auth0

Auth0 används för hantering av användare samt inloggning i applikationen. Vi har valt det som en extern tjänst för att ni ska få ett säkert inlogg och smidigt interface för att hantera era kunder samt lägga till nya. Auth0 stödjer även utökning av användarroller, för närvarande finns det Users och Admins enl. ursprunglig spec. 

Auth0 används både på Klient och Server. På Klienten ligger auth0s lock.js script implementerat i login.handlebars. 

