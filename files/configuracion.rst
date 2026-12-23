Introducción
============

Con la localización ecuatoriana puede generar documentos electrónicos con su XML, clave de acceso,
firma electrónica y conexión directa al :abbr:`SRI (Servicio de Rentas Internas)`.

Los documentos soportados son facturas, notas de crédito, notas de débito, liquidaciones de compra,
retenciones y guías de remisión.


Instalación de los módulos
--------------------------

Desde la aplicación :guilabel:`Aplicaciones`, instale los siguientes módulos:

.. list-table::
   :header-rows: 1
   :widths: 25 25 150

   * - Nombre
     - Nombre técnico
     - Descripción
   * - :guilabel:`Localización base`
     - ``l10n_ec``
     - Agrega las características contables que representan la configuración mínima requerida para que una
       empresa opere en Ecuador, de acuerdo con los lineamientos del SRI. Al instalarlo se cargan el plan
       contable, los impuestos y los tipos de documentos.
   * - :guilabel:`Documentos electrónicos`
     - ``l10n_ec_edi``
     - Incluye los requisitos técnicos y funcionales para generar y validar documentos electrónicos, según la
       documentación técnica publicada por el SRI.
   * - :guilabel:`Guía de remisión`
     - ``l10n_ec_edi_stock``
     - Permite emitir guías de remisión desde las entregas de Inventario.
   * - :guilabel:`Reportes`
     - ``l10n_ec_reports``
     - Agrega los reportes contables y tributarios de Ecuador.
   * - :guilabel:`Validaciones de documentos electrónicos`
     - ``l10n_ec_ed_validation``
     - Módulo de AIDRA que agrega los motivos SRI de las notas de crédito (Art. 15) y de débito (Art. 16), y las
       reglas de retención de IVA y de renta.

.. note::
   Si crea una base de datos desde cero y selecciona `Ecuador` como país, Odoo instala automáticamente el
   módulo base de la localización.

Configurar la compañía
----------------------

Vaya a :menuselection:`Ajustes --> Usuarios y empresas --> Empresas`, abra su empresa y configure:

- :guilabel:`Nombre de la empresa` y logotipo.
- :guilabel:`Dirección`.
- :guilabel:`RUC`.
- :guilabel:`Teléfono`.
- :guilabel:`Correo electrónico`.

.. image:: ecuador/companie.png
   :align: center
   :alt: Datos de la compañía en Odoo.

.. important::
   En el contacto de la empresa, el tipo de :guilabel:`Número de Identificación` debe ser `Registro Único de
   Contribuyentes` (RUC). Con otro tipo, Odoo no genera la clave de acceso y el SRI rechaza el documento.

Documentos electrónicos
-----------------------

Para configurar los documentos electrónicos vaya a :menuselection:`Contabilidad --> Configuración -->
Ajustes` y busque la sección :guilabel:`Localización ecuatoriana`:

- :guilabel:`Razón social de la Compañía`: nombre legal de la empresa. Es obligatorio para confirmar facturas.
- :guilabel:`Régimen`: seleccione si su empresa está en régimen regular o está calificada como RIMPE.
- :guilabel:`Número de Contribuyente Especial`: si su empresa está calificada como contribuyente especial,
  escriba su número.
- :guilabel:`Obligado a Llevar Libros de Contabilidad`: marque la casilla si su empresa tiene esta condición.
- :guilabel:`Archivo de certificado para SRI`: seleccione el certificado de firma electrónica. Para cargarlo,
  siga el enlace :guilabel:`Certificados SRI`.
- :guilabel:`Usar servidores de producción`: marque la casilla para emitir documentos en el entorno de
  producción. Si está desmarcada, los documentos se envían al entorno de pruebas del SRI.
- Retenciones predeterminadas para bienes, servicios y tarjeta de crédito: código de retención que se aplica en
  cada caso.
- :guilabel:`Número de agente de retención`: número de resolución, si aplica a su empresa.

.. image:: ecuador/firma-electronica.png
   :align: center
   :alt: Ajustes de la localización ecuatoriana y firma electrónica.


Tipos de contribuyente y retención de IVA
-----------------------------------------

Esta configuración solo aplica si el SRI ha calificado a su empresa como *agente de retención*; en caso
contrario, omita este paso. Vaya a :menuselection:`Contabilidad --> Configuración --> Ecuatoriano SRI --> Tipo
Contribuyente SRI`.

Configure los porcentajes que aplican a cada tipo de contribuyente en :guilabel:`Retención IVA Bienes` y
:guilabel:`Retención de IVA de servicios`.

.. image:: ecuador/contributor-type.png
   :align: center
   :alt: Tipos de contribuyente del SRI.

.. tip::
   Si el tipo de contribuyente es `RIMPE`, configure también el porcentaje de :guilabel:`Retención Renta`.

Puntos de emisión
-----------------

Los puntos de emisión se configuran en los diarios: vaya a :menuselection:`Contabilidad --> Configuración -->
Diarios`. Configure para cada punto de emisión la siguiente información:

- :guilabel:`Nombre del diario`: en el formato `[Entidad emisora]-[Punto de emisión] [Tipo de documento]`, por
  ejemplo `001-001 Facturas de cliente`.
- :guilabel:`Tipo`: seleccione `Ventas`.
- :guilabel:`Usa Documentos?`: se marca automáticamente; déjela marcada.
- :guilabel:`Entidad emisora`: número del establecimiento.
- :guilabel:`Punto de emisión`: número del punto de emisión.
- :guilabel:`Dirección de emisiones`: dirección del establecimiento.
- :guilabel:`Prefijo de secuencia`: código único para la secuencia de los asientos contables.
- :guilabel:`Cuenta de ingresos predeterminada`: cuenta contable de ingresos.
- :guilabel:`Secuencia de notas de crédito dedicada` y :guilabel:`Secuencia de notas de débito dedicada`:
  márquelas si las notas emitidas desde este diario llevan su propia secuencia.

Las facturas de cliente, las notas de crédito y las notas de débito de un mismo punto de emisión usan el mismo
diario.

.. image:: ecuador/printer-point.png
   :align: center
   :alt: Diario de ventas configurado como punto de emisión.

.. note::
   En la pestaña :guilabel:`Ajustes avanzados`, marque `Ecuadorian Edi Format` en :guilabel:`Facturación
   electrónica` para habilitar el envío al SRI.

Configuración de datos maestros
-------------------------------

Plan de cuentas
~~~~~~~~~~~~~~~

El plan de cuentas se instala con la localización, y sus cuentas quedan asignadas automáticamente en los
impuestos y en las cuentas predeterminadas por pagar y por cobrar.

Se basa en el plan de la Superintendencia de Compañías, está agrupado en categorías y es compatible con las
NIIF. Puede agregar o eliminar cuentas según las necesidades de la empresa.

Productos
~~~~~~~~~

Además de la información básica del producto, configure el código de retención que le aplica. Vaya a
:menuselection:`Contabilidad --> Proveedores --> Productos`, abra el producto y, en la pestaña
:guilabel:`Información general`, complete el campo :guilabel:`Retención Renta`.

.. image:: ecuador/products.png
   :align: center
   :alt: Producto con su código de retención de renta.

Contactos
~~~~~~~~~

Configure la siguiente información al crear un contacto:

- Marque :guilabel:`Empresa` si el contacto es una sociedad o :guilabel:`Persona` si es una persona natural.
- Nombre del contacto.
- :guilabel:`Dirección`: la calle es obligatoria para confirmar la factura electrónica.
- :guilabel:`Número de Identificación`: seleccione el tipo (RUC, cédula o pasaporte) y escriba el número.
- :guilabel:`SRI Tipo de Contribuyente`: seleccione el tipo de contribuyente del contacto.
- Teléfono y correo electrónico.
- :guilabel:`Posición fiscal`: en la pestaña :guilabel:`Ventas y compras`, por ejemplo `Régimen nacional`.

.. image:: ecuador/contacts.png
   :align: center
   :alt: Contacto con los datos requeridos para Ecuador.

.. note::
   El :guilabel:`SRI Tipo de Contribuyente` determina qué retenciones de IVA y de renta se proponen al registrar
   la retención de una factura de este proveedor.

Revisión de impuestos
~~~~~~~~~~~~~~~~~~~~~

Los impuestos se crean automáticamente con su configuración y sus cuentas contables. Para revisarlos vaya a
:menuselection:`Contabilidad --> Configuración --> Impuestos`.

.. image:: ecuador/impuestos.png
   :align: center
   :alt: Lista de impuestos para Ecuador.

Cada impuesto incluye las siguientes opciones:

- :guilabel:`Sustento Tributario`: se configura solo en los impuestos de IVA y se usa al registrar las
  retenciones de compra.
- :guilabel:`Código ATS`: se configura solo en los códigos de retención y se usa al registrar la retención.
- :guilabel:`Código base` y :guilabel:`Código aplicado`: casillas del formulario 104, si es un impuesto de IVA, o
  del formulario 103, si es una retención de renta.
- :guilabel:`Nombre del impuesto`:

  - IVA: `IVA [porcentaje] ([código de formulario], [código de sustento] [nombre corto del sustento])`, por
    ejemplo `IVA 15% (510, 01 Créd)`.
  - Retención de renta: `[código ATS] [porcentaje] [nombre de la retención]`, por ejemplo `312 2% Transferencia
    Bienes`.

Si necesita un impuesto adicional, créelo tomando como base la configuración de uno existente.

.. image:: ecuador/impuestos-con-impuestos-soporte.png
   :align: center
   :alt: Impuesto de IVA con sustento tributario.


Tipos de documentos contables
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

Las facturas de clientes, las facturas de proveedores y otras transacciones se clasifican por los tipos de
documento que define el SRI. Cada tipo puede tener una secuencia única por diario.

Los tipos de documento se crean automáticamente al instalar la localización, por lo que no necesita configurar
nada. Puede consultarlos en :menuselection:`Contabilidad --> Configuración --> Tipos de Documentos`.

.. image:: ecuador/document-types.png
   :align: center
   :alt: Tipos de documento para Ecuador.
