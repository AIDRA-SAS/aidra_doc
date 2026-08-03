================================================================
TEMA 2: GESTIÓN DE PRODUCTOS, CLIENTES Y PROVEEDORES
================================================================

En este capítulo se muestra cómo dar de alta productos, clientes y proveedores,
crear listas de materiales y puntos de pedido, asignar niveles de inventario y
realizar búsquedas y filtros.

Alta de productos
=================

Para dar de alta un producto, se debe seleccionar el módulo **FABRICACIÓN** en
la pantalla inicial del ERP y luego pulsar sobre el submenú **PRODUCTOS**, que
se encuentra dentro del menú **DATOS PRINCIPALES** de la parte superior.
Posteriormente, se debe pulsar **CREAR**.

La pantalla principal está formada por (véase figura 2):

* **Campo NOMBRE DEL PRODUCTO**: que describe el nombre del producto que
  aparecerá en pedidos de venta, facturas y formularios en los que se presenta
  el producto.
* **Opción PUEDE SER VENDIDO**: indica si el producto puede ser seleccionado en
  un pedido de venta.
* **Opción PUEDE SER COMPRADO**: indica si el producto puede ser seleccionado
  en una línea de un pedido de compra, es decir, que puede ser directamente
  adquirido por la empresa.

.. figure:: figura_002.png
   :alt: Formulario de alta de los productos

   Figura 2. Formulario de alta de los productos. Fuente: www.odoo.es

En la parte superior derecha aparece una serie adicional de botones
complementarios a la información de cada producto, tales como:

* **ACTIVO**: permite intercambiar el estado de activo o inactivo de un producto
  en el ERP.
* **STOCK FÍSICO**: muestra el stock disponible del producto; se puede, a través
  de la selección del botón, acceder al listado de los movimientos de stock que
  ha tenido en el pasado. Para volver al formulario de producto debe pulsar sobre
  el nombre del producto.
* **PREVISTO**: permite visualizar la previsión de los niveles de existencias.
* **TRAZABILIDAD**: permite visualizar los movimientos seguidos por el producto
  a través de las distintas ubicaciones.
* **REGLAS DE ABASTECIMIENTO**: permite introducir reglas para controlar el
  abastecimiento.
* **LISTA DE MATERIALES**: permite crear una lista de materiales de fabricación
  asociada al producto.
* **FABRICACIÓN**: permite visualizar y crear las órdenes de fabricación
  asociadas al producto.
* **COMPRAS**: permite visualizar las compras realizadas del producto.
* **VENTAS**: permite visualizar las ventas realizadas del producto.

Por otra parte, desde la pestaña **INFORMACIÓN GENERAL** del formulario de
producto se pueden modificar ciertos datos principales del producto como:

* **TIPO DE PRODUCTO**: se puede elegir entre: a) productos almacenables ―para
  los que se gestiona el stock, es decir, el módulo INVENTARIO―; b) productos
  consumibles ―para los que no se gestiona este stock―; y c) servicios que
  proporciona la empresa.
* **REFERENCIA INTERNA**: permite de manera opcional introducir un código al
  producto para mejorar su identificación interna.
* **CÓDIGO DE BARRAS**: permite la inclusión de un código de barras del producto
  (EAN13).
* **CATEGORÍA INTERNA**: permite asignar una categoría o familia de productos
  para el control interno de los mismos.
* **PRECIO DE VENTA**: representa el precio base para calcular el precio que
  pagarán los clientes por el producto.
* **COSTE**: permite indicar el coste en unidades monetarias del producto para
  facilitar el cálculo de los márgenes de beneficios existentes con el mismo.
  Este valor también es utilizado para valorar en contabilidad el stock estándar
  y como precio base en los pedidos de compra.
* **CONTROL DE FACTURAS COMPRADAS**: en caso de que el producto se pueda
  comprar, esta opción permite controlar el inventario de los pedidos recibidos
  de compra del producto.

El formulario de alta de productos cuenta con varias pestañas adicionales,
relacionadas con otros módulos del ERP, entre las que cabe destacar: **VENTAS**,
**COMERCIO ELECTRÓNICO**, **COMPRAS**, **INVENTARIO** o **CONTABILIDAD**. La
disponibilidad de estas opciones depende de la configuración de cada ERP. A modo
de ejemplo, en el caso analizado, al abrir la pestaña **INVENTARIO**, esta
presenta las siguientes opciones:

* **RUTAS**: determina la forma de obtención del producto, bien por fabricación
  propia (**FABRICAR**), por compra a proveedores (**COMPRAR**), u obtención
  bajo pedido (**BAJO PEDIDO**).
* **PESO**: indica el peso en kilogramos del producto sin tener en cuenta el
  empaquetado.
* **VOLUMEN**: indica el volumen del producto en metros cuadrados sin tener en
  cuenta el empaquetado.
* **PROVEEDORES**: hace referencia a aquellos proveedores que suministran el
  producto; indicando el tiempo de entrega y la cantidad mínima que estos
  exigen.

.. note::
   Recuerde pulsar el botón **GUARDAR** situado en la parte superior izquierda
   para almacenar en el sistema la información sobre el producto introducido.

Una vez introducidos todos los productos deseados y sus características básicas,
se puede acceder a ellos pulsando en el enlace superior **FABRICACIÓN**, botón
**DATOS PRINCIPALES**, seleccionando la opción **PRODUCTOS** en el desplegable
tal y como se muestra en la siguiente figura 3.

.. figure:: figura_003.png
   :alt: Listado de productos introducidos en el sistema

   Figura 3. Listado de productos introducidos en el sistema. Fuente: www.odoo.es

Lista de materiales
-------------------

Las listas de materiales representan la estructura que forman los productos
finales y todos sus componentes, detallados por cantidades. Pueden crearse
incluso listas de materiales complejas de varios niveles de componentes y
subcomponentes.

Para dar de alta una lista de materiales se debe pulsar en el menú superior
**FABRICACIÓN** y luego pulsar sobre el submenú **LISTA DE MATERIALES**,
emplazado dentro del menú **DATOS PRINCIPALES** de la parte superior. Luego,
deberá pulsar sobre el botón **CREAR**.

Los campos principales que debe completar en la lista de materiales son:

* **PRODUCTO**: al que pertenece la lista de materiales.
* **CANTIDAD**: de productos finales que forman la lista de materiales.
* **REFERENCIA**: código interno para identificar la lista de materiales.
* **TIPO DE LDM**: indicación al sistema para crear una lista de materiales
  normal (opción **FABRICAR ESTE PRODUCTO**) o una lista de materiales fantasma
  (opción **ENVIAR ESTE PRODUCTO COMO CONJUNTO DE COMPONENTES ―KIT―**), la que
  permite, al procesar un pedido de venta, incluir en el albarán los componentes
  de la lista de materiales, en lugar del producto terminado.

La pestaña **COMPONENTES** del formulario permite introducir los diferentes
componentes y la cantidad de los mismos a través de la opción **AÑADIR UN
ELEMENTO**. Una vez introducida esta información, se debe pulsar la opción
**GUARDAR** de la parte superior izquierda.

La figura 4 muestra un ejemplo de un formulario de alta de lista de materiales.

.. figure:: figura_004.png
   :alt: Ejemplo de formulario de alta de lista de materiales

   Figura 4. Ejemplo de formulario de alta de lista de materiales. Fuente: www.odoo.es

Una vez introducidas las diferentes listas de materiales, se puede acceder a las
mismas desde el menú superior **FABRICACIÓN**, opción **LISTA DE MATERIALES**,
tal y como muestra la imagen siguiente (véase figura 5).

.. figure:: figura_005.png
   :alt: Listado de listas de materiales introducidas en el sistema

   Figura 5. Listado de listas de materiales introducidas en el sistema. Fuente: www.odoo.es

Si se desea visualizar su estructura se debe seleccionar la lista de materiales
concreta marcando la casilla que aparece a su izquierda y pulsar sobre la opción
**ESTRUCTURA DE LA LDM** que aparece en el menú central **IMPRIMIR**.

A) Punto de pedido o reglas de reabastecimiento
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

La opción de punto de pedido o regla de abastecimiento (véase figura 6) permite
forzar al sistema, cuando este detecte que el stock de un determinado producto
haya disminuido hasta un límite preestablecido, de manera que se genere
automáticamente un pedido de compra del producto al proveedor por una cantidad
determinada.

Para acceder a la introducción de las reglas de reabastecimiento se debe
seleccionar el módulo **INVENTARIO** y pulsar la opción **REGLAS DE
REABASTECIMIENTO**, en el submenú superior dentro del apartado **DATOS
PRINCIPALES**.

Una vez en el listado de reglas de reabastecimiento asociadas al producto, se
debe pulsar la opción **CREAR**, situada en la parte superior izquierda para
introducir una nueva regla de abastecimiento, rellenando los siguientes campos
principales:

* **NOMBRE**: denominación del punto de pedido generado automáticamente por el
  sistema, por lo que no es necesario rellenarlo por el usuario.
* **PRODUCTO**: indicación del producto.
* **CANTIDAD MÍNIMA**: por la que se emite una orden automática de compra.
* **CANTIDAD MÁXIMA**: cuando el nivel de inventario es menor que la cantidad
  mínima, el sistema realizará un pedido para que el stock remanente junto con
  la cantidad solicitada en el pedido se ajustará a esta cantidad máxima, sin
  rebasarla nunca.
* **MÚLTIPLO DE LA CANTIDAD**: la cantidad de abastecimiento será siempre
  múltiplo de este número.
* **PLAZO DE ENTREGA**: número de días antes de que el punto de pedido sea
  generado para recibir los productos o para pedirlos al proveedor.

Por otra parte, en la parte superior derecha aparecen las dos opciones
siguientes:

* **ACTIVO**: indica si la regla de abastecimiento está activa.
* **ABASTECIMIENTO**: permite gestionar ―crear y modificar― abastecimientos
  relacionados con el producto.

Se debe pulsar el botón **GUARDAR** para almacenar todos los datos introducidos.

.. figure:: figura_006.png
   :alt: Formulario para la creación de puntos de pedido

   Figura 6. Formulario para la creación de puntos de pedido. Fuente: www.odoo.es

Una vez introducidas en el sistema todas las reglas de reabastecimiento se puede
acceder a estas a través del menú superior **INVENTARIO**, **DATOS
PRINCIPALES**, **REGLAS DE ABASTECIMIENTO**.

B) Niveles de inventario
^^^^^^^^^^^^^^^^^^^^^^^^

La forma más fácil de introducir los niveles de inventario es mediante la
edición de los datos por modificar, desde la vista Formulario, a la que se puede
acceder a través del módulo fabricación menú **DATOS PRINCIPALES**,
**PRODUCTOS** y posteriormente se debe pulsar sobre el producto elegido.

Una vez se accede al producto deseado, se debe pulsar sobre el botón situado en
la parte superior denominado **ACTUALIZA CANTIDAD DE STOCK FÍSICO**, tal y como
se detalla en la siguiente figura 7.

.. figure:: figura_007.png
   :alt: Opción disponible para actualizar el nivel de inventario de un producto

   Figura 7. Opción disponible para actualizar el nivel de inventario de un producto. Fuente: www.odoo.es

Tras la introducción de datos, el listado de productos/componentes queda tal y
como se muestra en la figura 8.

.. figure:: figura_008.png
   :alt: Listado de productos/componentes tras la actualización de su stock físico

   Figura 8. Listado de productos/componentes tras la actualización de su stock físico. Fuente: www.odoo.es

Alta de clientes
================

Para dar de alta a los clientes se debe ir al módulo **VENTAS** y luego pulsar
sobre el menú **PEDIDOS**, submenú **CLIENTES** de la parte superior. En la
nueva pantalla se debe pulsar el botón **CREAR** para proceder a dar de alta a
un nuevo cliente. En el formulario de alta de clientes se debe perfilar el tipo
de cliente; en concreto, si el recién registrado se trata de un cliente
individual con o sin actividad económica o, por otra parte, se trata de una
organización, es decir, entidades con personalidad jurídica (véase figura 9).

.. figure:: figura_009.png
   :alt: Formulario de alta de clientes

   Figura 9. Formulario de alta de clientes. Fuente: www.odoo.es

En el ejemplo actual, se elige la opción **COMPAÑÍA**. Para el caso de las
empresas individuales, se muestran dos campos más por introducir: Puesto de
trabajo y Título.

Los campos principales mostrados en el formulario de alta de cliente del tipo
Compañías son:

* **NOMBRE**: razón social del cliente.
* **DIRECCIÓN**: dirección física del cliente.
* **SITIO WEB**: URL del sitio web del cliente.
* **ETIQUETAS**: palabras clave que permiten organizar y filtrar a los clientes.
* **TELÉFONO**: número de teléfono del cliente.
* **MÓVIL**: número de móvil del cliente.
* **CORREO ELECTRÓNICO**: correo electrónico principal de la empresa cliente.
* **IDIOMA**: idioma de preferencia del cliente. Si el idioma seleccionado está
  introducido en el ERP, todos los documentos asociados con el cliente se
  imprimirán en este idioma.

Por otra parte, en la parte superior derecha aparecen las tres opciones
siguientes:

* **ACTIVO**: indica si el cliente está activo.
* **FACTURADO**: permite visualizar el importe facturado al cliente, así como
  las facturas expedidas.
* **VENTAS**: indican el valor de los presupuestos elaborados y los pedidos
  realizados por el cliente.

A título informativo interno, la pestaña **NOTAS INTERNAS** permite añadir, en
formato texto, la información que se considere del cliente. Al igual que en los
formularios anteriores, para almacenar los datos introducidos se debe pulsar el
botón **GUARDAR** situado en la parte superior izquierda de la pantalla.

Alta de proveedores
===================

Para dar de alta a los proveedores, debe ir al módulo de **COMPRAS**, menú
**COMPRA**, submenú **PROVEEDORES** de la parte superior. En la nueva pantalla
se deberá pulsar el botón **CREAR**. Al igual que para el caso de los clientes,
el primer dato importante por introducir es el de tipo de proveedor; esto es, si
se trata de un proveedor individual con actividad económica o, por otra parte,
se trata de una compañía, es decir, entidades con personalidad jurídica. El
campo mostrado para ello es el que se indica en la parte superior de la pantalla,
tal y como se destaca en la siguiente figura 10.

.. figure:: figura_010.png
   :alt: Formulario de alta de proveedores

   Figura 10. Formulario de alta de proveedores. Fuente: www.odoo.es

Se optará de nuevo por la opción **COMPAÑÍA**, que tiene los mismos campos que
los explicados para clientes, pero en este caso para el proveedor.

Por otro lado, en la parte superior derecha aparecen las opciones siguientes:

* **ACTIVO**: indica si el proveedor está activo.
* **FACTURAS DE PROVEEDOR**: permite visualizar el importe acumulado de las
  facturas de compra emitidas por el proveedor.
* **COMPRAS**: indica el valor de las órdenes de compra acumuladas del
  proveedor.

A título informativo interno, la pestaña **NOTAS INTERNAS** permite añadir, en
formato texto, la información que se considere del proveedor. Al igual que en
los formularios anteriores, para almacenar los datos introducidos se deberá
pulsar el botón **GUARDAR** situado en la parte superior izquierda de la
pantalla.

Para finalizar el proceso de gestión de proveedores, se debe relacionar cada
componente introducido en el sistema con el proveedor que se encargará del
suministro, con el objetivo de facilitar la creación de órdenes de
reabastecimiento y de compra. Para ello se debe seleccionar en el módulo
**FABRICACIÓN**, menú **DATOS PRINCIPALES**, **PRODUCTOS**. Tras aparecer el
listado de componentes y productos de la empresa, se deberá proceder a
seleccionar uno de ellos. En el formulario de producto se debe pulsar sobre el
botón **EDITAR** y seleccionar la pestaña **COMPRA**, tal y como se muestra en
la figura 11.

.. figure:: figura_011.png
   :alt: Edición de un componente para la asignación de un proveedor

   Figura 11. Edición de un componente para la asignación de un proveedor. Fuente: www.odoo.es

Realización de búsquedas y aplicación de filtros
================================================

Para aplicar esta opción se debe ir, por ejemplo, al módulo de **VENTAS**,
submenú **PRODUCTOS** de la parte superior. Los resultados de esta acción se han
configurado para que se aplique un filtro por defecto: **PUEDE SER VENDIDO**.
Este se observa en la siguiente figura 12.

.. figure:: figura_012.png
   :alt: Búsqueda y filtro

   Figura 12. Búsqueda y filtro. Fuente: www.odoo.es

Seleccionado el signo con forma de X del filtro **PUEDE SER VENDIDO**, este se
elimina y ya aparecen todos los productos/componentes de su empresa, tal como se
muestra en la figura 13.

.. figure:: figura_013.png
   :alt: Listado de productos/componentes sin filtros

   Figura 13. Listado de productos/componentes sin filtros. Fuente: www.odoo.es

De la misma manera, la herramienta permite aplicar los filtros que se considere
oportuno. Para ello, pulse el botón con forma de lupa situado en el cuadro de
filtro. Aparecerán diversos botones nuevos con los que se pueden aplicar nuevos
filtros. La figura 14 muestra estas opciones.

.. figure:: figura_014.png
   :alt: Opciones de aplicación de filtros

   Figura 14. Opciones de aplicación de filtros. Fuente: www.odoo.es

Pulsando el botón de **FILTROS** se despliegan diferentes opciones para filtrar
los resultados. Por ejemplo, pulsando la opción **PRODUCTOS DISPONIBLES** se
muestran solo aquellos productos que tienen stock.

A través de la opción, también disponible en este menú, **AÑADIR FILTRO
PERSONALIZADO** se pueden incluir filtros específicos (véase figura 15).

.. figure:: figura_015.png
   :alt: Aplicación de filtro personalizado

   Figura 15. Aplicación de filtro personalizado. Fuente: www.odoo.es

Al pulsar sobre los iconos en forma de X de los filtros, estos se desactivan.
Además, existe la opción de pulsar directamente sobre la barra de búsqueda, se
pueden filtrar los resultados por una palabra elegida.

Vistas de Odoo
==============

Odoo permite mostrar la información de cada uno de sus submenús y menús desde
distintas vistas:

* **VISTA KANBAN**: vista en forma de tarjetas de visita.
* **VISTA LISTA**: lista de elementos.

Para cambiar de una vista a otra debe pulsar en el botón, que se encuentra en la
parte superior derecha de la pantalla, correspondiente a la vista deseada (véase
figura 16).

.. figure:: figura_016.png
   :alt: Vistas de Odoo

   Figura 16. Vistas de Odoo. Fuente: www.odoo.es
