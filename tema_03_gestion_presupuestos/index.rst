===================================================================
TEMA 3: GESTIÓN DE PRESUPUESTOS, PEDIDOS Y ÓRDENES DE PRODUCCIÓN
===================================================================

Este capítulo aborda el alta de ventas y la gestión de presupuestos a clientes.
Además, enseña a resolver la necesidad de lanzar órdenes de producción o de
compra cuando el almacén no dispone de stock suficiente.

Gestión de ventas de productos fabricados contra stock
======================================================

Introducción de pedidos de venta
--------------------------------

Para crear un pedido de venta, abra la aplicación **VENTAS** y seleccione
**ÓRDENES ‣ ÓRDENES** en la barra superior. Pulse después el botón **NUEVO**,
situado en la parte superior izquierda, cuya ubicación muestra la figura 17.

.. figure:: figura_017.png
   :alt: Botón para el alta de pedidos de venta

   Figura 17. Botón para el alta de pedidos de venta. Fuente: elaboración propia
   a partir de Odoo 19 Enterprise.

La figura 18 muestra el formulario que permite dar de alta un pedido.

.. figure:: figura_018.png
   :alt: Formulario de alta de pedido

   Figura 18. Formulario de alta de pedido. Fuente: elaboración propia a partir
   de Odoo 19 Enterprise.

Sus campos principales son:

* **CLIENTE**: quien realiza el pedido.
* **DIRECCIÓN DE FACTURA** y **DIRECCIÓN DE ENTREGA**.
* **VENCIMIENTO**: fecha en que la oferta deja de ser válida para el cliente,
  cuando no se trata de un pedido en firme.
* **TÉRMINOS DE PAGO**: forma de pago acordada.
* **PLANTILLA DE COTIZACIÓN**: permite partir de un modelo predefinido con
  productos, condiciones y textos ya cumplimentados.

El formulario cuenta con las pestañas **LÍNEAS DE LA ORDEN**, **OTRA
INFORMACIÓN** y **NOTAS**. Según la configuración puede mostrar otras, como
**CREADOR DE COTIZACIONES**.

En **LÍNEAS DE LA ORDEN** se incluyen los productos que componen el pedido
mediante el enlace **AGREGAR UN PRODUCTO**, cumplimentando los campos
siguientes:

* **PRODUCTO**: desplegable en el que se elige el artículo. Solo aparecen los
  marcados como vendibles.
* **DESCRIPCIÓN**: se rellena automáticamente a partir de la ficha del producto y
  se muestra bajo su nombre, en la misma columna.
* **CANTIDAD**: número de unidades que desea el cliente.
* **PRECIO UNITARIO**: precio de venta. Por defecto se recupera el de la ficha
  del producto, aunque puede modificarse.
* **IMPUESTOS**: tipo impositivo aplicable.
* **IMPORTE**: importe de la línea.

.. note::
   El enlace **CATÁLOGO**, situado bajo las líneas del pedido, abre una vista de
   fichas de producto que agiliza la incorporación de varios artículos.

La pestaña **OTRA INFORMACIÓN** permite escoger la política de entrega y
consultar o modificar, entre otros datos, el vendedor responsable y la fecha del
pedido.

Una vez introducida toda la información, pulse el icono de **nube**, situado
junto al nombre del registro, para almacenar el pedido.

La figura 19 muestra un ejemplo de pedido cumplimentado.

.. figure:: figura_019.png
   :alt: Situación del pedido introducido

   Figura 19. Situación del pedido introducido. Fuente: elaboración propia a
   partir de Odoo 19 Enterprise.

Conviene matizar que, pese a las apariencias, el sistema no ha creado todavía un
pedido de venta, sino una **COTIZACIÓN** —*presupuesto* en otras traducciones—,
paso previo al pedido. Se trata de un estado en el que el documento queda
retenido hasta que lo valida un usuario autorizado.

Puede comprobarlo volviendo a **ÓRDENES ‣ ÓRDENES**: el pedido no aparece. En
cambio, el submenú **COTIZACIONES** sí recoge el futuro pedido de venta, a la
espera de aprobación (véase figura 20).

.. figure:: figura_020.png
   :alt: Listado de cotizaciones en Odoo

   Figura 20. Listado de cotizaciones en Odoo. Fuente: elaboración propia a
   partir de Odoo 19 Enterprise.

Al abrir la cotización puede remitirla al cliente —o a cualquier persona,
interna o externa, que deba verificarla— mediante el botón **ENVIAR**. Tras el
envío, el estado cambia a **COTIZACIÓN ENVIADA** (véase figura 21).

.. figure:: figura_021.png
   :alt: Visualización del estado de cotización enviada

   Figura 21. Visualización del estado de cotización enviada. Fuente:
   elaboración propia a partir de Odoo 19 Enterprise.

Suponiendo que el cliente acepte la oferta, el siguiente paso es confirmar el
pedido con el botón **CONFIRMAR** de la parte superior, tal y como indica la
figura 22. Para ello el usuario debe contar con la autorización correspondiente.

.. figure:: figura_022.png
   :alt: Formulario de la cotización y modificación de su estado

   Figura 22. Formulario de la cotización y modificación de su estado. Fuente:
   elaboración propia a partir de Odoo 19 Enterprise.

Esta acción cambia el estado a **ORDEN DE VENTA** y habilita nuevas acciones,
entre ellas **CREAR FACTURA** (véase figura 23).

.. figure:: figura_023.png
   :alt: Confirmación de una venta

   Figura 23. Confirmación de una venta. Fuente: elaboración propia a partir de
   Odoo 19 Enterprise.

Si accede ahora a **ÓRDENES ‣ ÓRDENES**, comprobará que el pedido ya figura en
el listado de pedidos de venta, correctamente registrado en el sistema.

Gestión de inventarios
----------------------

Una vez registrado el pedido, hay que gestionar su entrega. Cuando el producto
se gestiona contra stock, lo primero es comprobar que existen unidades
disponibles. Para ello abra la aplicación **INVENTARIO** y acceda a **PRODUCTOS
‣ PRODUCTOS**, tal y como muestra la figura 24.

.. figure:: figura_024.png
   :alt: Stock disponible

   Figura 24. Stock disponible. Fuente: elaboración propia a partir de Odoo 19
   Enterprise.

El estado del movimiento puede consultarse en **INVENTARIO ‣ OPERACIONES ‣
ENTREGAS**. El estado **LISTO** indica que el almacén disponía
de existencias suficientes para servir el pedido (véase figura 25). Si no las
hubiera, el estado sería **EN ESPERA**, señal de que es necesario producir o
adquirir nuevas unidades.

.. figure:: figura_025.png
   :alt: Movimiento de existencias tras registrar el pedido

   Figura 25. Movimiento de existencias tras la introducción del pedido. Fuente:
   elaboración propia a partir de Odoo 19 Enterprise.

.. note::
   En Odoo 19 estos documentos se denominan **TRASLADOS**; en versiones
   anteriores aparecían como *albaranes* o *transferencias*. El menú
   **INVENTARIO ‣ OPERACIONES** los agrupa en tres submenús: **RECEPCIONES**,
   **ENTREGAS** y **FABRICACIONES**. También puede llegarse a ellos desde las
   tarjetas de la pantalla principal de Inventario.

Una vez enviado el producto al cliente, hay que registrarlo en el ERP. Acceda a
**VENTAS ‣ ÓRDENES ‣ ÓRDENES**, seleccione el pedido y pulse el botón
inteligente **ENTREGA**, situado en la parte superior, tal y como indica
la figura 26.

.. figure:: figura_026.png
   :alt: Registro de la entrega del pedido

   Figura 26. Registro de la entrega del pedido. Fuente: elaboración propia a
   partir de Odoo 19 Enterprise.

El traslado se abre directamente en modo editable. La columna **CANTIDAD**
aparece ya cumplimentada con las unidades reservadas; compruebe que coincide con
las unidades enviadas y, si no es así, corríjala (véase figura 27).

.. figure:: figura_027.png
   :alt: Registro del envío del pedido al cliente

   Figura 27. Registro del envío del pedido al cliente. Fuente: elaboración
   propia a partir de Odoo 19 Enterprise.

.. important::
   La antigua columna **HECHO** ha desaparecido. En Odoo 19, la columna
   **CANTIDAD** recoge las unidades que efectivamente se mueven. La casilla
   **RECOLECCIÓN**, que confirma línea a línea lo que se ha preparado, es una
   columna opcional y está oculta por defecto. Si el traslado se valida con una
   cantidad inferior a la solicitada, el sistema propone **CREAR ORDEN PARCIAL**
   (*backorder*) con las unidades restantes.

Si no se dispone de unidades suficientes para cubrir todo el pedido, puede
registrarse una entrega parcial; las unidades que falten se servirán más
adelante a través de la orden parcial generada.

Indicadas las cantidades, pulse **VALIDAR**. El envío queda así registrado de
forma definitiva y su estado pasa a **HECHO**, tal y como recoge la figura 28.

.. figure:: figura_028.png
   :alt: Estado final del envío del pedido en el sistema

   Figura 28. Estado final del envío del pedido en el sistema. Fuente:
   elaboración propia a partir de Odoo 19 Enterprise.

El efecto del pedido puede observarse en otros apartados del ERP. Por ejemplo,
en **INVENTARIO ‣ PRODUCTOS ‣ PRODUCTOS** (véase figura 29).

.. figure:: figura_029.png
   :alt: Inventario de productos

   Figura 29. Inventario de productos. Fuente: elaboración propia a partir de
   Odoo 19 Enterprise.

En **OPERACIONES ‣ ENTREGAS** se aprecia cómo el movimiento que antes figuraba
como **LISTO** ha pasado a **HECHO** (véase figura 30).

.. figure:: figura_030.png
   :alt: Movimientos de existencias del sistema

   Figura 30. Movimientos de existencias del sistema. Fuente: elaboración propia
   a partir de Odoo 19 Enterprise.

También puede consultarse la ficha del producto desde **INVENTARIO ‣ PRODUCTOS ‣
PRODUCTOS**. El botón inteligente **VENDIDO** muestra las unidades vendidas
(véase figura 31).

.. figure:: figura_031.png
   :alt: Ventas del producto

   Figura 31. Ventas del producto. Fuente: elaboración propia a partir de Odoo
   19 Enterprise.

Aunque la gestión del pedido ha concluido, queda verificar si el stock ha caído
por debajo del valor fijado en el campo **MÍNIMO** de la regla de
reabastecimiento.

Si se ha roto el stock de seguridad, habrá que fabricar las unidades de
reposición necesarias. Cuando la regla es automática (**AUTO**), Odoo 19 la
evalúa en el mismo momento en que se confirma el pedido y lanza la orden sin
intervención del usuario. Para forzar la revisión de todas las reglas a la vez,
acceda a **INVENTARIO ‣ OPERACIONES** y pulse **APROVISIONAMIENTO: EJECUTAR
PLANIFICADOR** (véase figura 32).

.. figure:: figura_032.png
   :alt: Activación de la opción ejecutar planificadores

   Figura 32. Activación de la opción Ejecutar planificador. Fuente: elaboración
   propia a partir de Odoo 19 Enterprise.

Esta opción verifica el cumplimiento de todos los stocks de seguridad. Cuando
detecta que alguno no se cumple, lanza de forma automática las órdenes
necesarias, ya se trate de fabricar el producto o de comprarlo a un proveedor.

.. note::
   El planificador se ejecuta también de forma automática una vez al día
   mediante una acción programada. La opción de menú que fuerza su ejecución
   inmediata solo es visible con el **modo de desarrollador** activado, desde
   **AJUSTES ‣ ACTIVAR EL MODO DE DESARROLLADOR**.

Si el stock roto corresponde a un producto que fabrica la propia empresa,
conviene comprobar que se ha lanzado la orden de producción. Acceda para ello a
**MANUFACTURA ‣ OPERACIONES ‣ ÓRDENES DE FABRICACIÓN** (véase figura 33).

.. figure:: figura_033.png
   :alt: Nueva orden de fabricación generada por el planificador

   Figura 33. Ejemplo de nueva orden de fabricación generada por el
   planificador. Fuente: elaboración propia a partir de Odoo 19 Enterprise.

Al abrir la orden y pulsar el botón inteligente **VISTA GENERAL** se muestran las
necesidades de material para producirla: las cantidades requeridas, las
disponibles, las reservadas y la fecha prevista de recepción de las que faltan
(véase figura 34).

.. figure:: figura_034.png
   :alt: Necesidades de material de la orden de fabricación

   Figura 34. Necesidades de material derivadas de la orden de fabricación.
   Fuente: elaboración propia a partir de Odoo 19 Enterprise.

En el listado, la columna **ESTADO DEL COMPONENTE** indica si existe stock
suficiente para ejecutar cada orden: **DISPONIBLE** o **NO DISPONIBLE**.

Para comprobar la disponibilidad e iniciar la orden, acceda a **MANUFACTURA ‣
OPERACIONES ‣ ÓRDENES DE FABRICACIÓN** y pulse sobre la orden creada (véase
figura 35).

.. figure:: figura_035.png
   :alt: Formulario de la orden de fabricación

   Figura 35. Formulario de la orden de fabricación. Fuente: elaboración propia
   a partir de Odoo 19 Enterprise.

El formulario recoge los componentes necesarios, sus cantidades y las unidades
que ya han quedado reservadas, que se muestran en la columna **CONSUMIDO**.

En el ejemplo, las cantidades reservadas de los dos primeros componentes son
inferiores a las necesarias (véase figura 36).

.. figure:: figura_036.png
   :alt: Orden de fabricación con los componentes que faltan

   Figura 36. Formulario de la orden de fabricación donde se muestran los
   componentes que faltan. Fuente: elaboración propia a partir de Odoo 19
   Enterprise.

Los componentes que faltan se destacan con la etiqueta roja **NO DISPONIBLE**.

Si esos componentes cuentan con una regla de reabastecimiento automática y un
proveedor asignado, el sistema genera la solicitud de compra al confirmarse la
orden de fabricación; en ese caso, la orden muestra el botón inteligente
**COMPRAS**. Si no fuera así, ejecute el planificador desde **INVENTARIO ‣
OPERACIONES** o pulse **ORDEN** en la línea correspondiente de **INVENTARIO ‣
OPERACIONES ‣ REABASTECIMIENTO**.

Las solicitudes generadas pueden consultarse en **COMPRAS ‣ ÓRDENES ‣ SOLICITUDES
DE COTIZACIÓN** (véase figura 37).

.. figure:: figura_037.png
   :alt: Listado de solicitudes de cotización

   Figura 37. Listado de solicitudes de cotización. Fuente: elaboración propia a
   partir de Odoo 19 Enterprise.

Una solicitud de cotización refleja la voluntad de adquirir un producto o
componente a un proveedor, pero no constituye un compromiso firme. Para que
adquiera ese carácter, una persona autorizada —normalmente del Departamento de
Compras— debe pulsar **CONFIRMAR ORDEN** en la parte superior (véase figura
38).

.. figure:: figura_038.png
   :alt: Formulario de gestión de la solicitud de cotización

   Figura 38. Formulario de gestión de la solicitud de cotización. Fuente:
   elaboración propia a partir de Odoo 19 Enterprise.

Igual que ocurre con los pedidos de venta, las solicitudes de cotización pueden
enviarse por correo electrónico a las partes interesadas para negociar las
condiciones.

Confirmado el pedido, puede simularse su recepción pulsando el botón inteligente
**RECEPCIÓN** de la parte superior. En la nueva ventana, que se abre ya en modo
editable, compruebe que la columna **CANTIDAD** recoge la totalidad del pedido
(véanse figuras 39 y 40).

.. figure:: figura_039.png
   :alt: Formulario de gestión de la orden de compra

   Figura 39. Formulario de gestión de la orden de compra. Fuente: elaboración
   propia a partir de Odoo 19 Enterprise.

.. figure:: figura_040.png
   :alt: Formulario de gestión de la recepción del pedido de compra

   Figura 40. Formulario de gestión de la recepción del pedido de compra.
   Fuente: elaboración propia a partir de Odoo 19 Enterprise.

Para confirmar la recepción pulse **VALIDAR**. El pedido figura entonces en el
submenú **ÓRDENES DE COMPRA** con el estado de facturación **FACTURAS EN
ESPERA**.

El stock resultante puede consultarse en **INVENTARIO ‣ PRODUCTOS ‣ PRODUCTOS**.

Al validar la recepción, Odoo asigna automáticamente el nuevo stock a los
componentes que faltaban en la orden de fabricación. Para comprobarlo, acceda a
**MANUFACTURA ‣ OPERACIONES ‣ ÓRDENES DE FABRICACIÓN** y abra la orden: todos los
componentes aparecen como **DISPONIBLE** (véase figura 41). Si alguno siguiera
pendiente, pulse **COMPROBAR DISPONIBILIDAD** para reservarlo.

.. figure:: figura_041.png
   :alt: Orden de fabricación con las cantidades de componentes asignadas

   Figura 41. Orden de fabricación con las cantidades de componentes asignadas.
   Fuente: elaboración propia a partir de Odoo 19 Enterprise.

Reservados los componentes, se pasa a ejecutar la producción. En Odoo 19
Enterprise, el seguimiento de las órdenes de trabajo se realiza desde la
aplicación **TALLER** (*Shop Floor*), accesible desde el selector de aplicaciones
o mediante el botón inteligente **TALLER** de la propia orden de fabricación. En
ella se activan los centros de trabajo, se registran los tiempos de cada
operación y se marca como hecha al finalizarla.

Si la orden no tiene órdenes de trabajo asociadas, o si se prefiere registrar la
producción desde el propio formulario, basta con pulsar **PRODUCIR TODO**: la
orden pasa directamente al estado **HECHO**. Si solo se ha fabricado una parte,
indique antes la cantidad en el campo **CANTIDAD**. El resultado de la producción
puede consultarse después en el listado de productos.

.. important::
   Los botones **EMPEZAR A TRABAJAR**, **PRODUCCIÓN ACTUAL** y **MARCAR COMO
   HECHO** de versiones anteriores ya no aparecen en el formulario de la orden de
   fabricación. Su funcionalidad se reparte ahora entre la aplicación **TALLER**
   y el botón **PRODUCIR TODO**.

En la ficha del producto fabricado puede consultarse el conjunto de movimientos
que ha experimentado mediante el botón inteligente **ENTRADA / SALIDA**, que abre
el **HISTORIAL DE MOVIMIENTOS** (véase figura 42). Los movimientos se ordenan
cronológicamente pulsando sobre la cabecera de la columna **FECHA**.

.. figure:: figura_042.png
   :alt: Trazabilidad del producto

   Figura 42. Trazabilidad del producto mediante el historial de movimientos.
   Fuente: elaboración propia a partir de Odoo 19 Enterprise.

Gestión de ventas de productos fabricados bajo pedido
=====================================================

Para cerrar el capítulo se analiza un producto que la empresa fabrica bajo
pedido, partiendo de un stock nulo. En este supuesto, la entrada del pedido
desencadena la orden de producción. Introduzca y confirme el pedido siguiendo lo
explicado en el apartado 3.1.1, tal como muestra la figura 43.

.. figure:: figura_043.png
   :alt: Información del pedido que debe introducirse en el sistema

   Figura 43. Ejemplo de información sobre el pedido que debe introducirse en el
   sistema. Fuente: elaboración propia a partir de Odoo 19 Enterprise.

.. note::
   Para que este comportamiento se produzca, el producto debe tener una lista
   de materiales y, en la pestaña **INVENTARIO** de su ficha, la ruta
   **REABASTECER SOBRE PEDIDO (MTO)** marcada. Esta ruta se encuentra archivada
   por defecto en las bases de datos nuevas; para activarla hay que acceder a
   **INVENTARIO ‣ CONFIGURACIÓN ‣ RUTAS**, filtrar por **ARCHIVADO** y
   desarchivarla. Si el menú **RUTAS** no aparece, active antes las rutas
   multietapa en los ajustes de Inventario.

Al tratarse de un producto bajo pedido y sin existencias, el ERP genera una
orden de fabricación por las unidades solicitadas. Puede consultarla en
**MANUFACTURA ‣ OPERACIONES ‣ ÓRDENES DE FABRICACIÓN**.

La diferencia con la fabricación contra stock es sustancial. En aquella la orden
solo se genera cuando el stock previsto desciende por debajo del mínimo fijado en
la regla de reabastecimiento, y por la cantidad necesaria para reponerlo; en la
fabricación bajo pedido, en cambio, el ERP crea una orden de fabricación por cada
pedido registrado y por las unidades exactas que solicita el cliente. El pedido
de venta muestra entonces el botón inteligente **FABRICACIÓN**.

Al abrirla se comprueba si existe stock de todos los componentes necesarios
(véase figura 44). Si alguno no estuviera reservado, pulse **COMPROBAR
DISPONIBILIDAD**.

.. figure:: figura_044.png
   :alt: Orden de fabricación con todos sus componentes asignados

   Figura 44. Detalle de la orden de fabricación con todos sus componentes
   asignados. Fuente: elaboración propia a partir de Odoo 19 Enterprise.

La producción se registra desde la aplicación **TALLER** o, en su defecto,
mediante el botón **PRODUCIR TODO** de la parte superior del formulario.

El resultado puede verificarse en **INVENTARIO ‣ PRODUCTOS ‣ PRODUCTOS**. Para
servir las unidades al cliente, acceda al pedido en **VENTAS ‣ ÓRDENES ‣
ÓRDENES**, pulse el botón inteligente **ENTREGA**, compruebe las unidades
enviadas en la columna **CANTIDAD** y pulse **VALIDAR** (véase figura 45).

.. figure:: figura_045.png
   :alt: Validación del envío del producto

   Figura 45. Validación del envío del producto. Fuente: elaboración propia a
   partir de Odoo 19 Enterprise.

Por último, para comprobar si la orden de fabricación ha agotado el stock de
alguno de los componentes, consulte **INVENTARIO ‣ OPERACIONES ‣
REABASTECIMIENTO**. Si se detecta una rotura, deberá gestionarse la orden de
compra correspondiente desde **COMPRAS ‣ ÓRDENES ‣ SOLICITUDES DE COTIZACIÓN**.
