================================================================
TEMA 2: GESTIÓN DE PRODUCTOS, CLIENTES Y PROVEEDORES
================================================================

En este capítulo se explica cómo dar de alta productos, clientes y proveedores,
crear listas de materiales y reglas de reabastecimiento, fijar los niveles de
inventario y realizar búsquedas y filtros.

Alta de productos
=================

Para dar de alta un producto, abra la aplicación **FABRICACIÓN** desde el
selector de aplicaciones y, en el menú **PRODUCTOS** de la barra superior, elija
el submenú **PRODUCTOS**. A continuación pulse el botón **NUEVO**, situado en la
parte superior izquierda.

La parte principal del formulario está formada por los siguientes elementos
(véase figura 2):

* **NOMBRE DEL PRODUCTO**: denominación con la que el producto aparecerá en
  pedidos de venta, facturas y demás documentos.
* **PUEDE SER VENDIDO**: indica si el producto puede seleccionarse en un pedido
  de venta.
* **PUEDE SER COMPRADO**: indica si el producto puede seleccionarse en la línea
  de un pedido de compra, es decir, si la empresa puede adquirirlo directamente.
* **SE PUEDE RECURRIR**: indica si el producto se factura de forma periódica
  mediante una suscripción. Solo aparece cuando la aplicación Suscripciones está
  instalada.

.. figure:: figura_002.png
   :alt: Formulario de alta de los productos

   Figura 2. Formulario de alta de los productos. Fuente: elaboración propia a
   partir de Odoo 19 Enterprise.

En la parte superior derecha figura una serie de **botones inteligentes** que
completan la información de cada producto:

* **EN MANO**: muestra el stock disponible y permite consultar el detalle de las
  cantidades por ubicación. Desde él se accede también a la opción **ACTUALIZAR
  CANTIDAD**, que registra un ajuste de inventario.
* **PRONOSTICADO**: muestra la previsión de existencias teniendo en cuenta las
  entradas y salidas planificadas.
* **REGLAS DE REORDENAMIENTO** —o **MÍN / MÁX**, si ya existen reglas
  definidas—: permite establecer las condiciones del reabastecimiento
  automático.
* **LISTA DE MATERIALES**: da acceso a la lista de materiales de fabricación
  asociada al producto.
* **FABRICADO**, **COMPRADO** y **VENDIDO**: muestran, respectivamente, las
  órdenes de fabricación, las compras y las ventas del producto.
* **HISTORIAL DE MOVIMIENTOS**: recoge los movimientos del producto entre las
  distintas ubicaciones. Sustituye al antiguo botón **TRAZABILIDAD**.

El menú de engranaje situado junto al nombre del producto contiene, entre otras,
la opción **ARCHIVAR**, que reemplaza a la antigua casilla **ACTIVO** y permite
retirar un producto del uso corriente sin eliminarlo.

La pestaña **INFORMACIÓN GENERAL** reúne los datos principales:

* **TIPO DE PRODUCTO**: puede ser **BIENES**, para objetos tangibles;
  **SERVICIO**, para prestaciones inmateriales; o **COMBO**, para agrupaciones
  de bienes y servicios que se venden conjuntamente.
* **RASTREAR INVENTARIO**: casilla que determina si Odoo lleva el seguimiento de
  las existencias. Solo está disponible para los productos de tipo **BIENES**.
* **REFERENCIA INTERNA**: código opcional que facilita la identificación interna
  del producto.
* **CÓDIGO DE BARRAS**: permite incluir el código de barras del producto, por
  ejemplo en formato EAN13.
* **CATEGORÍA DE PRODUCTO**: asigna una familia de productos para el control
  interno.
* **PRECIO DE VENTA**: precio base a partir del cual se calcula el importe que
  pagarán los clientes.
* **COSTE**: coste unitario del producto. Sirve para calcular los márgenes, para
  valorar el stock en contabilidad y como precio de referencia en los pedidos de
  compra.
* **POLÍTICA DE CONTROL DE FACTURAS**: cuando el producto se compra, determina
  si la factura del proveedor se basa en las cantidades pedidas o en las
  recibidas.

.. important::
   Este es el cambio más relevante respecto a versiones anteriores. Hasta Odoo
   17 los productos se clasificaban en *almacenable*, *consumible* y *servicio*.
   Desde Odoo 18, un antiguo producto **almacenable** equivale a uno de tipo
   **BIENES** con la casilla **RASTREAR INVENTARIO** marcada, mientras que un
   antiguo **consumible** equivale a un producto de tipo **BIENES** con dicha
   casilla desmarcada. Solo los productos con inventario rastreado activan las
   reglas de reabastecimiento y generan de forma automática órdenes de compra o
   de fabricación; por ello, en las prácticas de este manual todos los productos
   y componentes deben configurarse como **BIENES** con **RASTREAR INVENTARIO**
   activado.

El formulario cuenta además con varias pestañas vinculadas a otras aplicaciones
del ERP, entre las que destacan **VENTAS**, **COMERCIO ELECTRÓNICO**,
**COMPRA**, **INVENTARIO**, **CONTABILIDAD** y **ATRIBUTOS Y VARIANTES**. Su
disponibilidad depende de la configuración de cada instalación. La pestaña
**INVENTARIO**, por ejemplo, presenta las siguientes opciones:

* **RUTAS**: determinan la forma de obtención del producto, ya sea por
  fabricación propia (**FABRICAR**), por compra a proveedores (**COMPRAR**) o
  bajo pedido (**REABASTECER SOBRE PEDIDO (MTO)**).
* **PESO** y **VOLUMEN**: magnitudes del producto sin considerar el embalaje.
* **PLAZO DE ENTREGA DEL CLIENTE** y **TIEMPO DE ENTREGA DE FABRICACIÓN**: días
  necesarios para servir o para producir el artículo. En versiones anteriores el
  plazo de entrega se configuraba dentro de la propia regla de reabastecimiento.

Los proveedores que suministran el producto, junto con su plazo de entrega y la
cantidad mínima exigida, se configuran en la pestaña **COMPRA**.

.. note::
   En Odoo 19 no existe el botón **GUARDAR**. Al modificar cualquier campo
   aparece en la barra de navegación el icono de **nube**, que almacena la
   información; el icono de **flecha circular** situado junto a él descarta los
   cambios.

Una vez introducidos los productos y sus características, puede consultarlos de
nuevo en **FABRICACIÓN ‣ PRODUCTOS ‣ PRODUCTOS**, tal y como muestra la figura 3.

.. figure:: figura_003.png
   :alt: Listado de productos introducidos en el sistema

   Figura 3. Listado de productos introducidos en el sistema. Fuente:
   elaboración propia a partir de Odoo 19 Enterprise.

Lista de materiales
-------------------

La lista de materiales representa la estructura que forman un producto final y
todos sus componentes, detallados por cantidades. Pueden crearse listas
complejas, con varios niveles de componentes y subcomponentes.

Para dar de alta una lista de materiales, abra la aplicación **FABRICACIÓN** y
seleccione el submenú **LISTAS DE MATERIALES**, situado dentro del menú
**PRODUCTOS**. Después pulse **NUEVO**.

Los campos principales que debe completar son:

* **PRODUCTO**: aquel al que pertenece la lista de materiales.
* **CANTIDAD**: número de productos finales que produce la lista.
* **REFERENCIA**: código interno que la identifica.
* **TIPO DE LDM**: determina si se trata de una lista de materiales normal
  (**FABRICAR ESTE PRODUCTO**) o de una lista fantasma (**KIT**). Esta última
  hace que, al procesar un pedido de venta, el albarán recoja los componentes en
  lugar del producto terminado.

La pestaña **COMPONENTES** permite introducir los distintos componentes y sus
cantidades mediante el enlace **AGREGAR UNA LÍNEA**. Guarde después con el icono
de nube.

La figura 4 muestra un ejemplo de formulario de alta de lista de materiales.

.. figure:: figura_004.png
   :alt: Ejemplo de formulario de alta de lista de materiales

   Figura 4. Ejemplo de formulario de alta de lista de materiales. Fuente:
   elaboración propia a partir de Odoo 19 Enterprise.

Las listas creadas se consultan desde **FABRICACIÓN ‣ PRODUCTOS ‣ LISTAS DE
MATERIALES**, tal y como muestra la figura 5.

.. figure:: figura_005.png
   :alt: Listado de listas de materiales introducidas en el sistema

   Figura 5. Listado de listas de materiales introducidas en el sistema. Fuente:
   elaboración propia a partir de Odoo 19 Enterprise.

Para visualizar su estructura, abra la lista de materiales y pulse el botón
inteligente **ESTRUCTURA Y COSTE**, situado en la parte superior del formulario.
También puede marcarla en la vista de lista y emplear la opción **ESTRUCTURA DE
LA LDM** del menú **IMPRIMIR**.

A) Reglas de reabastecimiento o punto de pedido
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

La regla de reabastecimiento, o punto de pedido (véase figura 6), hace que el
sistema genere automáticamente un pedido de compra —o una orden de
fabricación— cuando detecta que el stock de un producto ha descendido hasta un
límite preestablecido.

Para definirlas, abra la aplicación **INVENTARIO** y, en el menú
**OPERACIONES**, seleccione **REABASTECIMIENTO**.

Una vez en el listado, pulse **NUEVO** y cumplimente los campos principales:

* **PRODUCTO**: artículo al que se aplica la regla.
* **UBICACIÓN**: almacén o ubicación afectados.
* **CANTIDAD MÍNIMA**: nivel de existencias por debajo del cual se emite la
  orden automática.
* **CANTIDAD MÁXIMA**: nivel hasta el que el sistema repone. Cuando el
  inventario cae por debajo de la cantidad mínima, la orden se dimensiona para
  que el stock resultante alcance esta cifra sin rebasarla.
* **MÚLTIPLO DE LA CANTIDAD**: la cantidad solicitada será siempre múltiplo de
  este número.
* **RUTA**: determina si el reabastecimiento se resuelve mediante compra o
  mediante fabricación, cuando el producto admite ambas posibilidades.

.. note::
   El campo **PLAZO DE ENTREGA** ya no forma parte de la regla de
   reabastecimiento. En Odoo 19 los plazos se configuran en la ficha del
   producto: el de fabricación, en la pestaña **INVENTARIO**; el de cada
   proveedor, en la pestaña **COMPRA**.

Para retirar una regla que ya no se necesite, utilice el menú de tres puntos
situado al final de la línea y elija **ARCHIVAR**. Los cambios se almacenan con
el icono de nube.

.. figure:: figura_006.png
   :alt: Formulario de creación de reglas de reabastecimiento

   Figura 6. Formulario para la creación de reglas de reabastecimiento. Fuente:
   elaboración propia a partir de Odoo 19 Enterprise.

Las reglas ya introducidas se consultan en **INVENTARIO ‣ OPERACIONES ‣
REABASTECIMIENTO** o, para un producto concreto, desde el botón inteligente
**MÍN / MÁX** de su ficha.

B) Niveles de inventario
^^^^^^^^^^^^^^^^^^^^^^^^

La forma más sencilla de fijar los niveles de inventario es hacerlo desde la
ficha del producto, a la que se accede en **FABRICACIÓN ‣ PRODUCTOS ‣
PRODUCTOS** pulsando sobre el artículo elegido.

Una vez abierta la ficha, pulse el botón inteligente **EN MANO**. En la pantalla
de ajuste de inventario que se abre, cumplimente la columna **CANTIDAD CONTADA**
y pulse **APLICAR**, tal y como detalla la figura 7.

.. figure:: figura_007.png
   :alt: Opción disponible para actualizar el nivel de inventario de un producto

   Figura 7. Opción disponible para actualizar el nivel de inventario de un
   producto. Fuente: elaboración propia a partir de Odoo 19 Enterprise.

.. note::
   El mismo ajuste puede realizarse de forma masiva desde **INVENTARIO ‣
   OPERACIONES ‣ AJUSTES FÍSICOS DE INVENTARIO**, opción recomendable cuando hay
   que inicializar el stock de todo el catálogo.

Tras introducir los datos, el listado de productos y componentes queda como
muestra la figura 8.

.. figure:: figura_008.png
   :alt: Listado de productos y componentes tras actualizar su stock físico

   Figura 8. Listado de productos y componentes tras la actualización de su
   stock físico. Fuente: elaboración propia a partir de Odoo 19 Enterprise.

Alta de clientes
================

Para dar de alta a un cliente, abra la aplicación **VENTAS** y seleccione el
submenú **CLIENTES**, dentro del menú **ÓRDENES**. En la nueva pantalla pulse
**NUEVO**. Lo primero que debe determinarse es el tipo de cliente: si se trata de
una persona física, con o sin actividad económica, o de una organización con
personalidad jurídica (véase figura 9).

.. figure:: figura_009.png
   :alt: Formulario de alta de clientes

   Figura 9. Formulario de alta de clientes. Fuente: elaboración propia a partir
   de Odoo 19 Enterprise.

En el ejemplo se elige la opción **COMPAÑÍA**. Si se optara por una persona
física, aparecerían dos campos adicionales: puesto de trabajo y título.

Los campos principales del formulario de una compañía son:

* **NOMBRE**: razón social del cliente.
* **DIRECCIÓN**: domicilio del cliente.
* **NIF**: número de identificación fiscal, imprescindible para la facturación.
* **SITIO WEB**: dirección de su página web.
* **ETIQUETAS**: palabras clave que permiten organizar y filtrar los contactos.
* **TELÉFONO** y **MÓVIL**.
* **CORREO ELECTRÓNICO**: dirección principal de la empresa cliente.
* **IDIOMA**: lengua preferida del cliente. Si el idioma está instalado en el
  ERP, los documentos asociados se imprimirán en él.

En la parte superior derecha aparecen los siguientes botones inteligentes:

* **FACTURADO**: muestra el importe facturado al cliente y las facturas
  emitidas.
* **VENTAS**: recoge el valor de los presupuestos elaborados y de los pedidos
  realizados.
* **CONTACTOS Y DIRECCIONES**: reúne las personas de contacto y las direcciones
  alternativas de facturación y entrega.

La opción **ARCHIVAR**, disponible en el menú de engranaje situado junto al
nombre del contacto, sustituye a la antigua casilla **ACTIVO** y permite retirar
un cliente sin borrar su histórico.

La pestaña **NOTAS INTERNAS** admite cualquier información de uso interno en
formato libre. Recuerde guardar los datos con el icono de nube.

Alta de proveedores
===================

Para dar de alta a un proveedor, abra la aplicación **COMPRA** y seleccione el
submenú **PROVEEDORES**, dentro del menú **ÓRDENES**. En la nueva pantalla pulse
**NUEVO**. Al igual que ocurre con los clientes, el primer dato relevante es el
tipo de proveedor: persona física con actividad económica o compañía con
personalidad jurídica. El campo correspondiente se sitúa en la parte superior de
la pantalla, tal y como destaca la figura 10.

.. figure:: figura_010.png
   :alt: Formulario de alta de proveedores

   Figura 10. Formulario de alta de proveedores. Fuente: elaboración propia a
   partir de Odoo 19 Enterprise.

Se opta de nuevo por **COMPAÑÍA**, cuyos campos coinciden con los descritos para
los clientes.

En la parte superior derecha figuran estos botones inteligentes:

* **FACTURAS DE PROVEEDOR**: muestra el importe acumulado de las facturas
  emitidas por el proveedor.
* **COMPRAS**: recoge el valor de las órdenes de compra acumuladas.

Como en el caso de los clientes, la pestaña **NOTAS INTERNAS** permite añadir
información de uso interno, y los datos se almacenan con el icono de nube.

Para cerrar el proceso conviene relacionar cada componente con el proveedor que
lo suministra, lo que facilitará la creación de órdenes de reabastecimiento y de
compra. Acceda a **FABRICACIÓN ‣ PRODUCTOS ‣ PRODUCTOS** y seleccione uno de los
artículos del listado. En su ficha, abra directamente la pestaña **COMPRA** y
pulse **AGREGAR UNA LÍNEA** para introducir el proveedor, el precio, la cantidad
mínima y el plazo de entrega, tal y como muestra la figura 11.

.. figure:: figura_011.png
   :alt: Asignación de un proveedor en la pestaña Compra de un componente

   Figura 11. Asignación de un proveedor en la pestaña Compra de un componente.
   Fuente: elaboración propia a partir de Odoo 19 Enterprise.

Realización de búsquedas y aplicación de filtros
================================================

Para practicar con los filtros, abra por ejemplo **VENTAS ‣ PRODUCTOS ‣
PRODUCTOS**. Esta pantalla aplica por defecto el filtro **PUEDE SER VENDIDO**,
visible en la barra de búsqueda (véase figura 12).

.. figure:: figura_012.png
   :alt: Búsqueda y filtro

   Figura 12. Búsqueda y filtro. Fuente: elaboración propia a partir de Odoo 19
   Enterprise.

Al pulsar el aspa (✕) del filtro **PUEDE SER VENDIDO**, este desaparece y se
muestran todos los productos y componentes de la empresa, tal como recoge la
figura 13.

.. figure:: figura_013.png
   :alt: Listado de productos y componentes sin filtros

   Figura 13. Listado de productos y componentes sin filtros. Fuente:
   elaboración propia a partir de Odoo 19 Enterprise.

La herramienta permite aplicar cuantos filtros se consideren oportunos. Para
ello, pulse la flecha desplegable situada en el extremo derecho de la barra de
búsqueda: se abre entonces un panel con tres columnas, **FILTROS**, **AGRUPAR
POR** y **FAVORITOS** (véase figura 14).

.. figure:: figura_014.png
   :alt: Panel de filtros, agrupaciones y favoritos

   Figura 14. Panel de filtros, agrupaciones y favoritos. Fuente: elaboración
   propia a partir de Odoo 19 Enterprise.

La columna **FILTROS** ofrece distintas opciones para acotar los resultados. Al
elegir **PRODUCTOS DISPONIBLES**, por ejemplo, solo se muestran los artículos con
existencias.

La opción **AÑADIR FILTRO PERSONALIZADO**, al final de esa misma columna, permite
definir condiciones específicas. Al pulsarla se abre un editor en el que se
seleccionan el campo, el operador y el valor buscado; varias condiciones pueden
encadenarse mediante los conectores **todos** y **cualquiera** (véase figura 15).

.. figure:: figura_015.png
   :alt: Aplicación de filtro personalizado

   Figura 15. Aplicación de un filtro personalizado. Fuente: elaboración propia
   a partir de Odoo 19 Enterprise.

Los filtros se desactivan pulsando sus respectivas aspas (✕). También es posible
escribir directamente en la barra de búsqueda para filtrar por una palabra
concreta; el sistema propone entonces sobre qué campo aplicar la búsqueda.

Las combinaciones de filtros y agrupaciones de uso frecuente pueden almacenarse
desde la columna **FAVORITOS**, opción **GUARDAR BÚSQUEDA ACTUAL**.

Vistas de Odoo
==============

Odoo puede mostrar la información de cada menú desde distintas vistas:

* **LISTA**: relación de elementos, adecuada para el trabajo masivo y la edición
  en línea.
* **KANBAN**: tarjetas agrupadas por columnas.
* **GRÁFICO**: representación en barras, líneas o sectores.
* **TABLA DINÁMICA**: análisis multidimensional de los datos.
* **CALENDARIO**, **COHORTE** y **ACTIVIDAD**: disponibles en aquellos modelos
  que manejan fechas o actividades planificadas.

Para cambiar de vista, pulse el icono correspondiente en la parte superior
derecha de la pantalla (véase figura 16). No todas las vistas están disponibles
en todos los menús.

.. figure:: figura_016.png
   :alt: Selector de vistas de Odoo

   Figura 16. Selector de vistas de Odoo. Fuente: elaboración propia a partir de
   Odoo 19 Enterprise.
