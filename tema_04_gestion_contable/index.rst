========================
TEMA 4: GESTIÓN CONTABLE
========================

Este capítulo muestra la operativa de creación de facturas asociadas a los
pedidos de venta y de compra ya analizados, así como el alta de asientos
contables. El ERP permite, entre otras funciones, anotar cobros y pagos,
préstamos o nóminas. El alumnado aprenderá también a consultar los estados
contables de la empresa: Libro Mayor, Estado de Resultados —o Cuenta de Pérdidas
y Ganancias— y Balance General —o Balance de Situación—.

.. important::
   Antes de comenzar debe estar instalado el **paquete de localización fiscal**
   correspondiente al país de la empresa, disponible en **CONTABILIDAD ‣
   CONFIGURACIÓN ‣ AJUSTES**. En el caso de Ecuador, su instalación incorpora el
   plan de cuentas, los impuestos —IVA en ventas y en compras, con la tarifa
   general del 15 %, y retenciones—, las posiciones fiscales y los reportes
   tributarios. La localización solo puede instalarse mientras no existan
   asientos contabilizados, de modo que debe abordarse al principio.

Estados de una factura en Odoo 19
=================================

La nomenclatura de los estados cambió respecto a versiones anteriores del ERP y
conviene fijarla antes de continuar, pues se emplea a lo largo de todo el
capítulo:

* **BORRADOR**: la factura existe pero no genera asiento contable; puede
  modificarse o eliminarse libremente.
* **REGISTRADO**: la factura se ha confirmado, tiene número definitivo y ha
  generado su asiento contable. Sustituye al antiguo estado **ABIERTO**; en otras
  traducciones aparece como *Publicado* o *Contabilizado*.
* **CANCELADO**: la factura se ha anulado.

Una vez registrada la factura, la columna **ESTADO** de los listados refleja
también la situación del pago: se mantiene en **REGISTRADO** mientras no haya
ningún cobro y pasa después a **PAGADO PARCIALMENTE**, **EN PROCESO DE PAGO** o
**PAGADO**. Conviene señalar, asimismo, que el botón que confirma una factura se
denomina ahora **CONFIRMAR**, y no **VALIDAR**.

Creación y contabilización de facturas de venta y de compra
===========================================================

Para crear las facturas asociadas a los pedidos de venta registrados, acceda a
**VENTAS ‣ ÓRDENES ‣ ÓRDENES** y localice los pedidos cuyo estado de facturación
sea **POR FACTURAR** (véase figura 46). También puede consultarlos directamente
en el menú **VENTAS ‣ POR FACTURAR**.

.. figure:: figura_046.png
   :alt: Pedidos de venta dados de alta en el sistema

   Figura 46. Pedidos de venta dados de alta en el sistema. Fuente: elaboración
   propia a partir de Odoo 19 Enterprise.

Abra el pedido correspondiente y pulse el botón **CREAR FACTURA**, situado en la
parte superior izquierda (véase figura 47).

.. figure:: figura_047.png
   :alt: Proceso de creación de la factura de venta

   Figura 47. Proceso de creación de la factura de venta. Fuente: elaboración
   propia a partir de Odoo 19 Enterprise.

El cuadro de diálogo ofrece tres opciones:

* **FACTURA NORMAL**: factura las líneas del pedido y deduce los anticipos
  recibidos con anterioridad. Es la opción predeterminada.
* **ANTICIPO (PORCENTAJE)**: importe porcentual del anticipo.
* **ANTICIPO (IMPORTE FIJO)**: cuantía concreta del anticipo.

Seleccione **FACTURA NORMAL** y pulse **CREAR BORRADOR**. Las facturas
se generan en estado **BORRADOR** y pueden modificarse antes de confirmarse
(véase figura 48).

.. figure:: figura_048.png
   :alt: Factura en estado borrador

   Figura 48. Factura en estado borrador. Fuente: elaboración propia a partir de
   Odoo 19 Enterprise.

Aunque esté en borrador, la factura ya figura en **CONTABILIDAD ‣ CLIENTES ‣
FACTURAS**. Mientras conserve ese estado puede modificarse haciendo clic
directamente sobre los campos —sin ningún botón de edición previo— para ajustar,
por ejemplo, la **FECHA DE FACTURA** o los **TÉRMINOS DE PAGO**.

La pestaña **OTRA INFORMACIÓN** permite asignar la **POSICIÓN FISCAL** aplicable
al cliente —por ejemplo, **RÉGIMEN NACIONAL** en la localización ecuatoriana—, el
vendedor responsable y las referencias del documento.

La cuenta contable de cada línea aparece en la columna **CUENTA** de la pestaña
**LÍNEAS DE FACTURA**. La cuenta del cliente, es decir, la cuenta a cobrar, se
define en su ficha, pestaña **CONTABILIDAD**, campo **CUENTA POR COBRAR**, y
puede crearse desde el propio desplegable: escriba el código y el nombre de la
cuenta y elija **CREAR Y EDITAR**.

El código depende del plan de cuentas de la empresa; en la localización
ecuatoriana, por ejemplo, la cuenta de clientes locales predeterminada es la
1102050101. El campo **TIPO** debe ser **POR COBRAR**. El campo **IMPUESTOS
PREDETERMINADOS** puede dejarse en blanco, ya que los impuestos de la factura
proceden del producto; en Ecuador, el habitual es el que corresponde a un 15 % de
IVA.
Pulse **GUARDAR** para crear la cuenta y almacene la ficha del cliente con el
icono de **nube**, situado junto al nombre del registro. La figura 49 muestra un
ejemplo de cuenta contable asociada a un cliente.

.. important::
   Al crear una cuenta desde el desplegable, Odoo puede proponer un tipo
   incorrecto, como **INGRESO**. Cámbielo antes de guardar: si la cuenta del
   cliente no es de tipo **POR COBRAR**, el sistema impedirá crear la factura.

.. figure:: figura_049.png
   :alt: Datos de la nueva cuenta contable de un cliente

   Figura 49. Datos que deben introducirse en la nueva cuenta contable de un
   cliente. Fuente: elaboración propia a partir de Odoo 19 Enterprise.

En Ecuador, el IVA cobrado en ventas locales se refleja en la cuenta 2114010101.
Conviene advertir que la base de datos de demostración de Odoo emplea un plan
contable genérico —con cuentas como la 121000, *Cuenta por cobrar*— distinto del
que aparece tras instalar la localización ecuatoriana. Las figuras 50 y 51
muestran los datos que deben introducirse en las pestañas **LÍNEAS DE FACTURA**
y **OTRA INFORMACIÓN**.

.. figure:: figura_050.png
   :alt: Factura de cliente: pestaña Líneas de factura

   Figura 50. Datos para la creación y contabilización de la factura de un
   cliente: pestaña Líneas de factura. Fuente: elaboración propia a partir de
   Odoo 19 Enterprise.

.. figure:: figura_051.png
   :alt: Factura de cliente: pestaña Otra información

   Figura 51. Datos para la creación y contabilización de la factura de un
   cliente: pestaña Otra información. Fuente: elaboración propia a partir de
   Odoo 19 Enterprise.

Si todo es correcto, pulse **CONFIRMAR** para contabilizar la factura. El sistema
le asigna entonces su número definitivo y genera de forma automática el asiento
contable correspondiente.

Concluido el proceso, los pedidos deben figurar en **VENTAS ‣ ÓRDENES ‣ ÓRDENES**
con el estado de facturación **FACTURADO POR COMPLETO** (véase figura 52).

.. figure:: figura_052.png
   :alt: Listado de pedidos de venta

   Figura 52. Listado de pedidos de venta. Fuente: elaboración propia a partir de
   Odoo 19 Enterprise.

De igual modo, en **CONTABILIDAD ‣ CLIENTES ‣ FACTURAS** aparecerán como
facturas en estado **REGISTRADO**, al estar pendientes de cobro (véase figura
53).

.. figure:: figura_053.png
   :alt: Listado de facturas de venta existentes

   Figura 53. Listado de facturas de venta existentes. Fuente: elaboración propia
   a partir de Odoo 19 Enterprise.

Gestionada la facturación de las ventas, corresponde ahora crear y contabilizar
las facturas de compra. Abra **COMPRAS ‣ ÓRDENES ‣ ÓRDENES DE COMPRA** y aplique
el filtro **FACTURAS EN ESPERA** de la barra de búsqueda (véase figura 54).

.. figure:: figura_054.png
   :alt: Pedidos de compra pendientes de facturar

   Figura 54. Pedidos de compra pendientes de facturar. Fuente: elaboración
   propia a partir de Odoo 19 Enterprise.

Existen dos formas de registrar la factura recibida del proveedor:

* Abrir el pedido, pulsar **SUBIR FACTURA** y adjuntar el documento recibido
  (véase figura 55). El sistema crea el borrador con las líneas del pedido y le
  vincula el archivo.
* Si no se dispone del archivo, marcar la casilla del pedido en el listado y
  pulsar **CREAR FACTURAS** en la parte superior.

.. figure:: figura_055.png
   :alt: Registro de la factura del proveedor

   Figura 55. Registro de la factura del proveedor. Fuente: elaboración propia a
   partir de Odoo 19 Enterprise.

En el formulario deben introducirse la **REFERENCIA DE FACTURA** —el número del
documento emitido por el proveedor—, la **FECHA DE LA FACTURA**, que es
obligatoria, y la **FECHA DE VENCIMIENTO** del pago, o bien los **TÉRMINOS DE
PAGO**. Las cuentas implicadas son la de gastos o compras, que aparece en la
columna **CUENTA** —la 600000 en el ejemplo de la figura 56—, y la del IVA
pagado, que en la localización ecuatoriana es la 11050101 para las compras
locales.

.. figure:: figura_056.png
   :alt: Detalle de los datos de la factura del proveedor

   Figura 56. Detalle de los datos de la factura del proveedor. Fuente:
   elaboración propia a partir de Odoo 19 Enterprise.

.. note::
   Odoo 19 Enterprise permite además digitalizar las facturas de proveedor:
   basta con adjuntar el PDF recibido para que el sistema extraiga
   automáticamente el proveedor, las fechas, los importes y los impuestos, datos
   que deben revisarse antes de confirmar.

La cuenta a pagar del proveedor se configura en su ficha, pestaña
**CONTABILIDAD**, campo **CUENTA POR PAGAR**. Por defecto aparece seleccionada
la cuenta genérica del sistema; si desea emplear una cuenta específica, escriba en
ese campo el código y el nombre de la cuenta y elija **CREAR Y EDITAR**. Hágalo
antes de crear la factura, para que esta tome la nueva cuenta.

En el formulario que se abre, compruebe el código de la cuenta —por ejemplo,
400001—, su denominación, que puede coincidir con el nombre del proveedor, y el
**TIPO** de cuenta, que en este caso debe ser **POR PAGAR**. Como en las cuentas
de clientes, el campo **IMPUESTOS PREDETERMINADOS** puede dejarse en blanco. Pulse
después **GUARDAR** y almacene la ficha del proveedor con el icono de nube. La
figura 57 recoge un ejemplo.

.. figure:: figura_057.png
   :alt: Datos de la cuenta contable de un proveedor

   Figura 57. Datos que deben introducirse en la cuenta contable de un
   proveedor. Fuente: elaboración propia a partir de Odoo 19 Enterprise.

La fecha de contabilización se indica en el campo **FECHA CONTABLE** de la
cabecera, que por defecto toma la fecha de la factura y solo debe modificarse si
difiere de ella. Las figuras 58 y 59 muestran los datos que deben introducirse en
las pestañas **LÍNEAS DE FACTURA** y **OTRA INFORMACIÓN**.

.. figure:: figura_058.png
   :alt: Factura de proveedor: pestaña Líneas de factura

   Figura 58. Datos para la creación y gestión de las facturas de proveedor:
   pestaña Líneas de factura. Fuente: elaboración propia a partir de Odoo 19
   Enterprise.

.. figure:: figura_059.png
   :alt: Factura de proveedor: pestaña Otra información

   Figura 59. Datos para la creación y gestión de las facturas de proveedor:
   pestaña Otra información. Fuente: elaboración propia a partir de Odoo 19
   Enterprise.

Si todo es correcto, pulse **CONFIRMAR** para contabilizar la factura del
proveedor.

En **COMPRAS ‣ ÓRDENES ‣ ÓRDENES DE COMPRA**, al aplicar el filtro **FACTURAS
RECIBIDAS**, los pedidos deben aparecer con el estado de facturación **TOTALMENTE
FACTURADO** (véase figura 60). Este estado indica que el pedido se ha facturado pero
sigue pendiente de pago.

.. figure:: figura_060.png
   :alt: Listado de pedidos de compra

   Figura 60. Listado de pedidos de compra. Fuente: elaboración propia a partir
   de Odoo 19 Enterprise.

En **CONTABILIDAD ‣ PROVEEDORES ‣ FACTURAS** figurarán como facturas en estado
**REGISTRADO** (véase figura 61).

.. figure:: figura_061.png
   :alt: Listado de facturas de compra existentes en el sistema

   Figura 61. Listado de facturas de compra existentes en el sistema. Fuente:
   elaboración propia a partir de Odoo 19 Enterprise.

El **TABLERO**, pantalla principal de la aplicación **CONTABILIDAD**, ofrece un
resumen de la situación contable de la empresa: tarjetas de facturas de cliente
y de proveedor, diarios bancarios y tareas pendientes de conciliación (véase
figura 62).

.. figure:: figura_062.png
   :alt: Resumen de la información contable

   Figura 62. Resumen de la información contable. Fuente: elaboración propia a
   partir de Odoo 19 Enterprise.

Registro de cobros y pagos de facturas
======================================

Registradas y contabilizadas las facturas, tanto de venta como de compra,
procede anotar su cobro y su pago.

Para registrar el cobro de una factura de venta, acceda a **CONTABILIDAD ‣
CLIENTES ‣ FACTURAS**, abra la factura y pulse el botón **PAGAR** de la parte
superior (véase figura 63).

.. figure:: figura_063.png
   :alt: Registro del cobro al cliente

   Figura 63. Registro del cobro al cliente. Fuente: elaboración propia a partir
   de Odoo 19 Enterprise.

En la ventana que se abre deben indicarse los datos del cobro:

* **DIARIO**: registro donde se anota el ingreso. Las opciones habituales son
  **BANCO**, si el cobro se recibe por vía bancaria, o **EFECTIVO**.
* **MÉTODO DE PAGO**: forma concreta empleada, ya sea manual, transferencia u
  otra.
* **IMPORTE**: cuantía que abona el cliente.
* **FECHA DE PAGO**: fecha en que se efectúa el cobro.
* **MEMO**: referencia de la factura que se cobra. Se rellena
  automáticamente con la del documento.

La figura 64 presenta un ejemplo de formulario de registro de cobros.

.. figure:: figura_064.png
   :alt: Formulario de registro de cobros de facturas

   Figura 64. Formulario de registro de cobros de facturas. Fuente: elaboración
   propia a partir de Odoo 19 Enterprise.

Comprobados los datos, pulse **CREAR PAGO**. En **CONTABILIDAD ‣ CLIENTES ‣
FACTURAS** podrá verificar que la factura presenta ya el estado **EN PROCESO DE
PAGO** (véase figura 65).

.. figure:: figura_065.png
   :alt: Listado de facturas de cliente

   Figura 65. Listado de facturas de cliente. Fuente: elaboración propia a partir
   de Odoo 19 Enterprise.

.. note::
   En Odoo 19 Enterprise la factura no pasa a **PAGADO** al registrar el pago,
   sino al **conciliarlo** con el movimiento correspondiente del extracto
   bancario, tarea que se realiza desde la tarjeta del banco del **TABLERO**. Con
   la configuración predeterminada, el registro del pago tampoco genera un
   asiento: este se crea con el movimiento bancario. Solo se contabiliza de
   inmediato, en una cuenta puente, si el método de pago del diario tiene
   asignada una cuenta de recibos o de pagos pendientes.

Para registrar el pago de una factura de compra, acceda a **CONTABILIDAD ‣
PROVEEDORES ‣ FACTURAS**, abra una factura pendiente y pulse **PAGAR** en la
parte superior izquierda (véase figura 66).

.. figure:: figura_066.png
   :alt: Registro del pago al proveedor

   Figura 66. Registro del pago al proveedor. Fuente: elaboración propia a
   partir de Odoo 19 Enterprise.

Los datos que deben indicarse son:

* **DIARIO**: origen de los fondos con los que se paga. Las opciones habituales
  son **BANCO** y **EFECTIVO**.
* **MÉTODO DE PAGO**: forma concreta empleada.
* **IMPORTE**: cuantía abonada al proveedor.
* **FECHA DE PAGO**: fecha en que se efectúa el pago.
* **MEMO**: referencia de la factura que se paga.

Revisados los campos, pulse **CREAR PAGO** para registrar la operación (véase
figura 67).

.. figure:: figura_067.png
   :alt: Formulario de registro de pagos de facturas

   Figura 67. Formulario de registro de pagos de facturas. Fuente: elaboración
   propia a partir de Odoo 19 Enterprise.

En **CONTABILIDAD ‣ PROVEEDORES ‣ FACTURAS** podrá comprobar que la factura
presenta el estado **EN PROCESO DE PAGO**, tal y como muestra la figura 68.

.. figure:: figura_068.png
   :alt: Listado de facturas de proveedor

   Figura 68. Listado de facturas de proveedor. Fuente: elaboración propia a
   partir de Odoo 19 Enterprise.

El **TABLERO** de **CONTABILIDAD** reflejará entonces los nuevos cobros y pagos:
disminuyen las facturas **SIN PAGAR** y **POR PAGAR** (véase figura 69).

.. figure:: figura_069.png
   :alt: Resumen de la información contable

   Figura 69. Resumen de la información contable actualizado. Fuente:
   elaboración propia a partir de Odoo 19 Enterprise.

Desde esta misma aplicación puede accederse a los asientos a través de
**CONTABILIDAD ‣ CONTABILIDAD ‣ ASIENTOS CONTABLES**. El listado aplica por
defecto el filtro **REGISTRADO**. Si se desactiva mediante el aspa (✕) que lo
acompaña en la barra de búsqueda (véase figura 70), se muestran también los
asientos en borrador, junto con los creados automáticamente al registrar las
facturas y los movimientos bancarios (véase figura 71). Al pulsar sobre
cualquiera de ellos se accede a su detalle.

.. figure:: figura_070.png
   :alt: Desactivación del filtro predefinido

   Figura 70. Desactivación del filtro predefinido. Fuente: elaboración propia a
   partir de Odoo 19 Enterprise.

.. figure:: figura_071.png
   :alt: Listado de asientos contables creados automáticamente

   Figura 71. Listado de asientos contables creados automáticamente. Fuente:
   elaboración propia a partir de Odoo 19 Enterprise.

Alta de asientos contables
==========================

Además de las facturas y de sus cobros y pagos, es necesario dar de alta
asientos contables vinculados a otras actividades.

Para ello, acceda a **CONTABILIDAD ‣ CONTABILIDAD ‣ ASIENTOS CONTABLES** y pulse
**NUEVO** (véase figura 72).

.. figure:: figura_072.png
   :alt: Creación de un asiento contable

   Figura 72. Creación de un asiento contable. Fuente: elaboración propia a
   partir de Odoo 19 Enterprise.

El primer campo que debe cumplimentarse es el **DIARIO**, que en este caso se
deja en la opción **OPERACIONES MISCELÁNEAS**. En **FECHA CONTABLE** se introduce la
fecha del asiento y en **REFERENCIA**, una descripción del mismo.

El enlace **AGREGAR UNA LÍNEA**, situado en la parte inferior, permite añadir los
apuntes que componen el asiento, indicando en cada uno la **CUENTA**, la
**ETIQUETA** o concepto y los importes de las columnas **DÉBITO** (Debe) y
**CRÉDITO** (Haber) (véase figura 73).

.. figure:: figura_073.png
   :alt: Introducción de un apunte contable

   Figura 73. Introducción de un apunte contable. Fuente: elaboración propia a
   partir de Odoo 19 Enterprise.

Cuando el asiento está cuadrado —es decir, cuando la suma del Debe coincide con
la del Haber— puede procederse a su guardado y contabilización. Pulse primero el
icono de **nube**, situado junto al nombre del registro, y, a continuación, el
botón **REGISTRAR**, denominado *Publicar* o *Contabilizar* en otras traducciones
(véase figura 74).

.. figure:: figura_074.png
   :alt: Guardado y contabilización en el formulario de alta de asientos contables

   Figura 74. Guardado y contabilización en el formulario de alta de asientos
   contables. Fuente: elaboración propia a partir de Odoo 19 Enterprise.

Una vez contabilizado, el asiento queda registrado y su estado pasa a
**REGISTRADO**. Si no estuviera cuadrado, el sistema lo advierte e impide su
contabilización.

Consulta de estados contables
=============================

El primer estado que conviene consultar es el **LIBRO DIARIO**, es decir, la
relación cronológica de asientos contables. Acceda a **CONTABILIDAD ‣
CONTABILIDAD ‣ ASIENTOS CONTABLES** y, si desea incluir también los borradores,
desactive el filtro que se aplica por defecto (véase figura 75).

.. figure:: figura_075.png
   :alt: Filtro que debe eliminarse en el listado de asientos contables

   Figura 75. Filtro que debe eliminarse en el listado de asientos contables.
   Fuente: elaboración propia a partir de Odoo 19 Enterprise.

Retirado el filtro, se muestra el conjunto de asientos registrados. Al pulsar
sobre cualquiera de ellos pueden consultarse los apuntes que lo componen.

.. important::
   Los informes financieros de Odoo 19 Enterprise son **informes dinámicos**. A
   diferencia de lo que ocurría en versiones anteriores, no existe un formulario
   previo de configuración con un botón **IMPRIMIR**: el informe se abre
   directamente en pantalla y se ajusta mediante la **barra de opciones**
   situada en su parte superior. Los saldos son desplegables —al pulsar sobre
   una cuenta se muestran sus apuntes— y la exportación se realiza con los
   botones **PDF** y **XLSX** de la esquina superior izquierda.

Del mismo modo que el Libro Diario, puede consultarse el **LIBRO MAYOR**, que
recoge los apuntes del Debe y del Haber de cada cuenta contable junto con su
saldo. Acceda a **CONTABILIDAD ‣ REPORTES ‣ LIBRO MAYOR**: el informe se muestra
directamente y puede configurarse desde la barra de opciones superior (véase
figura 76).

.. figure:: figura_076.png
   :alt: Barra de opciones del informe del Libro Mayor

   Figura 76. Barra de opciones del informe del Libro Mayor. Fuente: elaboración
   propia a partir de Odoo 19 Enterprise.

Dicha barra incluye las siguientes opciones:

* **Periodo** (*dic 2026* en el ejemplo): selector de fechas que permite elegir un
  **MES**, un **TRIMESTRE**, un **AÑO** o unas **FECHAS PERSONALIZADAS**.
* **TODOS LOS DIARIOS**: permite restringir el informe a determinados diarios. Por
  defecto se incluyen todos. Conviene recordar que un diario agrupa las
  operaciones de una misma naturaleza: ventas, compras, banco, etc.
* **ASIENTOS REGISTRADOS, BASE DE ACUMULACIÓN**: menú que reúne, entre otros
  ajustes, **BORRADORES DE ASIENTOS**, para incluir los no registrados,
  **DESPLEGAR TODO** y **MÉTODO DE BASE DE EFECTIVO**.
* **EN .$**: unidad en la que se expresan los importes.

Los botones **PDF** y **XLSX** generan el archivo correspondiente. La primera
página del documento obtenido en el ejemplo se recoge en la figura 77.

.. figure:: figura_077.png
   :alt: Informe del Libro Mayor en PDF

   Figura 77. Informe del Libro Mayor en PDF. Fuente: elaboración propia a partir de
   Odoo 19 Enterprise.

El informe relaciona las cuentas contables con los apuntes contabilizados en
cada una durante el periodo seleccionado, así como sus saldos.

Junto al Libro Mayor puede obtenerse el **BALANCE DE COMPROBACIÓN**, o de sumas
y saldos, disponible en **CONTABILIDAD ‣ REPORTES ‣ BALANCE DE COMPROBACIÓN**.
Este informe presenta, para cada cuenta contable, el balance inicial, los importes
del Debe y del Haber del periodo y el balance final.

Sus parámetros se ajustan desde la barra de opciones, igual que en el Libro
Mayor, con la opción añadida **COMPARACIÓN**, que incorpora columnas con periodos
anteriores. Los botones **PDF** y **XLSX** permiten exportarlo (véase figura
78).

.. figure:: figura_078.png
   :alt: Balance de Comprobación

   Figura 78. Balance de Comprobación. Fuente: elaboración propia a partir de
   Odoo 19 Enterprise.

El **BALANCE GENERAL** —denominado *Balance de situación* en otras traducciones— se
encuentra en **CONTABILIDAD ‣ REPORTES ‣ BALANCE GENERAL**. Sus opciones son:

* **Fecha** (*Al 23/12/2026* en el ejemplo): día al que se refiere el balance.
* **COMPARACIÓN**: incorpora columnas con los datos del **PERIODO ANTERIOR**, del
  **MISMO PERIODO EL AÑO ANTERIOR** o de unas **FECHAS PERSONALIZADAS**.
* **TODOS LOS DIARIOS**: restringe el informe a determinados diarios.
* **ASIENTOS REGISTRADOS, BASE DE ACUMULACIÓN**: además de los ajustes ya vistos,
  incluye **OCULTA LAS LÍNEAS EN 0** y **DIVIDIR HORIZONTALMENTE**.
* **REPORTE**: permite elegir la variante del informe. Aparece cuando hay más de
  una, por ejemplo la genérica y la propia de la localización del país.

Las líneas del informe son desplegables: al pulsar sobre una masa patrimonial se
descompone en sus epígrafes y, finalmente, en los apuntes individuales.
Configurado el informe, los botones **PDF** y **XLSX** permiten exportarlo (véase
figura 79).

.. figure:: figura_079.png
   :alt: Balance General

   Figura 79. Balance General. Fuente: elaboración propia a partir de Odoo
   19 Enterprise.

Por último, el **ESTADO DE RESULTADOS** —*Pérdidas y ganancias* en otras
traducciones— se obtiene en **CONTABILIDAD ‣ REPORTES ‣ ESTADO DE RESULTADOS**.
Sus opciones coinciden en lo esencial con las del Balance General, a las que se
suma **PRESUPUESTO**, que compara los resultados con las cifras presupuestadas.
Una vez ajustadas, los botones **PDF** y **XLSX** generan el documento (véase
figura 80).

.. figure:: figura_080.png
   :alt: Estado de Resultados

   Figura 80. Estado de Resultados. Fuente: elaboración propia a
   partir de Odoo 19 Enterprise.

.. note::
   El menú **REPORTES** de Odoo 19 Enterprise incluye otros informes de interés
   para la práctica contable, como la **DECLARACIÓN FISCAL** —modelo de IVA—, el
   **LIBRO MAYOR DE LA EMPRESA**, con el detalle por contacto, los informes de
   **CUENTA POR COBRAR VENCIDA** y **CUENTA POR PAGAR VENCIDA**, y el **ESTADO DE
   FLUJO DE EFECTIVO**.
