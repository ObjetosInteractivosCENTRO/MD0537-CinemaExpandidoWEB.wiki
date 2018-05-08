
## Three.js
8 de Mayo de 2018.

3D con WebGL

*Librería:*

[Three.js](https://threejs.org/)


*Orbit Controls:*

[OrbitControls.js](https://raw.githubusercontent.com/mrdoob/three.js/master/examples/js/controls/OrbitControls.js)

*Modelo 3D:*

[OBJ](http://adriansantuario.com/downloads/Objetos3D.zip)


**TEMPLATE**


````
/*
 *
 * Cinema Expandido WEB
 * demo3D (8 de mayo 2018)
 * Adrian Santuario Hernández
 * 
 *
 * URL: 
 */

/*
 *****************************************
 *****************************************
 * VARIABLES
 *****************************************
 *****************************************
 */
 
 //console.log("Todo bien");
 var scene;
 var camera;
 var renderer;
 var lightDirectional;
 var lightAmbiental;
 
 var cube;
 /*
 *****************************************
 *****************************************
 * LIFE CYCLE METHODS
 *****************************************
 *****************************************
 */
 init();
 render();
 
 function init(){
   //console.log("init");
   //Init my scene
   scene = new THREE.Scene();
   
   camera = new THREE.PerspectiveCamera(45,window.innerWidth/window.innerHeight,0.1,1000);
   camera.position.set(0,0,0);
   scene.add(camera);
   
   renderer = new THREE.WebGLRenderer();
   renderer.setClearColor("#000000");
   renderer.setSize(window.innerWidth,window.innerHeight);
   
   lightDirectional = new THREE.DirectionalLight(0xffffff,0.5);
   lightDirectional.position.set(1,2,1);
   scene.add(lightDirectional);
   
   lightAmbiental = new THREE.AmbientLight(0x808080,0.5);
   scene.add(lightAmbiental);
   
   
   document.body.appendChild(renderer.domElement);
   
   
   
   
 }
 
 function render(){
   //console.log("render");
   requestAnimationFrame(render);
   
   renderer.render(scene,camera);
 }
 
 
```


