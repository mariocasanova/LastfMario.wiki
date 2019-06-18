Welcome to the LastfMario wiki!

API Consultada: last.fm/es/api
Consultes realitzades: last.fm/api/show/album.getInfo
Consultes realitzades: https://www.last.fm/api/show/track.getInfo

 - Consulta sense _autorització_, la qual ens demana diferents parametres > 

Exemple URLs

**JSON:** _/2.0/?method=album.getinfo&api_key=YOUR_API_KEY&artist=Cher&album=Believe&format=json_
**XML:** _/2.0/?method=album.getinfo&api_key=YOUR_API_KEY&artist=Cher&album=Believe_

   - **Artista** (Requerido (a menos que mbid)]: El nombre del artista
   - **Álbum** (Requerido (a menos que mbid)]: El nombre del álbum
   - **mbid** (opcional): el id de musicbrainz para el álbum
   -  **autocorrección** [0 | 1] (Opcional): Transforme los nombres de artistas mal escritos en nombres de artistas             correctos, devolviendo la versión correcta. El nombre del artista corregido se devolverá en la respuesta. 
   - **nombre de usuario** (opcional): el nombre de usuario para el contexto de la solicitud. Si se proporciona, la  cuenta  del usuario para este álbum se incluye en la respuesta.   
   - **lang** (Opcional): el idioma para devolver la biografía, expresado como un código ISO 639 alpha-2.
   - **api_key** (Requerido): Una clave API de Last.fm.

 - Com es pot veure en el moment de realitzar la crida d'aquella funció, esperan't informació proporcionada per la api, la crida de la funció te uns parametres opcionals, i altres que son requerits.
  
  - Necessitem un _nom d'artista_ requerit > artist=cher
  - També un _nom de cançó_ > track=believe
  - I una _api key_ > api_key=d30c30f2e4eddeb7eac9ca3f90272243&

   - Amb aquests tres parametres formarem la consulta a l'api de la seguent manera:
   **!!**IMPORTANT**!!** per diferenciar els parametres dins la consulta farem servir el component **&**

 ```javascript
var urlquery ="http://ws.audioscrobbler.com/2.0/?method=track.getInfo&api_key=d30c30f2e4eddeb7eac9ca3f90272243&artist=cher&track=believe&format=json";
 ```

 - Si la consulta es correcta, el resultat esperat es un arxiu en format **.json **

- Consulta sense _autorització_, la qual ens demana diferents parametres > 

Exemple URLs

**JSON:** _/2.0/?method=track.getInfo&api_key=YOUR_API_KEY&artist=cher&track=believe&format=json_
**XML:** _/2.0/?method=track.getInfo&api_key=YOUR_API_KEY&artist=cher&track=believe_

**mbid** (Opcional): el id de musicbrainz para la pista
**track** (Requerido (a menos que mbid)]: El nombre del track
**artista** (Requerido (a menos que mbid)]: El nombre del artista
**nombre de usuario** (Opcional): el nombre de usuario para el contexto de la solicitud. Si se proporciona, la cuenta de reproducción del usuario para esta pista y si han disfrutado de la pista se incluyen en la respuesta.
**autocorrección [0 | 1]** (Opcional): Transforme los nombres de artistas y pistas mal escritos en nombres de artistas y pistas correctos, devolviendo la versión correcta. El artista corregido y el nombre de la pista se devolverán en la respuesta.
**api_key** (Requerido): una clave API de Last.fm

- Consulta sense _autorització_, la qual ens demana diferents parametres > 