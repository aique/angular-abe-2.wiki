Dentro de la carpeta app, a la misma altura que el fichero app.js, ha de crearse un fichero JavaScript de configuración llamado conf.js, siguiendo el modelo expuesto a continuación:

*** INICIO DEL CONTENIDO DEL FICHERO ***

function Config()
{

}

Config.dbname = "XXXXXX";
Config.apiKey = "XXXXXXXXXXXXXXXXXX";

*** FIN DEL CONTENIDO DEL FICHERO ***

Estas variables corresponden a los siguientes datos:

* dbname: Nombre de la base de datos
* apiKey: Clave para utilizar la API de MongoLab