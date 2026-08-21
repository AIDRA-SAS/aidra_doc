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
* **CADUCIDAD**: fecha en que la oferta deja de ser válida para el cliente,
  cuando no se trata de un pedido en firme.
* **PLAZOS DE PAGO**: forma de pago acordada.
* **PLANTILLA DE PRESUPUESTO**: permite partir de un modelo predefinido con
  productos, condiciones y textos ya cumplimentados.

El formulario cuenta con las pestañas **LÍNEAS DE LA ORDEN**, **PRODUCTOS
OPCIONALES** y **OTRA INFORMACIÓN**.

En **LÍNEAS DE LA ORDEN** se incluyen los productos que componen el pedido
mediante el enlace **AGREGAR UN PRODUCTO**, cumplimentando los campos
siguientes:

* **PRODUCTO**: desplegable en el que se elige el artículo. Solo aparecen los
  marcados como vendibles.
* **DESCRIPCIÓN**: se rellena automáticamente a partir de la ficha del producto.
* **CANTIDAD**: número de unidades que desea el cliente.
* **PRECIO UNITARIO**: precio de venta. Por defecto se recupera el de la ficha
  del producto, aunque puede modificarse.
* **IMPUESTOS**: tipo impositivo aplicable.
* **SUBTOTAL**: importe de la línea.

.. note::
   El botón **CATÁLOGO**, situado bajo las líneas del pedido, abre una vista de
   fichas de producto que agiliza la incorporación de varios artículos.

La pestaña **OTRA INFORMACIÓN** permite escoger la política de entrega y
consultar o modificar, entre otros datos, el vendedor responsable y la fecha del
pedido.

Una vez introducida toda la información, pulse el icono de **nube** de la barra
de navegación para almacenar el pedido.

La figura 19 muestra un ejemplo de pedido cumplimentado.

.. figure:: figura_019.png
   :alt: Situación del pedido introducido

   Figura 19. Situación del pedido introducido. Fuente: elaboración propia a
   partir de Odoo 19 Enterprise.

Conviene matizar que, pese a las apariencias, el sistema no ha creado todavía un
pedido de venta, sino un **PRESUPUESTO** —*cotización* en otras traducciones—,
paso previo al pedido. Se trata de un estado en el que el documento queda
retenido hasta que lo valida un usuario autorizado.

Puede comprobarlo volviendo a **ÓRDENES ‣ ÓRDENES**: no aparece ningún pedido.
En cambio, el submenú **PRESUPUESTOS** sí recoge el futuro pedido de venta, a la
espera de aprobación (véase figura 20).

.. figure:: figura_020.png
   :alt: Listado de presupuestos en Odoo

   Figura 20. Listado de presupuestos en Odoo. Fuente: elaboración propia a
   partir de Odoo 19 Enterprise.

Al abrir el presupuesto puede remitirlo al cliente —o a cualquier persona,
interna o externa, que deba verificarlo— mediante la opción **ENVIAR POR CORREO
ELECTRÓNICO**. Tras el envío, el estado cambia a **PRESUPUESTO ENVIADO** (véase
figura 21).

.. figure:: figura_021.png
   :alt: Visualización del estado de presupuesto enviado

   Figura 21. Visualización del estado de presupuesto enviado. Fuente:
   elaboración propia a partir de Odoo 19 Enterprise.

Suponiendo que el cliente acepte la oferta, el siguiente paso es confirmar el
pedido con el botón **CONFIRMAR** de la parte superior, tal y como indica la
figura 22. Para ello el usuario debe contar con la autorización correspondiente.

.. figure:: figura_022.png
   :alt: Formulario del presupuesto y modificación de su estado

   Figura 22. Formulario del presupuesto y modificación de su estado. Fuente:
   elaboración propia a partir de Odoo 19 Enterprise.

Esta acción cambia el estado a **PEDIDO DE VENTA** y habilita nuevas acciones,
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

El estado del movimiento puede consultarse en el listado de **TRASLADOS**, dentro
del menú **OPERACIONES**. El estado **PREPARADO** indica que el almacén disponía
de existencias suficientes para servir el pedido (véase figura 25). Si no las
hubiera, el estado sería **EN ESPERA**, señal de que es necesario producir o
adquirir nuevas unidades.

.. figure:: figura_025.png
   :alt: Movimiento de existencias tras registrar el pedido

   Figura 25. Movimiento de existencias tras la introducción del pedido. Fuente:
   elaboración propia a partir de Odoo 19 Enterprise.

.. note::
   En Odoo 19 estos documentos se denominan **TRASLADOS**; en versiones
   anteriores aparecían como *albaranes* o *transferencias*. El menú se
   encuentra en **INVENTARIO ‣ OPERACIONES ‣ TRASLADOS**, aunque también puede
   llegarse a ellos desde las tarjetas **RECEPCIONES**, **ENTREGAS** o
   **FABRICACIÓN** de la pantalla principal de Inventario.

Una vez enviado el producto al cliente, hay que registrarlo en el ERP. Acceda a
**VENTAS ‣ ÓRDENES ‣ ÓRDENES**, seleccione el pedido y pulse el botón
inteligente **ENTREGA**, situado en la parte superior derecha, tal y como indica
la figura 26.

.. figure:: figura_026.png
   :alt: Registro de la entrega del pedido

   Figura 26. Registro de la entrega del pedido. Fuente: elaboración propia a
   partir de Odoo 19 Enterprise.

El traslado se abre directamente en modo editable. Introduzca en la columna
**CANTIDAD** el número de unidades enviadas y marque la casilla **RECOGIDO** de
cada línea (véase figura 27).

.. figure:: figura_027.png
   :alt: Registro del envío del pedido al cliente

   Figura 27. Registro del envío del pedido al cliente. Fuente: elaboración
   propia a partir de Odoo 19 Enterprise.

.. important::
   La antigua columna **HECHO** ha desaparecido. En Odoo 19, la columna
   **CANTIDAD** recoge las unidades que efectivamente se mueven y la casilla
   **RECOGIDO** confirma que la línea se ha preparado. Si el traslado se valida
   con una cantidad inferior a la solicitada, el sistema propone crear un
   **PEDIDO PENDIENTE** (*backorder*) con las unidades restantes.

Si no se dispone de unidades suficientes para cubrir todo el pedido, puede
registrarse una entrega parcial; las unidades que falten se servirán más
adelante a través del pedido pendiente generado.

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

En **OPERACIONES ‣ TRASLADOS** se aprecia cómo el movimiento que antes figuraba
como **PREPARADO** ha pasado a **HECHO** (véase figura 30).

.. figure:: figura_030.png
   :alt: Movimientos de existencias del sistema

   Figura 30. Movimientos de existencias del sistema. Fuente: elaboración propia
   a partir de Odoo 19 Enterprise.

También puede consultarse la ficha del producto desde **INVENTARIO ‣ PRODUCTOS ‣
PRODUCTOS** (véase figura 31).

.. figure:: figura_031.png
   :alt: Ventas del producto

   Figura 31. Ventas del producto. Fuente: elaboración propia a partir de Odoo
   19 Enterprise.

Aunque la gestión del pedido ha concluido, queda verificar si el stock ha caído
por debajo del valor fijado en el campo **CANTIDAD MÍNIMA** de la regla de
reabastecimiento.

Si se ha roto el stock de seguridad, habrá que fabricar las unidades de
reposición necesarias. La comprobación puede hacerse tras cada envío, si bien
resulta más práctico acceder a **INVENTARIO ‣ OPERACIONES** y pulsar **EJECUTAR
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
   mediante una acción programada. La opción **EJECUTAR PLANIFICADOR** fuerza su
   ejecución inmediata, algo imprescindible en un entorno de prácticas para no
   tener que esperar al ciclo automático.

Si el stock roto corresponde a un producto que fabrica la propia empresa,
conviene comprobar que se ha lanzado la orden de producción. Acceda para ello a
**FABRICACIÓN ‣ OPERACIONES ‣ ÓRDENES DE FABRICACIÓN** (véase figura 33).

.. figure:: figura_033.png
   :alt: Nueva orden de fabricación generada por el planificador

   Figura 33. Ejemplo de nueva orden de fabricación generada por el
   planificador. Fuente: elaboración propia a partir de Odoo 19 Enterprise.

En **INVENTARIO ‣ OPERACIONES ‣ TRASLADOS** se muestran las necesidades de
material para producir dicha orden (véase figura 34).

.. figure:: figura_034.png
   :alt: Movimientos de existencias del sistema

   Figura 34. Necesidades de material derivadas de la orden de fabricación.
   Fuente: elaboración propia a partir de Odoo 19 Enterprise.

Algunas órdenes de fabricación aparecen en estado **EN ESPERA**: el sistema
aguarda a comprobar si existe stock suficiente de los componentes para
ejecutarlas y, en su caso, reservarlos.

Para comprobar la disponibilidad e iniciar la orden, acceda a **FABRICACIÓN ‣
OPERACIONES ‣ ÓRDENES DE FABRICACIÓN** y pulse sobre la orden creada (véase
figura 35).

.. figure:: figura_035.png
   :alt: Formulario de la orden de fabricación

   Figura 35. Formulario de la orden de fabricación. Fuente: elaboración propia
   a partir de Odoo 19 Enterprise.

El formulario recoge los componentes necesarios, sus cantidades y las unidades
que ya han quedado reservadas.

Antes de pulsar el botón **VERIFICAR DISPONIBILIDAD**, las cantidades reservadas
de los dos primeros componentes son iguales a cero (véase figura 36).

.. figure:: figura_036.png
   :alt: Orden de fabricación con los componentes que faltan

   Figura 36. Formulario de la orden de fabricación donde se muestran los
   componentes que faltan. Fuente: elaboración propia a partir de Odoo 19
   Enterprise.

Las cantidades no disponibles se destacan en rojo en el listado de componentes.
El mismo hecho puede observarse en el submenú **TRASLADOS** de la aplicación
**INVENTARIO**.

Para reponer las unidades que se encuentran **EN ESPERA** y deben adquirirse en
el exterior, pulse de nuevo **EJECUTAR PLANIFICADOR** en **INVENTARIO ‣
OPERACIONES**.

Como en el caso anterior, siempre que se detecte falta de existencias en
productos que se fabrican contra stock o se compran a proveedores, hay que
recurrir a esta opción para que el sistema genere las órdenes de fabricación o
de compra oportunas.

Una vez ejecutado el planificador, el sistema crea las órdenes de compra de los
productos que faltan. Puede consultarlas en **COMPRA ‣ ÓRDENES ‣ SOLICITUDES DE
PRESUPUESTO** (véase figura 37).

.. figure:: figura_037.png
   :alt: Listado de solicitudes de presupuesto

   Figura 37. Listado de solicitudes de presupuesto. Fuente: elaboración propia
   a partir de Odoo 19 Enterprise.

Una solicitud de presupuesto refleja la voluntad de adquirir un producto o
componente a un proveedor, pero no constituye un compromiso firme. Para que
adquiera ese carácter, una persona autorizada —normalmente del Departamento de
Compras— debe pulsar **CONFIRMAR PEDIDO** en la parte superior (véase figura
38).

.. figure:: figura_038.png
   :alt: Formulario de gestión de la solicitud de presupuesto

   Figura 38. Formulario de gestión de la solicitud de presupuesto. Fuente:
   elaboración propia a partir de Odoo 19 Enterprise.

Igual que ocurre con los pedidos de venta, las solicitudes de presupuesto pueden
enviarse por correo electrónico a las partes interesadas para negociar las
condiciones.

Confirmado el pedido, puede simularse su recepción pulsando el botón inteligente
**RECEPCIÓN** de la parte superior. En la nueva ventana, que se abre ya en modo
editable, indique en la columna **CANTIDAD** la recepción de la totalidad del
pedido y marque la casilla **RECOGIDO** (véanse figuras 39 y 40).

.. figure:: figura_039.png
   :alt: Formulario de gestión de la orden de compra

   Figura 39. Formulario de gestión de la orden de compra. Fuente: elaboración
   propia a partir de Odoo 19 Enterprise.

.. figure:: figura_040.png
   :alt: Formulario de gestión de la recepción del pedido de compra

   Figura 40. Formulario de gestión de la recepción del pedido de compra.
   Fuente: elaboración propia a partir de Odoo 19 Enterprise.

Para confirmar la recepción pulse **VALIDAR**. La solicitud desaparece entonces
del listado de solicitudes de presupuesto y pasa al submenú **ÓRDENES DE
COMPRA** con el estado **PARA FACTURAR**.

El stock resultante puede consultarse en **INVENTARIO ‣ PRODUCTOS ‣ PRODUCTOS**.

Para asignar el nuevo stock a los componentes que faltaban en la orden de
fabricación creada anteriormente, acceda a **FABRICACIÓN ‣ OPERACIONES ‣ ÓRDENES
DE FABRICACIÓN**, abra la orden y pulse **VERIFICAR DISPONIBILIDAD**. De este
modo se reservan los componentes pendientes y queda habilitado el lanzamiento de
la orden (véase figura 41).

.. figure:: figura_041.png
   :alt: Orden de fabricación con las cantidades de componentes asignadas

   Figura 41. Orden de fabricación con las cantidades de componentes asignadas.
   Fuente: elaboración propia a partir de Odoo 19 Enterprise.

Reservados los componentes, se pasa a ejecutar la producción. En Odoo 19
Enterprise, el seguimiento de las órdenes de trabajo se realiza desde la
aplicación **TALLER** (*Shop Floor*), accesible mediante el botón **TALLER** de
la propia orden de fabricación o desde **FABRICACIÓN ‣ OPERACIONES ‣ TALLER**.
En ella se pulsa **INICIAR** para comenzar el registro de tiempos de cada
operación y **HECHO** al finalizarlas.

Si la orden no tiene órdenes de trabajo asociadas, o si se prefiere registrar la
producción desde el propio formulario, basta con indicar la cantidad en el campo
**CANTIDAD** y pulsar sucesivamente **PRODUCIR TODO** y **MARCAR COMO HECHO**.
El resultado de la producción puede consultarse después en el listado de
productos.

.. important::
   Los botones **EMPEZAR A TRABAJAR** y **PRODUCCIÓN ACTUAL** de versiones
   anteriores han desaparecido. Su funcionalidad se reparte ahora entre la
   aplicación **TALLER** y los botones **PRODUCIR TODO** y **MARCAR COMO HECHO**
   del formulario de la orden de fabricación.

En la ficha del producto fabricado puede consultarse el conjunto de movimientos
que ha experimentado mediante el botón inteligente **HISTORIAL DE MOVIMIENTOS**
(véase figura 42). Los movimientos se ordenan cronológicamente pulsando sobre la
cabecera de la columna **FECHA**.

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
   Para que este comportamiento se produzca, la ficha del producto debe tener
   asignadas en su pestaña **INVENTARIO** las rutas **FABRICAR** y
   **REABASTECER SOBRE PEDIDO (MTO)**. Esta última se encuentra archivada por
   defecto en las bases de datos nuevas; para activarla hay que acceder a
   **INVENTARIO ‣ CONFIGURACIÓN ‣ RUTAS**, filtrar por **ARCHIVADO** y
   desarchivarla.

Al tratarse de un producto bajo pedido y sin existencias, el ERP genera una
orden de fabricación por las unidades solicitadas. Puede consultarla en
**FABRICACIÓN ‣ OPERACIONES ‣ ÓRDENES DE FABRICACIÓN**.

La diferencia con la fabricación contra stock es sustancial. En aquella hay que
lanzar **EJECUTAR PLANIFICADOR** para comprobar si se ha roto el stock y, en su
caso, generar la orden; en la fabricación bajo pedido, en cambio, el ERP crea la
orden de fabricación de forma automática cada vez que se registra un pedido
(véase figura 44).

Para procesarla, ábrala y pulse **VERIFICAR DISPONIBILIDAD**. El sistema
comprueba si existe stock de todos los componentes necesarios y reserva los
disponibles.

.. figure:: figura_044.png
   :alt: Orden de fabricación con todos sus componentes asignados

   Figura 44. Detalle de la orden de fabricación con todos sus componentes
   asignados. Fuente: elaboración propia a partir de Odoo 19 Enterprise.

La producción se registra desde la aplicación **TALLER** o, en su defecto,
mediante los botones **PRODUCIR TODO** y **MARCAR COMO HECHO** de la parte
superior del formulario.

El resultado puede verificarse en **INVENTARIO ‣ PRODUCTOS ‣ PRODUCTOS**. Para
servir las unidades al cliente, acceda al pedido en **VENTAS ‣ ÓRDENES ‣
ÓRDENES**, pulse el botón inteligente **ENTREGA**, introduzca las unidades
enviadas en la columna **CANTIDAD**, marque la casilla **RECOGIDO** y valide el
envío con **VALIDAR** (véase figura 45).

.. figure:: figura_045.png
   :alt: Validación del envío del producto

   Figura 45. Validación del envío del producto. Fuente: elaboración propia a
   partir de Odoo 19 Enterprise.

Por último, para comprobar si la orden de fabricación ha agotado el stock de
alguno de los componentes, ejecute de nuevo **EJECUTAR PLANIFICADOR** en
**INVENTARIO ‣ OPERACIONES**. Si se detecta una rotura, deberá gestionarse la
orden de compra correspondiente desde **COMPRA ‣ ÓRDENES ‣ SOLICITUDES DE
PRESUPUESTO**.
