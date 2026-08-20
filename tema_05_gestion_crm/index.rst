TEMA 5. GESTIÓN DE RELACIONES CON EL CLIENTE (CRM)
===================================================

Importancia y función de los sistemas CRM
-----------------------------------------

Este sistema se ocupa de la gestión de las tareas específicas de la venta que no
cubre el módulo de ventas del ERP. Este tipo de tareas va más allá de la mera
operativa administrativa y burocrática centrándose en las relaciones con los
clientes para incrementar su fidelidad y contribuir de esta forma a la
rentabilidad de la empresa. En este contexto, las funciones principales de un
sistema CRM son:

* **Gestión de contactos**: historial de actividad, comunicaciones con los
  clientes y las conversaciones internas sobre las cuentas.
* **Gestión de oportunidades de venta**: detalles sobre la fase, los productos,
  las competencias, los presupuestos, etc.
* **Gestión del rendimiento de ventas**: estadísticas, inserción de comentarios,
  recompensas, etc.
* **Gestión de reclamaciones y rechazos**.
* **Organización de campañas de Marketing y Eventos**: integración de los
  equipos de venta, seguimiento de las campañas, etc.
* **Integración de herramientas relacionales**: dispositivos móviles, flujos de
  trabajo y aprobaciones (p. ej., aprobación de descuentos en negociaciones),
  correo electrónico, agendas, sincronización y uso compartido de archivos.
* **Previsión de ventas y comparación con las cifras presupuestadas**.
* **Informes y paneles del negocio**.
* **Automatización de los procesos de ventas (Workflow)**: crear alertas
  automáticas por correo electrónico para negociaciones de un cierto volumen,
  asignar automáticamente tareas a medida que las negociaciones avanzan por las
  distintas etapas, etc.
* **Estudios de mercado y de productos**.

Al igual que ocurre con el resto de las extensiones, existen empresas
especializadas en CRM (Salesforce, Zoho) y también fabricantes de ERP que
incorporan este tipo de complemento en su catálogo de productos (SAP, Sage,
Oracle). En el caso de Odoo se incorpora una funcionalidad propia del CRM. A
continuación, se abordan algunas de las operaciones que se pueden realizar con
este complemento que, a efectos prácticos, funciona como un módulo más de Odoo.

Nuevos menús tras la instalación de la extensión CRM
----------------------------------------------------

La extensión del CRM se debe incluir en la preinstalación, tras la instalación
del módulo CRM se muestran, dentro del menú **VENTAS**, nuevos submenús.

Con el objeto de poder utilizar todas las funcionalidades del CRM se debe
habilitar la posibilidad de uso de **INICIATIVAS**. Para ello, se debe acceder al
módulo de **VENTAS**, opción **CONFIGURACIÓN**, **AJUSTES**, CRM. Tras ello, se
habilita la opción **USE INICIATIVAS SI NECESITA UN PASO DE CALIFICACIÓN ANTES
DE CREAR UNA OPORTUNIDAD O UN CLIENTE**. Posteriormente, se debe pulsar el botón
**APLICAR** para efectuar el cambio (véase figura 81).

.. figure:: figura_081.png
   :alt: Opción para activar para el uso de iniciativas

   Figura 81. Opción para activar para el uso de iniciativas. Fuente: www.odoo.es

Definición del flujo de ventas
..............................

La primera tarea que se debe realizar cuando se configura el módulo de CRM, es
la definición del proceso que sigue una oportunidad de venta a un cliente en la
empresa, es decir, las fases por las que una oportunidad de venta evoluciona en
la relación con la empresa, desde que se da de alta la oportunidad para la compra
de ciertos productos hasta que se produce la compra de los mismos. Por tanto,
cada etapa se refiere a un paso específico en el ciclo de la venta con un
determinado cliente.

Si se accede al menú **VENTAS**, **FLUJO DE VENTAS** dentro del módulo de CRM se
accede a las 4 fases predefinidas del módulo:

1) **NUEVO**: la oportunidad de venta se ha detectado por parte de algún miembro
   del equipo comercial. Los intereses del cliente aún no están confirmados.

2) **CALIFICADO**: se conoce el interés del cliente por nuestros productos. Las
   necesidades del cliente y las áreas de oportunidad son identificadas y
   confirmadas. También se posee una estimación del presupuesto y los plazos
   requeridos de entrega y servicio.

3) **PROPUESTA**: la empresa elabora y remite la propuesta (oferta) al cliente o
   posible cliente.

4) **GANADO**: el cliente o posible cliente acepta la oferta recibida y se
   confirma, por tanto, el pedido.

Odoo también ayuda a estimar en cada etapa un porcentaje de éxito de cara a
conseguir la venta. De esta manera, a la Etapa NUEVO le asigna un porcentaje de
un 10 %, un 30 % a la de CALIFICADO, un 70 % a la de PROPUESTA y un 100 % a la
de GANADO. De este modo, el porcentaje va aumentando a medida que la oportunidad
de venta va avanzando en el proceso definido en el flujo de ventas.

El módulo CRM permite también añadir o eliminar las etapas que se consideren más
necesarias, así como ajustar los porcentajes de posibilidad de éxito. Por
ejemplo, se podría considerar una etapa intermedia entre PROPUESTA (con un
porcentaje de éxito de 60 %) y GANADO (100 %) denominada NEGOCIACIÓN (75 %).

Para proceder a modificar las etapas del flujo de ventas se debe acceder a la
pantalla de visualización del flujo de ventas y pulsar en la opción situada en la
parte de la derecha **AÑADIR NUEVA COLUMNA** (véase figura 82).

.. figure:: figura_082.png
   :alt: Ubicación de la opción para añadir una nueva fase al proceso de flujo de ventas

   Figura 82. Ubicación de la opción para añadir una nueva fase al proceso de flujo de ventas. Fuente: www.odoo.es

Una vez pulsada la opción, se inserta en el nuevo campo mostrado el nombre de la
nueva etapa, por ejemplo, NEGOCIACIÓN y se selecciona el botón **AÑADIR** (véase
figura 83).

.. figure:: figura_083.png
   :alt: Fase añadida al proceso de flujo de ventas

   Figura 83. Fase añadida al proceso de flujo de ventas. Fuente: www.odoo.es

Posteriormente se debe reorganizar la etapa en la posición correspondiente,
seleccionándola y arrastrándola con el cursor a su ubicación correcta. Por
último, para reasignar los nuevos porcentajes a las etapas Propuesta y
Negociación se debe seleccionar el nombre de la etapa, por ejemplo, sobre la de
PROPUESTA, y seleccionar el icono de configuración asociado con forma de
engranaje (véase figura 84).

.. figure:: figura_084.png
   :alt: Modificación de las características de las etapas del proceso de flujo de ventas

   Figura 84. Modificación de las características de las etapas del proceso de flujo de ventas. Fuente: www.odoo.es

Al pulsar sobre el icono se despliega un menú con diferentes opciones. Se debe
seleccionar la opción **EDITAR ETAPA** para modificar sus características. Una
vez modificado el valor se debe pulsar el botón **GUARDAR** (figura 85).

.. figure:: figura_085.png
   :alt: Modificación del porcentaje de éxito

   Figura 85. Modificación del porcentaje de éxito. Fuente: www.odoo.es

Siguiendo el mismo proceso, se podría cambiar la probabilidad de la etapa
NEGOCIACIÓN mediante la opción **CAMBIAR LA PROBABILIDAD AUTOMÁTICAMENTE**. Una
vez realizados los cambios se debe seleccionar GUARDAR.

Alta del equipo comercial
-------------------------

Para configurar el equipo comercial se debe dar de alta a sus diferentes
miembros, para que tengan acceso al sistema, y puedan introducir los datos
vinculados a su actividad. Asimismo, podrán mantener comunicaciones con el resto
de miembros del equipo y planificar sus acciones y tareas de forma conjunta.

Para introducir los miembros del equipo comercial se debe seleccionar el menú
**CONFIGURACIÓN**, opción **EQUIPOS DE VENTAS**.

Por defecto el programa solo tiene dado de alta a un usuario en el sistema, el
usuario **ADMINISTRADOR**, que posee los máximos privilegios de acceso.

Para proceder a dar de alta a los miembros del equipo comercial, se debe pulsar
el botón **CREAR** ubicado en la parte superior izquierda.

En el nuevo formulario se puede introducir el nombre del nuevo usuario en el
campo **NOMBRE**. Asimismo, en el campo **DIRECCIÓN EMAIL** se puede introducir
la dirección de su correo electrónico. De la misma manera, también puede
introducirse una foto del usuario. Por otra parte, en los campos que aparecen en
la pestaña **PERMISOS DE ACCESOS**, será posible también asignarle los permisos
de acceso a los diferentes módulos del sistema ERP correspondientes a su
posición en la empresa.

Los permisos disponibles dependen del módulo, pero en general son tres las
posibilidades disponibles:

* **RESPONSABLE**: puede modificar la configuración del módulo y acceder a toda
  la información del mismo.
* **USUARIO**: tiene acceso a la información del módulo, pero no a su
  configuración ni a los informes y estadísticas.
* **EN BLANCO**: no tienen acceso al módulo.

Por otra parte, en la pestaña **PREFERENCIAS** se pueden modificar también
algunas preferencias del usuario como, por ejemplo, el idioma de la aplicación,
la zona horaria en la que se encuentra trabajando el usuario, así como las
plantillas por defecto que aparecen cuando envíen un email.

Por otra parte, en la parte superior del formulario, se muestra el botón
**CAMBIAR LA CONTRASEÑA** que permite establecer la contraseña del usuario al
sistema a través del campo **NUEVA CONTRASEÑA**. Para almacenar todos los datos
introducidos, se debe pulsar el botón **GUARDAR**.

Una vez introducidos los datos de los comerciales, se accederá al menú
**CONFIGURACIÓN** y luego a la opción del submenú lateral **USUARIOS**. Para
probar que los usuarios disponen de acceso al sistema, que todo está
correctamente configurado y confirmar su cuenta, se debe acceder al sistema, con
cada usuario introducido.

Asignación de los clientes actuales al personal comercial
---------------------------------------------------------

Una vez dados de alta los miembros del equipo comercial en el sistema, se procede
a asignar los clientes que están dados de alta al personal del equipo comercial.
De esta manera, mediante la asignación del comercial al cliente, se puede
organizar mejor los clientes en los informes y en análisis estadísticos
adicionales.

Para proceder a la asignación se accede al menú **VENTAS**, submenú **CLIENTES**.
En el formulario de clientes, en primer lugar, se debe seleccionar la empresa
elegida. En la pantalla que muestra la información del cliente, se debe pulsar el
botón **EDITAR** de la parte superior y, posteriormente, sobre la pestaña
**VENTAS Y COMPRAS**. Posteriormente, se procede a seleccionar al comercial en el
campo **COMERCIAL** (véase figura 86).

.. figure:: figura_086.png
   :alt: Selección del comercial vinculado a un cliente

   Figura 86. Selección del comercial vinculado a un cliente. Fuente: www.odoo.es

Tras ello, se debe pulsar el botón **GUARDAR** de la parte superior para
almacenar el cambio.

Introducción de la actividad comercial del equipo de ventas
-----------------------------------------------------------

Una vez configurados las etapas del flujo de ventas, el equipo comercial y su
asignación a clientes, se debe proceder a introducir la actividad comercial que
se ha realizado durante, por ejemplo, la última semana POR cada uno de los
miembros del equipo comercial, tanto con clientes actuales como con clientes
potenciales de la empresa.

Esta información debe ser introducida por cada comercial en el sistema a medida
que los acontecimientos y tareas se van sucediendo, ya que está ligada
completamente a la actividad que desarrolla diariamente. Además, es solo el
propio comercial quien conoce con detalle esta información. Esta información
proporcionada por el comercial permite gestionar adecuadamente la interacción
con los clientes, mejorando su satisfacción y fidelidad a la empresa. Por otra
parte, esta información posibilita a gerentes y responsables evaluar la labor de
los comerciales y valorar su rendimiento.

Iniciativas o clientes
----------------------

Odoo denomina **INICIATIVAS** a los potenciales clientes que no conocen la
empresa, pero que podrían ser futuros clientes. Estos posibles clientes o
iniciativas se obtienen generalmente de fuentes secundarias como bases de datos o
sus datos se compran directamente a empresas proveedoras de los mismos.

Odoo incluye como **CLIENTES** a los potenciales interesados que han contactado
con la empresa y con los que es posible comenzar una relación comercial, aunque
no hayan adquirido aún ningún producto.

Para introducir las iniciativas se debe acceder al menú **INICIATIVAS** (véase
figura 87).

.. figure:: figura_087.png
   :alt: Alta de iniciativas

   Figura 87. Alta de iniciativas. Fuente: www.odoo.es

Posteriormente, se pulsa el botón **CREAR** ubicado en la parte superior. Tras
ello, se procede a introducir la información en los campos de la iniciativa:

* **INICIATIVA**: nombre con el que se podría identificar la posible futura
  oportunidad de venta.
* **NOMBRE DE LA COMPAÑÍA**: nombre del posible cliente de la empresa.
* **DIRECCIÓN**: dirección del posible cliente de la empresa.
* **COMERCIAL**: nombre del comercial asignado a la iniciativa.
* **EQUIPO DE VENTAS**: equipo de ventas asignado a la iniciativa. Solo se
  dispone de la opción de Ventas directas. También, en determinados casos, está
  disponible la opción de Venta online.
* **NOMBRE DE CONTACTO**: nombre de la persona de contacto dentro del posible
  cliente de la empresa.
* **CORREO ELECTRÓNICO**: email de la persona de contacto dentro del posible
  cliente de la empresa.
* **PUESTO DE TRABAJO**: puesto de trabajo que ocupa la persona de contacto
  dentro del posible cliente de la empresa.
* **TELÉFONO**: teléfono de la persona de contacto dentro del posible cliente de
  la empresa.
* **MÓVIL**: teléfono móvil de la persona de contacto dentro del posible cliente
  de la empresa.
* **FAX**: número de fax de la persona de contacto dentro del posible cliente de
  la empresa.
* **CALIFICACIÓN**: importancia que se le asigna dentro de la empresa a la
  iniciativa. Puede ser 1, 2 o 3 estrellas, siendo la importancia de la iniciativa
  mayor a medida que se le asigna un número mayor de estrellas.
* **ETIQUETAS**: etiquetas que se le asignan a la iniciativa. Se utilizan para
  clasificar las iniciativas y facilitar su búsqueda.

Para almacenar toda la información de la iniciativa introducida se debe pulsar el
botón **GUARDAR** de la parte superior (véase figura 88).

.. figure:: figura_088.png
   :alt: Datos por introducir vinculados a las iniciativas

   Figura 88. Datos por introducir vinculados a las iniciativas. Fuente: www.odoo.es

Para dar de alta a los nuevos clientes, se accede al menú **VENTAS**, submenú
**CLIENTES**. Una vez en el listado de clientes, se pulsa en el menú superior
**CREAR**.

En el listado de clientes Odoo incluye también a los miembros del equipo
comercial de la empresa por cuestiones vinculadas a la estructura del ERP. De
hecho, en dicho listado se incluyen tanto clientes en firme que ya han adquirido
productos de la empresa, como clientes potenciales que conocen la empresa y con
los que se está empezando a negociar posibles ventas.

.. figure:: figura_089.png
   :alt: Listado de clientes y miembros del equipo comercial

   Figura 89. Listado de clientes y miembros del equipo comercial. Fuente: www.odoo.es

Ofertas y presupuestos al cliente
---------------------------------

Para gestionar una oferta comercial y un presupuesto económico de venta a los
clientes se deben introducir **OPORTUNIDADES**, las cuales permiten a la empresa
hacer estimaciones de posibles ingresos, registrar las interacciones con los
clientes y mejorar su atención y satisfacción, así como conocer la labor que
desarrollan los comerciales de la empresa.

Para dar de alta una oportunidad en el sistema, se accede al menú **VENTAS**,
opción **FLUJO DE VENTAS**, **OPORTUNIDAD**. Existen dos formas de introducir la
oportunidad: pulsando en el signo + que aparece al lado de cada una de las etapas
del proceso de flujo de ventas establecido, o bien pulsando el botón **CREAR**
que hay en la parte superior izquierda (véase figura 90).

.. figure:: figura_090.png
   :alt: Alta de una oportunidad de cliente

   Figura 90. Alta de una oportunidad de cliente. Fuente: www.odoo.es

El nuevo formulario requiere la introducción de unos primeros datos relacionados
con la oportunidad:

* **TÍTULO DE LA OPORTUNIDAD**: nombre con el que se podría identificar la
  oportunidad de venta.
* **CLIENTE**: nombre del cliente con el que está relacionado la oportunidad.
* **INGRESO ESTIMADO**: estimación del posible ingreso vinculado a la
  oportunidad de venta.
* **CALIFICACIÓN**: importancia y prioridad asignada por la empresa a la
  oportunidad.

Una vez que están los datos introducidos, se pulsa el botón **CREAR**. Tras ello,
el proceso de flujo de ventas muestra la oportunidad de venta creada (véase
figura 91).

.. figure:: figura_091.png
   :alt: Oportunidad de venta creada

   Figura 91. Oportunidad de venta creada. Fuente: www.odoo.es

La oportunidad se ha ubicado por defecto en la etapa NUEVO del flujo de ventas.
Para reubicar esta oportunidad en la etapa de NEGOCIACIÓN, es decir, cuando ya se
ha remitido el presupuesto y la oferta al cliente, se debe seleccionar (el cursor
cambia a uno con forma de mano) y luego pulsando el botón izquierdo del ratón y
sin soltarlo, se debe arrastrar la oportunidad a la etapa de NEGOCIACIÓN.

Para introducir los datos vinculados con la oportunidad se debe pulsar en el
botón con forma de tres rayas que aparece en la esquina superior derecha del
cuadro perteneciente a la oportunidad (véase figura 92). Al pulsar sobre este
botón se accede a editar la oportunidad o a archivarla, cambiando su color. En el
nuevo formulario también será posible introducir información nueva vinculada a la
oportunidad, como la **ACTIVIDAD SIGUIENTE**, consistente por ejemplo en una
**LLAMADA** telefónica. Una vez introducidos los datos, se procede a insertar el
campo denominado **CIERRE PREVISTO**. Este campo indica la fecha en la que está
previsto que se cierre la oportunidad (figura 92).

.. figure:: figura_092.png
   :alt: Nuevos datos en la oportunidad

   Figura 92. Nuevos datos en la oportunidad. Fuente: www.odoo.es

Para almacenar los cambios realizados en la oportunidad, se debe pulsar el botón
**GUARDAR** ubicado en la parte superior. Dado que se le ha elaborado una
oferta/presupuesto al cliente, se debe proceder también a darlo de alta en el
sistema. Para ello, desde el formulario donde se muestra la oportunidad, se debe
pulsar el botón **NUEVO PRESUPUESTO** que aparece en la parte superior (figura
93).

.. figure:: figura_093.png
   :alt: Introducción del nuevo presupuesto

   Figura 93. Introducción del nuevo presupuesto. Fuente: www.odoo.es

Tras ello se deben dar de alta los datos de la cotización/presupuesto. Después de
confirmar que la información introducida es correcta, se debe pulsar el botón
**GUARDAR** para almacenar el presupuesto introducido. Si se accede al menú
**VENTAS**, opción **PRESUPUESTOS** se puede apreciar cómo ha quedado la misma
(véase figura 94).

.. figure:: figura_094.png
   :alt: Nuevo presupuesto introducido en el sistema

   Figura 94. Nuevo presupuesto introducido en el sistema. Fuente: www.odoo.es

Por otra parte, cuando se introduce una actividad programada con un vínculo a una
oportunidad se aprecia en el menú **VENTAS**, submenú **FLUJO DE VENTA** que la
oportunidad introducida tiene ahora un punto verde. Si se hace clic sobre el
punto se puede ver el detalle de la actividad, introducir los resultados de la
actividad, así como nuevas actividades en el proceso de gestión de la oportunidad
(véase figura 95).

.. figure:: figura_095.png
   :alt: Actividad programada vinculada con la oportunidad

   Figura 95. Actividad programada vinculada con la oportunidad. Fuente: www.odoo.es

Para proceder a convertir una iniciativa a la opción cliente y oportunidad, se
accede al menú **INICIATIVAS**. Una vez mostrada la iniciativa en pantalla, se
debe pulsar en el botón superior titulado **CONVERTIR EN OPORTUNIDAD** (véase
figura 96).

.. figure:: figura_096.png
   :alt: Ubicación del botón para proceder a la conversión de iniciativa en oportunidad

   Figura 96. Ubicación del botón para proceder a la conversión de iniciativa en oportunidad. Fuente: www.odoo.es

En el nuevo formulario se deben introducir los datos de conversión.

.. figure:: figura_097.png
   :alt: Formulario para la conversión de iniciativa en oportunidad/cliente

   Figura 97. Formulario para la conversión de iniciativa en oportunidad/cliente. Fuente: www.odoo.es

Se puede cambiar la OPORTUNIDAD (creada por defecto en la etapa de NUEVO) a la
etapa de CALIFICADO desde la opción **FLUJO DE VENTAS** del menú **VENTAS**.

Histórico de acciones
---------------------

Otra de las ventajas de los sistemas CRM es la posibilidad de dejar constancia de
todas las interacciones con los clientes en forma de un histórico de acciones
(p. ej., llamadas telefónicas). Odoo incorpora una función de documentación
(histórico) en casi todos los objetos de la aplicación: iniciativas, clientes,
oportunidades, etc. Esta se sitúa generalmente en la parte inferior de cualquier
formulario de cliente, oportunidad, iniciativa, etc.

La figura 98 muestra un histórico de llamadas de una iniciativa (menú **VENTAS**,
submenú **INICIATIVAS**).

.. figure:: figura_098.png
   :alt: Área de histórico en la iniciativa

   Figura 98. Área de histórico en la iniciativa. Fuente: www.odoo.es

Para indicar la acción desarrollada con la iniciativa, existen dos posibilidades:
a) pulsar el botón **ENVIAR MENSAJE** que aparece en la parte superior del
histórico, o b) pulsar la opción **PONER UNA NOTA**.

Las dos opciones dejan constancia de la acción que se haya indicado en el
histórico. No obstante, en la primera se enviará un mensaje a todos aquellos que
sean seguidores de la iniciativa tras la introducción de la acción en el
histórico, mientras que en la segunda quedará constancia, pero no se enviará
ningún mensaje. Odoo permite establecer «seguidores» (parecido a lo que ocurre en
redes sociales), de tal forma, que una vez que una persona es establecida como
seguidor, recibe todas las actualizaciones del histórico de un objeto. Este hecho
se realiza desde la opción que aparece en la parte superior derecha que posee un
icono con forma de persona (véase figura 99).

.. figure:: figura_099.png
   :alt: Seguidores de un objeto

   Figura 99. Seguidores de un objeto. Fuente: www.odoo.es

Consulta de pendientes
----------------------

Para consultar el listadogit clone --recurse-submodules --branch leonardo_tasks_purchase git@github.com:loixs/apdayc.git de actividades comerciales pendientes de realizar, se
debe acceder al menú **VENTAS**, **FLUJO DE VENTAS** y utilizar el filtro de
**ACTIVIDADES A REALIZAR**.

Confirmación de pedidos
-----------------------

Las oportunidades que se han alcanzado deben recalificarse desde el menú
**VENTAS**, **OPORTUNIDADES**, mediante el botón **MARCAR COMO GANADO** (véase
figura 100).

.. figure:: figura_100.png
   :alt: Indicación de la oportunidad como ganada

   Figura 100. Indicación de la oportunidad como ganada. Fuente: www.odoo.es

Este proceso permitirá reconocer que dicha oportunidad ha sido ganada y se
trasladará a la etapa GANADO (véase figura 101).

.. figure:: figura_101.png
   :alt: Oportunidad ganada

   Figura 101. Oportunidad ganada. Fuente: www.odoo.es

Por otra parte, si el presupuesto (cotización) ha sido aceptado se debe indicar
en el sistema mediante el menú **VENTAS**, opción **MIS PRESUPUESTOS**, y
pulsando el botón superior **CONFIRMAR**, confirmando así el pedido y finalizando
el proceso.

El pedido está disponible desde ese momento en el módulo **VENTAS**, submenú
**PEDIDOS DE VENTAS**.

Gestión de la actividad comercial del equipo de ventas
------------------------------------------------------

Los responsables del equipo de ventas necesitan visualizar y evaluar la actividad
desarrollada por el personal comercial. Desde el menú **VENTA**, **FLUJOS DE LOS
EQUIPOS** se pueden visualizar diferentes informes de cara a conocer la actividad
comercial desarrollada por el equipo de ventas (véase figura 102).

.. figure:: figura_102.png
   :alt: Informes del equipo comercial

   Figura 102. Informes del equipo comercial. Fuente: www.odoo.es

Por ejemplo, si se accede a la opción **FLUJO** dentro del apartado **INFORMES**
y deshabilitamos el filtro aplicado en la parte superior derecha, se puede ver
que se muestra una tabla dinámica donde filtrar múltiples datos según la etapa de
proceso del flujo de venta (véase figura 103).

.. figure:: figura_103.png
   :alt: Tabla dinámica que muestra información sobre las etapas del flujo de ventas

   Figura 103. Tabla dinámica que muestra información sobre las etapas del flujo de ventas. Fuente: www.odoo.es

Dado que se trata de una tabla dinámica, se pueden modificar los datos que se
muestran. De esta manera, se pueden añadir nuevas columnas de datos a través del
botón superior **MEDIDAS**. Por ejemplo, si se pulsa dicho botón y se selecciona
la opción **PROBABILIDAD**, en el informe aparecerá, además del valor de ingresos
probables, el valor real de las oportunidades (véase figura 104).

.. figure:: figura_104.png
   :alt: Tabla dinámica con una nueva columna de datos

   Figura 104. Tabla dinámica con una nueva columna de datos. Fuente: www.odoo.es

De la misma manera se puede desglosar los datos que se muestran mediante otras
variables. Por ejemplo, si además de por el mes, se desea que los datos mostrados
en cada columna se desglosen por el comercial que ha conseguido las ventas, se
pulsará en el botón + que hay justo al lado del mes y año, y se selecciona la
opción **USUARIO** (véase figura 105).

.. figure:: figura_105.png
   :alt: Opciones disponibles para desglosar los valores de las columnas de las tablas dinámicas

   Figura 105. Opciones disponibles para desglosar los valores de las columnas de las tablas dinámicas. Fuente: www.odoo.es

De esta forma se puede evaluar el desempeño del equipo comercial y ajustar, por
ejemplo, las remuneraciones económicas que percibirá cada uno de ellos. Si se
pulsa el signo – que está justo a la izquierda del mes, se elimina el desglose
añadido, permitiendo así poder añadir otro. De la misma manera, si se pulsa el
botón + que hay a la izquierda del nombre de los comerciales, se puede seguir
desglosando los datos de la tabla dinámica por los campos que se considere.
