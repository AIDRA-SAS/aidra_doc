TEMA 4: GESTIÓN CONTABLE
========================

En el presente capítulo se muestra la operativa de creación de facturas,
asociadas a los pedidos de ventas y compras ya analizados. También se muestra
cómo dar de alta asientos contables, para poder realizar la contabilización. Es
posible, entre otras funciones, anotar registros de cobros y pagos, préstamos o
nóminas. Se capacita al alumno para aprender a consultar los estados contables
de la empresa, tales como Libro Mayor, Cuenta de Pérdidas y Ganancias o Balance
de Situación.

Creación y contabilización de facturas de venta y de compra
===========================================================

Para crear las facturas asociadas a los pedidos de venta registrados se debe
acceder al módulo **VENTAS**, submenú **PEDIDOS**, **PEDIDOS**, todos ellos en
el estado **A FACTURAR** (véase figura 46).

.. figure:: figura_046.png
   :alt: Pedidos de venta dados de alta en el sistema

   Figura 46. Pedidos de venta dados de alta en el sistema. Fuente: www.odoo.es

Para proceder a la facturación de estos se debe acceder al pedido pertinente y
pulsar sobre el botón ubicado en la parte superior izquierda **CREAR FACTURA**
(véase figura 47).

.. figure:: figura_047.png
   :alt: Proceso de creación de la factura de venta

   Figura 47. Proceso de creación de la factura de venta. Fuente: www.odoo.es

Existen cuatro opciones a completar:

* **LÍNEAS DE FACTURA**: si desea facturar las líneas de factura, ignorando los
  anticipos que haya recibido anteriormente.
* **LÍNEAS A FACTURAR (deducir pagos por adelantado)**: si desea facturar las
  líneas de factura, deduciendo los anticipos que haya recibido anteriormente.
  Esta es la opción predeterminada, ya que permite comprobar la existencia o no
  de anticipos.
* **DEPÓSITO (porcentaje)**: importe porcentual del anticipo.
* **DEPÓSITO (cantidad fija)**: cantidad del anticipo.

Al seleccionar **LÍNEAS DE FACTURACIÓN**, se debe pulsar **CREAR Y VER
FACTURAS**. Las facturas se generan en modo borrador, pudiendo ser modificadas
antes de ser finalmente validadas (véase figura 48).

.. figure:: figura_048.png
   :alt: Factura en estado borrador

   Figura 48. Factura en estado borrador. Fuente: www.odoo.es

En este momento, la factura, aunque en estado borrador, ya aparece en el módulo
Contabilidad, apartado **CLIENTES**, **FACTURAS**. Se puede **EDITAR** la factura
ajustando, por ejemplo, la **FECHA DE FACTURA**, **TÉRMINOS DE PAGO**. La cuenta
contable asignada a la venta en este ejemplo ilustrativo es la de 101200 de
**ACCOUNT RECEIVABLE**.

En la pestaña **OTRA INFORMACIÓN** donde se puede asignar, entre otros datos, la
cuenta contable del cliente para proceder a su contabilización y el tipo de
cliente de qué se trata. En esta pestaña se puede seleccionar en el campo
**POSICIÓN FISCAL**, la opción **RÉGIMEN NACIONAL**, si el cliente es nacional.
Por otra parte, en el campo **CUENTA** se puede crear y editar la cuenta contable
asociada al cliente, lo que permite llevar una gestión contable personalizada del
mismo.

Los códigos de cuenta de los clientes empiezan, en algunos casos en el ámbito
español, por 430000 y son del tipo **POR COBRAR**. El tipo de **IMPUESTOS POR
DEFECTO** es el S_IVA21, es decir, un 21 % de IVA. Cuando se realizan cambios en
las cuentas de los clientes se debe seleccionar posteriormente la opción
**GUARDAR** para almacenar la nueva cuenta contable asociada al cliente. La
figura 49 muestra un ejemplo de una cuenta contable asociada a un cliente.

.. figure:: figura_049.png
   :alt: Datos por introducir en la nueva cuenta contable de un cliente

   Figura 49. Datos por introducir en la nueva cuenta contable de un cliente. Fuente: www.odoo.es

El IVA repercutido debe mostrarse en la cuenta contable 477000 en el caso de
España. En las figuras se muestran los datos por defecto de la base de datos de
demostración (Código 101200–Account receivable) que difieren de los que se
muestran cuando se abre una base de datos nueva (para un ejemplo contable
español). Las siguientes figuras (50 y 51) muestran los datos que se deben
introducir en las pestañas **LÍNEA DE FACTURA** y **OTRA INFORMACIÓN**.

.. figure:: figura_050.png
   :alt: Datos por introducir para la creación y contabilización de la factura de un cliente: Pestaña Líneas de Factura

   Figura 50. Datos por introducir para la creación y contabilización de la factura de un cliente: Pestaña Líneas de Factura. Fuente: www.odoo.es

.. figure:: figura_051.png
   :alt: Datos por introducir para la creación y contabilización de la factura de un cliente: Pestaña Otra Información

   Figura 51. Datos por introducir para la creación y contabilización de la factura de un cliente: Pestaña Otra Información. Fuente: www.odoo.es

Finalmente, y si todo es correcto, para crear y contabilizar la factura, se deben
pulsar consecutivamente los botones **GUARDAR** y **VALIDAR**.

Tras todo el proceso, en el módulo **VENTAS**, **PEDIDOS**, **PEDIDOS**, deben
aparecer los pedidos introducidos en estado **FACTURADO** (véase figura 52).

.. figure:: figura_052.png
   :alt: Listado de pedidos de venta

   Figura 52. Listado de pedidos de venta. Fuente: www.odoo.es

De la misma manera, en el módulo **CONTABILIDAD**, opción **CLIENTES**,
**FACTURAS**, los pedidos deben aparecer como facturas en estado **ABIERTO**,
dado que están pendiente de cobro (véase figura 53).

.. figure:: figura_053.png
   :alt: Listado de facturas de venta existentes

   Figura 53. Listado de facturas de venta existentes. Fuente: www.odoo.es

Una vez gestionada la facturación y contabilización de los pedidos de venta, se
deben crear y contabilizar las facturas de compra. Para ello se debe pulsar en
el módulo **COMPRA**, opción **COMPRA**, **PEDIDOS DE COMPRA**. El listado de
pedidos puede encontrarse en el estado **PARA FACTURAR** mediante el uso de los
filtros en la parte superior (véase figura 54).

.. figure:: figura_054.png
   :alt: Pedidos de compra para facturar

   Figura 54. Pedidos de compra para facturar. Fuente: www.odoo.es

Si se selecciona uno de estos pedidos se puede proceder a su facturación pulsando
el botón **CREAR** para registrar la factura recibida del proveedor (véase
figura 55).

.. figure:: figura_055.png
   :alt: Registro de la factura del proveedor

   Figura 55. Registro de la factura del proveedor. Fuente: www.odoo.es

En el formulario de alta de factura de un proveedor se deben introducir los datos
del campo de **FECHA DE FACTURA** y **FECHA DE VENCIMIENTO** del pago de la
factura del proveedor. La cuenta contable donde se contabiliza la factura de
compra es la cuenta 600000 de **COMPRAS DE MERCADERÍAS**, y también la cuenta
contable de **IVA SOPORTADO** de código 472000 (véase ejemplo en figura 56),
según el plan contable que aplique en cada caso.

.. figure:: figura_056.png
   :alt: Detalle de los datos de la factura del proveedor

   Figura 56. Detalle de los datos de la factura del proveedor. Fuente: www.odoo.es

La pestaña **OTRA INFORMACIÓN** contiene información de la cuenta contable
asociada al proveedor. Por defecto, aparece seleccionada la cuenta contable por
defecto en el sistema, considerando que el proveedor es una empresa de servicios.
Si el proveedor no es de servicios se debe seleccionar otra cuenta
**PROVEEDORES**, pulsando sobre el menú desplegable del campo **CUENTA** y
seleccionando la opción **CREAR Y EDITAR**.

En el nuevo formulario, se debe añadir el código de cuenta contable, por ejemplo
el 400001, el nombre de la cuenta contable a la que se puede asignar el mismo que
el nombre del proveedor de la factura que se está gestionando, y el tipo de
cuenta contable, que en este caso es **A PAGAR**. Por último, en el campo
**IMPUESTOS POR DEFECTO** se debe seleccionar la opción P_IVA21_BC, es decir, un
21 % IVA SOPORTADO (OPERACIONES CORRIENTES). Tras ello, se debe seleccionar la
opción **GUARDAR** para almacenar la nueva cuenta contable asociada al proveedor.
La siguiente figura 57 muestra un ejemplo.

.. figure:: figura_057.png
   :alt: Datos por introducir en la cuenta contable de un proveedor

   Figura 57. Datos por introducir en la cuenta contable de un proveedor. Fuente: www.odoo.es

Una vez ya creado e introducido el número de cuenta del proveedor, se le puede
asignar una fecha de contabilización a través del campo **FECHA CONTABLE**. Si
la fecha de contabilización es la misma que la de la factura, se debe dejar el
campo en blanco. La figura 58 y la figura 59 muestran ejemplos de datos por
introducir en las pestañas, **CUENTA** y **OTRA INFORMACIÓN**, para la creación
de la factura del proveedor.

.. figure:: figura_058.png
   :alt: Datos por introducir para la creación y gestión de las facturas al proveedor: Pestaña Cuenta

   Figura 58. Datos por introducir para la creación y gestión de las facturas al proveedor: Pestaña Cuenta. Fuente: www.odoo.es

.. figure:: figura_059.png
   :alt: Datos por introducir para la creación y gestión de las facturas al proveedor: Pestaña

   Figura 59. Datos por introducir para la creación y gestión de las facturas al proveedor: Pestaña. Fuente: www.odoo.es

Si todo es correcto, se debe pulsar el botón **GUARDAR** y, tras ello, el de
**VALIDAR** para guardar y confirmar la factura del proveedor.

En el módulo **COMPRAS**, **PEDIDOS**, deben aparecer los pedidos en estado
**FACTURAS RECIBIDAS** (véase figura 60), utilizando de nuevo el filtro. Este
estado hace referencia a una situación en el que el pedido ha sido facturado,
pero que todavía está pendiente de pago.

.. figure:: figura_060.png
   :alt: Listado de pedidos de compra

   Figura 60. Listado de pedidos de compra. Fuente: www.odoo.es

En el módulo **CONTABILIDAD**, opción **PROVEEDORES**, **FACTURAS**, deberían
aparecer los pedidos como facturas en estado **ABIERTO**, pendientes de pago al
proveedor (véase figura 61).

.. figure:: figura_061.png
   :alt: Listado de facturas de compra existentes en el sistema

   Figura 61. Listado de facturas de compra existentes en el sistema. Fuente: www.odoo.es

En el módulo **CONTABILIDAD** se muestra un resumen con información importante
relacionada con los aspectos contables de la empresa (véase figura 62).

.. figure:: figura_062.png
   :alt: Resumen de la información contable

   Figura 62. Resumen de la información contable. Fuente: www.odoo.es

Registro de cobros y pagos de facturas
======================================

Tras haber registrado y contabilizado las facturas, tanto de venta como de
compra, se debe proceder al cobro y pago de las mismas.

Para introducir el cobro de una factura de venta, se debe acceder al módulo de
**CONTABILIDAD**, submenú **CLIENTES**, **FACTURAS**, se accede a la factura en
concreto y se pulsa sobre el botón **REGISTRAR PAGO** ubicado en la parte
superior de la pantalla (véase figura 63).

.. figure:: figura_063.png
   :alt: Registro del pago del cliente

   Figura 63. Registro del pago del cliente. Fuente: www.odoo.es

En la nueva ventana se deben indicar los datos referentes al cobro del cliente
como:

* **DIARIO DE PAGO**: espacio donde registrar el ingreso percibido del cliente
  por la venta. Las opciones son **BANCO**, para indicar que se cobra por medio
  del banco; o **EFECTIVO** para indicar que se cobra en efectivo.
* **CANTIDAD A PAGAR**: importe que abona el cliente en el cobro.
* **FECHA DE PAGO**: fecha en la que se efectúa el cobro.
* **CONCEPTO**: código de la factura que se está cobrando.

La figura 64 presenta un ejemplo de formulario de registro de cobros de facturas.

.. figure:: figura_064.png
   :alt: Formulario de registro de cobros de facturas

   Figura 64. Formulario de registro de cobros de facturas. Fuente: www.odoo.es

Una vez verificados los anteriores conceptos se debe seleccionar la opción
**VALIDAR** para registrar el cobro de la factura. En el módulo de
**CONTABILIDAD**, **CLIENTES**, **FACTURAS**, se puede comprobar que la factura
ya se encuentra en estado **PAGADO** (véase figura 65).

.. figure:: figura_065.png
   :alt: Listado de facturas de cliente

   Figura 65. Listado de facturas de cliente. Fuente: www.odoo.es

Para introducir el pago de una factura de compra a un proveedor, se debe acceder
al módulo de **CONTABILIDAD**, **PROVEEDORES**, **FACTURAS**. Seleccionando una
factura pendiente de pago se debe pulsar sobre el botón **REGISTRAR PAGO**,
ubicado en la parte superior izquierda de la pantalla (véase figura 66).

.. figure:: figura_066.png
   :alt: Registro del pago

   Figura 66. Registro del pago. Fuente: www.odoo.es

Se deberán indicar los datos referentes al pago al proveedor como:

* **DIARIO DE PAGO**: indica el origen de donde procede el pago al proveedor.
  Las opciones son **BANCO**, para indicar que se paga por medio del banco; o
  **EFECTIVO** para indicar que se paga en efectivo.
* **CANTIDAD A PAGAR**: importe que se abona al proveedor en el pago.
* **FECHA DE PAGO**: fecha en la que se efectúa el pago.
* **CONCEPTO** (o **CIRCULAR**): código de la factura que se está pagando.

Una vez revisados los campos, se debe pulsar sobre **VALIDAR** para registrar el
pago de la factura (véase figura 67).

.. figure:: figura_067.png
   :alt: Formulario de registro de pagos de facturas

   Figura 67. Formulario de registro de pagos de facturas. Fuente: www.odoo.es

En el módulo **CONTABILIDAD**, submenú **PROVEEDORES**, **FACTURAS**, se puede
comprobar que la factura ya se encuentra en estado **PAGADO**, tal y como se
muestra en la figura 68.

.. figure:: figura_068.png
   :alt: Listado de facturas del proveedor

   Figura 68. Listado de facturas del proveedor. Fuente: www.odoo.es

En la pantalla de resumen, tras pulsar en el módulo **CONTABILIDAD**, los datos
deben actualizarse con los nuevos cobros y pagos (véase figura 69).

.. figure:: figura_069.png
   :alt: Resumen de la información contable

   Figura 69. Resumen de la información contable. Fuente: www.odoo.es

Dentro de este módulo de **CONTABILIDAD**, también se puede acceder a los
**ASIENTOS CONTABLES** a través del menú **CONTABILIDAD** y, tras desactivar el
filtro mediante el botón con forma de «x» situado en la parte superior derecha
(véase figura 70), se puede acceder a los asientos contables creados
automáticamente al registrar las facturas de venta/compra y los cobros/pagos
(véase figura 71). Al pulsar sobre cada uno de los **ASIENTOS CONTABLES**, se
accede al detalle de los mismos.

.. figure:: figura_070.png
   :alt: Desactivación del filtro predefinido

   Figura 70. Desactivación del filtro predefinido. Fuente: www.odoo.es

.. figure:: figura_071.png
   :alt: Listado de asientos contables creados automáticamente

   Figura 71. Listado de asientos contables creados automáticamente. Fuente: www.odoo.es

Alta de asientos contables
==========================

Complementariamente al registro y contabilización de facturas, así como de sus
pagos y cobros, se deben dar de alta asientos contables vinculados a actividades
diversas.

Para proceder con el alta de un asiento contable, se debe acceder al módulo de
**CONTABILIDAD**, opción **ASIENTOS CONTABLES** del menú **CONTABILIDAD** y
pulsar el botón **CREAR** (véase figura 72).

.. figure:: figura_072.png
   :alt: Creación de un asiento contable

   Figura 72. Creación de un asiento contable. Fuente: www.odoo.es

Una vez en el formulario de alta del asiento contable, se procede a introducir
los datos relacionados con el mismo. El primer campo por introducir es el de
**DIARIO**. En este caso, se deja sin modificaciones, en la opción **OPERACIONES
VARIAS (EUR)**. En el campo **FECHA**, se debe introducir la fecha del pago. En
el campo **REFERENCIA** se incluye una descripción del asiento.

Seleccionando el enlace con el texto **AÑADIR REGISTRO** de la parte inferior,
se añaden los diferentes apuntes contables vinculados con el asiento (véase
figura 73).

.. figure:: figura_073.png
   :alt: Introducción de un apunte contable

   Figura 73. Introducción de un apunte contable. Fuente: www.odoo.es

Cuando el asiento está cuadrado, y la suma del Debe coincide con la del Haber se
puede proceder a su guardado y contabilización. Para ello, se debe seleccionar en
primer lugar el botón **GUARDAR** ubicado en la parte superior y,
posteriormente, el botón **CONTABILIZAR** (o **PUBLICAR**) (véase figura 74).

.. figure:: figura_074.png
   :alt: Guardado y contabilización en el formulario de alta de asientos contables

   Figura 74. Guardado y contabilización en el formulario de alta de asientos contables. Fuente: www.odoo.es

Una vez contabilizado, el apunte contable queda registrado en el sistema. En
caso de que el asiento no esté cuadrado, el sistema informa de este hecho.

Consulta de estados contables
=============================

Lo primero es visualizar el **LIBRO DIARIO DE LA EMPRESA**, es decir, el listado
de asientos contables por fecha. Para ello, se debe acceder al módulo
**CONTABILIDAD** y pulsar en la opción **ASIENTOS CONTABLES**, deshabilitando el
filtro que aparece por defecto que solo muestra los asientos contables vinculados
a **OPERACIONES VARIAS** (véase figura 75).

.. figure:: figura_075.png
   :alt: Filtro para eliminar en el listado de asientos contables

   Figura 75. Filtro para eliminar en el listado de asientos contables. Fuente: www.odoo.es

Tras eliminar el filtro, se puede visualizar el listado de asientos contables que
se han registrado en el sistema. Pulsando sobre cualquier de ellos se pueden
visualizar los apuntes contables que conforman el asiento.

De la misma manera que se consulta el **LIBRO DIARIO**, se puede también
consultar el **LIBRO MAYOR** de la empresa, el cual muestra los apuntes en el
Debe y Haber de cada cuenta contable registrados en el sistema y su saldo. Para
ello se debe acceder al módulo **CONTABILIDAD**, submenú **INFORMES**, opción
**LIBRO MAYOR**. Tras seleccionar la opción señalada, se muestra el informe
correspondiente. Se pueden modificar los datos visibles según las preferencias.

.. figure:: figura_076.png
   :alt: Formulario de configuración del informe del Libro Mayor

   Figura 76. Formulario de configuración del informe del Libro Mayor. Fuente: www.odoo.es

Las opciones que se incluyen este formulario son las siguientes:

* **MOVIMIENTOS DESTINO**: permite elegir entre mostrar solo los asientos
  contabilizados o mostrar todos los asientos, estén o no contabilizados.
* **ORDENAR POR**: permite elegir el orden en el que se muestran los apuntes.
* **MOSTRAR CUENTAS**: permite seleccionar las cuentas que se muestran. Se
  dispone de tres opciones diferentes para seleccionar: **TODAS LAS CUENTAS**,
  **SOLO LAS QUE TIENEN MOVIMIENTOS** o **LAS QUE TIENEN SALDO DISTINTO DE
  CERO**.
* **INCLUIR SALDO INICIAL**: permite indicar al sistema que incluya el saldo
  inicial de cada cuenta en la fecha de inicio.
* **FECHA DE INICIO**: fecha a partir de la cual se seleccionan los apuntes que
  se van a mostrar en el Libro Mayor.
* **FECHA FINALIZACIÓN**: fecha hasta la cual se seleccionan los apuntes que se
  van a mostrar en el Libro Mayor.
* **DIARIOS**: diarios que se seleccionan para mostrar en el Libro Mayor. Por
  defecto están todos. Se debe recordar que un diario agrupa un número concreto
  de cuentas contables.

Al pulsar el botón **IMPRIMIR** se genera un archivo PDF, donde, tras abrirlo
con un lector de archivos PDF, se puede ver el Libro Mayor. La primera página del
documento obtenido del ejemplo se observa en la figura 77.

.. figure:: figura_077.png
   :alt: Informe del Libro Mayor

   Figura 77. Informe del Libro Mayor. Fuente: www.odoo.es

El informe, que consta de tres páginas, muestra el listado de cuentas contables
junto con los apuntes contabilizados en cada una de ellas durante el período de
fechas seleccionado y sus saldos.

Junto con el Libro Mayor, se puede obtener el informe del **BALANCE DE
COMPROBACIÓN O DE SUMAS Y SALDOS**. Este informe, al que se accede desde el
módulo **CONTABILIDAD** a través de la opción que está justo debajo de la del
**LIBRO MAYOR** en el menú **CONTABILIDAD**, permite obtener un listado de las
cuentas contables con la suma de saldos en el Debe y el Haber, así como el saldo
pendiente en cada una de ellas.

Tras seleccionar la opción **BALANCE DE COMPROBACIÓN O DE SUMAS Y SALDOS**, y al
igual que en Libro Mayor, se pueden seleccionar una serie de parámetros para la
configuración del informe. Los campos disponibles son:

* **MOVIMIENTOS DESTINO**: permite elegir entre mostrar solo los asientos
  contabilizados o mostrar todos los asientos, estén o no contabilizados.
* **MOSTRAR CUENTAS**: permite seleccionar las cuentas que se mostrarán. Se
  dispone de tres opciones diferentes para seleccionar: **TODAS LAS CUENTAS**,
  **SOLO LAS QUE TIENEN MOVIMIENTOS** o **LAS QUE TIENEN SALDO DISTINTO DE
  CERO**.
* **FECHA DE INICIO**: fecha desde la cual se seleccionan los apuntes que se van
  a mostrar en el Balance de Comprobación.
* **FECHA FINALIZACIÓN**: fecha hasta la cual se seleccionan los apuntes que se
  van a incluir en el Balance de Comprobación.

Al pulsar el botón **IMPRIMIR** se genera un archivo PDF, donde, tras abrirlo
con un lector de archivos PDF, se puede obtener el Balance de Comprobación
(véase figura 78).

.. figure:: figura_078.png
   :alt: Balance de Comprobación

   Figura 78. Balance de Comprobación. Fuente: www.odoo.es

Para obtener el informe del **BALANCE DE SITUACIÓN** de la empresa se debe
acceder a la opción **BALANCE DE SITUACIÓN**, que está en el menú
**CONTABILIDAD** debajo de la opción **BALANCE DE COMPROBACIÓN**.

Tras pulsar en dicha opción, y al igual que en los informes anteriores, se puede
configurar su información visible. Las opciones disponibles son:

* **INFORMES FINANCIEROS**: permite seleccionar los informes financieros que se
  quieren mostrar. De forma preconfigurada aparecen el Balance de Situación y el
  informe de Ganancias y Pérdidas.
* **MOVIMIENTOS DESTINO**: permite elegir en el informe entre mostrar solo los
  asientos contabilizados o mostrar todos los asientos, estén o no contabilizados.
* **HABILITAR COMPARACIÓN**: permite incluir una nueva columna en el informe
  donde muestra los datos filtrados según otras características, por ejemplo,
  otro rango de fechas diferentes al general del informe.
* **MOSTRAR COLUMNAS DEBE/HABER**: permite indicar si se desean incluir o no las
  columnas Debe/Haber en el informe. En caso incluirlas, en lugar de mostrar solo
  el saldo pendiente en cada cuenta, se mostrarían desglosados los saldos del
  Debe y del Haber de las mismas.
* **FECHA DE INICIO**: fecha a partir de la cual se seleccionan los apuntes que
  se van a incluir en el Balance de Situación.
* **FECHA FINALIZACIÓN**: fecha hasta la cual se seleccionan los apuntes que se
  van a incluir en el Balance de Situación.

Una vez seleccionadas las opciones se debe pulsar sobre el botón **IMPRIMIR**.
Tras ello se genera un archivo PDF, donde se accede al Balance de Situación
(véase figura 79).

.. figure:: figura_079.png
   :alt: Balance de Situación

   Figura 79. Balance de Situación. Fuente: www.odoo.es

Por último, se puede obtener el informe de **GANANCIAS Y PÉRDIDAS** de la
empresa. Para ello, se accede al menú **CONTABILIDAD**, opción **GANACIAS Y
PÉRDIDAS**. Tras pulsar en dicha opción, y al igual que en los informes
anteriores, se puede configurar la información por mostrar en el mismo. Las
opciones disponibles son exactamente las mismas que el informe anterior del
Balance de Situación. Tras introducir las opciones deseadas, se pulsa el botón
**IMPRIMIR**, que genera un archivo PDF con el correspondiente Informe de
Pérdidas y Ganancias (véase figura 80).

.. figure:: figura_080.png
   :alt: Informe de Pérdidas y Ganancias

   Figura 80. Informe de Pérdidas y Ganancias. Fuente: www.odoo.es
