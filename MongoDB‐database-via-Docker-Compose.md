# Inleiding MongoDB

### Wat is MongoDB?

MongoDB is een bronbeschikbaar, platformonafhankelijk, documentgeoriënteerd databaseprogramma. MongoDB is geclassificeerd als een NoSQL-databaseproduct en maakt gebruik van JSON-achtige documenten met optionele schema's. MongoDB is ontwikkeld door MongoDB Inc. en de versies vallen onder de Server Side Public License.

### Wanneer en door wie is MongoDB uitgevonden?

MongoDB hun release was op 11 februari 2009 uitgevonden door Mongodb inc.

### We gaan met docker compose een mongoDB-database opzetten en beheren:
* Installeer docker en docker compose [druk hier als je het nog niet gedaan hebt ](https://github.com/ErenAlci/It-Landscape_opdract/wiki/Docker#hoe-installeer-je-docker-voor-windows)

### Maak een Docker Compose bestand: 
* Je moet een nieuwe directory aanmaken en er dan naar navigeren.
![Screenshot (263)](https://github.com/ErenAlci/It-Landscape_opdract/assets/145167083/ae849ad6-42b8-4f84-bc48-44ad8f05d2e0)

* Maak daarna een bestand in je directory die 'docker-compose.yml' noemt.
![Screenshot (264)](https://github.com/ErenAlci/It-Landscape_opdract/assets/145167083/fb4c4c10-d4a0-4339-853b-c00d2f664d70)

### Docker Compose configuartie:

Open je bestand die je 'docker-compose.yml' hebt genoemd en voeg deze code toe in het bestand: 

`version: '3.8'`
`services:`
  `mongo:`
    `image: mongo:latest`
    `container_name: mongodb`
    `ports:`
      
`"27017:27017"`
  `volumes:`
`mongo-data:/data/db`
`volumes:`
  `mongo-data:`

![Screenshot (265)](https://github.com/ErenAlci/It-Landscape_opdract/assets/145167083/59cfd984-c587-452c-9f10-25efd1a094cc)

****In onze configuartie zie je content , ik zal deze hieronder uitleggen:****

* > 'version' Toont welke versie van docker compose het is.

* > Onder services geef je de Mongodb-dienst aan.

* > Dan hebben we 'image: mongo:latest' dit geeft aan dat we de laatste mongodb docker-image aan het gebruiken zijn.

* > 'container-name' stelt de naam in van de container naar 'mongodb'

* > 'ports' geeft aan dat poort 21017 van de container word doorgegeven naar poort 27017 op de host.

* > 'volumes' definieert een named volume 'mongo-data' om gegevens op te slaan.

### Opstarten van de MongoDB container:

**Nu ga je naar de directory waar het bestand 'docker-compose.yml' is opgeslagen en voer je deze commando uit:**

`docker-compose up -d`
Dit gaat de MongoDb-container starten in de achtergrond.

![Screenshot (266)](https://github.com/ErenAlci/It-Landscape_opdract/assets/145167083/d80efaec-591c-47d6-8000-8f0c00605a4c)


**Controleer of je container draait via deze commando:**

`docker-compose ps`

![Screenshot (267)](https://github.com/ErenAlci/It-Landscape_opdract/assets/145167083/ee0358e0-5f46-42d1-a066-21c4c018d86f)

Dit toont dus een lijst met draaiende containers.

Verbinden met MongoDB:

Normaal zou je nu kunnen verbinden met je mongodb-database. Stel je MongoDb-client verbinding naar 'mongodb://localhost:21017'.

**Het beheren van je MongoDB container:**

Om de logs te zien:

`docker-compose logs -f`

![Screenshot (268)](https://github.com/ErenAlci/It-Landscape_opdract/assets/145167083/549768d2-f884-4c3f-a9bf-dfb2874d73cf)

**Om de container stop te zetten:**

`docker-compose down`


![Screenshot (269)](https://github.com/ErenAlci/It-Landscape_opdract/assets/145167083/749a01db-2037-49c2-a5ab-7c14b1ce2852)


Zo we hebben dus een MongoDB-database opgezet en beheerd via Docker Compose.

Dan hebben we de tool MongoDB Compass

We gaan op google zoeken naar [MongoDB compass ](https://www.mongodb.com/products/tools/compass)
![Screenshot (284)](https://github.com/ErenAlci/It-Landscape_opdract/assets/145167083/cd22dfde-5224-478a-8cdf-88ba281db570)

Nu ga je de app runnen en zie je normaal dit:
![Screenshot (277)](https://github.com/ErenAlci/It-Landscape_opdract/assets/145167083/3e28c687-adfb-41c0-a5bd-af4329065f3c)

Dan ga je een nieuwe connection aanmaken en stel je je  MongoDb-client verbinding naar 'mongodb://localhost:21017'zoals ik hierboven al had vermeld.
![Screenshot (278)](https://github.com/ErenAlci/It-Landscape_opdract/assets/145167083/15954937-b58a-4052-9c18-e8f2684f9076)

Zo hebben we dus alles gezien zoals het moet en hoe je een tool kunt gebruiken om je database te kunnen beheren.


![1_doAg1_fMQKWFoub-6gwUiQ](https://github.com/ErenAlci/It-Landscape_opdract/assets/145167083/87db146c-ab2e-431d-8471-fd574c4142e5)
