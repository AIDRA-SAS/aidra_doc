Facturación electrónica
#######################

Clientes
========

Factura de cliente
~~~~~~~~~~~~~~~~~~

Las facturas de cliente son documentos electrónicos que, una vez confirmados, se envían al SRI. Puede crearlas
desde un pedido de venta o manualmente en :menuselection:`Contabilidad --> Clientes --> Facturas`. Deben
contener los siguientes datos:

- :guilabel:`Cliente`: seleccione el cliente.
- :guilabel:`Diario`: seleccione el diario del punto de emisión. Se elige mientras la factura es un borrador.
- :guilabel:`Tipo de Documento`: `(01) Factura`.
- :guilabel:`Método de pago (SRI)`: seleccione cómo se pagará la factura.
- :guilabel:`Líneas de factura`: agregue los productos con los impuestos correctos.

Revise la información y haga clic en :guilabel:`Confirmar`. Odoo asigna el número y la clave de acceso, y el
campo :guilabel:`Facturación electrónica` queda en `Por enviar` hasta que el documento se procesa. Para enviarlo
de inmediato, haga clic en :guilabel:`Procesar ahora`.

.. image:: ecuador/customer-invoice.png
   :align: center
   :alt: Factura de cliente registrada.


Nota de crédito
~~~~~~~~~~~~~~~

La nota de crédito es un documento electrónico que, una vez confirmado, se envía al SRI. Para registrarla
necesita una factura registrada: ábrala, haga clic en :guilabel:`Nota de crédito` y complete la siguiente
información:

- :guilabel:`Motivo que aparece en la nota de crédito`: texto que se imprime en el documento.
- :guilabel:`Motivo SRI (Art. 15)`: seleccione el motivo. Los motivos se administran en
  :menuselection:`Contabilidad --> Configuración --> Validaciones Ecuador --> Motivos Nota de Crédito (Art. 15)`.
- :guilabel:`Diario`: punto de emisión de la nota de crédito.
- :guilabel:`Tipo de Documento`: `(04) Nota de Crédito`.
- :guilabel:`Fecha de reversión`: fecha de la nota de crédito.

.. image:: ecuador/add-customer-credit-note.png
   :align: center
   :alt: Asistente para crear una nota de crédito.

Después elija una de las opciones:

- :guilabel:`Revertir`: crea la nota de crédito.
- :guilabel:`Revertir y crear factura`: crea la nota de crédito y, además, una factura nueva en borrador.

Si la nota de crédito queda en borrador, revise el cliente, el tipo de documento, los productos y los
impuestos. Para una nota de crédito parcial, cambie las cantidades o los importes. Después haga clic en
:guilabel:`Confirmar`.

.. image:: ecuador/customer-credit-note.png
   :align: center
   :alt: Nota de crédito de cliente registrada.

.. note::
   El plazo de 5 días hábiles desde el documento original se aplica solo al motivo de anulación.

Nota de débito
~~~~~~~~~~~~~~

La nota de débito es un documento electrónico que, una vez confirmado, se envía al SRI. Para registrarla
necesita una factura registrada: ábrala, haga clic en :guilabel:`Nota de débito` y complete la siguiente
información:

- :guilabel:`Motivo`: escriba el motivo de la nota de débito.
- :guilabel:`Razón SRI (Art. 16)`: seleccione la razón. Las razones se administran en
  :menuselection:`Contabilidad --> Configuración --> Validaciones Ecuador --> Razones Nota de Débito (Art. 16)`.
- :guilabel:`Fecha de nota de débito`: seleccione la fecha.
- :guilabel:`Copiar líneas`: márquela si la nota de débito debe llevar las mismas líneas que la factura.
- :guilabel:`Utilizar diario específico`: seleccione el punto de emisión o déjelo vacío para usar el mismo
  diario de la factura original.

Una vez revisada la información, haga clic en :guilabel:`Crear nota de débito`.

.. image:: ecuador/add-customer-debit-note.png
   :align: center
   :alt: Asistente para crear una nota de débito.

La nota de débito se crea en borrador. Revise el cliente, el tipo de documento `(05) Nota de Débito`, los
productos y los impuestos; cambie el importe si es necesario y haga clic en :guilabel:`Confirmar`.

.. image:: ecuador/customer-debit-note.png
   :align: center
   :alt: Nota de débito de cliente registrada.


Proveedores
===========

Factura de proveedor
~~~~~~~~~~~~~~~~~~~~

La factura de proveedor la emite su proveedor cuando su empresa realiza una compra, por lo que en Odoo solo se
registra: no se envía al SRI. Puede crearla desde el pedido de compra o manualmente en
:menuselection:`Contabilidad --> Proveedores --> Facturas`. Debe contener la siguiente información:

- :guilabel:`Proveedor`: seleccione el proveedor.
- :guilabel:`Fecha de la factura`: fecha de emisión.
- :guilabel:`Diario`: diario de compras.
- :guilabel:`Tipo de Documento`: `(01) Factura`.
- :guilabel:`Número de Documento`: número de la factura del proveedor.
- :guilabel:`Método de pago (SRI)`: seleccione cómo se pagará la factura.
- :guilabel:`Numero de autorización`: número de autorización de 49 o 10 dígitos.
- :guilabel:`Líneas de factura`: agregue los productos con los impuestos correctos.

.. image:: ecuador/purchase-invoice.png
   :align: center
   :alt: Factura de proveedor registrada.

.. important::
   Antes de crear la retención de compra, verifique que las bases imponibles y los impuestos de la factura sean
   correctos. Para corregirlos, haga clic en :guilabel:`Restablecer a borrador`.
