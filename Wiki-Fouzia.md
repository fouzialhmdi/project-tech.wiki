

# Week 3
## Data API
### Proces
Deze week heb ik geprobeerd de API van Ivo op te halen, tot nu toe is dat nog niet gelukt. Ik heb online gezocht naar waar het aan zou kunnen liggen en ik heb de volgende dingen geprobeerd:
- Gecheckt of er een VPN aanstaat
- Gekeken of er iets geblokkeerd wordt in de firewall (niet zeker of ik dit juist heb gedaan, ik heb hem even kort uitgezet)
- Proberen te hotspotten
- Ik heb ook gekeken of ik de gegevens juist had ingevoerd, maar ook dat leek allemaal te kloppen.

Geen idee hoe ik dit kan verhelpen en wat ik in het vervolg anders kan doen. 

### Hulpvragen
- Waarom lukt het mij niet om de API van Ivo op te halen?

# Week 4 
## Aanmaken database en samenwerken in Github
### Proces
Deze heb ik mij verdiept in hoe ik zelf een database kan aanmaken in MongoDB. Ik heb nu vooral de focus gelegd op het begrijpen van MongoDB en wat het doet. Ik heb in het registratieformulier dat ik had gemaakt voor het eerst een gebruiker toegevoegd. Net heb ik bij mijn team aangegeven dat ik graag wat meer duidelijkheid zou willen in de taken omdat het mij nu niet duidelijk is wie wat doet en welke data wij nodig hebben. Als team gaan wij op vrijdag bespreken

### Feedbackvragen
- Hoe werkt het samenwerken in Github?

### Hulpvragen
- Als ik werk aan een feature, moet ik dan zelf de html (ejs) maken? zo ja, is dat dan voor tijdelijk gebruik
- Wat laat je zien als er geen data is?
- Hoe bepaal ik aan welke feature ik ga werken en waar kan ik het beste beginnen?

# Week 5
## Detailpagina gebruiker
### Proces
Ik vind het soms nog wel lastig om te bedenken waar ik moet beginnen en wat ik nodig heb om een detailpagina te maken voor gebruikers. Deze week heb ik gekeken naar hoe ik het profiel van een specifieke gebruiker kan ophalen. Dit is gelukt met de volgende code: 
![image](https://github.com/QuyNg13/project-tech-team-5/assets/112877092/0a22585f-7415-4a2e-8c0b-a0cc527a6e58)
![image](https://github.com/QuyNg13/project-tech-team-5/assets/112877092/f7659288-889b-4bc4-97e8-b59d3c900828)

Ik vraag mij af of het wel handig is om mij te richten op 1 gebruiker en hoe ik het beste verder kan werken. Wat heb ik nodig om iets moois neer te zetten? Voor mijn gevoel begrijp ik niet altijd even goed wat er nodig is. Of is het beter om het dynamisch te maken?

Is het goed om de gebruiker op te uit de database? of kan ik dat beter anders aanpakken? 

Het is gelukt om een specifieke gebruiker op te halen uit de database. 

### Hulpvragen
- Hoe zorg ik ervoor dat gebruikersprofielen dynamisch worden opgehaald?

### Feedbackvragen
- Wat willen we als team? Dat er een specifieke gebruiker wordt opgehaald of dat het dynamisch opgehaald wordt?

# Week 6
## Gebruiker toevoegen als vriend
### Proces
Deze week heb ik een route toegevoegd voor het toevoegen van een gebruiker als vriend en is het ook mogelijk een gebruiker op te halen met de ObjectId die is gekoppeld aan een gebruiker in MongoDB. 
![image](https://github.com/QuyNg13/project-tech-team-5/assets/112877092/6565fa30-c193-4d10-8c6d-803389fa732d)
![image](https://github.com/QuyNg13/project-tech-team-5/assets/112877092/fa61b487-cb3c-48e3-984a-b2227cbeaaa6)

Een andere taak waar ik mij op heb gefocust deze week is het toevoegen van een gebruiker als vriend. Wanneer een gebruiker klikt op de knop om een vriend toe te voegen, wordt de verzender meteen toegevoegd aan de friends-array van de ontvanger. Ik kreeg regelmatig terug dat er een fout was bij het versturen van het vriendverzoek. Bij zowel bij mijn team als de docenten gevraagd wat ik verkeerd doe en ik kwam erachter dat het te maken had met dat ik geen verzoek kan sturen zo lang er geen sessions aanwezig zijn. Nadat Quy dit had toegevoegd, lukte het om de ontvanger toe te voegen aan de vriendenlijst.
![image](https://github.com/QuyNg13/project-tech-team-5/assets/112877092/4478585d-fe04-49dc-a39c-762a3c9efd25)
![image](https://github.com/QuyNg13/project-tech-team-5/assets/112877092/f06f901e-6309-4ce3-9229-fb8c97a14f14)

### Hupvragen
- Hoe kan het dat ik steeds terugkrijg dat het versturen van een verzoek niet is gelukt?

### Feedbackvragen
- Ik ben met mijn probleem naar de docenten gegaan en met hun hulp ben ik erachter gekomen dat er geen sessions aanwezig zijn. 

# Week 7
## Toevoegen en ophalen van vriendschapsverzoeken
### Proces
Ik heb deze week gewerkt aan de lijst met de ontvangen vriendschapsverzoeken. Om de verzoeken op te halen moest ik eerste de ingelogde gebruiker ophalen en vervolgens de verzoeken die in friendRequest array staan in de database. In het begin lukte het niet om de verzoeken toe te voegen aan de database en daarom lukte het ook niet om de verzoeken vervolgens op te halen. Ik heb geprobeerd dit mongoose te doen, maar ik kwam er al snel achter dat ik dit lastig te begrijpen vond, vervolgens maakte ik een aparte collectie aan voor de vriendschapsverzoeken, maar uitzoeken hoe dit precies zou moeten zou mij misschien te veel tijd kosten. Ik heb aan mijn team uitgelegd waar ik tegen aanliep en Quy gaf mij toen de tip om een array aan te maken die gekoppeld is aan een gebruiker.
![image](https://github.com/QuyNg13/project-tech-team-5/assets/112877092/b144a9f2-3f0e-4c31-b06c-45480b89c528)
![image](https://github.com/QuyNg13/project-tech-team-5/assets/112877092/859a9e42-1b4e-430d-8dbe-208fd8688c46)

### Hulpvragen 
- Hoe voeg ik het verzoek toe aan een gebruiker in de database

# Week 8
## Vriendschapsverzoek accepteren
### Proces
De allerlaatste feature waar ik aan moest werken en ook meteen degene waar ik het meest tegenop keek was uitzoeken hoe ik een vriendschapsverzoek kan accepteren. Ik wilde dat wanneer er een verzoek wordt verstuurd naar de ontvanger, dat dit verzoek toegevoegd zou worden aan de friendRequests-array van de ontvanger. Wanneer dit verzoek geaccepteerd wordt, moet het verzoek verwijderd worden uit de friendRequests en vervolgens in de friends-array van beide gebruikers komen. Ik kreeg steeds Cannot Post '/accept-friend-request/:friendId' terug en ik vond het lastig terug te halen waar dit aan zou kunnen liggen. Danny heeft proberen uit te leggen welke stappen ik moet volgen en dit ook voor mij uitgeschetst. Helaas lukte het mij thuis steeds niet en gaf ik aan bij mijn team dat het niet lukt en dat ik het ga laten voor wat het is. Nadat ik er even afstand van had genomen heb ik er met een frisse blik naar kunnen kijken en is het eindelijk gelukt om het verzoek te accepteren.
![image](https://github.com/QuyNg13/project-tech-team-5/assets/112877092/aeaddd99-afbd-4a8f-a738-b5396e918dca)
![image](https://github.com/QuyNg13/project-tech-team-5/assets/112877092/69382999-75a4-48f4-9967-7b4a6bc38b57)

# Bronnen
* https://www.mongodb.com/docs/manual/reference/operator/update/push/
* https://www.mongodb.com/docs/manual/reference/method/db.collection.updateOne/
* https://www.mongodb.com/docs/manual/reference/method/db.collection.findOne/
* https://www.mongodb.com/docs/manual/reference/method/db.collection.findOneAndUpdate/
* https://www.mongodb.com/docs/manual/reference/operator/update/addToSet/
* https://expressjs.com/en/resources/middleware/session.html
* https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/splice
* https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object/toString
* https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/findIndex
* ChatGPT

