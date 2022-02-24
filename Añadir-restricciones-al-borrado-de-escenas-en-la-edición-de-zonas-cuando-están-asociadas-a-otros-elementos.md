# Restricciones activas en el borrado de escenas por orden:

No se pueden borrar escenas cuando:

1. Tiene hotspots
1. Tiene escenas secundarias
1. Está asociada a una visita guiada
1. Está asociada a un punto destacado

# Añadir más restricciones al borrado de escenas

Sigue los siguientes pasos:

1. Debido a que el borrado de escenas se realiza desde la vista de edición de zonas, tenemos que añadir el modal que mostrará el aviso personalizado que indica que no se pueden borrar escenas debido a que está asociada a algún elemento. Sería el siguiente archivo (resources\views\backend\zone\edit.blade.php)

> Ten en cuenta, que si se pueden borrar escenas desde otra vista de la aplicación, se debe añadir también el modal.

2. Añade al controlador, en este caso (app\Http\Controllers\SceneController.php) un método que compruebe que una escena no está asociada al elemento de la base de datos. 

> Este método recibirá el id de la escena y realizará una consulta a la base de datos para comprobar que una escena concreta no esté asociada a un elementos de la BD. Esta consulta se puede realizar con Laravel o SQL nativo y debe comprobarse en cada caso que la consulta nos de la respuesta deseada.


> **Nota:** Puede que tengas que añadir el modelo del elemento que vayas a comprobar. Por ejemplo si queremos comprobar si hay escenas asociadas a puntos destacados, en (app\Http\Controllers\SceneController.php) añadiremos (`use App\Highlight;`), en el que `Highlight` es el modelo de puntos destacados.

3. El siguiente paso es añadir la ruta al enrutador (routes\web.php), ya que se consultará por Ajax para saber si la escena está asociada a un elemento concreto.

> Revisa como son las rutas de las otras restricciones. Por ejemplo la de puntos destacados es así: `Route::post('scene/{id}/checkHighlights', 'SceneController@checkHighlights')->name("scene.checkHighlights");`

4. Ahora tendrás que hacer la llamada de una función JavaScript, que en este caso, está en (resources\views\backend\zone\edit.blade.php), que aunque no parece un buen lugar, para que esté ahí, no nos hemos centrado en la refactorización de código, por lo que lo hemos hecho siguiendo el hilo de los anteriores desarrolladores. Esta llamada a la función se hará desde el archivo .js (public\js\zone\zoneEdit.js) en el que llegará un número que indicará el número de relaciones que tiene la escena con el elemento que estamos comprobando. La lógica será la siguiente: si el número es 0, siginifica que no hay ninguna coincidencia y a su vez implica que la escena no está asociada a ningún elemento, por ello podemos borrar la escena. Si el número no es 0, la escena está asociada a algún elemento por lo que se cancela el borrado de la escena.


> **Nota importante:** El lugar donde se encuentra declarada la función que realizará la consulta Ajax a la base de datos es, en la vista (resources\views\backend\zone\edit.blade.php). Como hemos mencianado antes, se podría poner en otro sitio mejor pero de momento se ha puesto en la vista, ya tu decides si refactorizas el código o sigues avanzando.

***

> En este caso, hicimos un commit compacto, añadiendo la restricción de escenas asociadas a puntos destacados. Te dejamos por aquí el enlace: [Restricción añadida: No se puede borrar una escena que esté asociada a un punto destacado](https://github.com/avozme/celia-tour/commit/db05e16d9b26f6e65948f5d6933517db8955fb3a)

> Esperamos que te sirva :)

