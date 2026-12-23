Guía de remisión
################

La guía de remisión es el documento electrónico que sustenta el traslado de mercadería. En Odoo se emite desde una
orden de entrega de la aplicación :guilabel:`Inventario`.

Configurar el almacén
~~~~~~~~~~~~~~~~~~~~~

Vaya a :menuselection:`Inventario --> Configuración --> Almacenes`, abra el almacén y configure:

- :guilabel:`Dirección`: dirección de partida de la mercadería.
- :guilabel:`Entidad emisora`: número del establecimiento.
- :guilabel:`Punto de emisión`: número del punto de emisión.
- :guilabel:`Siguiente número de guía de remisión`: siguiente número de la secuencia. Puede cambiarlo si ya emitió
  guías desde otro sistema; el campo es editable después de guardar el almacén.

.. image:: ecuador/almacen-guia-remision.png
   :align: center
   :alt: Almacén con los datos de emisión de guías de remisión.

Datos de la guía
~~~~~~~~~~~~~~~~

Abra la orden de entrega y, en la pestaña :guilabel:`Información adicional`, complete la sección :guilabel:`Guía de
remisión`:

- :guilabel:`Transportista`: contacto que traslada la mercadería.
- :guilabel:`Número de placa`: placa del vehículo.
- :guilabel:`Motivo de la transferencia`: por ejemplo `Despacho de mercancías`.
- :guilabel:`Fecha de inicio` y :guilabel:`Fecha de finalización`: período del traslado.

.. image:: ecuador/guia-remision-datos.png
   :align: center
   :alt: Sección Guía de remisión de una entrega, con los datos de identificación cubiertos.

El :guilabel:`Transportista` depende de quién realiza el traslado:

.. list-table::
   :header-rows: 1
   :widths: 30 70

   * - Caso
     - Transportista
   * - Transporte propio
     - El contacto de su propia empresa.
   * - Transporte de terceros
     - El contacto de la empresa o persona contratada para el traslado.
   * - Retiro del cliente
     - El contacto del cliente que retira la mercadería.

Emitir la guía
~~~~~~~~~~~~~~

#. Valide la entrega para que pase al estado `Hecho`.
#. Haga clic en :guilabel:`Generar guía de remisión`. Odoo asigna el :guilabel:`Número de guía de remisión` y el
   :guilabel:`Número de autorización`.

.. important::
   Para generar la guía se requiere lo siguiente:

   - Motivo de la transferencia, transportista y número de placa.
   - Número y tipo de identificación en el contacto del transportista.
   - Calle en la dirección de la empresa, del almacén y del cliente.
   - Número de identificación del cliente, RUC y razón social de la empresa.
   - Entidad emisora y punto de emisión en el almacén.

El campo :guilabel:`Estado de la guía de remisión` pasa de `Por
enviar` a `Enviado` cuando el SRI la autoriza, y el XML autorizado queda adjunto en la entrega.

.. image:: ecuador/guia-remision.png
   :align: center
   :alt: Entrega con la guía de remisión autorizada, con los datos de identificación cubiertos.

Una vez autorizada, la entrega muestra los botones :guilabel:`Enviar guía de remisión` y :guilabel:`Solicitar
cancelación de la guía de remisión`.
