========================
TEMA 4: GESTIÓN CONTABLE
========================

Este capítulo muestra la operativa de creación de facturas asociadas a los
pedidos de venta y de compra ya analizados, así como el alta de asientos
contables. El ERP permite, entre otras funciones, anotar cobros y pagos,
préstamos o nóminas. El alumnado aprenderá también a consultar los estados
contables de la empresa: Libro Mayor, Cuenta de Pérdidas y Ganancias o Balance
de Situación.

.. important::
   Antes de comenzar debe estar instalado el **paquete de localización fiscal**
   correspondiente al país de la empresa, disponible en **CONTABILIDAD ‣
   CONFIGURACIÓN ‣ AJUSTES**. En el caso español, su instalación incorpora el
   Plan General Contable, los impuestos —IVA repercutido y soportado—, las
   posiciones fiscales y los modelos tributarios. La localización solo puede
   instalarse mientras no existan asientos contabilizados, de modo que debe
   abordarse al principio.

Estados de una factura en Odoo 19
=================================

La nomenclatura de los estados cambió respecto a versiones anteriores del ERP y
conviene fijarla antes de continuar, pues se emplea a lo largo de todo el
capítulo:

* **BORRADOR**: la factura existe pero no genera asiento contable; puede
  modificarse o eliminarse libremente.
* **PUBLICADO** —o **CONTABILIZADO**—: la factura se ha confirmado, tiene número
  definitivo y ha generado su asiento contable. Sustituye al antiguo estado
  **ABIERTO**.
* **CANCELADO**: la factura se ha anulado.

Con independencia del estado, cada factura muestra un **estado de pago**: **NO
PAGADO**, **PARCIALMENTE PAGADO**, **PAGADO** o **EN PROCESO DE PAGO**. Conviene
señalar, asimismo, que el botón que confirma una factura se denomina ahora
**CONFIRMAR**, y no **VALIDAR**.

Creación y contabilización de facturas de venta y de compra
===========================================================

Para crear las facturas asociadas a los pedidos de venta registrados, acceda a
**VENTAS ‣ ÓRDENES ‣ ÓRDENES** y localice los pedidos cuyo estado de facturación
sea **A FACTURAR** (véase figura 46). Resulta útil emplear la agrupación por
**ESTADO DE FACTURACIÓN** del panel de filtros.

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

* **FACTURA REGULAR**: factura las líneas del pedido y deduce los anticipos
  recibidos con anterioridad. Es la opción predeterminada.
* **ANTICIPO (PORCENTAJE)**: importe porcentual del anticipo.
* **ANTICIPO (IMPORTE FIJO)**: cuantía concreta del anticipo.

Seleccione **FACTURA REGULAR** y pulse **CREAR BORRADOR DE FACTURA**. Las
facturas se generan en estado **BORRADOR** y pueden modificarse antes de
confirmarse (véase figura 48).

.. figure:: figura_048.png
   :alt: Factura en estado borrador

   Figura 48. Factura en estado borrador. Fuente: elaboración propia a partir de
   Odoo 19 Enterprise.

Aunque esté en borrador, la factura ya figura en **CONTABILIDAD ‣ CLIENTES ‣
FACTURAS**. Mientras conserve ese estado puede modificarse haciendo clic
directamente sobre los campos —sin ningún botón de edición previo— para ajustar,
por ejemplo, la **FECHA DE FACTURA** o los **TÉRMINOS DE PAGO**.

La pestaña **OTRA INFORMACIÓN** permite asignar la **POSICIÓN FISCAL** aplicable
al cliente —por ejemplo, **RÉGIMEN NACIONAL** si es nacional—, el vendedor
responsable y las referencias del documento.

La cuenta contable de cada línea aparece en la columna **CUENTA** de la pestaña
**LÍNEAS DE FACTURA**. La cuenta del cliente, es decir, la cuenta a cobrar, se
define en su ficha, pestaña **CONTABILIDAD**, campo **CUENTA POR COBRAR**, y
puede crearse desde el propio desplegable con la opción **CREAR Y EDITAR**.

En el ámbito español, las cuentas de clientes comienzan por 430000 y son del
tipo **POR COBRAR**. El valor habitual del campo **IMPUESTOS POR DEFECTO** es
S_IVA21, correspondiente a un 21 % de IVA. Recuerde almacenar cualquier cambio
con el icono de **nube** de la barra de navegación. La figura 49 muestra un
ejemplo de cuenta contable asociada a un cliente.

.. figure:: figura_049.png
   :alt: Datos de la nueva cuenta contable de un cliente

   Figura 49. Datos que deben introducirse en la nueva cuenta contable de un
   cliente. Fuente: elaboración propia a partir de Odoo 19 Enterprise.

En España, el IVA repercutido se refleja en la cuenta 477000. Conviene advertir
que la base de datos de demostración de Odoo emplea un plan contable genérico
—con cuentas como la 121000, *Account Receivable*— distinto del que aparece tras
instalar la localización española. Las figuras 50 y 51 muestran los datos que
deben introducirse en las pestañas **LÍNEAS DE FACTURA** y **OTRA INFORMACIÓN**.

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
con el estado de facturación **FACTURADO** (véase figura 52).

.. figure:: figura_052.png
   :alt: Listado de pedidos de venta

   Figura 52. Listado de pedidos de venta. Fuente: elaboración propia a partir de
   Odoo 19 Enterprise.

De igual modo, en **CONTABILIDAD ‣ CLIENTES ‣ FACTURAS** aparecerán como
facturas en estado **PUBLICADO** y con estado de pago **NO PAGADO**, al estar
pendientes de cobro (véase figura 53).

.. figure:: figura_053.png
   :alt: Listado de facturas de venta existentes

   Figura 53. Listado de facturas de venta existentes. Fuente: elaboración propia
   a partir de Odoo 19 Enterprise.

Gestionada la facturación de las ventas, corresponde ahora crear y contabilizar
las facturas de compra. Abra **COMPRA ‣ ÓRDENES ‣ ÓRDENES DE COMPRA** y acote el
listado al estado **PARA FACTURAR** mediante los filtros de la barra de búsqueda
(véase figura 54).

.. figure:: figura_054.png
   :alt: Pedidos de compra pendientes de facturar

   Figura 54. Pedidos de compra pendientes de facturar. Fuente: elaboración
   propia a partir de Odoo 19 Enterprise.

Seleccione uno de estos pedidos y pulse **CREAR FACTURA** para registrar la
factura recibida del proveedor (véase figura 55).

.. figure:: figura_055.png
   :alt: Registro de la factura del proveedor

   Figura 55. Registro de la factura del proveedor. Fuente: elaboración propia a
   partir de Odoo 19 Enterprise.

En el formulario deben introducirse la **REFERENCIA DE FACTURA** —el número del
documento emitido por el proveedor—, la **FECHA DE FACTURA** y la **FECHA DE
VENCIMIENTO** del pago. Las cuentas implicadas son la 600000, de compras de
mercaderías, y la 472000, de IVA soportado (véase el ejemplo de la figura 56),
según el plan contable que resulte aplicable.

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
la cuenta genérica del sistema; si desea emplear una cuenta específica, despliegue
el campo **CUENTA** y elija **CREAR Y EDITAR**.

En el formulario que se abre, indique el código de la cuenta —por ejemplo,
400001—, su denominación, que puede coincidir con el nombre del proveedor, y el
tipo de cuenta, en este caso **A PAGAR**. En el campo **IMPUESTOS POR DEFECTO**
seleccione P_IVA21_BC, correspondiente a un 21 % de IVA soportado en operaciones
corrientes. Almacene después los cambios con el icono de nube. La figura 57
recoge un ejemplo.

.. figure:: figura_057.png
   :alt: Datos de la cuenta contable de un proveedor

   Figura 57. Datos que deben introducirse en la cuenta contable de un
   proveedor. Fuente: elaboración propia a partir de Odoo 19 Enterprise.

Creada la cuenta del proveedor, puede asignarse una fecha de contabilización
mediante el campo **FECHA CONTABLE**, disponible en la pestaña **OTRA
INFORMACIÓN**. Si dicha fecha coincide con la de la factura, el campo debe
dejarse en blanco. Las figuras 58 y 59 muestran los datos que deben introducirse
en las pestañas **LÍNEAS DE FACTURA** y **OTRA INFORMACIÓN**.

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

En **COMPRA ‣ ÓRDENES ‣ ÓRDENES DE COMPRA**, los pedidos deben aparecer con el
estado de facturación **FACTURADO** (véase figura 60), aplicando de nuevo el
filtro correspondiente. Este estado indica que el pedido se ha facturado pero
sigue pendiente de pago.

.. figure:: figura_060.png
   :alt: Listado de pedidos de compra

   Figura 60. Listado de pedidos de compra. Fuente: elaboración propia a partir
   de Odoo 19 Enterprise.

En **CONTABILIDAD ‣ PROVEEDORES ‣ FACTURAS** figurarán como facturas en estado
**PUBLICADO** y estado de pago **NO PAGADO** (véase figura 61).

.. figure:: figura_061.png
   :alt: Listado de facturas de compra existentes en el sistema

   Figura 61. Listado de facturas de compra existentes en el sistema. Fuente:
   elaboración propia a partir de Odoo 19 Enterprise.

La pantalla principal de la aplicación **CONTABILIDAD** ofrece un resumen de la
situación contable de la empresa: tarjetas de facturas de cliente y de
proveedor, diarios bancarios y tareas pendientes de conciliación (véase figura
62).

.. figure:: figura_062.png
   :alt: Resumen de la información contable

   Figura 62. Resumen de la información contable. Fuente: elaboración propia a
   partir de Odoo 19 Enterprise.

Registro de cobros y pagos de facturas
======================================

Registradas y contabilizadas las facturas, tanto de venta como de compra,
procede anotar su cobro y su pago.

Para registrar el cobro de una factura de venta, acceda a **CONTABILIDAD ‣
CLIENTES ‣ FACTURAS**, abra la factura y pulse el botón **REGISTRAR PAGO** de la
parte superior (véase figura 63).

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
* **CONCEPTO** (*memo*): referencia de la factura que se cobra. Se rellena
  automáticamente con la del documento.

La figura 64 presenta un ejemplo de formulario de registro de cobros.

.. figure:: figura_064.png
   :alt: Formulario de registro de cobros de facturas

   Figura 64. Formulario de registro de cobros de facturas. Fuente: elaboración
   propia a partir de Odoo 19 Enterprise.

Comprobados los datos, pulse **CREAR PAGO**. En **CONTABILIDAD ‣ CLIENTES ‣
FACTURAS** podrá verificar que la factura presenta ya el estado de pago
**PAGADO** (véase figura 65).

.. figure:: figura_065.png
   :alt: Listado de facturas de cliente

   Figura 65. Listado de facturas de cliente. Fuente: elaboración propia a partir
   de Odoo 19 Enterprise.

.. note::
   El registro del pago genera un asiento en una cuenta puente de pagos
   pendientes. El circuito contable no queda cerrado hasta que ese pago se
   **concilia** con el movimiento correspondiente del extracto bancario, tarea
   que se realiza desde **CONTABILIDAD ‣ CONTABILIDAD ‣ CONCILIACIÓN**.

Para registrar el pago de una factura de compra, acceda a **CONTABILIDAD ‣
PROVEEDORES ‣ FACTURAS**, seleccione una factura pendiente y pulse **REGISTRAR
PAGO** en la parte superior izquierda (véase figura 66).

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
* **CONCEPTO** (*memo*): referencia de la factura que se paga.

Revisados los campos, pulse **CREAR PAGO** para registrar la operación (véase
figura 67).

.. figure:: figura_067.png
   :alt: Formulario de registro de pagos de facturas

   Figura 67. Formulario de registro de pagos de facturas. Fuente: elaboración
   propia a partir de Odoo 19 Enterprise.

En **CONTABILIDAD ‣ PROVEEDORES ‣ FACTURAS** podrá comprobar que la factura
presenta el estado de pago **PAGADO**, tal y como muestra la figura 68.

.. figure:: figura_068.png
   :alt: Listado de facturas de proveedor

   Figura 68. Listado de facturas de proveedor. Fuente: elaboración propia a
   partir de Odoo 19 Enterprise.

La pantalla principal de **CONTABILIDAD** reflejará entonces los nuevos cobros y
pagos (véase figura 69).

.. figure:: figura_069.png
   :alt: Resumen de la información contable

   Figura 69. Resumen de la información contable actualizado. Fuente:
   elaboración propia a partir de Odoo 19 Enterprise.

Desde esta misma aplicación puede accederse a los **ASIENTOS CONTABLES** a través
de **CONTABILIDAD ‣ ASIENTOS CONTABLES**. Tras desactivar los filtros
predefinidos mediante el aspa (✕) que acompaña a cada uno en la barra de
búsqueda (véase figura 70), se muestran los asientos creados automáticamente al
registrar las facturas y los cobros y pagos (véase figura 71). Al pulsar sobre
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
deja en la opción **OPERACIONES VARIAS**. En **FECHA CONTABLE** se introduce la
fecha del asiento y en **REFERENCIA**, una descripción del mismo.

El enlace **AGREGAR UNA LÍNEA**, situado en la parte inferior, permite añadir los
apuntes que componen el asiento, indicando en cada uno la cuenta, el concepto y
los importes de las columnas **DEBE** y **HABER** (véase figura 73).

.. figure:: figura_073.png
   :alt: Introducción de un apunte contable

   Figura 73. Introducción de un apunte contable. Fuente: elaboración propia a
   partir de Odoo 19 Enterprise.

Cuando el asiento está cuadrado —es decir, cuando la suma del Debe coincide con
la del Haber— puede procederse a su guardado y contabilización. Pulse primero el
icono de **nube** de la barra de navegación y, a continuación, el botón
**PUBLICAR**, denominado **CONTABILIZAR** o **ASENTAR** en algunas traducciones
(véase figura 74).

.. figure:: figura_074.png
   :alt: Guardado y contabilización en el formulario de alta de asientos contables

   Figura 74. Guardado y contabilización en el formulario de alta de asientos
   contables. Fuente: elaboración propia a partir de Odoo 19 Enterprise.

Una vez contabilizado, el asiento queda registrado y su estado pasa a
**PUBLICADO**. Si no estuviera cuadrado, el sistema lo advierte e impide su
publicación.

Consulta de estados contables
=============================

El primer estado que conviene consultar es el **LIBRO DIARIO**, es decir, la
relación cronológica de asientos contables. Acceda a **CONTABILIDAD ‣
CONTABILIDAD ‣ ASIENTOS CONTABLES** y desactive los filtros que se aplican por
defecto (véase figura 75).

.. figure:: figura_075.png
   :alt: Filtro que debe eliminarse en el listado de asientos contables

   Figura 75. Filtro que debe eliminarse en el listado de asientos contables.
   Fuente: elaboración propia a partir de Odoo 19 Enterprise.

Retirados los filtros, se muestra el conjunto de asientos registrados. Al pulsar
sobre cualquiera de ellos pueden consultarse los apuntes que lo componen.

.. important::
   Los informes financieros de Odoo 19 Enterprise son **informes dinámicos**. A
   diferencia de lo que ocurría en versiones anteriores, no existe un formulario
   previo de configuración con un botón **IMPRIMIR**: el informe se abre
   directamente en pantalla y se ajusta mediante la **barra de opciones**
   situada en su parte superior. Los saldos son desplegables —al pulsar sobre
   una cuenta se muestran sus apuntes— y la exportación se realiza con los
   botones **PDF** y **XLSX** de la esquina superior derecha.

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

* **PERIODO**: selector de fechas que permite elegir un ejercicio, un trimestre,
  un mes o un intervalo personalizado.
* **COMPARACIÓN**: añade columnas con periodos anteriores para observar la
  evolución de los saldos.
* **DIARIOS**: permite restringir el informe a determinados diarios. Por defecto
  se incluyen todos. Conviene recordar que un diario agrupa un conjunto concreto
  de cuentas contables.
* **OPCIONES**: menú que reúne, entre otros ajustes, **SOLO ASIENTOS
  PUBLICADOS** —frente a incluir también los borradores—, **CUENTAS SIN
  MOVIMIENTOS** y **DESGLOSE POR MES**.

Los botones **PDF** y **XLSX** generan el archivo correspondiente. La primera
página del documento obtenido en el ejemplo se recoge en la figura 77.

.. figure:: figura_077.png
   :alt: Informe del Libro Mayor

   Figura 77. Informe del Libro Mayor. Fuente: elaboración propia a partir de
   Odoo 19 Enterprise.

El informe relaciona las cuentas contables con los apuntes contabilizados en
cada una durante el periodo seleccionado, así como sus saldos.

Junto al Libro Mayor puede obtenerse el **BALANCE DE COMPROBACIÓN**, o de sumas
y saldos, disponible en **CONTABILIDAD ‣ REPORTES ‣ BALANCE DE COMPROBACIÓN**.
Este informe presenta las cuentas contables con la suma de sus saldos deudores y
acreedores, así como el saldo pendiente de cada una.

Sus parámetros se ajustan desde la barra de opciones, igual que en el Libro
Mayor: periodo, comparación, diarios y visualización de cuentas sin
movimientos. Los botones **PDF** y **XLSX** permiten exportarlo (véase figura
78).

.. figure:: figura_078.png
   :alt: Balance de Comprobación

   Figura 78. Balance de Comprobación. Fuente: elaboración propia a partir de
   Odoo 19 Enterprise.

El **BALANCE DE SITUACIÓN** —denominado *Balance general* en algunas
traducciones— se encuentra en **CONTABILIDAD ‣ REPORTES ‣ BALANCE DE
SITUACIÓN**. Sus opciones son:

* **PERIODO**: fecha a la que se refiere el balance.
* **COMPARACIÓN**: incorpora columnas con los datos de ejercicios o periodos
  anteriores, junto con la variación en importe y en porcentaje.
* **OPCIONES ‣ SOLO ASIENTOS PUBLICADOS**: permite mostrar únicamente los
  asientos contabilizados o incluir también los que están en borrador.
* **OPCIONES ‣ MOSTRAR COLUMNAS DEBE/HABER**: determina si dichas columnas
  aparecen en el informe.
* **JERARQUÍA**: agrupa las cuentas según los grupos definidos en el plan
  contable.

Las líneas del informe son desplegables: al pulsar sobre una masa patrimonial se
descompone en sus epígrafes y, finalmente, en los apuntes individuales.
Configurado el informe, los botones **PDF** y **XLSX** permiten exportarlo (véase
figura 79).

.. figure:: figura_079.png
   :alt: Balance de Situación

   Figura 79. Balance de Situación. Fuente: elaboración propia a partir de Odoo
   19 Enterprise.

Por último, el informe de **PÉRDIDAS Y GANANCIAS** —*Estado de resultados* en
algunas traducciones— se obtiene en **CONTABILIDAD ‣ REPORTES ‣ PÉRDIDAS Y
GANANCIAS**. Sus opciones coinciden con las del Balance de Situación. Una vez
ajustadas, los botones **PDF** y **XLSX** generan el documento (véase figura
80).

.. figure:: figura_080.png
   :alt: Informe de Pérdidas y Ganancias

   Figura 80. Informe de Pérdidas y Ganancias. Fuente: elaboración propia a
   partir de Odoo 19 Enterprise.

.. note::
   El menú **REPORTES** de Odoo 19 Enterprise incluye otros informes de interés
   para la práctica contable española, como la **DECLARACIÓN DE IMPUESTOS**
   —modelo de IVA—, el **LIBRO DE IVA**, los informes de **ANTIGÜEDAD DE CUENTAS
   POR COBRAR** y **POR PAGAR**, y el **ESTADO DE FLUJOS DE EFECTIVO**.
