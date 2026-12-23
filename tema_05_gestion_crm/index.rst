===================================================
TEMA 5: GESTIÓN DE RELACIONES CON EL CLIENTE (CRM)
===================================================

Importancia y función de los sistemas CRM
=========================================

El CRM se ocupa de aquellas tareas específicas de la venta que el módulo de
ventas del ERP no cubre. Se trata de tareas que van más allá de la operativa
administrativa y que se centran en la relación con los clientes, con el fin de
incrementar su fidelidad y contribuir así a la rentabilidad de la empresa. Sus
funciones principales son:

* **Gestión de contactos**: historial de actividad, comunicaciones con los
  clientes y conversaciones internas sobre las cuentas.
* **Gestión de oportunidades de venta**: seguimiento de la fase, los productos,
  la competencia o los presupuestos, entre otros aspectos.
* **Gestión del rendimiento de ventas**: estadísticas, comentarios y
  recompensas.
* **Gestión de reclamaciones y rechazos**.
* **Organización de campañas de marketing y eventos**, con integración de los
  equipos de venta y seguimiento de las campañas.
* **Integración de herramientas relacionales**: dispositivos móviles, flujos de
  trabajo y aprobaciones —por ejemplo, la de descuentos en una negociación—,
  correo electrónico, agendas y uso compartido de archivos.
* **Previsión de ventas** y comparación con las cifras presupuestadas.
* **Informes y paneles de negocio**.
* **Automatización de los procesos de venta**: alertas automáticas por correo
  electrónico para negociaciones de cierto volumen, asignación automática de
  tareas conforme la negociación avanza por las distintas etapas, etc.
* **Estudios de mercado y de productos**.

Como sucede con el resto de las extensiones, existen empresas especializadas en
CRM —Salesforce o Zoho— y también fabricantes de ERP que incorporan este tipo de
complemento a su catálogo, como SAP, Sage u Oracle. Odoo, por su parte,
incorpora una funcionalidad propia. A continuación se abordan algunas de las
operaciones que permite realizar.

.. note::
   En Odoo 19, **CRM es una aplicación independiente**, con su propia entrada en
   el selector de aplicaciones y sus propios menús: **VENTAS**, **LEADS**,
   **REPORTES** y **CONFIGURACIÓN**. El menú **LEADS** solo aparece cuando se
   activa su uso en los ajustes. En versiones antiguas del ERP, el CRM se
   presentaba como un conjunto de submenús dentro de la aplicación Ventas. Esta
   es la diferencia estructural más importante de este capítulo respecto a
   ediciones anteriores del manual.

Nuevos menús tras la instalación de la aplicación CRM
=====================================================

La aplicación CRM debe instalarse desde el menú **APLICACIONES**. Tras hacerlo,
aparece una nueva entrada **CRM** en el selector de aplicaciones.

Para aprovechar todas sus funcionalidades conviene habilitar el uso de **LEADS**
—denominados **INICIATIVAS** en versiones anteriores del ERP—. Acceda a **CRM ‣
CONFIGURACIÓN ‣ AJUSTES** y, en la sección **CRM**, marque la casilla **LEADS**,
que agrega un paso de calificación previo a la creación de una oportunidad. Pulse
después el botón **GUARDAR** de la parte superior para aplicar el cambio (véase
figura 81).

.. figure:: figura_081.png
   :alt: Opción que activa el uso de leads

   Figura 81. Opción que activa el uso de leads. Fuente: elaboración propia a
   partir de Odoo 19 Enterprise.

.. note::
   La pantalla de **AJUSTES** es una de las pocas de Odoo 19 que conserva un
   botón **GUARDAR** explícito, ya que sus cambios afectan a la configuración
   general de la base de datos.

Definición del flujo de ventas
==============================

La primera tarea al configurar el CRM consiste en definir el proceso que sigue
una oportunidad de venta dentro de la empresa; es decir, las fases por las que
esta evoluciona desde que se detecta el interés del cliente hasta que se
materializa la compra. Cada etapa representa un paso concreto del ciclo de venta.

En **CRM ‣ VENTAS ‣ MI FLUJO** se accede a las cuatro fases predefinidas:

1) **NUEVO**: algún miembro del equipo comercial ha detectado la oportunidad,
   pero los intereses del cliente aún no están confirmados.

2) **CALIFICADO**: se conoce el interés del cliente por los productos de la
   empresa. Sus necesidades y las áreas de oportunidad están identificadas y
   confirmadas, y se dispone de una estimación del presupuesto y de los plazos
   de entrega y servicio requeridos.

3) **PROPUESTA**: la empresa elabora y remite la oferta al cliente o cliente
   potencial.

4) **GANADO**: el destinatario acepta la oferta y, por tanto, se confirma el
   pedido.

Cada oportunidad tiene, además, una **PROBABILIDAD** estimada de éxito. Odoo 19 la
calcula automáticamente mediante la **puntuación predictiva**, a partir del
histórico de oportunidades ganadas y perdidas y de datos como la etapa, el país,
el origen o las etiquetas. La probabilidad llega al 100 % al alcanzar la etapa
GANADO.

.. important::
   A diferencia de versiones anteriores, las etapas ya no tienen asignado un
   porcentaje fijo de éxito: el campo **PROBABILIDAD** ha desaparecido de su
   configuración. Si no se está de acuerdo con el valor calculado, puede
   modificarse manualmente en el formulario de cada oportunidad. Las variables que
   intervienen en el cálculo se consultan en **CRM ‣ CONFIGURACIÓN ‣ AJUSTES**,
   apartado **PUNTUACIÓN PREDICTIVA DE LEADS**.

El CRM permite añadir o eliminar las etapas que se consideren necesarias. Podría,
por ejemplo, intercalarse entre PROPUESTA y GANADO una etapa denominada
NEGOCIACIÓN.

Para añadir una etapa, acceda a la vista kanban del flujo y pulse el icono de
doble flecha (**»**) situado a la derecha de la última columna (véase figura 82).

.. figure:: figura_082.png
   :alt: Opción para añadir una nueva fase al flujo de ventas

   Figura 82. Ubicación de la opción que añade una nueva fase al flujo de
   ventas. Fuente: elaboración propia a partir de Odoo 19 Enterprise.

Escriba en el campo que aparece el nombre de la nueva etapa —NEGOCIACIÓN, en
nuestro ejemplo— y confirme con el botón **✓** (véase figura 83).

.. figure:: figura_083.png
   :alt: Fase añadida al flujo de ventas

   Figura 83. Fase añadida al flujo de ventas. Fuente: elaboración propia a
   partir de Odoo 19 Enterprise.

A continuación hay que reubicar la etapa en la posición que le corresponde,
seleccionando su cabecera y arrastrándola con el cursor. Para modificar las
características de una etapa, sitúe el cursor sobre su nombre y pulse el icono de
engranaje que aparece a su derecha (véase figura 84).

.. figure:: figura_084.png
   :alt: Modificación de las características de las etapas del flujo de ventas

   Figura 84. Modificación de las características de las etapas del flujo de
   ventas. Fuente: elaboración propia a partir de Odoo 19 Enterprise.

El icono despliega un menú con las opciones **PLEGAR**, **EDITAR**,
**AUTOMATIZACIONES** y **ELIMINAR**. Elija **EDITAR** para abrir el cuadro de
diálogo de la etapa (véase figura 85), que contiene los siguientes campos:

* **PLEGADO EN EL FLUJO**: muestra la columna contraída en la vista kanban.
* **EQUIPOS DE VENTAS**: limita la etapa a determinados equipos. Si se deja en
  blanco, se comparte con todos.
* **¿ESTÁ EN LA ETAPA GANADA?**: indica que las oportunidades de esta etapa se
  consideran ganadas.
* **DÍAS PARA DETERIORARSE**: número de días sin avances a partir del cual la
  oportunidad se considera estancada y se destaca en rojo en el flujo.
* **REQUISITOS**: condiciones que debe cumplir una oportunidad para pasar a la
  etapa.

.. figure:: figura_085.png
   :alt: Edición de una etapa del flujo de ventas

   Figura 85. Edición de una etapa del flujo de ventas. Fuente: elaboración propia
   a partir de Odoo 19 Enterprise.

Realizados los cambios, pulse **GUARDAR**.

Alta del equipo comercial
=========================

Configurar el equipo comercial exige dar de alta a sus miembros para que puedan
acceder al sistema e introducir los datos de su actividad. De este modo podrán,
además, comunicarse con el resto del equipo y planificar conjuntamente sus
acciones y tareas.

En Odoo 19 el proceso consta de dos partes diferenciadas.

**a) Alta de los usuarios.** Los usuarios se crean desde **AJUSTES ‣ USUARIOS Y
EMPRESAS ‣ USUARIOS**. Por defecto, la base de datos solo cuenta con el usuario
**ADMINISTRADOR**, que posee los máximos privilegios de acceso.

Para dar de alta a un miembro del equipo comercial, pulse **NUEVO** en la parte
superior izquierda.

En el formulario se introducen el **NOMBRE** del usuario y su **DIRECCIÓN DE
CORREO ELECTRÓNICO**, que actúa además como identificador de acceso. También
puede incorporarse una fotografía. La pestaña **PERMISOS DE ACCESO** permite
asignar los permisos sobre las distintas aplicaciones del ERP según el puesto
que ocupe la persona en la empresa.

El campo **FUNCIÓN** distingue entre **USUARIO** y **ADMINISTRADOR**, que puede
modificar la configuración general. Debajo se elige el permiso de cada
aplicación. Los niveles disponibles varían de una a otra, pero en general se
reducen a tres posibilidades:

* **ADMINISTRADOR**: puede modificar la configuración de la aplicación y acceder
  a toda su información.
* **USUARIO**: accede a la información de la aplicación, pero no a su
  configuración.
* **NO**: no tiene acceso a la aplicación.

El acceso al CRM depende del permiso **VENTAS**, que puede restringirse a
**USUARIO: SOLO MOSTRAR DOCUMENTOS PROPIOS** o ampliarse a **USUARIO: TODOS LOS
DOCUMENTOS**, lo que determina si el comercial ve únicamente sus oportunidades o
las de todo el equipo.

La pestaña **PREFERENCIAS** permite ajustar, entre otros datos, el idioma de la
aplicación y la firma que acompañará a los correos electrónicos del usuario.

El menú de acciones —icono de engranaje de la parte superior— incluye la opción
**CAMBIAR CONTRASEÑA**. Como alternativa, el botón **ENVIAR UN CORREO ELECTRÓNICO
DE INVITACIÓN** permite que sea el propio usuario quien la establezca. Guarde los
datos con el icono de **nube**.

**b) Configuración de los equipos de ventas.** Creados los usuarios, se agrupan
en equipos comerciales desde **CRM ‣ CONFIGURACIÓN ‣ EQUIPOS DE VENTAS**. Al
abrir un equipo se designa un **LÍDER DEL EQUIPO** y se incorporan los miembros
mediante la opción **AGREGAR VENDEDORES** de la pestaña **MIEMBROS**. Desde aquí
también puede fijarse un **OBJETIVO DE FACTURACIÓN** mensual y, si se activa en
los ajustes la **ASIGNACIÓN POR REGLAS**, el reparto automático de leads.

Conviene, por último, iniciar sesión con cada usuario creado para verificar que
dispone de acceso, que la configuración es correcta y que su cuenta queda
confirmada.

Asignación de los clientes actuales al personal comercial
=========================================================

Dados de alta los miembros del equipo, procede asignarles los clientes ya
registrados. Vincular cada cliente a un comercial permite organizar mejor la
información en los informes y en los análisis estadísticos.

Acceda a **VENTAS ‣ ÓRDENES ‣ CLIENTES** y seleccione la empresa deseada. En la
ficha del cliente, abra directamente la pestaña **VENTAS Y COMPRAS** —el
formulario ya es editable, sin necesidad de pulsar ningún botón previo— y elija
al comercial en el campo **VENDEDOR** (véase figura 86).

.. figure:: figura_086.png
   :alt: Selección del comercial vinculado a un cliente

   Figura 86. Selección del comercial vinculado a un cliente. Fuente:
   elaboración propia a partir de Odoo 19 Enterprise.

Pulse después el icono de **nube** para almacenar el cambio.

Introducción de la actividad comercial del equipo de ventas
===========================================================

Configuradas las etapas del flujo de ventas, el equipo comercial y su asignación
a clientes, procede registrar la actividad comercial desarrollada —por ejemplo,
durante la última semana— por cada miembro del equipo, tanto con clientes
actuales como potenciales.

Cada comercial debe introducir esta información a medida que los acontecimientos
se suceden, pues está ligada por completo a su actividad diaria y solo él la
conoce en detalle. Los datos así recogidos permiten gestionar adecuadamente la
interacción con los clientes y mejorar su satisfacción y fidelidad. Además,
facilitan que los responsables evalúen la labor de los comerciales y valoren su
rendimiento.

Leads y clientes
----------------

Odoo denomina **LEADS** —traducidos como **INICIATIVAS** en versiones anteriores
del ERP— a los clientes potenciales que aún no conocen la empresa. Sus datos
suelen proceder de fuentes secundarias, como bases de datos adquiridas a
proveedores especializados.

Los **CLIENTES**, en cambio, son aquellos interesados que ya han contactado con
la empresa y con los que es posible iniciar una relación comercial, aunque
todavía no hayan adquirido ningún producto.

Para introducir los leads, acceda a **CRM ‣ LEADS** (véase figura 87).

.. figure:: figura_087.png
   :alt: Alta de leads

   Figura 87. Alta de leads. Fuente: elaboración propia a partir de Odoo 19
   Enterprise.

Pulse el botón **NUEVO** de la parte superior y cumplimente los campos del lead:

* **Título del lead**: denominación que identifica la posible oportunidad de venta.
* **NOMBRE DE LA EMPRESA**: razón social del cliente potencial.
* **DIRECCIÓN**: domicilio del cliente potencial.
* **VENDEDOR**: comercial asignado al lead.
* **EQUIPO DE VENTAS**: equipo asignado al lead.
* **NOMBRE DEL CONTACTO**: persona de contacto dentro de la empresa potencial.
* **CORREO ELECTRÓNICO**: dirección de dicha persona de contacto.
* **PUESTO DE TRABAJO**: cargo que ocupa en su empresa.
* **TELÉFONO**: número de contacto.
* **PRIORIDAD**: importancia que la empresa atribuye al lead, expresada de una a
  tres estrellas.
* **ETIQUETAS**: palabras clave que permiten clasificar los leads y facilitar su
  búsqueda.

.. note::
   Los campos **FAX** y **MÓVIL**, presentes en versiones anteriores del ERP, ya
   no forman parte del formulario estándar de contactos ni de leads.

El campo **PROBABILIDAD** lo calcula el sistema. Guarde la información con el icono
de **nube**, situado junto al nombre del registro (véase figura 88).

.. figure:: figura_088.png
   :alt: Datos vinculados a los leads

   Figura 88. Datos vinculados a los leads. Fuente: elaboración propia a partir
   de Odoo 19 Enterprise.

Para dar de alta nuevos clientes, acceda a **VENTAS ‣ ÓRDENES ‣ CLIENTES** y
pulse **NUEVO**.

El listado aplica por defecto un filtro que muestra únicamente los clientes a los
que ya se ha facturado o que se han dado de alta desde este menú. Si se retira, aparecen todos los contactos: los clientes en firme, los
potenciales con los que se está empezando a negociar y, por la propia estructura
del ERP, también los miembros del equipo comercial (véase figura 89).

.. figure:: figura_089.png
   :alt: Listado de clientes y miembros del equipo comercial

   Figura 89. Listado de clientes y miembros del equipo comercial. Fuente:
   elaboración propia a partir de Odoo 19 Enterprise.

Ofertas y presupuestos al cliente
---------------------------------

La gestión de una oferta comercial se articula mediante **OPORTUNIDADES**, que
permiten estimar los ingresos previstos, registrar las interacciones con los
clientes y evaluar la labor de los comerciales.

Para dar de alta una oportunidad, acceda a **CRM ‣ VENTAS ‣ MI FLUJO**. Existen
dos formas de hacerlo: pulsar el signo **+** de la cabecera de la etapa
correspondiente o utilizar el botón **NUEVO** de la parte superior izquierda
(véase figura 90).

.. figure:: figura_090.png
   :alt: Alta de una oportunidad de cliente

   Figura 90. Alta de una oportunidad de cliente. Fuente: elaboración propia a
   partir de Odoo 19 Enterprise.

Los primeros datos que solicita el formulario son:

* **EMPRESA** y **CONTACTO**: cliente con el que se relaciona.
* **NOMBRE DE LA OPORTUNIDAD**: denominación que la identifica.
* **CORREO ELECTRÓNICO** y **TELÉFONO DEL CONTACTO**.
* **Ingreso esperado**: estimación del ingreso asociado.
* **Prioridad**: importancia que la empresa le atribuye, de una a tres estrellas.

Introducidos los datos, pulse **AGREGAR**. El flujo de ventas mostrará entonces
la oportunidad creada (véase figura 91).

.. figure:: figura_091.png
   :alt: Oportunidad de venta creada

   Figura 91. Oportunidad de venta creada. Fuente: elaboración propia a partir
   de Odoo 19 Enterprise.

La oportunidad se sitúa por defecto en la etapa NUEVO. Para trasladarla a
NEGOCIACIÓN —esto es, cuando ya se ha remitido la oferta al cliente— basta con
seleccionarla, momento en que el cursor adopta forma de mano, y arrastrarla
manteniendo pulsado el botón izquierdo del ratón.

Los datos de la oportunidad pueden completarse pulsando sobre la tarjeta, lo que
abre su formulario, o mediante el icono de tres puntos verticales (⋮) situado en
su esquina superior derecha, que aparece al situar el cursor sobre ella. Este
icono da acceso a las acciones **EDITAR** y **ELIMINAR** y al cambio de color.

En el formulario puede registrarse información adicional, como la **ACTIVIDAD**
siguiente —una **LLAMADA** telefónica, por ejemplo—, que se planifica desde el
botón **ACTIVIDAD** del *chatter*. Conviene cumplimentar también el campo
**CIERRE ESPERADO**, que indica la fecha en la que se espera cerrar la
oportunidad (véase figura 92).

.. figure:: figura_092.png
   :alt: Nuevos datos en la oportunidad

   Figura 92. Nuevos datos en la oportunidad. Fuente: elaboración propia a
   partir de Odoo 19 Enterprise.

Guarde los cambios con el icono de **nube**. Dado que se ha elaborado una oferta
para el cliente, conviene darla de alta en el sistema: desde el formulario de la
oportunidad, pulse el botón **NUEVA COTIZACIÓN** de la parte superior (véase
figura 93).

.. figure:: figura_093.png
   :alt: Introducción de la nueva cotización

   Figura 93. Introducción de la nueva cotización. Fuente: elaboración propia a
   partir de Odoo 19 Enterprise.

Cumplimente los datos de la cotización y, tras comprobar que son correctos,
guárdela con el icono de **nube**. En **VENTAS ‣ ÓRDENES ‣ COTIZACIONES** podrá
comprobar el resultado (véase figura 94).

.. figure:: figura_094.png
   :alt: Nueva cotización introducida en el sistema

   Figura 94. Nueva cotización introducida en el sistema. Fuente: elaboración
   propia a partir de Odoo 19 Enterprise.

Cuando se programa una actividad vinculada a una oportunidad, la tarjeta
correspondiente muestra en **CRM ‣ VENTAS ‣ MI FLUJO** un indicador de color que
señala su urgencia: verde para las actividades futuras, amarillo para las
previstas para hoy y rojo para las vencidas. Al hacer clic sobre él pueden
consultarse los detalles de la actividad, marcarla como realizada, registrar sus
resultados y planificar nuevas acciones (véase figura 95).

.. figure:: figura_095.png
   :alt: Actividad programada vinculada con la oportunidad

   Figura 95. Actividad programada vinculada con la oportunidad. Fuente:
   elaboración propia a partir de Odoo 19 Enterprise.

Para convertir un lead en cliente y oportunidad, acceda a **CRM ‣ LEADS**, ábralo
y pulse el botón **CONVERTIR A OPORTUNIDAD** de la parte superior (véase figura
96).

.. figure:: figura_096.png
   :alt: Botón que convierte un lead en oportunidad

   Figura 96. Ubicación del botón que convierte un lead en oportunidad. Fuente:
   elaboración propia a partir de Odoo 19 Enterprise.

El cuadro de diálogo solicita los datos de la conversión: si el lead debe
transformarse en una oportunidad nueva o fusionarse con otra existente, el
vendedor y el equipo de ventas asignados y si el cliente debe crearse como
contacto nuevo o vincularse a uno ya registrado. Para completar la operación
pulse **CREAR OPORTUNIDAD** (véase figura 97).

.. figure:: figura_097.png
   :alt: Formulario de conversión de lead en oportunidad y cliente

   Figura 97. Formulario de conversión de lead en oportunidad y cliente. Fuente:
   elaboración propia a partir de Odoo 19 Enterprise.

La oportunidad se crea por defecto en la etapa NUEVO, desde la que puede
trasladarse a CALIFICADO en **CRM ‣ VENTAS ‣ MI FLUJO**.

Histórico de acciones
---------------------

Otra ventaja de los sistemas CRM es la posibilidad de dejar constancia de todas
las interacciones con los clientes mediante un histórico de acciones, como las
llamadas telefónicas. Odoo incorpora esta función de documentación —denominada
*chatter*— en casi todos los objetos de la aplicación: leads, clientes,
oportunidades, etc. Se sitúa en la parte inferior del formulario o en su lateral
derecho, según el ancho de la pantalla.

La figura 98 muestra el histórico de un lead, accesible desde **CRM ‣ LEADS**.

.. figure:: figura_098.png
   :alt: Área de histórico en el lead

   Figura 98. Área de histórico —chatter— en el lead. Fuente: elaboración propia
   a partir de Odoo 19 Enterprise.

Para dejar constancia de una acción existen dos posibilidades: el botón **ENVIAR
MENSAJE**, situado en la parte superior del histórico, y la opción **REGISTRAR
UNA NOTA**, denominada **PONER UNA NOTA** en versiones anteriores.

Ambas registran la acción en el histórico, pero difieren en su alcance: la
primera envía un mensaje a todos los seguidores del lead, mientras que la segunda
deja constancia interna sin remitir comunicación alguna al exterior. Odoo permite
establecer «seguidores», de manera parecida a como funcionan las redes sociales:
quien adquiere esa condición recibe todas las actualizaciones del histórico del
objeto. Los seguidores se gestionan desde el icono con forma de persona situado
en la cabecera del *chatter*, que indica además cuántos hay (véase figura 99).

.. figure:: figura_099.png
   :alt: Seguidores de un objeto

   Figura 99. Seguidores de un objeto. Fuente: elaboración propia a partir de
   Odoo 19 Enterprise.

Consulta de pendientes
----------------------

Para consultar las actividades comerciales pendientes, acceda a **CRM ‣ VENTAS ‣
MIS ACTIVIDADES**. En el flujo de ventas, los colores de la barra situada bajo el
nombre de cada etapa indican, además, qué parte de sus oportunidades tiene
actividades futuras, previstas para hoy o vencidas.

Resulta especialmente práctica la **VISTA DE ACTIVIDAD**, accesible desde el
selector de vistas de la esquina superior derecha. Presenta una cuadrícula que
cruza oportunidades y tipos de actividad, y permite planificar o completar tareas
directamente sobre ella.

Confirmación de pedidos
-----------------------

Las oportunidades alcanzadas deben recalificarse desde **CRM ‣ VENTAS ‣ MI
FLUJO**: abra la oportunidad y pulse el botón **GANADO** de la parte superior
del formulario (véase figura 100). El botón **PERDIDO**, situado junto a él,
permite descartarla indicando el motivo.

.. figure:: figura_100.png
   :alt: Marcado de la oportunidad como ganada

   Figura 100. Marcado de la oportunidad como ganada. Fuente: elaboración propia
   a partir de Odoo 19 Enterprise.

La oportunidad queda así reconocida como ganada y se traslada a la etapa GANADO
(véase figura 101).

.. figure:: figura_101.png
   :alt: Oportunidad ganada

   Figura 101. Oportunidad ganada. Fuente: elaboración propia a partir de Odoo
   19 Enterprise.

Si el cliente ha aceptado la cotización, debe reflejarse en el sistema desde
**VENTAS ‣ ÓRDENES ‣ COTIZACIONES**, pulsando el botón **CONFIRMAR** de la parte
superior. Con ello se confirma el pedido y concluye el proceso.

A partir de ese momento, el pedido está disponible en **VENTAS ‣ ÓRDENES ‣
ÓRDENES**.

Gestión de la actividad comercial del equipo de ventas
------------------------------------------------------

Los responsables del equipo de ventas necesitan visualizar y evaluar la actividad
que desarrolla el personal comercial. El menú **REPORTES** de la aplicación
**CRM** reúne con ese fin varios informes: **PRONÓSTICO**, **FLUJO**, **LEADS** y
**ACTIVIDADES** (véase figura 102).

.. figure:: figura_102.png
   :alt: Informes del equipo comercial

   Figura 102. Informes del equipo comercial. Fuente: elaboración propia a
   partir de Odoo 19 Enterprise.

Si accede al informe **FLUJO**, desactiva los filtros de la barra de búsqueda y
selecciona la vista **TABLA DINÁMICA**, obtendrá una tabla con los ingresos
esperados por mes y etapa del flujo de venta (véase figura 103). Tenga en cuenta
que, al retirar los filtros, el informe incluye también los leads.

.. figure:: figura_103.png
   :alt: Tabla dinámica con las etapas del flujo de ventas

   Figura 103. Tabla dinámica con información sobre las etapas del flujo de
   ventas. Fuente: elaboración propia a partir de Odoo 19 Enterprise.

Al tratarse de una tabla dinámica, los datos mostrados pueden modificarse. El
botón **MEDIDAS** permite añadir nuevas columnas: si se selecciona la opción
**INGRESO PRORRATEADO**, por ejemplo, el informe mostrará, junto a los ingresos
esperados, ese mismo importe ponderado por la probabilidad de cada oportunidad
(véase figura 104).

.. figure:: figura_104.png
   :alt: Tabla dinámica con una nueva columna de datos

   Figura 104. Tabla dinámica con una nueva columna de datos. Fuente:
   elaboración propia a partir de Odoo 19 Enterprise.

Los datos pueden desglosarse también por otras variables. Si, además del mes, se
desea diferenciar por el comercial que ha conseguido las ventas, basta con pulsar
el botón **+** situado junto al mes y el año y seleccionar la opción **VENDEDOR**
(véase figura 105).

.. figure:: figura_105.png
   :alt: Opciones para desglosar los valores de las tablas dinámicas

   Figura 105. Opciones para desglosar los valores de las columnas de las tablas
   dinámicas. Fuente: elaboración propia a partir de Odoo 19 Enterprise.

De este modo puede evaluarse el desempeño del equipo comercial y ajustar, por
ejemplo, la remuneración de cada uno de sus miembros. El botón **–** situado a la
izquierda del mes elimina el desglose añadido y permite sustituirlo por otro; el
botón **+** que aparece junto al nombre de los comerciales admite, a su vez,
nuevos niveles de desglose.

.. note::
   El botón **DESCARGAR XLSX**, situado sobre la tabla, exporta la tabla
   dinámica a una hoja de cálculo. Odoo 19 Enterprise ofrece además la opción
   **INSERTAR EN HOJA DE CÁLCULO**, que incorpora el informe a un documento de
   la aplicación **HOJA DE CÁLCULO** manteniendo el vínculo dinámico con los
   datos del ERP.
