======================
Introducción
=====================

Este manual tiene por objetivo que el alumnado alcance el conocimiento
suficiente para configurar y utilizar Odoo, uno de los sistemas ERP (*Enterprise
Resource Planning*, planificación de recursos empresariales) más difundidos. Las
prácticas se han desarrollado sobre **Odoo 19 Enterprise**.

Un sistema ERP es una herramienta de gestión empresarial integral, eficaz para
la mayoría de los negocios con independencia del tamaño de la compañía o del
sector al que esta pertenezca. Integra, por lo general, los módulos de
producción, compras, finanzas, ventas y logística, habitualmente combinados con
CRM (*Customer Relationship Management*, gestión de la relación con los
clientes) y BI (*Business Intelligence*, inteligencia de negocio) .

Al tratarse de un ERP, Odoo permite abordar desde una única herramienta la
gestión de productos, clientes y proveedores; la de presupuestos, pedidos y
órdenes de producción; la contable; y la de las relaciones con los clientes.

Ediciones Community y Enterprise
================================

Odoo se distribuye en dos ediciones. La edición **Community** es software libre
—licencia LGPLv3— y cubre la funcionalidad esencial. La edición **Enterprise**,
sobre la que se basa este manual, añade una capa propietaria con prestaciones
adicionales que resultan relevantes para las prácticas aquí planteadas:

* Informes contables dinámicos —Balance de Situación, Cuenta de Pérdidas y
  Ganancias, Libro Mayor y Balance de Comprobación— con desglose interactivo y
  exportación a PDF y a hoja de cálculo.
* Conciliación bancaria y sincronización con entidades financieras.
* Aplicación **Taller** (*Shop Floor*), destinada al seguimiento de las órdenes
  de trabajo en planta.
* Aplicación **Studio**, que permite personalizar vistas, campos e informes.
* Funcionalidades de inteligencia artificial integradas en varias aplicaciones.

Entre las ventajas de Odoo destacan las siguientes (Forés, Ferrer y Fernández,
2018):

* Su modularidad, que admite las modificaciones y adaptaciones que requiera cada
  empresa.
* Su ergonomía: se trata de una aplicación intuitiva, lo que reduce de forma
  notable los costes de formación de los usuarios.
* La disponibilidad de miles de módulos desarrollados por socios de Odoo, que
  cubren una amplia variedad de necesidades.
* La integración de las principales extensiones del propio ERP en una solución
  única, lo que evita tener que recurrir a distintos programas con interfaces
  diferentes.
* La existencia de una extensa red internacional de socios tecnológicos y
  colaboradores que desarrollan nuevos módulos de forma continua, lo que asegura
  el crecimiento y la continuidad de la solución.
* Su implantación en compañías de relevancia internacional, su traducción a
  decenas de idiomas y el respaldo de una sólida comunidad de soporte y de foros
  gratuitos de consulta.

Cambios de interfaz respecto a versiones anteriores
===================================================

Quien haya trabajado con versiones anteriores de Odoo —la 13 o anteriores— debe
tener presentes los cambios que recoge la tabla siguiente, pues afectan a
prácticamente todas las prácticas del manual.

.. list-table::
   :header-rows: 1
   :widths: 40 60

   * - Versiones anteriores
     - Odoo 19
   * - Botón **CREAR**
     - Botón **NUEVO**, en la parte superior izquierda.
   * - Botón **EDITAR**
     - Ha desaparecido. Los registros se modifican haciendo clic directamente
       sobre el campo correspondiente.
   * - Botón **GUARDAR**
     - Icono de **nube**, que aparece en la barra de navegación —las migas de
       pan— en cuanto hay cambios sin guardar. El icono de **flecha circular**
       los descarta. También funcionan los atajos ``Alt`` + ``S`` para guardar y
       ``Alt`` + ``J`` para descartar.
   * - Menú **DATOS PRINCIPALES**
     - Menú **PRODUCTOS**, en las aplicaciones Inventario, Fabricación, Ventas y
       Compra.
   * - Tipo de producto **ALMACENABLE**
     - Tipo **BIENES**, con la casilla **RASTREAR INVENTARIO** marcada.
   * - Tipo de producto **CONSUMIBLE**
     - Tipo **BIENES**, con la casilla **RASTREAR INVENTARIO** desmarcada.
   * - Enlace **AÑADIR UN ELEMENTO**
     - Enlace **AGREGAR UNA LÍNEA** o **AGREGAR UN PRODUCTO**.
   * - Estado de factura **ABIERTO**
     - Estado **PUBLICADO** —o **CONTABILIZADO**—, acompañado de un indicador
       independiente de estado de pago.

.. note::
   Odoo dispone de varias traducciones al español que no son idénticas. La de
   España (es_ES) emplea términos como *presupuesto*, *pedido* o *iniciativa*,
   mientras que la latinoamericana (es_419) usa *cotización*, *orden* o *lead*.
   Este manual sigue la terminología de España e indica entre paréntesis la
   alternativa cuando puede inducir a confusión. El idioma se cambia desde el
   menú de usuario, opción **PREFERENCIAS**.

Las prácticas que se presentan a continuación están organizadas de forma
secuencial. Persiguen que el alumnado conozca el proceso de gestión completo:
desde que se registra un pedido hasta que este se sirve, se emite la factura
correspondiente y se traslada al Departamento de Contabilidad. De forma
complementaria, se abordan los aspectos relacionados con el CRM. Conviene tener
en cuenta que la ubicación de los menús y de sus opciones puede variar según la
versión instalada y las aplicaciones que se encuentren activas.
