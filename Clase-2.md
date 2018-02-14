## Clase 2
13 de Febrero de 2018.

### Videojuegos, documentales y cómo resucitar a los muertos con 0 y 1's

Primero recordemos los formatos que existen:

- [Formatos](https://drive.google.com/file/d/1LIqLd-cQsEXzZxS6n-UrWRtX7j46sKUr/view?usp=sharing)
- [Death on the walls at the Waterloo Panorama](https://katemacdonald.net/2015/06/17/death-on-the-walls-at-the-waterloo-panorama/)
- Busquen los inventos que hizo Abel Gance para su película. [ABEL GANCE ET SON NAPOLÉON](http://www.festival-cannes.com/es/peliculas/abel-gance-et-son-napoleon)
- [Formatos de compresión](https://drive.google.com/file/d/1tTPqyG9p4xDGsJIo1Xk4czYXBYxgd1w9/view?usp=sharing)

### Sigan las instrucciones que se detallan acá:
- [Instrucciones para poder ver la historia del cine: Una odisea](https://drive.google.com/open?id=1ooiJCKaeAkJaRrrwTizA9S-ZL31M737X)


### Documentales Interactivos WEB
Chequen los sigientes ejemplos:
- [Clouds Over Cuba](http://cloudsovercuba.com)
- [Collapsus](http://www.collapsus.com/experience.php)

### WEB Interactiva de Investigación
Chequen los sigientes ejemplos:
- [Forensic Architecture](http://www.forensic-architecture.org/)


### La tecnología y matemáticas para simular nuestra realidad:
- [LA HISTORIA DE LOS ESTUDIOS PIXAR](https://vimeo.com/58794418)
- [Pixar: The math behind the movies - Tony DeRose](https://www.youtube.com/watch?v=_IZMVMf4NQ0)
- [Milky Way and Andromeda Galaxies Collision Simulated](https://www.youtube.com/watch?v=4disyKG7XtU)

### Directores que debemos checar:

- *Serious Games*, de [Harun Farocki](https://www.youtube.com/watch?v=tERIscWmpSo)
- *Parallel I*, de [Harun Farocki](https://www.youtube.com/watch?v=Yzc3OPc8gUM)
- *Parallel II*, de [Harun Farocki](https://www.youtube.com/watch?v=FfzMYGmLA8Q)
- *Redacted*, de [Brian de Palma](https://www.youtube.com/watch?v=J9pASqOR6Ag) **¡Vean la película!**

- ¿Encuentran alguna diferencia entre un videojuego? [Detención del Chapo](https://www.youtube.com/watch?v=466ALazv6w0)

### Lo más bello en el cine, es filmar el viento:
- [American Beauty](https://www.youtube.com/watch?v=wyz5VWDlSHo)
- [How Disney's 'Moana' created its amazing water effects](https://www.youtube.com/watch?v=S-HG8IA-2T)


### Revisen los textos:
- ['This Is Not a Game': Immersive
Aesthetics and Collective Play](https://drive.google.com/file/d/1QMXCfKNJN5PsYuvJZv62zY36ZTejQIN3/view?usp=sharing)

### ¡A jugar!:
- [JFK RELOADED](https://www.theguardian.com/technology/2004/nov/22/usnews.games)

### Mira los videos que hemos puesto y trata de identificar los siguiente en cada uno:
- Tamaño
- Movimiento
- Ángulo

### Recuerden la estructura narrativa:
- Introducción
- Desarrollo
- Desenlace



### Pixel Array

Aquí esta lo que yo llamo el *CANVAS*. (CANVAS, Imagen, Video o cualquier cosa que sale en el navegador al dar click en un link.):


Esencialmente es un grid de pixeles.

### Header

```
/*
 *
 * HEADER
 * TITULO (FECHA)
 * NOMBRE
 * 
 *
 * URL
 */


/*
 *****************************************
 *****************************************
 * VARIABLES
 *****************************************
 *****************************************
 */
```
### Para arreglar el HTML y sea responsive:

```
  <style>
    body {
      padding: 0;
      margin: 0;
    }
    
    canvas {
      position: fixed;
      top: 0;
      left: 0;
      z-index: 1;
    }
    
    #content {
      position: relative;
      z-index: 2;
    }
    
    html {
      overflow: hidden;
    }
  </style>
  <meta name="viewport" content="user-scalable=no,initial-scale=1,maximum-scale=1,minimum-scale=1,width=device-width">


```
