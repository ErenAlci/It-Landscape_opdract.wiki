Stappenplan voor het opzetten van WordPress met Docker
1. Vereisten
Zorg ervoor dat je Docker geïnstalleerd hebt op je machine. Je kunt Docker downloaden en installeren vanaf de officiële website.

2. Creëer een Docker Compose bestand
Maak een nieuwe map aan voor je project, bijvoorbeeld wordpress-docker, en maak hierin een bestand genaamd docker-compose.yml. Plaats de volgende inhoud in dit bestand:

version: '3.1'

services:

  wordpress:
    image: wordpress:latest
    restart: always
    ports:
      - 8080:80
    environment:
      WORDPRESS_DB_HOST: db
      WORDPRESS_DB_USER: exampleuser
      WORDPRESS_DB_PASSWORD: examplepass
      WORDPRESS_DB_NAME: exampledb
    volumes:
      - wordpress_data:/var/www/html

  db:
    image: mysql:5.7
    restart: always
    environment:
      MYSQL_DATABASE: exampledb
      MYSQL_USER: exampleuser
      MYSQL_PASSWORD: examplepass
      MYSQL_ROOT_PASSWORD: somerootpassword
    volumes:
      - db_data:/var/lib/mysql

volumes:
  wordpress_data:
  db_data:
3. Start Docker containers
Navigeer in je terminal naar de map waar je docker-compose.yml hebt opgeslagen en voer het volgende commando uit om de containers te starten:

sh
Copy code
docker-compose up -d
Dit commando downloadt de benodigde Docker images en start de containers voor WordPress en MySQL. De -d vlag zorgt ervoor dat de containers op de achtergrond draaien.

4. Installeer WordPress
Open je webbrowser en ga naar http://localhost:8080. Je ziet nu het installatieproces van WordPress. Volg de stappen om WordPress te installeren:
![Screenshot (224)](https://github.com/ErenAlci/It-Landscape_opdract/assets/145167083/629b2d0f-55f6-4f9d-b596-a2f6616e0395)


Selecteer je taal en klik op "Doorgaan".
Vul de database details in zoals aangegeven in je docker-compose.yml bestand:
Database Name: exampledb
Username: exampleuser
Password: examplepass
Database Host: db
Table Prefix: wp_
Klik op "Submit" en daarna op "Run the installation".
Vul de vereiste informatie in voor je website zoals de sitetitel, gebruikersnaam, wachtwoord en e-mailadres en klik op "Install WordPress".
![Screenshot (223)](https://github.com/ErenAlci/It-Landscape_opdract/assets/145167083/f04a5ef7-0415-4176-9be8-00911c54fc35)
 

5. Maak een pagina over jezelf
Log in op je WordPress-dashboard (te bereiken via http://localhost:8080/wp-admin met de door jou aangemaakte gebruikersnaam en wachtwoord). Volg deze stappen om een pagina te maken:

Ga naar Pages > Add New.
Geef de pagina een titel zoals "Over Mij" of "Mijn CV".
Voeg inhoud toe over jezelf, zoals je naam, achtergrond, vaardigheden, werkervaring en opleiding.
Klik op "Publish" om de pagina live te zetten.
6. Documenteer je stappen op GitHub Wiki
Maak een repository aan op GitHub als je die nog niet hebt. Voeg een Wiki toe aan je repository en documenteer alle stappen die je hebt genomen. Je kunt Markdown gebruiken om de tekst op te maken. Een voorbeeldstructuur kan zijn:

Introductie
Korte beschrijving van het project en het doel.
Vereisten
Softwarevereisten zoals Docker.
Stappenplan
Gedetailleerde stappen om de containers op te zetten en WordPress te installeren.
Resultaat
Beschrijving van het eindresultaat en eventuele screenshots van de WordPress-pagina.
Voorbeeld van een Markdown documentatie
markdown
WordPress met Docker

Introductie:
In dit project zet ik een WordPress-website op met behulp van Docker. Deze website fungeert als een online versie van mijn cv.

Vereisten:
- Docker

 Stappenplan:

### 1. Docker Compose bestand
Creëer een bestand `docker-compose.yml` met de volgende inhoud:

2. Start Docker containers
Navigeer naar de map met je docker-compose.yml bestand en voer het volgende commando uit:



docker-compose up -d
3. Installeer WordPress
Open je webbrowser en ga naar http://localhost:8080 en volg de installatie-instructies.

4. Maak een pagina over jezelf
Log in op je WordPress-dashboard en maak een nieuwe pagina aan met informatie over jezelf.

Resultaat
Hieronder zie je een screenshot van de gemaakte pagina:
![Screenshot (222)](https://github.com/ErenAlci/It-Landscape_opdract/assets/145167083/af0b0d32-658c-491b-8463-4c9139591ae1)
