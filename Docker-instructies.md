Docker installatie 
In dit hoofdstuk zal ik de installatie van Docker en enkele basisprincipes- en commando's documenteren.
Vooraleer we Docker kunnen beginnen gebruiken is het belangrijk dat we weten wat het juist is en waarvoor het dient. Docker is namelijk een platform dat toelaat om applicaties en hun dependencies of afhankelijkheden te isoleren van je eigen ontwikkelingsomgeving zodat er probleemloos tussen verschillende ontwikkelaars met verschillende systemen samengewerkt kan worden. Wanneer je Docker gebruikt zou je dus nooit problemen moeten ondervinden in verband met versiecontrole.

Docker werkt met een technologie genaamd containerization, dit betekent dat de afhankelijkheden van een applicatie ingepakt worden in containers die geïsoleerd van het systeem van de ontwikkelaar kunnen worden uitgevoerd zonder aan strikte systeemvereisten te moeten voldoen. Dit kan omdat de containers zelf de requirements of afhankelijkheden bevat, maar om de containers compact te houden bevatten ze enkel diegenen die absoluut nodig zijn voor de applicatie. Deze lightweight containers zijn daarom dan ook makkelijker te delen tussen ontwikkelaars. Daarnaast zijn de containers en het Docker systeem zo opgebouwd dat de containers makkelijk te verplaatsen zijn tussen omgevingen, van ontwikkeling tot productie zonder verdere wijzigingen. Daarnaast  kunnen ze snel worden opgestart en afgesloten, wat het mogelijk maakt om gemakkelijk de applicatie op te schalen als een reactie op veranderende belasting. De containers bieden een geïsoleerde omgeving om applicaties in uit te voeren om de betrouwbaarheid en consistentie van de applicatie verbeterd. Containers delen de kernel  of het centrale deel van een besturingssysteem wat hen efficiënter en lichter maakt dan traditionele VMs.
https://nl.wikipedia.org/wiki/Kernel

Docker installatie:
Om Docker te installeren zal je moeten navigeren naar de Docker website en klik je op de knop “Download Docker Desktop. Vervolgens kies je het bestuuringssysteem waarvoor je de applicatie wilt downloaden In mijn geval is dit Windows - AMD64. Hierna zal de Docker installer op het systeem gedownload worden, dit kan enkele minuten duren en zou een goedkeuring kunnen vragen aan de gebruiker.
Wanneer de installer geïnstalleerd is kan je het in de file explorer of in de browser waar je de download deed uitvoeren. Wanneer je dit doet zal je de applicatie rechten moeten geven om aanpassingen te maken op je toestel, waarna het je door de installer zou moeten lijden wat even kan duren. Wanneer de installatie voltooid is zal je een installation succeeded bericht ontvangen.
https://www.docker.com/products/docker-desktop/

Op deze foto zien we een voorbeeld van een dockerfile, ik zal nu even uitleggen wat de inhoud ervan betekent. 
We beginnen met de eerste regel verwijst naar de node:18-alpine image die we willen gebruiken, en omdat deze niet standaard op een machine staat zal deze gedownload moeten worden bij het uitvoeren van het build commando.
De lijn eronder maakt een directory of map aan genaamd app en zorgt ervoor dat volgende commando’s in de app map uitgevoerd zullen worden.
Nadat deze basis gelegd was kopieert de volgende lijn van het dockerfile onze applicatie waarna we yarn (een package manager voor node.js javascript runtime) gebruiken om de dependencies of afhankelijkheden van onze applicatie te installeren. 
De laatste lijn van dit dockerfile bepaalt de standaard commando’s om uit te voeren wanneer men dit een container start vanuit deze image.
![Dockerfile_Voorbeeld](https://github.com/user-attachments/assets/d38f7d93-3fb1-4743-90d3-fef0c6ed645b)

 Om deze uit te voeren zullen we een terminal moeten opstarten en het volgende commando uitvoeren. `Docker build -t getting-started . `
Het Docker build commando is een process waarbij Docker een image bouwt aan de hand van een dockerfile.
De -t in dit commando tagt onze image, waarna we verwijzen naar de naam van de image die uitgevoerd moet worden. Ten slotte betekent de “ .” aan het einde van het commando dat Docker in deze directory moet zoeken naar de dockerfile.
![Docker_Build_Voorbeeld](https://github.com/user-attachments/assets/80c3f065-6e04-4941-ad5d-977035698448)


Nu we onze image hebben uitgebouwd kunnen we de applicatie uitvoeren met het volgende commando: `docker run -dp 3000:3000 getting-started`
![Docker_Run_Voorbeeld](https://github.com/user-attachments/assets/011aab8f-1d4a-4542-8b93-267d7d9bafbd)

 
Dit Docker run commando gebruiken we de -d flag om de applicatie in “detached” modus uit te voeren en de -p flag om te verwijzen naar de poort waarop het uitgevoerd moet worden, in dit geval poort 3000. Daarna geven we nog de naam van de image die uitgevoerd moet worden mee.

Het Docker ps commando geeft je de id van een container, wanneer je dit hebt kan je het Docker stop commando gebruiken om de container te stoppen en indien nodig het Docker rm commando om de container te verwijderen.
![Docker_ps_stop_rm](https://github.com/user-attachments/assets/ed98daa4-bb6f-4667-b1d7-70376f437f39)

 
Met het Docker Logs commando kan je de logs van je container bekijken.
 
![Docker_Logs](https://github.com/user-attachments/assets/d15117be-77f8-4805-916f-cbbff7069d33)


Docker Compose is een tool dat bestaat om applicaties met een meervoud van containers te delen en overzichtelijker te beheren. Je kan Docker Compose gebruiken om volledige applicaties te beheren door je applicatie in een file te defineren dat je in het repository van je project plaatst zodat iedereen aan je project kan werken. Hiervoor zouden ze enkel het repository van je project moeten clonen en de Compose-app starten.

 
![Docker_Compose](https://github.com/user-attachments/assets/057d4ccf-eea1-4cfd-aa28-89edb93f38eb)

Hier zien we een voorbeeld van een Docker Compose bestand.
In dit compose bestand worden twee containers aangemaakt, waarvan de ene een node.js app op de poort 3000 en de andere een MySQL database. Daarnaast maakt het bestand een volume aan, dit is een deel opslagruimte die Docker beheert buiten de scope van de container zelf om data op te slaan. Ook maakt het bestand een verbinding met de mySQL container en omgeving.

De spelling in deze text heb ik laten nakijken door ChatGPT. Hiervoor heb ik het volgende commando gebruikt om te voldoen aan de voorwaarden voor het gebruik van generatieve AI voor het vak IT Landscape: 
![image](https://github.com/user-attachments/assets/a4eacb00-6560-4142-8a35-a3b9e1e18c2c)
Haal aub. de spelfouten uit de volgende text, geef geen grammaticale of structurele suggesties. Genereer geen nieuwe text en geef enkel de schrijffouten. [Wiki entry].



