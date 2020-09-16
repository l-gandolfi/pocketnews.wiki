Il sistema di autenticazione utilizza il paradigma Json Web Tokens (JWT). Con i JWT il client invia una richiesta di autenticazione al server, il server genera un token firmato e lo restituisce al client che, da quel momento in poi, lo utilizzerà per autenticare le successive richieste.

![image](https://user-images.githubusercontent.com/60106640/93326307-e13d0e80-f818-11ea-90bf-d5f93b59618c.png)

Il token viene generato nel backend utilizzando `flask_jwt_extended` nelle route di Login e (temp) Registrazione. Il token viene poi salvato nel frontend e utilizzato per l'autorizzazione delle route che ne necessitino apponendolo nell'header della richiesta (fatta tramite `Axios`)