Questa sezione presenta una descrizione dell'utilizzo dei container docker definiti nel nostro sistema. Una descrizione sommaria di quali container sono presenti e qual è il loro scopo è già descritta nella pagina di **Home**.

Per ulteriori informazioni e/o lacune sull'utilizzo di Docker e Docker-compose, si rimanda ad una lettura della [documentazione ufficiale](https://docs.docker.com/get-started/overview/).

## Setup dell'environment
Il progetto utilizza Docker e Docker Compose per orchestrare i vari componenti dell'architettura sotto forma di container. 
Il progetto prevede due ambienti e configurazioni: `development` e `testing`.
Le corrispettive configurazioni e .env file sono riportate di seguito:
* Development: 
  * `docker-compose.yml (base)`
  * `.env.dev`
* Testing:
  * `docker-compose.test.yml (override)`
  * `.env.dev`

Prima di cominciare è necessario spegnere il servizio di POSTGRESQL qualora fosse attivo.

```sh
### Stop servizio POSTGRESQL
$ sudo service postgresql stop
```

Seguono i passi necessari per inizializzare l'ambiente in modalità sviluppo. 
```sh
### Inizializzazione dev
$ cd pocketnews
$ sudo docker-compose up --build # flag --build necessaria solo la prima volta
```
In modalità testing:
```sh
### Inizializzazione test
$ cd pocketnews
$ sudo docker-compose -f docker-compose.yml -f docker-compose.test.yml up --build # flag --build necessaria solo la prima volta
```

Nota a margine per l'inizializzazione.

Il popolamento del DB avviene in automatico durante la build: è necessario aspettare uno/due minuti prima di poter utilizzare correttamente il sistema. Per sicurezza, è consigliato controllare se la tabella news sia effettivamente popolata prima di utilizzare il sistema. Per controllare è possibile accedere alla porta 8080, la quale fornisce un'interfaccia grafica per gestire il database postgresql utilizzato.

## Gestione dell'environment
Seguono alcuni comandi utili di controllo dei container.
```sh
### Comandi utili
$ sudo docker ps # visualizza i container up
$ sudo docker exec -it <nome_container> /bin/bash # entra dentro il container utilizzando la shell bash (il container deve essere up)
$ sudo docker stop $(sudo docker ps -a -q) # stop di tutti i container
$ sudo docker rm $(sudo docker ps -a -q) # rimozione di tutti i container 
$ sudo docker system prune --volumes # rimozione di tutti i volumi
$ sudo docker system prune -a # cancella tutte le immagini, volumi e reti di Docker
$ sudo docker-compose run <nome_container> # inizializza un singolo container
$ sudo docker-compose up # avvio dei container in un momento successivo alla build
```