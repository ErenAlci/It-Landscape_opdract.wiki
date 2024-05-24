Inleiding tot jouw gekozen CMS
Gekozen CMS: WordPress
Waarom WordPress?
WordPress is een van de meest populaire content management systemen (CMS) ter wereld. Het is gekozen vanwege zijn gebruiksvriendelijkheid, uitgebreide documentatie, grote gemeenschap en flexibiliteit. Bovendien is WordPress open-source en biedt het veel plugins en thema's die de functionaliteit en het uiterlijk van een website eenvoudig kunnen uitbreiden en aanpassen.

Belangrijkste concepten van WordPress:

Editors: WordPress biedt twee editors: de klassieke editor en de Gutenberg-editor. De Gutenberg-editor, ook wel bekend als de blokeditor, stelt gebruikers in staat om content te maken en te bewerken met behulp van een visuele interface en blokken.

Achterliggende programmeertaal: WordPress is voornamelijk geschreven in PHP en gebruikt MySQL voor de databasebeheer. Het ondersteunt ook HTML, CSS en JavaScript.

Populaire websites die WordPress gebruiken: Enkele bekende websites die WordPress gebruiken zijn The Walt Disney Company, The New Yorker, en Sony Music.

Opstart-instructies
WordPress opstarten via Docker
Hieronder volgen de stapsgewijze instructies om WordPress op te starten via Docker:

Installeer Docker:
Zorg ervoor dat Docker op je systeem is geïnstalleerd. Download en installeer Docker van de officiële Docker-website.

Maak een Docker-compose bestand aan:
Maak een nieuw bestand genaamd docker-compose.yml aan in je projectdirectory met de volgende inhoud:


version: '3.1'

services:
  wordpress:
    image: wordpress
    restart: always
    ports:
      - 8080:80
    environment:
      WORDPRESS_DB_HOST: db
      WORDPRESS_DB_USER: euser
      WORDPRESS_DB_PASSWORD: pass
      WORDPRESS_DB_NAME: dbname

  db:
    image: mysql:5.7
    restart: always
    environment:
      MYSQL_DATABASE: db
      MYSQL_USER: user
      MYSQL_PASSWORD: pass
      MYSQL_RANDOM_ROOT_PASSWORD: '1'
Start de Docker containers:
Voer het volgende commando uit in je projectdirectory om de containers op te starten:

docker-compose up -d
Toegang tot WordPress:
Open je webbrowser en ga naar http://localhost:8080. Volg de instructies op het scherm om de installatie van WordPress te voltooien.

Hulpbronnen voor problemen

Als je problemen ondervindt tijdens het opstarten van WordPress met Docker, kun je de volgende bronnen raadplegen:

Officiële WordPress Documentatie
Docker Documentation
[Stack Overflow](https://stackoverflow.com/)
WordPress Forums
Stappen voor het maken van de cv pagina
Installeer een thema:
Log in op je WordPress-dashboard, ga naar 'Weergave' -> 'Thema's' en selecteer een thema naar keuze. Voor dit voorbeeld gebruiken we het thema 'Astra'.

Installeer een CV-plugin:
Ga naar 'Plugins' -> 'Nieuwe plugin' en zoek naar 'Resume Builder'. Installeer en activeer de plugin.

Maak een nieuwe pagina aan:
Ga naar 'Pagina's' -> 'Nieuwe pagina' en geef de pagina een naam, bijvoorbeeld 'Mijn CV'.

Voeg CV-informatie toe:
Gebruik de 'Resume Builder' plugin om secties zoals werkervaring, opleiding, vaardigheden, etc. toe te voegen.

Publiceer de pagina:
Klik op de 'Publiceren' knop om je cv pagina live te zetten.

Screenshots
Thema installeren: 



Plugin installeren:



Nieuwe pagina aanmaken:

CV informatie toevoegen:

Eindresultaat:

Formattering
Codeblokken: Gebruik de `code` tags voor inline code en triple backticks (```) voor blokken code zoals hierboven getoond.
Lijsten: Gebruik `-` of `*` voor ongeordende lijsten en nummers voor geordende lijsten.
Links: Gebruik `[link tekst](https://chatgpt.com/c/URL)` om links toe te voegen.
Screenshots: Voeg screenshots toe door de juiste afbeeldingstags en paden te gebruiken, zoals `
`.