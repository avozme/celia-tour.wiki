# Índice
1. [Three.js](#item1)
2. [Script donde implementamos nuestro visor (model3d.blade.php)](#item2)
3. [Método load (cargando nuestro Modelo 3D)](#item3)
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

Usando esos tres archivos, hemos podido utilizar los recursos que nos ofrece esta librería. En nuestro caso **no necesitamos más**, pero la librería cuenta con muchísimas utilidades como se puede mostrar en la documentación oficial.

<a name="item2"></a>
## 2. Script donde implementamos nuestro visor (model3d.blade.php)

Una vez cargados estos tres archivos, generamos un archivo en JavaScript donde crearemos nuestro visor. En nuestro caso lo haremos en el archivo model3d.blade.php ubicado en la ruta: 

> resources/views/frontend

Desde ahí, cargamos los recursos de la librería con los tres scripts anteriormente mencionados.

![image](https://user-images.githubusercontent.com/94532650/168585301-2e59e526-c7e9-43a2-99b3-3d3e8579da0f.png)

Una vez cargados ya podemos comenzar a trabajar con esta librería. Importamos concretamente estos scripts para poder trabajar con **la iluminación, la cámara, la renderización de los modelos y los controles** (entendiendo por "controles" que podamos rotar el modelo y hacer zoom sobre él, por ejemplo).

El código está documentado y estructurado para que se sepa qué hace cada parte. Resulta realmente interesante tener localizados dónde podemos modificar la posición de la cámara, la rotación del modelo y la iluminación.

![image](https://user-images.githubusercontent.com/94532650/168585808-1637db84-07c2-4fd7-82bf-1fd228b28edc.png)

![image](https://user-images.githubusercontent.com/94532650/168585833-4229589a-add7-4ee7-baae-67d8b05b2258.png)

![image](https://user-images.githubusercontent.com/94532650/168585857-5620788d-0d95-4e31-b4b4-035b53354897.png)

<a name="item3"></a>
## 3. Método load (cargando nuestro Modelo 3D)