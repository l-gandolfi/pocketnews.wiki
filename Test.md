La definizione dei test ha visto la creazione di due classi per gli stessi: una classe per i test back-end e una classe per i test end-to-end. L'implementazione della struttura dei test è stata resa possibile dalla libreria [unittest](https://docs.python.org/3/library/unittest.html "Documentazione ufficiale unittest") di python; ogni test è indipendente da ogni altro, ognuno crea ciò di cui ha bisogno prima della sua esecuzione ed elimina in seguito alla stessa. 


La strutturazione logica dei test è la stessa per ogni classe: data la struttura impostata mediante Blueprint sono state create delle cartelle, ogni cartella raccoglie al suo interno un certo numero *n* di file di test dove *n* sono le funzionalità appartenenti al modulo rappresentato dalla cartella padre. 

Sia per i test backend, sia per i test end-to-end, sono presenti due launcher; eseguendo l'istruzione `python launch.py`, data la rispettiva classe di test, si andrà ad eseguire in batteria tutti i test presenti in tutte le cartelle.  

L'aggiunta di nuovi test dovrà seguire la seguente pipeline:
* Verificare a quale modulo Blueprint appartiene la funzionalità sviluppata e che si intende testare
* Creare, sia per i test backend che per i test frontend, un file denominato _test_nome_funzionalità.py_ (e.g. _test_registration.py_)
* Dato il file creato, definire i metodi con nomi che facciano riferimento al caso di test (e.g. def _test_correct_registration()_)

# Backend test
I test backend, come si evince dal nome, hanno come obiettivo quello di testare i diversi comportamenti propri del backend; avranno il compito dunque di verificare la corretta interazione con il database e il motore di raccomandazioni da parte delle API definite mediante Flask. Vengono quindi creati diversi payload e verranno quindi simulate diverse chiamate alle differenti routes definite.  
# End-to-end test
I test end-to-end hanno il compito di testare l'applicazione dal punto di vista dell'utente, a tal fine è stato utilizzato [Selenium](https://www.selenium.dev/ "Sito ufficiale selenium") per poter registrare i test, dunque le possibili attività dell'utente; in particolare è stato utilizzato [Selenium Python bindings ](https://selenium-python.readthedocs.io/ "Documentazione selenium python bindings"). I test vengono eseguiti su Firefox e Chrome. 
## Visualizzazione/debug test
È possibile visualizzare via display manager i test in modalità live utilizzando strumenti VNC (e.g. VNCViewer). Una volta che i container sono up, registrare gli host `localhost:5900` e `localhost:5901` con la password `secret` per accedere al display manager. Lanciando i test, è possibile visualizzarne la loro esecuzione.