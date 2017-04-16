### Arkitekturellt signifikanta krav
- [Krav ID: 1 - Inloggning.](https://github.com/1DV611/effect-reklambyra/wiki/Kravspecifikation#inloggning)  
- [Krav ID: 8 - Rapport.](https://github.com/1DV611/effect-reklambyra/wiki/Kravspecifikation#rapport)  

Dessa kraven valdes eftersom det är grunden på applikationen och tillsammans går dem igenom alla delar av arkitekturen/strukturen. Inloggningen börjar på klienten där användaruppgifter fylls i som sedan går vidare till authentiseringsservern.   
Rapporten börjar också på klienten, sen tar servern ut datan från de sociala mediernas API som sparas i databasen och skickas till klienten för att visa användaren i en rapport.

### Övergripande struktur (baserat på den tekniska dokumentationen)

![Struktur bild](http://i.imgur.com/RACCGJl.png)  

...