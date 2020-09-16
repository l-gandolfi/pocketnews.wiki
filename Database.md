Il database utilizzato è caratterizzato da tre tabelle principali e da 4 relazioni, tre delle quali in rapporto N:N che contribuiscono a generare altre tre tabelle. Il mapping ORM è stato effettuato mediante il package SQLAlchemy ed è presente nel file *pocketnews/api/pocketNews/models.py*.

![image](https://user-images.githubusercontent.com/60106640/93326069-915e4780-f818-11ea-92f8-1f45a4e6078c.png)

### Entità:
* **Consumer**: la più importante, l'utente che si registra al nostro servizio per ricevere news provenienti da Twitter, in base alle preferenze espresse;
* **News**: gli oggetti che devono essere raccomandati agli utenti iscritti. L'attributo più importante è, molto probabilmente, *embedding*, ovvero la rappresentazione latente ottenuta con BERT base-uncased, necessaria per il matching;
* **Topic**: informazioni relative ai topic presenti nel database. Ogni news è descritta da un topic, ogni utente esprime uno o più topic di preferenza.

### Relazioni:
*  **Like**: esprime la relazione generata dal meccanismo di *relevance feedback* implementato dal nostro recommender system. L'attributo *initial* è un Boolean che permette di marcare le news attribuite tramite *Cold Start*;
* **Recommended**: esprime la relazione generate dalla raccomandazione delle news. Per gestire la web-app in modo asincrono è stato ritenuto necessario salvare le raccomandazioni;
* **Interested in**: come anticipato nella descrizione della entità Topic, l'utente è interessato ad uno o più topic, così come un topic è espresso come preferenza da zero o più utenti;
* **Related**: esprime la relazione tra news e topic che la descrive.

### Eliminazioni
* All'eliminazione di un record della relazione **Consumer** seguirà l'eliminazione in cascata dei record nelle tabelle **Like**, **Recommended** e **Interested in**, facenti riferimento alla chiave primaria del record eliminato in **Consumer**.
* All'eliminazione di un record della relazione **News** seguirà l'eliminazione in cascata dei record nelle tabelle **Like** e **Recommended**, facenti riferimento alla chiave primaria del record eliminato in **News**.
* All'eliminazione di un record nella relazione **Topic** seguirà l'eliminazione in cascata dei record nelle tabelle **Interested in** e **News**, facenti riferimento alla chiave primaria del record eliminato in **Topic**.
* All'eliminazione di un record facente parte di una delle seguenti relazioni: **Recommended**, **Interested in**, **Like** non seguirà cancellazione in cascata alcuna se non del suddetto record.
