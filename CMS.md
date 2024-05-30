**# Inleiding CMS**

Een Content Management Systeem (CMS) is een softwaretoepassing of set van gerelateerde programma's die worden gebruikt om digitale content te creëren en te beheren. CMS's zijn ontworpen om gebruikers in staat te stellen gemakkelijk webpagina's, blogs, nieuwsartikelen en andere vormen van content te maken en te bewerken zonder dat ze uitgebreide technische kennis nodig hebben. Hier is een overzicht van de belangrijkste aspecten van een CMS:

Basisfunctionaliteiten van een CMS
Contentcreatie en -bewerking

WYSIWYG-editors: Gebruikers kunnen content maken en bewerken met een "What You See Is What You Get"-editor, die het mogelijk maakt om tekst, afbeeldingen, video's en andere media-inhoud te bewerken zoals ze op de uiteindelijke webpagina zullen verschijnen.
Sjablonen en thema's: CMS's bieden vaak kant-en-klare sjablonen en thema's die de lay-out en het ontwerp van de website bepalen.
Contentorganisatie

Categorisatie en tagging: Content kan worden georganiseerd in categorieën en voorzien van tags om de vindbaarheid en het beheer te vergemakkelijken.
Versiebeheer: Hiermee kunnen gebruikers verschillende versies van een document opslaan, bekijken en terugzetten.
Publicatie en distributie

Publicatieschema's: Gebruikers kunnen instellen wanneer content wordt gepubliceerd en voor hoe lang het zichtbaar blijft.
SEO-tools: CMS's bevatten vaak hulpmiddelen om de zoekmachineoptimalisatie te verbeteren, zoals meta-tags, beschrijvingen en trefwoorden.
Gebruikersbeheer en rechten

Toegangscontrole: Verschillende gebruikers kunnen verschillende niveaus van toegang en rechten hebben, zoals beheerders, redacteuren en auteurs.
Gebruikersrollen en -permissies: Bepaal wie wat kan doen binnen het CMS, waardoor een georganiseerde en veilige workflow wordt gewaarborgd.
Populaire CMS-platformen
WordPress: Verreweg het meest populaire CMS ter wereld, bekend om zijn gebruiksvriendelijkheid en enorme bibliotheek van plugins en thema's.
Joomla!: Een krachtig CMS dat bekend staat om zijn flexibiliteit en uitgebreide mogelijkheden voor gebruikersbeheer.
Drupal: Vooral gebruikt voor complexe en uitgebreide websites, met sterke mogelijkheden voor maatwerk en uitbreiding.
Shopify: Gespecialiseerd in e-commerce, biedt een volledige oplossing voor het opzetten en beheren van online winkels.
Magento: Een ander populair e-commerce CMS, vooral geschikt voor grotere bedrijven met complexe productcatalogi.
Voordelen van een CMS
Gebruiksgemak: Gebruikers hoeven geen experts te zijn in webontwikkeling om content te creëren en te beheren.
Snelheid: Versnelt het proces van contentcreatie en -publicatie aanzienlijk.
Flexibiliteit en schaalbaarheid: CMS's kunnen worden uitgebreid en aangepast naarmate de behoeften van de website veranderen.
Samenwerking: Meerdere gebruikers kunnen tegelijkertijd werken aan verschillende onderdelen van de website.
Nadelen van een CMS
Beveiligingsrisico's: Omdat CMS's populair zijn, kunnen ze een doelwit zijn voor hackers. Regelmatige updates en goede beveiligingspraktijken zijn essentieel.
Beperkingen in maatwerk: Hoewel CMS's veel flexibiliteit bieden, kunnen zeer specifieke maatwerkbehoeften soms moeilijk te implementeren zijn.
Prestatieproblemen: Bij het toevoegen van te veel plugins of het gebruik van complexe thema's kan de prestaties van de website beïnvloed worden.
Een CMS speelt een cruciale rol in het moderne webbeheer, waardoor organisaties van elke grootte efficiënt hun digitale aanwezigheid kunnen beheren en uitbreiden.

# Hoe Werkt CMS? 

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
