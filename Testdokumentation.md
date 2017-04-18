Intressenter är administratörer och kunder, och de betecknas som användare.

Vi kommer försöka automatisera testningen så mycket som möjligt. Den kommer sedan användas för att vi ska försäkra oss om att vi inte introducerar regression bugs och öka tryggheten vid refactorering samt ligga till underlag för att rätt produkt levereras till kund.

Av de krav som handlar om kontohantering kommer de bli svåra att testa eftersom vi använder en extern tjänst för det. Vi har en end-to-end testlösning som tillåter det men det är ingen hög prioritet eftersom testen då handlar mer om att testa en extern tjänst än vår applikation.

Huvuddelarna som användarna är intresserade av är att man kan logga in och att man han hantera rapporter. Dessa kommer testas med end-to-end-lösningen (utifrån webbläsaren som för övrigt kan köras headless m.h.a Xvfb). Relevanta testfall är:

| ID | [Krav-ID](https://github.com/1DV611/effect-reklambyra/wiki/Kravspecifikation#funktionsspecifikation) | Beskrivning |
| - | - | - |
| 1 | 1 | Administratör kan logga in |
| 2 | 1 | Administratör kan ej logga in med fel inloggningsuppgifter
| 3 | 1 | Redirect till /login när ej inloggad försöker komma åt url för inloggade
| 4 | 1 | Endast /login är tillgängligt för ej inloggade

* Administratör kan skapa rapport
* Administratör kan förhandsgranska rapport
* Förhandsgranska rapport
* Ta bort rapport
* Se rapporthistorik
* Hämta rapport

Kravspecifikationen ligger som direkt grund för vad som skall mynna ut i testscenarier. De specifika test scenarioerna kommer finnas som källkod i test-mappen.

Om tid finnes så vore det också bra att testa dataflödet mellan de olika delarna nämnda i den tekniska dokumentationen. Viktigt är dock att samtliga delar kollas manuellt, både av systemets utvecklare och dess framtida administratörer, när vi närmar oss Transition-fasen (om inte tidigare).

Testrapporter läggs upp löpande på https://github.com/1DV611/effect-reklambyra/wiki/Testrapporter.