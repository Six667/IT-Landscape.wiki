CMS of Content Management Systems zijn systemen waarmee je gemakkelijk digitale toepassingen kan verwezenlijken zonder diepgaande technische kennis. In deze wiki entry zal ik via Docker een CMS gebruiken om een website te maken en hiervoor instructies documenteren.
Het CMS dat ik heb gekozen is Wordpress, deze is geschreven in PHP als kern samen met Javascript voor interactieve onderdelen, het gebruikt HTML voor paginastructuur en CSS voor styling. Als database gebruikt Wordpress SQL voor opslag.
De websites van BBC America, Techcrunch, Sony music en andere bekende bedrijven gebruiken Wordpress, het bereik van deze toepassing is dus ruim.
Als voornaamste bron voor deze tutorial heb ik gebruik gemaakt van de Docker hub wordpress documentatie. https://hub.docker.com/_/wordpress


Om te beginnen zullen we Wordpress moeten inladen op Docker, dit doen we via een terminal waarop we het volgende docker pull commando uitvoeren: 

docker pull wordpress:beta-php8.4-fpm-alpine
<img width="1388" height="321" alt="Screenshot_Docker_Pull_Wordpress" src="https://github.com/user-attachments/assets/d3ba3a55-c409-4538-b682-368f4d4310c2" />

Nadat deze image geïmporteerd is kunnen we het gaan uitvoeren met het volgende docker run commando:

$ docker run --name some-wordpress --network some-network -d wordpress 
<img width="1308" height="60" alt="Screenshot_Docker_run_variabelen" src="https://github.com/user-attachments/assets/894b6f80-86fa-419a-93e7-eea134e1e293" />

Je kan dit commando ook wat aanpassen aan je noden maar om de tutorial te vereenvoudigen zal ik het bij de standaard naam houden.
Indien het niet direct lukt om ook het netwerk al te creeren kan je het volgende commando hiervoor gebruiken: docker network create some-network
Wordpress vereist een bestaande MySql databank, om deze aan te maken kan je het volgende commando gebruiken, dit kan natuurlijk ook aangepast worden aan je noden. 

docker run --name some-mysql --network some-network
-e MYSQL_ROOT_PASSWORD=rootpass
-e MYSQL_DATABASE=wordpress
-e MYSQL_USER=wp_user
-e MYSQL_PASSWORD=wp_pass
<img width="1368" height="253" alt="Docker_Run_DB" src="https://github.com/user-attachments/assets/273bba59-af5a-4b49-aba6-0b12509b6554" />

Hierna kan je de Wordpress container uitvoeren met de nodige omgevingsvariabelen:

docker run --name some wordpress --network some-network
-e WORDPRESS_DB_HOST=some-mysql:3306
-e WORDPRESS_DB_USER=WP-user
-e WORDPRESS_DB_PASSWORD=WP-pass
-e WORDPRESS_DB_NAME=wordpress
-p 8080:80
-d wordpress

Wanneer je dit hebt uitgevoerd zal je naar localhost:8080 kunnen navigeren waar docker zou moeten draaien zoals in de foto hieronder.
 
Na het selecteren van de taal zal je nog enkele basisinstellingen van je site moeten bepalen zoals de Titel, je gebruikersnaam en passwoord en je email adres.
Hierna zal je Wordpress moeten installeren en je moeten inloggen met de vooraf ingegeven gebruikersnaam en wachtwoord.
 
Na het voltooien van de registratie kom je uit op het Wordpress dashboard.  Van hieruit kan je de navigatiebalk links gebruiken om verschillende features te gebruiken, voor deze tutorial focussen we ons op pages voor het maken van de CV pagina.
 
Hier zien we de verschillende pagina’s en hebben we de optie om een nieuwe pagina aan te maken. Wanneer we dit doen kunnen we uit verschillende patterns kiezen, voor deze toepassing heb ik gekozen voor een template genaamd “portfolio homepage”.
Wanneer je uiteindelijk bij de editor terechtkomt krijg je talloze opties om je pagina aan te passen op een simpele manier en wanneer je links op het blauwe plusicoon klikt kan je de block inserter gebruiken om tekst, media, designelementen etc. toe te voegen.
Verder krijg je in Wordpress een herkenbare editor waarvoor je zelf best even de tijd neemt om hem te leren gebruiken.


