# Índice
1. [Three.js](#item1)
2. [Script donde implementamos nuestro visor (model3d.blade.php)](#item2)
3. [Método load (cargando nuestro Modelo 3D)](#item3)
4. [Obtener el Modelo 3D desde la base de datos por su id](#item4)
5. [Rutas en _web.php_](#item5)
6. [Backend](#item6)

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

Una vez cargados estos tres archivos, generamos un archivo en JavaScript donde crearemos nuestro visor. En nuestro caso lo haremos en el archivo `model3d.blade.php` ubicado en la ruta: 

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

Sin embargo, hay dos partes que tenemos que tener en cuenta. Por un lado, dónde se carga el modelo 3D. **Three.js cuenta con un método (load) que se encuentra en el archivo GLTFLoader.** A la hora de trabajar con modelos 3D existen muchos formatos en los que se puede guardar nuestro modelo y por eso Three.js nos permite cargar nuestros modelos 3D en distintos formatos como FBX, OBJ, BLEND, GCODE… 

Aunque FBX es uno de los más usados, debido a que pertenece a Facebook y se usa muchísimo en sus Oculus, en nuestro caso los modelos 3D se cargan en el formato GLB/GLTF ya que es el formato estándar que, además, se usa en la mayoría de ejemplos de la librería de three.js. 

Al llamar al método load, se debe especificar **la ubicación de nuestro modelo 3D**, y el tipo de formato de dicho modelo (glb en nuestro caso). Al cargar el modelo, podemos definir su escala y rotación:

![image](https://user-images.githubusercontent.com/94532650/168586584-fbdc3c98-54a7-4123-9951-b5bafae7becf.png)

> Seguimos en la ruta: resources/views/frontend

Las imágenes, audios y el resto de recursos que se pueden añadir en los hotspots se guardan en la ruta:

>  /img/resources/

Para encontrar el modelo en cuestión simplemente tenemos que añadirle el nombre del archivo (en el próximo punto veremos cómo se obtiene el nombre). 

Antes vamos a detenernos en la parte final de nuestro script. Tenemos un método llamado _animate_. Esta función es de suma importancia puesto que si no la llamamos **el modelo no se mostrará.** _Animate_ permite cargar **la composición de la escena, la cámara e incluso las animaciones del modelo** (nuestro script no contempla que los modelos que vamos a usar tengan animaciones, si las tuviese estas no se mostrarían).

![image](https://user-images.githubusercontent.com/94532650/168587721-011b400e-6725-477a-978a-7cc120927c76.png)

<a name="item4"></a>
## 4. Obtener el Modelo 3D desde la base de datos por su id

Para mostrar el nombre de nuestro modelo 3D debemos comprobar, en nuestra base de datos, qué modelo está asignado al hotspot en cuestión. Recordemos que nuestra aplicación funciona por recursos y hotspot. En primer lugar, debemos cargar un recurso a nuestra aplicación (una imagen, un modelo 3D, un audio…) después, en una de las escenas de nuestro tour virtual, añadimos un hotspot (un punto donde se puede interactuar y mostrar x recurso subido previamente al tour).

Por tanto, si un hotspot está vinculado a un recurso debemos de rescatar de la base de datos qué contenido es el asignado al hotspot en cuestión. Para ello hemos creado un script en public/js/frontend/model3d.js donde hemos creado un método llamado **getNameModel3D**. En él le mandamos el id del modelo asignado al hotspot y, a través de Ajax, rescata el nombre del modelo.

![image](https://user-images.githubusercontent.com/94532650/168758550-18e1ab8d-1688-4cc5-95c7-57b585a567b7.png)

Una vez recuperado el modelo, en este script se implementa también qué sucede al pulsar sobre el hotspot de tipo Modelo 3D: al hacer click, se despliega una pestaña nueva en el navegador donde se abre el visor con el modelo 3D asignado. Al abrir la nueva pestaña, le lanzamos también el nombre del archivo que después se recoge en `model3d.blade.php` (que hemos comentado anteriormente, ubicado en _resources/views/frontend_) en el método load:

![image](https://user-images.githubusercontent.com/94532650/168759019-bd81136d-a438-4e5e-9d46-5fa75a472eb8.png)

<a name="item5"></a>
## 5. Rutas en web.php

La ruta del archivo `model3d.blade.php` se define en el archivo de rutas de nuestro proyecto _web.php_, ubicado en la carpeta **routes**.

![image](https://user-images.githubusercontent.com/94532650/168759967-36da2606-7e11-4ea8-bdb8-756124a0dca0.png)

Y se definen la variable que llamará a estas rutas desde la visita libre, guiada o puntos destacados de nuestra aplicación. Los archivos que muestran la parte _frontend_ de la visita libre, guiada y puntos destacados se encuentra aquí: 

> resources/views/frontend

`freevisit.blade.php`
`guidedvisit.blade.php`
`highlights.blade.php`

Simplemente tendremos que añadir el script _model3d.js_, donde se encuentra el método **getNameModel3D**, y definir la variable de las rutas que después usaremos precisamente en dicho script de _javascript_:

![image](https://user-images.githubusercontent.com/94532650/168760399-2c7afbfc-da60-4074-af9a-37e500442f3d.png)

La consulta del nombre en la base de datos se hace en el archivo `FrontendController.php`, ubicado en:

> app/Http/Controllers

El nombre se obtiene a través del método **getName** y con el método _visualizarModelos3D_ le establecemos la ruta que desplegará el modelo, pasándole el nombre que estará asignado al hotspot correspondiente.

![image](https://user-images.githubusercontent.com/94532650/168761031-30c5ab53-f3c1-43fd-bf56-9dc8759876f1.png)

<a name="item6"></a>
## 6. Backend

Al crear el Celia Tour solo había hotspots del tipo texto, salto, video, audio e imágenes. Los modelos 3D es una nueva incorporación y para poder añadirlo a la aplicación hemos tenido que hacer una serie de cambios en la aplicación. En primer lugar, una pequeña modificación en la base de datos. 

En la tabla resources de nuestra bd, en el campo type, se estipulaba el tipo de recurso que se estaba almacenando (imagen, audio, texto, video…). Pero en nuestro caso hemos tenido que añadir otro tipo nuevo: **model3D**.

Como la aplicación ya está en producción, hemos añadido una nueva migración a la aplicación con una sentencia en SQL que modifique este campo y añada el **model3D a la enumeración del campo type**:

![image](https://user-images.githubusercontent.com/94532650/168761728-a3aeec9f-1f64-4d43-b3d2-c0b73b34e415.png)

![image](https://user-images.githubusercontent.com/94532650/168761757-50b65371-641a-48b2-9a58-c866ead56433.png)

Establecido esto simplemente es añadir un nuevo icono que identifique a los modelos 3D del resto de recursos. Lo hacemos en

> resources/views/backend/resources/index.php en las líneas 372, 373 y 396.

Añadimos los botones del hotspot de tipo model3D en:

> resources/views/backend/scene/edit.blade.php en las líneas 71, 216, 285, 331 y 492.

Es interesante prestar especial interés en la **línea 492**, pues para identificar el tipo de recurso que se está desplegando en la escena se utilizó un _switch_ donde cada _case_ corresponde al tipo de recurso que se esté usando. El número usado es para identificar el tipo de recurso que se está utilizando en cada caso (el valor type en la tabla resources, del que hemos hablado anteriormente). En el caso de los modelos 3D se usa el **valor 8** para identificar que el tipo de recurso que estamos usando es el de modelos 3D.

Para establecer que nuestra aplicación pueda subir también archivos de tipo .glb se ha añadido otro condicional ifelse que lo contemple en el controlador **ResouceController**.

> En la ruta app/Http/Controllers en la línea 86.

Solo tendríamos que tener en cuenta también que en la **visita libre, visita guiada y puntos destacados** se nos muestren los hotspot de tipo modelo 3D. Así que simplemente añadimos en el switch de cada script el case 8 con el método que llame a este tipo de recurso:

> resources/views/frontend/ en el archivo `freevisit.blade.php` que se encuentra en la línea 564:

![image](https://user-images.githubusercontent.com/94532650/168761952-4886b90a-5ae2-420b-81d3-dfbb7fa2dad9.png)

En `guidedvisit.blade.php` se encuentra en la línea 738 y en `highlights.blade.php `en la línea 402.

