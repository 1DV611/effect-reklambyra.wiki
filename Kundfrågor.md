# Första Kundmötet

Lars:

* Vad har dom för miljö annars?
* Andra webappar som är clientfacing?
* Design / stilmall?
* Corp branding?
* Behövs datan delas in i perioder?
* Hur låter det med att varje kund aktiverar varje social medie kanal enskilt?
* Behöver varje PDF ha enskilts företags logo/färgtema?
* Kommer appen ligga på egen domän eller ska den integreras i deras site eller dylikt?
* Kan ni skicka oss mer PDF exempel så vi kan se hur data/diagram typer ev varierar?
* Hur känslig är kundens data?
* Kod kommentarer på SV / EN?
* Ska alla stats sammanställas eller för varje enskild kund?
* Kan vi få en statistik / data dump? I.e. statistik från varje sociala kanal och ert sammanställningsark.
 
Tobias:

* Hur vill ni att sammanfattningstexten ska vara utformad?
* Vilka diagram ska ingå?
* Projektnamn? Projekt Effekt?
* Kodkommentarer på svenska/engelska?
 
Peter:

* Vad tror de om möjligheterna att hämta historisk data från API:erna (så vi kan slippa lagra)?
* Finns det något "Minimum browser requirement"?
* Har ni några önskemål om testverktyg, eller hur testing ska ske?


# Andra Mötet 19/4

Lars:

* Vad ska vara annorlunda från existerande plattformar? I o m att det finns massa liknande tjänster, varför inte använda en av dessa? 

Tobias:

* Hur vill kunden att presentationen av rapportsidan ska se ut? 
HTML-rapporter eller länkar till PDF:er?

# Nästa Möte

- Ska Instagram vara med? Finns som exempel login men inte i kravspec.
- För Instagram vad är kravet? Likes? Isf hur? Kan hämta ut senaste media och få totala likes, isf måste vi jämföra mot tidigare sparad data. Endast likes för media uppladdat aktuell månad? 

- Moz API ger inte tillgång till data om keywords? 
https://moz.com/community/q/keywords-api
- hur tar ni fram det manuellt idag och kan vi göra ett bra interface för er att spara in den datan med istället?
https://moz.com/help/guides/moz-api/mozscape/api-reference/top-pages
- Finns inte med i deras API spec.

- Vi behöver ett adWords manager konto / API tokens. (separat auth / api flow).

- https://developers.facebook.com/docs/graph-api/reference/page/
- Vad för typ av likes? För en page? har en kund flera pages? Isf sammanfatta?
- fan_count / engagement? 
- vi behöver ett Facebook konto som har Pages

- Vi behöver ett LinkedIn konto
- Ska Pinterest vara med? Det är med i en av rapporterna men inte i listan av sidorna vi fick.

- Twitter, followers för ett konto? Flera?