Het opzetten van een MongoDB-database via Docker Compose is vrij eenvoudig en kan in een paar stappen worden gedaan. Hier is een voorbeeld van hoe je dit kunt doen:

Installeer Docker en Docker Compose: Zorg ervoor dat Docker en Docker Compose zijn geïnstalleerd op je systeem.

Maak een directory voor je project: Maak een nieuwe directory aan voor je project en navigeer naar deze directory.

**mkdir my-mongo-project**
**cd my-mongo-project**
Maak een docker-compose.yml bestand: Maak een nieuw bestand genaamd docker-compose.yml in deze directory en open het in je favoriete teksteditor.

Voeg de MongoDB-service toe aan docker-compose.yml:

version: '3.8'

services:
  mongo:
    image: mongo:latest
    container_name: my_mongo
    ports:
      - "27017:27017"
    volumes:
      - mongo-data:/data/db

volumes:
  mongo-data:
In deze configuratie:

version specificeert de versie van Docker Compose.
services definieert de services die je wilt draaien. Hier voegen we de mongo service toe.
image specificeert de Docker-image die moet worden gebruikt. In dit geval gebruiken we de laatste versie van de MongoDB-image.
container_name geeft de naam van de container aan.
ports maakt de MongoDB-poort 27017 toegankelijk vanaf de host.
volumes zorgt ervoor dat de MongoDB-gegevens worden opgeslagen op een Docker Volume zodat ze persistent zijn.
**Start Docker Compose: Om de MongoDB-container te starten, gebruik je het volgende commando in de directory waar je docker-compose.yml is opgeslagen:**

**docker-compose up -d**
De -d optie zorgt ervoor dat de containers op de achtergrond worden gestart (detached mode).

**Verifieer of de MongoDB-container draait: Je kunt controleren of de MongoDB-container draait met het volgende commando:**

**docker ps**

Je zou een container moeten zien die draait met de naam my_mongo.

Verbind met MongoDB: Je kunt nu verbinding maken met je MongoDB-database via een MongoDB-client zoals mongosh, MongoDB Compass, of een applicatie die MongoDB ondersteunt. Gebruik localhost en poort 27017 als de host en poort.

Bijvoorbeeld met mongosh:


mongosh mongodb://localhost:27017
Dat is alles! Je hebt nu een MongoDB-database draaien via Docker Compose.