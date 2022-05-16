# Índice
1. [Three.js](#item1)
2. Script donde implementamos nuestro visor (model3d.blade.php)
3. Método load (cargando nuestro Modelo 3D)
4. Obtener el Modelo 3D desde la base de datos por su id
5. Rutas en _web.php_
6. Backend

<a name="item1"></a>
## 1. Three.js
Para la previsualización de los modelos 3D, hemos usado una librería de _Javascript_ denominada [three.js](https://threejs.org/docs/index.html#manual/en/introduction/Installation)

Desde su [página oficial](https://threejs.org/), no solo encontraremos toda la documentación necesaria para entender su funcionamiento, sino también ejemplos prácticos con distintos modelos en tres dimensiones.


![image](https://user-images.githubusercontent.com/94532650/168583120-befe8e0a-38f3-4f20-908c-c26c5ffd0f7a.png)

El código que hemos usado para mostrar los modelos 3D se encuentra en la siguiente dirección de **GitHub**:

> https://github.com/mrdoob/three.js/tree/master

Ahí tenemos todos los recursos de los que dispone esta librería, además de estar subidos también todos los ejemplos que se muestran en la web oficial. En nuestro caso **no es necesario importar todo el proyecto three.js a Celia Tour.** Solo hemos necesitado, concretamente, tres archivos: **GLTFLoader, Orbitcontrols y Three.module.js.** Estos tres archivos están añadidos en la siguiente ruta de nuestro proyecto Celia Tour: 

> public/js/model3d

Contando con esos tres archivos, hemos podido usar los recursos que nos ofrece esta librería. En nuestro caso **no necesitamos más**, pero la librería cuenta con muchísimas utilidades como se puede mostrar en la documentación oficial.