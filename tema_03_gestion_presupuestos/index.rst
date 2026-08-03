TEMA 3: GESTIÓN DE PRESUPUESTOS, PEDIDOS Y ÓRDENES DE LA PRODUCCIÓN
=====================================================================

En este capítulo se introducen el alta de venta y la gestión de presupuestos a
clientes. Además, se aprende a gestionar la necesidad de lanzar órdenes de
producción o compra cuando no exista stock suficiente de producto en el almacén
de la empresa.

Gestión de ventas de productos manufacturados contra stock
==========================================================

Introducción de pedidos de venta
--------------------------------

Para crear un pedido de venta, se accede al módulo de **VENTAS** para,
posteriormente, seleccionar **PEDIDOS**, **PEDIDOS** en el submenú de la parte
superior. Finalmente, deberá pulsar en el botón denominado **CREAR**. La figura
17 muestra la ubicación de este botón.

.. figure:: figura_017.png
   :alt: Botón para el alta de pedidos de venta

   Figura 17. Botón para el alta de pedidos de venta. Fuente: www.odoo.es

La figura 18 muestra el formulario necesario para dar de alta un pedido.

.. figure:: figura_018.png
   :alt: Formulario de alta de pedido

   Figura 18. Formulario de alta de pedido. Fuente: www.odoo.es

Los principales campos disponibles en este formulario son los siguientes:

* **CLIENTE**: nombre del cliente que realiza el pedido.
* **DIRECCIÓN DE FACTURA**.
* **DIRECCIÓN DE ENTREGA**.
* **VALIDEZ**: fecha en que caduca para el cliente la oferta introducida (en
  caso de que no se trate de un pedido en firme).
* **PLAZOS DE PAGO**: forma de pago acordada con el cliente.

El formulario cuenta, a su vez, con dos fichas: **LÍNEAS DE PEDIDO** y **OTRA
INFORMACIÓN**.

En **LÍNEAS DE PEDIDO** deben incluirse los distintos productos que conforman el
pedido mediante la cumplimentación de los siguientes campos:

* **PRODUCTO**: en este campo desplegable debe seleccionar el producto para
  vender. Solo aparecen aquellos productos marcados como vendibles.
* **DESCRIPCIÓN**: este campo se rellena automáticamente a partir de la
  información introducida en el alta del producto.
* **CANTIDAD PEDIDA**: indica la cantidad de productos que desea el cliente.
* **PRECIO UNITARIO**: precio de venta del producto. Por defecto aparece el
  precio que se introdujo al crear el producto, aunque es posible modificarlo.
* **IMPUESTOS**: debe seleccionar el valor de los impuestos.
* **SUBTOTAL**: importe de la línea de pedido introducida.

Adicionalmente, en la ficha **OTRA INFORMACIÓN** se puede escoger la política de
entrega. Además, de entre otros, la información del vendedor o la fecha de
pedido.

Una vez introducida toda la información del pedido hay que pulsar el botón
**GUARDAR** de la parte superior para almacenar el pedido en el sistema.

La figura 19 muestra un ejemplo con la información de un pedido.

.. figure:: figura_019.png
   :alt: Situación del pedido introducido

   Figura 19. Situación del pedido introducido. Fuente: www.odoo.es

Es importante matizar que, aun pareciendo que se ha creado un pedido de venta,
realmente el sistema ERP ha creado lo que él denomina un **PRESUPUESTO**, como
paso previo al pedido de venta. Es un estado en el cual el pedido se encuentra
retenido hasta la validación por un usuario autorizado.

Este hecho se puede también constatar pulsando de nuevo en el menú **PEDIDOS**,
**PEDIDOS** y observando que no aparece ningún pedido creado. En el submenú
**PRESUPUESTOS** aparece el futuro pedido de venta, actualmente convertido en un
presupuesto pendiente de aprobar (véase figura 20).

.. figure:: figura_020.png
   :alt: Listado de presupuestos en Odoo

   Figura 20. Listado de presupuestos en Odoo. Fuente: www.odoo.es

Pulsando sobre la cotización se puede enviar el presupuesto al cliente o a
cualquier otra persona interna o externa de la empresa para su verificación,
mediante la opción **ENVIAR POR CORREO ELECTRÓNICO**. Tras enviar el correo
electrónico, se puede observar cómo ha cambiado el estado de la cotización a
**PRESUPUESTO ENVIADO** (véase figura 21).

.. figure:: figura_021.png
   :alt: Visualización del estado de presupuesto enviado

   Figura 21. Visualización del estado de presupuesto enviado. Fuente: www.odoo.es

Tras enviar el presupuesto puede también confirmar el pedido de venta introducido
(considerando que el cliente ha aceptado el presupuesto). Para ello, debe pulsar
el botón **CONFIRMAR** que aparece en la parte superior, tal y como se indica en
la figura 22 (para proceder a dicha confirmación el usuario debe estar
autorizado).

.. figure:: figura_022.png
   :alt: Formulario para la edición de la cotización y modificación de su estado

   Figura 22. Formulario para la edición de la cotización y modificación de su estado. Fuente: www.odoo.es

Esta última acción cambia el estado del presupuesto a **PEDIDO DE VENTA** y
además presenta nuevas acciones como **CREAR FACTURA** (véase figura 23).

.. figure:: figura_023.png
   :alt: Confirmación de una venta

   Figura 23. Confirmación de una venta. Fuente: www.odoo.es

Accediendo al menú **PEDIDOS**, **PEDIDOS**, se puede observar que el pedido ya
aparece en el formulario de **PEDIDOS DE VENTA**, por lo que ya está
adecuadamente registrado en el sistema.

Gestión de inventarios
----------------------

Una vez que el pedido ha sido introducido en el sistema, hay que gestionar su
entrega al cliente. En el caso de que un producto se gestione contra stock, se
debe comprobar la existencia de unidades disponibles del producto que se desea
servir al cliente. Para ello se debe acceder al módulo **INVENTARIO** y luego al
menú superior **DATOS PRINCIPALES**, **PRODUCTOS**, tal y como se muestra en la
siguiente figura 24.

.. figure:: figura_024.png
   :alt: Stock disponible

   Figura 24. Stock disponible. Fuente: www.odoo.es

Es posible comprobar el stock desde el formulario de **TRANSFERENCIAS** del menú
**OPERACIONES**, dentro del módulo de **INVENTARIOS**. Si el estado de estas
existencias es **PREPARADO** indica que había suficiente stock en almacén para
servirlo (véase figura 25). En caso de que no hubiera habido suficiente stock
para servirlo en almacén, su estado sería el de **EN ESPERA**, indicativo de que
es necesario producir nuevas unidades del producto para poder servir el pedido.

.. figure:: figura_025.png
   :alt: Movimiento de existencias tras la introducción del pedido

   Figura 25. Movimiento de existencias tras la introducción del pedido. Fuente: www.odoo.es

Una vez enviado el producto al cliente, se debe registrar este hecho en el ERP,
accediendo al módulo de **VENTAS**, submenú lateral **PEDIDOS**, **PEDIDOS** y
seleccionado el pedido enviado. A continuación, se debe pulsar el botón
**ENTREGA** situado en la parte superior derecha de la pantalla, tal y como se
indica en la figura 26.

.. figure:: figura_026.png
   :alt: Registro de la entrega del pedido

   Figura 26. Registro de la entrega del pedido. Fuente: www.odoo.es

Para modificar una entrega, se debe pulsar el botón **EDITAR**. En el campo
**HECHO** se introducirá el número de unidades enviadas al cliente (véase figura
27).

.. figure:: figura_027.png
   :alt: Registro del envío del pedido al cliente

   Figura 27. Registro del envío del pedido al cliente. Fuente: www.odoo.es

En caso de no disponer de unidades suficientes para cubrir completamente el
pedido, se puede registrar una entrega parcial del mismo, y una vez producidas
las unidades para completar la entrega, se pueden registrar posteriormente en el
sistema.

Una vez indicadas las unidades en el campo **HECHO** del envío, se debe pulsar
el botón **GUARDAR** de la parte superior y luego el botón **VALIDAR**. De esta
manera queda registrado definitivamente el envío. Esta situación es posible
verla en el estado del envío que aparece como **HECHO**, tal y como aparece en
la figura 28.

.. figure:: figura_028.png
   :alt: Estado final del envío del pedido en el sistema

   Figura 28. Estado final del envío del pedido en el sistema. Fuente: www.odoo.es

Es posible visualizar el pedido efectuado en otros apartados del ERP. Por
ejemplo, en el **MÓDULO INVENTARIO**, menú **DATOS PRINCIPALES**,
**PRODUCTOS** (véase figura 29).

.. figure:: figura_029.png
   :alt: Inventario de productos

   Figura 29. Inventario de productos. Fuente: www.odoo.es

Por otra parte, en el menú **OPERACIONES**, del submenú **TRANSFERENCIAS**, es
posible ver cómo el movimiento de existencias que anteriormente se encontraba en
estado **RESERVADO**, después de estos últimos pasos, se transforma en **HECHO**
(véase figura 30).

.. figure:: figura_030.png
   :alt: Movimientos de existencias del sistema

   Figura 30. Movimientos de existencias del sistema. Fuente: www.odoo.es

También se puede acceder al formulario del producto mediante el módulo
**INVENTARIO**, submenú **PRODUCTOS**, en **DATOS PRINCIPALES** (véase figura
31).

.. figure:: figura_031.png
   :alt: Ventas del producto

   Figura 31. Ventas del producto. Fuente: www.odoo.es

Aunque el proceso de la gestión del pedido está concluido, se debe verificar si
el stock de seguridad es inferior al valor del campo **CANTIDAD MÍNIMA** de la
regla de reabastecimiento.

En el caso de ruptura del stock de seguridad, se debe fabricar el número
necesario de unidades de reposición. La comprobación se puede realizar en cada
envío, aunque una opción más recomendable es, tras enviar el pedido, acceder al
menú **INVENTARIO**, **OPERACIONES** y pulsar el botón **EJECUTAR
PLANIFICADORES** (véase figura 32).

.. figure:: figura_032.png
   :alt: Activación de la opción ejecutar planificadores

   Figura 32. Activación de la opción ejecutar planificadores. Fuente: www.odoo.es

Esta opción permite la verificación del cumplimiento de todos los stocks de
seguridad. Cuando el sistema detecta que no se cumple alguno de ellos, lanza
automáticamente las órdenes oportunas para solucionar la incidencia, ya sea un
producto que se deba fabricar o uno que se deba comprar a un proveedor.

Si el stock de seguridad que se ha roto es el de un producto fabricado por la
empresa, se debe realizar la comprobación de que se ha lanzado una orden de
producción. Se accede desde el menú **FABRICACIÓN**, **OPERACIONES**,
**ÓRDENES DE PRODUCCIÓN** (véase figura 33).

.. figure:: figura_033.png
   :alt: Ejemplo de nueva orden de producción visualizada desde la opción Ejecutar Planificadores

   Figura 33. Ejemplo de nueva orden de producción visualizada desde la opción Ejecutar Planificadores. Fuente: www.odoo.es

En la opción **TRANSFERENCIAS** del menú **OPERACIONES** en el módulo de
**INVENTARIO**, se muestran las necesidades de materiales para producir dicha
orden de producción (véase figura 34).

.. figure:: figura_034.png
   :alt: Movimientos de existencias del sistema

   Figura 34. Movimientos de existencias del sistema. Fuente: www.odoo.es

El estado actual de algunas órdenes de producción es el de **EN ESPERA**, lo que
indica que el sistema está a la espera de que se compruebe si existe suficiente
stock de los diversos componentes para poder ejecutar la orden de producción y,
en caso de que exista, sean asignados a la misma.

Para comprobar la disponibilidad y así iniciar la orden de producción, se debe
acceder a la orden de producción, a través del módulo **FABRICACIÓN**,
**OPERACIONES**, submenú **ÓRDENES DE PRODUCCIÓN** y pulsar sobre la orden de
producción creada (véase figura 35).

.. figure:: figura_035.png
   :alt: Formulario de la orden de producción

   Figura 35. Formulario de la orden de producción. Fuente: www.odoo.es

En el nuevo formulario que aparece de la orden de producción, se puede comprobar
el listado de componentes necesarios para producirla, y las cantidades necesarias
de los mismos. Asimismo, también indica las unidades reservadas para la misma.

Antes de comprobar la disponibilidad, desde el botón superior **COMPROBAR
DISPONIBILIDAD**, las cantidades actuales de los dos primeros componentes son
todas iguales a 0 (véase figura 36).

.. figure:: figura_036.png
   :alt: Formulario de la orden de producción donde se muestran los componentes que faltan

   Figura 36. Formulario de la orden de producción donde se muestran los componentes que faltan. Fuente: www.odoo.es

Las cantidades de stock no disponibles se marcan en rojo en el listado de
componentes. En el módulo **INVENTARIO**, submenú de **TRANSFERENCIAS**, es
posible también ver este hecho.

Para poder reponer las unidades que se encuentran **EN ESPERA** (con reglas de
reabastecimiento) y sean adquiridas del exterior, se debe pulsar la opción
**EJECUTAR PLANIFICADORES** del menú **INVENTARIO**.

Al igual que en el caso anterior, siempre que se detecte la falta de existencias
en productos que se fabrican contra stock o se adquieren de proveedores, se debe
pulsar la opción **EJECUTAR PLANIFICADORES** para que así se creen las órdenes
de producción y/o de compra oportunas.

Una vez pulsada la opción **EJECUTAR PLANIFICADORES**, el sistema crea las
órdenes de compra de los productos que falten. Dichas órdenes se observan
accediendo al menú **COMPRAS**, submenú **SOLICITUDES DE PRESUPUESTO** (véase
figura 37).

.. figure:: figura_037.png
   :alt: Formulario de solicitudes de presupuesto

   Figura 37. Formulario de solicitudes de presupuesto. Fuente: www.odoo.es

Una solicitud de presupuesto recoge la voluntad de adquisición de un determinado
producto/componente a un proveedor por parte de la empresa, aunque su estado no
es firme. Para que dicha solicitud quede en firme se debe **CONFIRMAR PEDIDO**
(parte superior) en el sistema por una persona autorizada, normalmente del
Departamento de Compras (véase figura 38).

.. figure:: figura_038.png
   :alt: Formulario de gestión de la solicitud de presupuesto

   Figura 38. Formulario de gestión de la solicitud de presupuesto. Fuente: www.odoo.es

Al igual que en el caso de los pedidos de venta, se pueden enviar por correo
electrónico las solicitudes de cotización de las compras de componentes, a las
partes interesadas, con el fin de negociar las condiciones.

Tras confirmar el pedido, se puede simular la recepción ya del pedido de compra,
pulsando para ello el botón que aparece en la parte superior de **RECIBIR
PRODUCTOS** y en la nueva ventana que aparece, el botón **EDITAR**, y en el
campo **HECHO**, indicando la recepción de la totalidad del pedido (véanse
figuras 39 y 40).

.. figure:: figura_039.png
   :alt: Formulario de gestión de la orden de compra

   Figura 39. Formulario de gestión de la orden de compra. Fuente: www.odoo.es

.. figure:: figura_040.png
   :alt: Formulario de gestión de la recepción del pedido de compra

   Figura 40. Formulario de gestión de la recepción del pedido de compra. Fuente: www.odoo.es

Para confirmar la recepción del pedido se debe pulsar el botón **VALIDAR**, y
para registrarlo, se pulsa el botón **GUARDAR**. Una vez realizados estos pasos,
el presupuesto desaparece del listado de solicitudes y aparece con el estado
**PARA FACTURAR** del submenú lateral **PEDIDOS DE COMPRA**.

Para visualizar el stock de los productos se puede acceder al menú
**INVENTARIOS**, submenú **PRODUCTOS**.

Con el fin de modificar la orden de producción creada anteriormente y asignar el
nuevo stock a los componentes que faltaban se debe acceder al menú
**FABRICACIÓN**, submenú **ÓRDENES DE PRODUCCIÓN**, editando la orden de
producción introducida y pulsando sobre el botón **COMPROBAR DISPONIBILIDAD**.
De este modo, se asignan los componentes faltantes desde stock y se habilita ya
la posibilidad de lanzar la orden de producción mediante el botón (véase figura
41) que aparece al pulsar en **ÓRDENES DE TRABAJO** y posteriormente en
**EMPEZAR A TRABAJAR**.

.. figure:: figura_041.png
   :alt: Orden de producción con las cantidades de componentes asignadas

   Figura 41. Orden de producción con las cantidades de componentes asignadas. Fuente: www.odoo.es

Una vez que las unidades se encuentran en stock, se pasa a realizar el pedido.
Para comenzar el proceso, se debe pulsar **EMPEZAR A TRABAJAR** (véase figura
41). Pulsando el botón **PRODUCCIÓN ACTUAL** se indica la cantidad de unidades
producidas. Una vez finalizado este procedimiento, se debe pulsar el botón
**HECHO** ubicado en la parte superior. Finalmente, hay que pulsar el botón
**GUARDAR**. La información concerniente a la nueva producción se puede visualizar
desde el listado de productos.

Si se visualiza el formulario del producto en concreto que ha sido producido, se
puede acceder a todos los movimientos que este ha sufrido desde el botón
**TRAZABILIDAD** (véase figura 42). Se pueden ordenar los eventos por fechas
pulsando sobre el campo **FECHA PREVISTA**.

.. figure:: figura_042.png
   :alt: Trazabilidad del producto

   Figura 42. Trazabilidad del producto. Fuente: www.odoo.es

Gestión de ventas de productos manufacturados bajo pedido
=========================================================

Para finalizar el presente capítulo, se analiza un ejemplo con un producto que
es fabricado bajo pedido en la empresa. Se supone que se dispone de stock cero.
El pedido entra cuando se lanza una orden de producción. Se debe introducir y
confirmar el pedido en el sistema, tal como se muestra en la figura 43, siguiendo
las explicaciones del apartado 3.1.1.

.. figure:: figura_043.png
   :alt: Ejemplo de información sobre el pedido para introducir en el sistema

   Figura 43. Ejemplo de información sobre el pedido para introducir en el sistema. Fuente: www.odoo.es

Al tratarse de un producto bajo pedido y sin stock, el ERP genera una orden de
producción por las mismas unidades solicitadas. Dicha orden automática se puede
visualizar accediendo al menú **FABRICACIÓN**, submenú **ÓRDENES DE
PRODUCCIÓN**.

A diferencia de la fabricación contra stock, en la que se debe lanzar la opción
**EJECUTAR PLANIFICADORES** para comprobar si se había roto dicho stock y, si es
así, lanzar una orden de producción, en la fabricación bajo pedido (siempre que
se registre un pedido), el ERP lanza una orden de producción para cubrir dicho
pedido (véase figura 44).

Para procesar la orden de producción se debe acceder a la misma pulsando sobre
ella. Posteriormente, se debe pulsar sobre el botón **COMPROBAR LA
DISPONIBILIDAD** para verificar si existe stock de todos los componentes
necesarios para llevar a cabo la orden de producción y reservar los componentes
disponibles.

.. figure:: figura_044.png
   :alt: Detalle de la orden de producción donde se han asignado todos sus componentes

   Figura 44. Detalle de la orden de producción donde se han asignado todos sus componentes. Fuente: www.odoo.es

Para indicar al sistema el comienzo de la producción, hay que pulsar el botón
**EMPEZAR A TRABAJAR**, que registra las unidades pendientes de producir. Una
vez realizado este paso, se debe notificar al sistema su finalización mediante el
botón **HECHO**. Ambas opciones se encuentran en la parte superior.

La finalización de la producción se puede comprobar desde el menú **INVENTARIO**,
submenú **PRODUCTOS**. Para servir estas unidades al cliente se debe acceder a
su pedido, en el módulo **VENTAS**, submenú **PEDIDOS**, **PEDIDOS**. Una vez
asignadas las unidades enviadas mediante el campo **HECHO**, se debe pulsar el
botón **ENTREGA**, validando el envío con el botón **VALIDAR** (véase figura 45).

.. figure:: figura_045.png
   :alt: Validación del envío del producto

   Figura 45. Validación del envío del producto. Fuente: www.odoo.es

Finalmente, para comprobar si tras la orden de producción se ha roto el stock de
alguno de los componentes se debe ejecutar la opción **EJECUTAR PLANIFICADORES**
del menú **INVENTARIO**. Al detectarse la rotura de stock de algún componente,
se debe crear la orden de compra correspondiente mediante el menú **COMPRAS**,
**SOLICITUDES DE PRESUPUESTO**.
