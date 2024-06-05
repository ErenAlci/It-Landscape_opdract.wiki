### Inleiding
### Wat is Docker?
Docker is een software die gemaakt is voor systeembeheerders en ontwikelaars.
Het kan vooral nuttig zijn voor toepassingen zoals serverdiensten en voor commandline-tools. 
In theorie krijg je ook grafische applicaties aan de praat met docker.
Docker werkt met containertechnologie.

### **Door wie is docker uitgevonden?**

Docker werd ontwikkeld door Solomon Hykes.
Hij was een oprichter van het bedrijf dotCloud.
Het project begon in 2013 en was bedoeld als een tool voor dotCloud.
Later besloot het bedrijf om docker als een apart project te launchen/lanceren.

### Wat is een container? 
Eenvoudig gezegd is een Docker container een geïsoleerde ruimte voor een applicatie om te draaien zonder de rest van het systeem te beïnvloeden. Deze eenheid van software verpakt alle code en dependencies, zodat die gemakkelijk van de ene applicatie naar de andere kan worden overgezet.

Hier is een voorbeeld van één container en ook waar je de containers ziet op docker hub:
![Screenshot (245)](https://github.com/ErenAlci/It-Landscape_opdract/assets/145167083/132a9c06-f88f-4f86-96a4-48cfb660e518)

### Hoe installeer je docker voor windows? 
* > Download Docker Desktop van de officiële website. ( https://www.docker.com/) 

![IMG_9894](https://github.com/ErenAlci/It-Landscape_opdract/assets/145167083/883db9da-d858-4baa-b0b8-d1989768dfb3)

* > Voer de installer uit en volg de instructies op het scherm.
![Screenshot (255)](https://github.com/ErenAlci/It-Landscape_opdract/assets/145167083/4b49683d-80b3-4562-9c90-4b4f6a331b32)

* > Start Docker Desktop via het startmenu.
![Screenshot (258)](https://github.com/ErenAlci/It-Landscape_opdract/assets/145167083/19a802ff-2e6f-417d-bbe9-421eec0c3925)

* > Controleer de installatie door een Command Prompt te openen en het volgende commando uit te voeren:
![Screenshot (257)](https://github.com/ErenAlci/It-Landscape_opdract/assets/145167083/5a4117d0-dabe-4c4f-bec4-68f35737f621)

* > Hieronder zie je de commando die we gebruiken om de installatie te controleren: 
* > `docker run hello-world`

### Installeer docker Voor macOS:
* Download Docker Desktop:

* > Ga naar de Docker Hub en download Docker Desktop voor macOS.
* > Installeer Docker Desktop:

* > Open het gedownloade .dmg bestand en sleep het Docker-pictogram naar de map Applications.
* > Start Docker Desktop:

* > Ga naar de map Applications en open Docker.
* > Controleer de installatie:

* > Open een terminal en voer het volgende commando uit:
* > docker run hello-world

### Installeer docker voor Linux bv ubuntu:
* Installeer vereiste pakketten:

`sudo apt-get update`
`sudo apt-get install \`
    `ca-certificates \`
    `curl \`
    `gnupg \`
    `lsb-release`

* Voeg de officiële Docker GPG-sleutel toe:


curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo gpg --dearmor -o /usr/share/keyrings/docker-archive-keyring.gpg
* Voeg de Docker-repository toe:


`echo \
  "deb [arch=$(dpkg --print-architecture) signed-by=/usr/share/keyrings/docker-archive-keyring.gpg] https://download.docker.com/linux/ubuntu \`
  `$(lsb_release -cs) stable" | sudo tee /etc/apt/sources.list.d/docker.list > /dev/null`
* Installeer Docker Engine:

`sudo apt-get update`
`sudo apt-get install docker-ce docker-ce-cli containerd.io`

* Controleer de installatie:

`sudo docker run hello-world`

### Basis-Commandos voor docker:

**`docker run`**

De commando docker run word gebruikt om een container te starten van een opgegeven docker image.

![Screenshot (259)](https://github.com/ErenAlci/It-Landscape_opdract/assets/145167083/a13d8103-a8d4-4c11-a5dc-2bbc5c2c5d96)

**`docker build`**

docker build commando word gebruikt om docker images te bouwen vanuit een docker file.

![Screenshot (260)](https://github.com/ErenAlci/It-Landscape_opdract/assets/145167083/e3da5446-8458-41ce-8446-289a3370a553)

**`docker ps`**
Docker ps geeft een lijst van draaiende conatiners. 
Als je -a toevoegd toont hij ook alle gestopte containers.

![Screenshot (261)](https://github.com/ErenAlci/It-Landscape_opdract/assets/145167083/2d7f2272-ed5e-40b2-93f1-86ab8024119a)


**Controleer Docker Versie:**
`docker --version`

![Screenshot (246)](https://github.com/ErenAlci/It-Landscape_opdract/assets/145167083/e076066c-ee18-4867-95ee-6c2e580ee1d2)

**Start een Container:**
`docker run -d --name <container_naam> <afbeelding_naam>`

**Voorbeeld:**
`docker run -d --name eren boom`

**Lijst van Actieve Containers:**
`docker ps`
![Screenshot (249)](https://github.com/ErenAlci/It-Landscape_opdract/assets/145167083/70b9c172-1272-4266-9e7d-0b44cc234529)

**Lijst van Alle Containers (inclusief gestopte containers):**
`docker ps -a`
![Screenshot (250)](https://github.com/ErenAlci/It-Landscape_opdract/assets/145167083/43f55595-0fd8-46ca-8cdf-40794347ad61)

### Dockerfile:

Een Dockerfile is een tekstbestand dat instructies bevat voor het bouwen van een Docker-afbeelding. Het specificeert de basisbestanden, configuraties en stappen die nodig zijn om een containeromgeving te creëren. Dit bestand is een essentieel onderdeel van het automatiseren van het bouwen van Docker-afbeeldingen.

**Hoe ziet een dockerfile eruit?**

Hier een voorbeeld:

`FROM php:8.1-apache`

`RUN echo "Hallo wereld!" > /var/www/html/index.php`

`RUN apt update`
`RUN apt -y install vim`

**Hoe maak je dan een eigen Docker image?**

Je hebt als eerst docker op je toestel nodig en een teksteditor bv visual studio code.
Je maakt dus een map aan op je computer en geeft die een naam bv 'docker test'.
Open dan je teksteditor en maak daar een nieuw bestand aan met de naam DockerFile.
Sla deze op in je map.

Het zou er nu moeten uit zien:

![Screenshot (251)](https://github.com/ErenAlci/It-Landscape_opdract/assets/145167083/1db6766f-89ef-432f-880f-4dc2ec7bf5f7)

Nu gaan we het image bouwen met het 'docker build' commando.
Voer het bouwen van je image uit met het commando:

`docker build -t <naam van image> <locatie van dockerfile>`

Vervolgens kun je jouw PHP-image opstarten met het volgende commando, om even te testen

`docker run -it -p 8080:80 --rm mijnimage`

Als je nu naar 'http://localhost:8080' gaat, zul je als het goed is het volgende zien:
![Screenshot (253)](https://github.com/ErenAlci/It-Landscape_opdract/assets/145167083/9b6566bb-bb37-4a73-a740-de08d0c68696)

Dat is dus hoe we met onze dockerfile werken.

### **Wat is DockerCompose ?**

Docker Compose is een tool die wordt gebruikt voor het definiëren en beheren van multi-container Docker-applicaties. 
Het wet je in staat om de services die je applicatie nodig heeft bv een webserver,database etc te definiëren in een YAML-bestand.
Dan kan je vervolgens met een enkele opdracht alle services opstarten,beheren en stoppen
Definiëren van services: In een bestand genaamd docker-compose.yml definieer je de verschillende services die je applicatie nodig heeft. Bijvoorbeeld, je kunt een service definiëren voor een webserver en een andere voor een database.

**YAML-bestand: **
Het docker-compose.yml bestand gebruikt YAML (Yet Another Markup Language) om de configuraties op een leesbare manier te beschrijven. Hier is een eenvoudig voorbeeld van zo'n bestand:
![Screenshot (1395)](https://github.com/ErenAlci/It-Landscape_opdract/assets/145167083/fb097386-e702-4242-9f7f-c93a1b53394e)

Hieronder is de code: 

`version: '3'`
`services:`
  `web:`
    `image: nginx:latest`
    `ports:`
     `- "80:80"`
  `db:`
   `image: mysql:latest`
   `environment:`
      `MYSQL_ROOT_PASSWORD: example`

**Opstarten van services:** Met de opdracht docker-compose up start je alle gedefinieerde services. Docker Compose zorgt ervoor dat de containers in de juiste volgorde worden gestart, afhankelijk van eventuele afhankelijkheden tussen services.

**Beheren van containers:** Je kunt met Docker Compose eenvoudig de status van je containers controleren, logs bekijken en de services herstarten. Bijvoorbeeld, met docker-compose down kun je alle services stoppen en de containers verwijderen.

**Samenwerking en versiebeheer:** Omdat de configuratie in een tekstbestand staat, kun je het eenvoudig delen en beheren met versiebeheersystemen zoals Git. Dit maakt het gemakkelijk voor teams om samen te werken aan dezelfde configuraties.
