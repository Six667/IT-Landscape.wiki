In deze Wiki entry zullen we een MongoDB databank opzetten en beheren via Docker compose.

Eerst wat meer uitleg over MongoDB en MySQL databases.
MongoDB is een opensource database geschreven in C++, die documenten met flexibele structuur in BSON (Binary JSON) formaat opslaat.
MySQL is een opensourse relationeel databasebeheersysteem, enkele voordelen aan MYSQL zijn dat het compatibel is met meerdere programmeertalen, dat het grbruiksvriendelijk is en dat het replicatie tussen verschillende releases/versies ondersteunt.

Om te beginnen hebben we een bron nodig om de nodige informatie over de MongoDB toepassing in te leiden. Hiervoor heb ik de officiele MongoDB documentatie gebruikt. https://www.mongodb.com/resources/products/compatibilities/docker In deze documentatie is een segment aanwezig voor het gebruik van MongoDB met Docker Compose.

Om te beginnen maak je ergens op je apparaat een docker-compose.yaml file aan waarin je het volgende kopieert: 
`version: '3'
services:
  myapplication:
    image: mongodb/mongodb-community-server:6.0-ubi8
    environment:
      - CONN_STR=mongodb://user:pass@mongodb
    command: '/bin/bash -c "sleep 5; mongosh $$CONN_STR --eval \"show dbs;\""'
    depends_on:
      - mongodb
  mongodb:
    image: mongodb/mongodb-community-server:6.0-ubi8
    environment:
      - MONGO_INITDB_ROOT_USERNAME=user
      - MONGO_INITDB_ROOT_PASSWORD=pass
    volumes:
      - type: bind
        source: ./data
        target: /data/db`

<img width="1132" height="695" alt="docker-compose yaml_Bestand" src="https://github.com/user-attachments/assets/1034ecef-6263-4ce3-b24a-6d6736b0f381" />

Vanuit het folder dat het docker-compose.yaml file bevat open je vervolgens een terminal en voer je er het volgende commando uit om je lokale MongoDB op te starten:
`docker-compose up` 

<img width="1190" height="392" alt="docker-compose_uitvoering" src="https://github.com/user-attachments/assets/5adf7d3e-19c3-4143-86cc-a002b241b508" />

Wanneer dit commando uitgevoerd is zal je de keuze krijgen om het resultaat in Docker desktop te bekijken, voor deze tutorial heb ik deze optie gekozen.
<img width="1457" height="757" alt="docker-compose_uitgevoerd" src="https://github.com/user-attachments/assets/e90b23f4-4680-46f5-b7cf-6631195b5fc2" />

De container voor je MongoDB zal ook toegevoegd zijn aan je Docker desktop applicatie, waar je het kan beheren.









