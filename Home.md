# Introduzione
Questa wiki contiene la documentazione del progetto PocketNews. 

Lo scopo del progetto è implementare una web-app che consenta agli utenti di visualizzare news a loro consigliate da un Recommender System, sulla base dei loro topic d'interesse e interazioni col sistema. Il Recommender System proposto è caratterizzato da un meccanismo di *Relevance Feedback*, il quale permette di migliorare le raccomandazioni sulla base delle interazioni dell'utente con le news stesse, le quali si traducono in *likes*.

Il sistema definito, prevede l'accesso al sistema di raccomandazione tramite una web-app, con meccanismi di registrazione, autenticazione e gestione del proprio profilo. Lo scopo, è quello di avvicinare il sistema ad un vero e proprio mondo social, definibile *Twitter-like*, permettendo agli utenti di interagire tra loro, visualizzando i profili e permettendo il follow.

Il sistema di raccomandazione, prevede tre diverse tipologie:
*  Raccomandazione classica delle news tramite Relevance Feedback, indirizzata al singolo utente;
*  Raccomandazione generica in live su news simili ad una determinata news visualizzata;
*  Raccomandazione specifica di utenti simili, sulla base dei topic di interesse.

# Architettura Funzionale

<table align="center"><tr><td align="center" width="9999">
![general_architecture](uploads/0a7b7e6cd482e14f56e00828b8f3d2df/general_architecture.png)
</td></tr></table>

## Componenti:
- **Client**
    - *Ruolo*: Visualizzazione dati, interfaccia di interazione utente-sistema
    - *Tecnologia*: Vue.js
- **Backend**
    - *Ruolo*: Gestione dei dati, gestione delle interazioni utente-sistema
    - *Tecnologia*: Flask
- **Recommender System**
    - *Ruolo*: Generazione delle raccomandazioni all'utente, update continuo del dataset
    - *Tecnologia*: Python nativo
- **Database**
    - *Ruolo*: Archivio dati
    - *Tecnologia*: PostgreSQL

