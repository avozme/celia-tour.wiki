# Añadir Drag & Drop en otras secciones de la aplicación:
Pasos para implementar la funcionalidad de ordenación de elementos por Drag & Drop en otras secciones de la aplicación:
> Ten en cuenta que estos pasos están pensados para una implementación de ordenación de elementos cuando ya estaba implementada la ordenación por flechas, de forma que el objetivo sería, mejorar la ordenación para que se haga por Drag & Drop aprovechando todo el código hecho todo lo posible y quitar las flechas. 

> En caso de que no esté implementada no importa ya que podrías aprovechar bastante estos pasos.

1. En el panel de administración de la aplicación, entra en la sección en la que vayas a implementar el Drag & Drop
1. Para ordenar vamos a usar el método sortable() de jQuery por lo que tienes que comprobar que se esté cargando jQuery (mira la versión de jQuery que use el proyecto y carga esa para evitar problemas)
1. Una vez que está cargado jQuery, hay que cargar también [jquery-ui](https://jqueryui.com/) para que funcione sortable().

> sortable() lo que hace es, permitir el Drag & Drop de elementos, pero solo lo hace visualmente. Mira el ejemplo de la documentación oficial de jquery-ui para entenderlo [ejemplo en la doc oficial](https://jqueryui.com/sortable/)

> Por ejemplo, en el celia-tour se implementaría así: 


`<div class="sortable">Aquí, todo el código html que representa todo lo que es arrastrable</div>`

4. Hay que obtener los ids de los elementos por JavaScript (puedes usar jQuery). Deber de estar puros (1,8,2), solo el número y la coma.

> Los ids de los elementos se guardan en el atributo id de HTML de cada elemento.

5. Para guardar estos ids, lo haremos en un formulario oculto con un input de texto, también oculto.
6. Estos ids se envían por Ajax a la BD.

> Nota: Para pasar los ids del input oculto a la BD tienes que haber creado la ruta en el enrrutador (web.php) y en el controlador correspondiente el método que almacena por Ajax los ids en la base de datos.

> Revisa la ordenación por Drag & Drop en zonas, en escenas de las visitas guiadas y en puntos destacados


