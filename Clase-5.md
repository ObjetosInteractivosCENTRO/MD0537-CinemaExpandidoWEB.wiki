
## Trabajando con datos
24 de Abril de 2018.

*Ejemplos:*

[Wind Map](http://hint.fm/wind/)

[Debate Presidencial](https://twitter.com/ladatamx/status/988266177045712896)

[Good Morning](https://vimeo.com/6238511)


*¿De dónde puedo sacar archivos JSON?*

[Corpora](https://github.com/dariusk/corpora)

*Ejemplo de API*

[People in space](http://open-notify.org/Open-Notify-API/People-In-Space/)

[The movie data base](https://www.themoviedb.org/)

*Buscar datos de un actor:*
```
var api = "http://api.themoviedb.org/3/search/person?";
var actorValue = "tom hanks";
var apiKey = "api_key=[KEY]";
var url = api + apiKey + "&query=" + actorValue;
```
*Buscar datos de una película:*
```
var api = "https://api.themoviedb.org/3/search/movie?";
var movieValue = "%27club%20de%20la%20pelea%27";
var apiKey = "api_key=[KEY]"
var url = api + apiKey + "&query=" + movieValue;
```
*Descargar una imagen del API:*
```
var urlImage = "https://image.tmdb.org/t/p/w300" + IMAGE_PATH;
```