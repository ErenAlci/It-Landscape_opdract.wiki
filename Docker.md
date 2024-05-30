Een introductie tot Docker
Docker heeft de spelregels veranderd als het gaat om het ontwikkelen en draaien van software. Het biedt een gestroomlijnde manier om applicaties te verpakken met al hun spullen in containers, waardoor ze overal consistent kunnen draaien.

Wat is Docker en waarom gebruiken we het?
Docker is als een magische doos waarin je alles wat je nodig hebt voor je app kunt stoppen: van code tot instellingen en bibliotheken. Het maakt het eenvoudiger om apps te bouwen, te delen en te draaien, omdat alles netjes verpakt is in containers. Dit betekent minder gedoe en meer consistente prestaties, ongeacht waar je het uitvoert.

Belangrijkste ideeën van Docker
Containers
Containers zijn als kleine virtuele machines die geïsoleerd draaien op je systeem. Ze hebben hun eigen ruimte om te werken, maar delen nog steeds de basis van het systeem met andere containers.

Images
Een image is als een sjabloon voor een container. Het bevat alles wat nodig is om je app te laten draaien, van de code tot de instellingen.

Dockerfile
Een Dockerfile is als een recept voor het maken van een image. Hierin staan de stappen die Docker moet volgen om een ​​image te bouwen.

Docker Hub
Docker Hub is een verzamelplaats voor Docker-images. Je kunt hier publieke images vinden en delen met de gemeenschap.

Installatie-instructies
Windows
Ga naar de Docker-website en download Docker Desktop voor Windows.
Volg de instructies op het scherm om het te installeren.
Start Docker Desktop nadat de installatie is voltooid.
macOS
Download Docker Desktop voor Mac van de Docker-website.
Open het .dmg-bestand en sleep Docker naar je toepassingenmap.
Start Docker Desktop vanuit de toepassingenmap.
Linux
Gebruik de pakketbeheerder van je distributie om Docker te installeren.
Start Docker met sudo systemctl start docker.
Hulpbronnen
Docker-documentatie: https://docs.docker.com/
Docker-forums: https://forums.docker.com/
Stack Overflow: https://stackoverflow.com/questions/tagged/docker
Basiscommando's
**docker run**

Gebruik dit om een container te maken en uit te voeren op basis van een image. Bijvoorbeeld:


* **docker run <image_naam>**
* **docker build**


Gebruik dit om een Docker-image te bouwen vanuit een Dockerfile. Bijvoorbeeld:



**docker build -t <image_naam> <pad_naar_Dockerfile>**
**docker ps**

Toont de actieve containers op het systeem. Bijvoorbeeld:

**docker ps**
**docker images**

Geeft een lijst van geïnstalleerde Docker-images weer. Bijvoorbeeld:

**docker images**

Deze commando's hebben verschillende opties om te verkennen. Je kunt meer ontdekken via de officiële documentatie of door --help toe te voegen aan de commando's.

Wat is een Dockerfile?

Een Dockerfile is een tekstbestand dat een reeks instructies bevat voor Docker om een Docker-image te bouwen. Deze instructies specificeren welke basisimage gebruikt moet worden, welke bestanden gekopieerd moeten worden, welke commando's uitgevoerd moeten worden, en meer. Een Dockerfile maakt het mogelijk om een omgeving te definiëren die consistent en reproduceerbaar is, waardoor de applicatie hetzelfde werkt ongeacht waar het wordt uitgevoerd.

Hoe wordt een Dockerfile gebruikt?

Een Dockerfile wordt gebruikt om een Docker-image te bouwen door het commando docker build uit te voeren. Dit commando leest de instructies in de Dockerfile en voert ze in volgorde uit om een image te maken. Deze image kan vervolgens gebruikt worden om containers te starten met het docker run commando.

Voorbeeld Dockerfile: Eenvoudige Webserver
Hier is een voorbeeld van een eenvoudige Dockerfile die een webserver opzet met behulp van Nginx:

Stap 1: Dockerfile maken
Maak een nieuw bestand genaamd Dockerfile en voeg de volgende inhoud toe:

Gebruik een Nginx-basisimage

FROM nginx:alpine

Kopieer de inhoud van de huidige directory naar de directory waar Nginx zijn bestanden serveert
COPY . /usr/share/nginx/html

Stel de standaard poort in waar Nginx naar luister
EXPOSE 80

Start Nginx wanneer de container wordt gestart
CMD ["nginx", "-g", "daemon off;"]

Stap 2: Projectstructuur
Zorg ervoor dat je een directory hebt met een Dockerfile en een index.html bestand. Bijvoorbeeld:


project-directory/
│
├── Dockerfile
└── index.html
In de index.html kun je een HTML-pagina plaatsen:

<!DOCTYPE html>
<html>
<head>
    <title>Hello, Docker!</title>
</head>
<body>
      h1 Hello, Docker! h1 (verandert naar titel grootte als ik de h1 met <> schrijf)
    <p>This is a simple web server running in a Docker container.</p>
</body>
</html>

Stap 3: Docker-image bouwen
Navigeer naar de directory waar de Dockerfile zich bevindt en voer het volgende commando uit om de Docker-image te bouwen:


**docker build -t my-nginx-image .**

Dit commando bouwt een Docker-image genaamd my-nginx-image op basis van de instructies in de Dockerfile.

Stap 4: Docker-container starten
Start een container op basis van de nieuwe image:


docker run -d -p 8080:80 my-nginx-image
Dit commando start een container in gedetacheerde modus (-d) en bindt poort 8080 van de host naar poort 80 van de container (-p 8080:80). Je kunt nu je webserver bezoeken door naar http://localhost:8080 te gaan in je webbrowser.

Wat is Docker Compose?
Docker Compose is een hulpmiddel waarmee je meerdere Docker-containers kunt definiëren en beheren die samen een applicatie vormen. Met een enkel docker-compose.yml bestand kun je alle services die je applicatie nodig heeft configureren, zoals databases, webservers, en backend-services, en deze allemaal samen starten en beheren met simpele commando's.

Hoe wordt Docker Compose gebruikt?
Docker Compose gebruikt een YAML-bestand (docker-compose.yml) om de configuratie van de applicatie vast te leggen. In dit bestand definieer je de services, netwerken en volumes die je applicatie nodig heeft. Vervolgens gebruik je de docker-compose commando's om deze configuratie te beheren, bijvoorbeeld docker-compose up om de services te starten en docker-compose down om ze te stoppen.

Voorbeeld: Eenvoudig docker-compose.yml Bestand
Hier is een voorbeeld van een docker-compose.yml bestand dat een eenvoudige omgeving opzet met een webserver (Nginx) en een database (MySQL).

Stap 1: docker-compose.yml maken
Maak een nieuw bestand genaamd docker-compose.yml en voeg de volgende inhoud toe:


version: '3.8'

services:
  web:
    image: nginx:alpine
    ports:
      - "8080:80"
    volumes:
      - ./html:/usr/share/nginx/html
    depends_on:
      - db

  db:
    image: mysql:5.7
    environment:
      MYSQL_ROOT_PASSWORD: example
      MYSQL_DATABASE: exampledb
      MYSQL_USER: exampleuser
      MYSQL_PASSWORD: examplepass
    volumes:
      - db-data:/var/lib/mysql

volumes:
  db-data:
Uitleg van de docker-compose.yml
version: '3.8': Dit geeft de versie van het Docker Compose formaat aan.

services: Hier definieer je de verschillende services die je applicatie nodig heeft.

web: De webservice gebruikt de Nginx-alpine image.

ports: Map poort 8080 op de host naar poort 80 in de container.
volumes: Mount de lokale html directory naar de Nginx webroot.
depends_on: Zorgt ervoor dat de db service gestart wordt voordat de web service.
db: De databaseservice gebruikt de MySQL 5.7 image.

environment: Stel de omgeving variabelen in voor de MySQL container om de root password, database, gebruiker, en wachtwoord te configureren.
volumes: Gebruik een named volume db-data om de database gegevens op te slaan.
volumes: Hier definieer je de named volumes die persistentie bieden voor de services.

Stap 2: Projectstructuur
Zorg ervoor dat je een directory hebt met de volgende structuur:

project-directory/
│
├── docker-compose.yml
└── html/
    └── index.html
Plaats een index.html in de html directory:

<!DOCTYPE html>
<html>
<head>
    <title>Hello, Docker Compose!</title>
</head>
<body>
    h1 Hello, Docker Compose! h1 (hier ook word het heel groot dus schrijf ik het zonder <>)
    <p>This is a simple web server running with a MySQL database in Docker containers.</p>
</body>
</html>

Stap 3: Services starten
Navigeer naar de directory waar het docker-compose.yml bestand zich bevindt en voer het volgende commando uit om de services te starten:


docker-compose up
Dit commando start alle gedefinieerde services en toont de log-output in je terminal. Je kunt de services in de achtergrond draaien met -d:


docker-compose up -d
Stap 4: Services stoppen
Om de services te stoppen en de containers te verwijderen, gebruik je:


docker-compose down

***
