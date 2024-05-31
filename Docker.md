Inleiding
Wat is Docker?
Containerisatie Platform: Docker is een open-source platform dat is ontworpen om applicaties te ontwikkelen, uit te leveren en uit te voeren in containers. Containers zijn lichtgewicht, draagbare en zelfvoorzienende eenheden die software bevatten.
Isolatie: Containers zorgen ervoor dat applicaties en hun afhankelijkheden geïsoleerd draaien van het systeem waarop ze worden uitgevoerd, waardoor consistentie wordt gegarandeerd in verschillende ontwikkel- en productiesystemen.
Efficiëntie: Docker maakt gebruik van containertechnologie om efficiënter gebruik te maken van systeembronnen in vergelijking met traditionele virtual machines, waardoor het ideaal is voor schaalbare applicaties.
Door wie?
Solomon Hykes: Docker werd in 2013 geïntroduceerd door Solomon Hykes, die het samen met zijn team bij dotCloud ontwikkelde.
DotCloud: Het bedrijf achter Docker, dotCloud, veranderde later zijn naam naar Docker Inc. om zich volledig te richten op de ontwikkeling en promotie van Docker.
Open-source Community: Naast de initiële oprichters, heeft de open-source gemeenschap een grote rol gespeeld in de ontwikkeling en verbetering van Docker.
Waarom?
DevOps Optimalisatie: Docker werd ontwikkeld om de samenwerking tussen ontwikkelings- en operationele teams te verbeteren door consistente ontwikkel- en productieomgevingen te bieden.
Schaalbaarheid: Het helpt bedrijven om applicaties schaalbaarder te maken door eenvoudig meerdere containers te draaien op verschillende machines.
Efficiënte Resource Gebruik: Docker containers delen de host OS kernel, wat resulteert in snellere opstarttijden en minder resource verbruik in vergelijking met traditionele VM's.
Wat willen ze ermee bereiken?
Efficiëntie in Software Ontwikkeling: De belangrijkste doelstelling is om het proces van software ontwikkeling, uitrol en uitvoering te stroomlijnen.
Portabiliteit: Applicaties kunnen zonder wijzigingen worden uitgevoerd in verschillende omgevingen, van de ontwikkelaar’s laptop tot grote cloud omgevingen.
Consistentie: Het elimineren van de “werkt op mijn machine” probleem door ervoor te zorgen dat alle omgevingen dezelfde configuratie en afhankelijkheden hebben.
Installatie
Van Docker zelf
Officiële Documentatie: De installatiegidsen voor verschillende besturingssystemen zijn beschikbaar op de officiële Docker website.
Pakketbeheer: Docker kan worden geïnstalleerd via de officiële pakketbeheerder van het betreffende OS, zoals apt voor Ubuntu, yum voor CentOS, of direct via Docker Desktop voor Windows en macOS.
Script-gebaseerde Installatie: Voor Linux is er een eenvoudig script beschikbaar dat Docker automatisch installeert met één enkele command.
Handleiding van de installatie van Docker
Voorbereiding: Update het pakketbeheer en installeer noodzakelijke afhankelijkheden.
sh
Copy code
sudo apt-get update
sudo apt-get install apt-transport-https ca-certificates curl gnupg lsb-release
Docker Repository Toevoegen: Voeg de officiële Docker repository toe.
sh
Copy code
curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo gpg --dearmor -o /usr/share/keyrings/docker-archive-keyring.gpg
echo "deb [arch=amd64 signed-by=/usr/share/keyrings/docker-archive-keyring.gpg] https://download.docker.com/linux/ubuntu $(lsb_release -cs) stable" | sudo tee /etc/apt/sources.list.d/docker.list > /dev/null
Docker Installeren: Installeer Docker Engine.
sh
Copy code
sudo apt-get update
sudo apt-get install docker-ce docker-ce-cli containerd.io
Basiscommando's
Essentiële commando's met uitleg
docker run: Start een nieuwe container.

sh
Copy code
docker run -d -p 80:80 nginx
Dit commando start een Nginx container in detached mode (-d) en bindt poort 80 van de host naar poort 80 van de container.

docker ps: Lijst de actieve containers.

sh
Copy code
docker ps
Geeft een lijst van draaiende containers, inclusief details zoals container ID, image, status, en geporteerde poorten.

docker stop: Stop een draaiende container.

sh
Copy code
docker stop <container_id>
Stopt de container met het opgegeven ID.

Hoe ze zijn opgebouwd
Command Syntax: De meeste Docker commando's beginnen met docker gevolgd door een subcommando (zoals run, ps, stop) en de benodigde opties en argumenten.
Opties en Flags: Elk subcommando kan verschillende opties en flags hebben, zoals -d voor detached mode, -p voor poortbinding, etc.
Argumenten: Vaak worden images of container ID’s als argumenten doorgegeven aan commando’s om specifieke acties uit te voeren.
Voorbeelden
docker run:

sh
Copy code
docker run -it ubuntu bash
Start een interactieve terminal (-it) binnen een Ubuntu container en opent een bash shell.

docker logs:

sh
Copy code
docker logs <container_id>
Bekijk de logs van een specifieke container.

docker rm:

sh
Copy code
docker rm <container_id>
Verwijdert een gestopte container.

Dockerfile
Wat het is
Definitiebestand: Een Dockerfile is een tekstbestand met instructies om een Docker image te bouwen.
Layered Build: Elke instructie in een Dockerfile vertegenwoordigt een laag in de uiteindelijke Docker image.
Reproduceerbaarheid: Zorgt voor een consistente build omgeving, waardoor dezelfde image altijd opnieuw kan worden gebouwd.
Voorbeeld die uitlegt wat de stappen zijn
Dockerfile
Copy code
# Gebruik de officiële Ubuntu image als basis
FROM ubuntu:20.04

# Stel de maintainer informatie in
LABEL maintainer="jouwnaam@example.com"

# Update het pakketbeheer en installeer nginx
RUN apt-get update && apt-get install -y nginx

# Kopieer de inhoud van de lokale directory naar de container
COPY . /var/www/html

# Stel de standaard werkdirectory in
WORKDIR /var/www/html

# Exposeer poort 80
EXPOSE 80

# Start nginx wanneer de container start
CMD ["nginx", "-g", "daemon off;"]
FROM: Specificeert de basisimage.
LABEL: Voeg metadata toe.
RUN: Voert commando’s uit in de container tijdens de build.
COPY: Kopieert bestanden van de host naar de container.
WORKDIR: Stelt de werkdirectory in.
EXPOSE: Geeft aan welke poort de container beluistert.
CMD: Definieert het standaard commando dat wordt uitgevoerd bij container start.
Docker Compose
Wat het is
Multi-Container Orchestratie Tool: Docker Compose is een tool voor het definiëren en draaien van multi-container Docker applicaties.
YAML Configuratie: Gebruikt een YAML bestand (docker-compose.yml) om de diensten, netwerken en volumes van een applicatie te definiëren.
Geautomatiseerd Management: Vergemakkelijkt het beheer van complexe applicaties met meerdere services.
Wat die doet
Diensten Definiëren: Beschrijft hoe verschillende diensten (containers) samenwerken.
Infrastructuur Configureren: Maakt het eenvoudig om netwerken en opslagvolumes te configureren en beheren.
Lifecycle Management: Beheert de volledige levenscyclus van applicaties, inclusief bouwen, starten en stoppen van alle containers met één enkele command.
Voorbeeld
version: '3'
services:
  web:
    image: nginx
    ports:
      - "80:80"
  db:
    image: postgres
    environment:
      POSTGRES_PASSWORD: example
version: 
* Specificeert de versie van het Docker Compose bestand.
* services: Definieert de verschillende diensten, zoals een webserver en een database.
* ports: Bindt poorten van de host naar de container.
* environment: Stelt omgevingsvariabelen in voor een dienst.
* Hoe je het gebruikt

Starten:


`docker-compose up`

Start alle diensten gedefinieerd in het docker-compose.yml bestand.

Stoppen:
`docker-compose down`

Stopt en verwijdert alle containers, netwerken, en volumes gedefinieerd in het bestand.

Logs Bekijken:


`docker-compose logs`

Bekijk de logs van alle diensten in de compose applicatie.

Dit biedt een overzicht van Docker, inclusief installatie, basiscommando’s, Dockerfile,