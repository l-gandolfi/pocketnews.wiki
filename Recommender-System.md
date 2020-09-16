Il Recommender System implementato risiede sul docker /recommender/ e accetta richieste http tramite una app Flask.

## Funzioni implementate
* **standard_exec()**: come suggerisce il termine, è l'esecuzione classica del RS che basa la sua computazione sul trovare News simili in base alle preferenze dell'utente. Il funzionamento è semplice: Per ogni topic preferito dall'utente, si ottiene un vettore medio e si calcola la similarità con tutte le rappresentazioni embedding ottenute con Google BERT presenti nel DB. Infine si stila una classifica delle News più simili tra quelle ottenute, restituendo gli id di esse in ordine di similarità.
* **alternative_exec()**: come suggerisce il termine, si tratta di una esecuzione alternativa alla precedente, che considera come vettore sorgente il vettore corrispondente alla News inizializzata. Richiede infatti una News e non un utente per funzionare, restituendo le News più simili ad essa analizzando soltanto quelle appartenenti allo stesso topic.
* **users_recommendation()**: terza ed ultima funzione implementata, restituisce dei suggerimenti di following per l'utente corrente. I suggerimenti si basano sulla presenza di uno o più topic in comune. La risposta è randomica, poichè i suggerimenti devono variare e non rispettano un livello di similarità.

## Route Flask
Sono disponibili due route sulla porta 5002, per permettere di gestire richieste http. Le route sono le seguenti:
* **recommender:5002/recommend/news/<news_id>**: accetta request di tipo GET e si occupa di computare la *alternative_exec()* descritta sopra. Restituisce una lista di news_id.
* **recommender:5002/recommend/users/<user_id>**: accetta request di tipo GET e si occupa di eseguire la *user_recommendation()* descritta sopra. Restituisce una lista di consumer_id.
 
## Updater
L'update del DB avviene tramite scheduler **BackgroundScheduler**. L'intervallo di update è impostato ogni 5 minuti, tuttavia può essere facilmente modificato in seguito all'inserimento di numerosi utenti nel sistema. Il compito dello scheduler è eseguire la *standard_exec()* e aggiornare la lista di raccomandazioni per ogni utente.