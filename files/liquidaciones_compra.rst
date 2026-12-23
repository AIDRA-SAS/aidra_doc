Liquidaciones de compra
#######################

Diario de liquidaciones
~~~~~~~~~~~~~~~~~~~~~~~

Para emitir liquidaciones de compra debe crear un diario específico. Vaya a :menuselection:`Contabilidad -->
Configuración --> Diarios` y configure la siguiente información:

- :guilabel:`Nombre del diario`: en el formato `[Entidad emisora]-[Punto de emisión] [Tipo de documento]`, por
  ejemplo `001-001 Liquidaciones de Compra`.
- :guilabel:`Tipo`: seleccione `Compras`.
- :guilabel:`Liquidaciones de Compra`: marque la casilla.
- :guilabel:`Usa Documentos?`: déjela marcada.
- :guilabel:`Entidad emisora`: número del establecimiento.
- :guilabel:`Punto de emisión`: número del punto de emisión.
- :guilabel:`Dirección de emisiones`: dirección del establecimiento.
- :guilabel:`Prefijo de secuencia`: código único para la secuencia de los asientos contables, por ejemplo
  `LIQCO`.

.. image:: ecuador/purchase-liqudations.png
   :align: center
   :alt: Diario de liquidaciones de compra.

.. note::
   En la pestaña :guilabel:`Ajustes avanzados`, marque `Ecuadorian Edi Format` en :guilabel:`Facturación
   electrónica` para habilitar el envío al SRI.


Emitir una liquidación de compra
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

La liquidación de compra es un documento electrónico que, una vez confirmado, se envía al SRI.

Las empresas la emiten cuando realizan una compra y el proveedor no entrega factura por alguno de estos casos:

- Servicios prestados por personas no residentes en Ecuador.
- Servicios prestados por sociedades extranjeras sin domicilio ni establecimiento en Ecuador.
- Compra de bienes o servicios a personas naturales no inscritas en el RUC que, por su nivel cultural o
  rusticidad, no pueden emitir comprobantes de venta.
- Reembolso de compras de bienes o servicios a empleados en relación de dependencia.
- Servicios prestados por miembros de cuerpos colegiados en el ejercicio de su función.

Puede crearla desde un pedido de compra o manualmente en :menuselection:`Contabilidad --> Proveedores -->
Facturas`. Debe contener los siguientes datos:

- :guilabel:`Proveedor`: seleccione el proveedor.
- :guilabel:`Fecha de la factura`: fecha de emisión.
- :guilabel:`Diario`: seleccione el diario de liquidaciones de compra.
- :guilabel:`Tipo de Documento`: `(03) Liquidación de compra de Bienes o Prestación de servicios`. Se asigna al
  elegir el diario.
- :guilabel:`Número de Documento`: escriba el número solo la primera vez; la secuencia se asigna automáticamente
  en los siguientes documentos.
- :guilabel:`Método de pago (SRI)`: seleccione cómo se pagará.
- :guilabel:`Líneas de factura`: agregue los productos con los impuestos correctos.

Una vez revisada la información, haga clic en :guilabel:`Confirmar`.

.. image:: ecuador/purchase-liquidation.png
   :align: center
   :alt: Liquidación de compra en borrador.
