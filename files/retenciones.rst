Retenciones
###########


Retención de cliente
~~~~~~~~~~~~~~~~~~~~

La retención de cliente la emite el cliente sobre una venta, por lo que en Odoo solo se registra: no se envía al
SRI.

Para registrarla necesita una factura de cliente registrada. Ábrala, haga clic en :guilabel:`Agregar retención` y
complete la siguiente información:

- :guilabel:`Fecha`: fecha de la retención.
- :guilabel:`Diario`: diario de retenciones de clientes.
- :guilabel:`Número del Documento`: número de la retención que emitió el cliente.
- :guilabel:`Líneas de la retención`: seleccione los impuestos que retiene el cliente.

Antes de hacer clic en :guilabel:`Crear y publicar`, revise que la base y el monto de cada impuesto coincidan con
los del documento original.

.. image:: ecuador/retencion-cliente.png
   :align: center
   :alt: Asistente de retención de cliente.


Retención de proveedor
~~~~~~~~~~~~~~~~~~~~~~

La retención de compra es un documento electrónico que, una vez publicado, se envía al SRI.

Para registrarla necesita una factura de proveedor registrada. Ábrala, haga clic en :guilabel:`Agregar retención` y
complete la siguiente información:

- :guilabel:`Diario`: diario de retenciones de compra.
- :guilabel:`Número del Documento`: escriba el número solo la primera vez; la secuencia se asigna
  automáticamente en los siguientes documentos.
- :guilabel:`Líneas de la retención`: los impuestos aparecen según la configuración del producto y del proveedor.
  Revise el impuesto y el :guilabel:`Sustento Tributario` y corríjalos si es necesario.

Una vez revisada la información, haga clic en :guilabel:`Crear y publicar`.

.. image:: ecuador/compra-retencion.png
   :align: center
   :alt: Asistente de retención de compra.

.. note::
   Solo puede usar un sustento tributario incluido en los impuestos de la factura de proveedor. Para usar otro,
   cambie el :guilabel:`Sustento Tributario` en la configuración del impuesto aplicado en la factura.

Una retención puede dividirse en dos o más líneas si se aplican varios porcentajes.

.. admonition:: Ejemplo

   Si el sistema propone una retención de IVA del 30 % con sustento tributario 01, puede agregar en una línea
   nueva una retención del 70 % con el mismo sustento, siempre que la suma de las bases coincida con el total de
   la factura de proveedor.
