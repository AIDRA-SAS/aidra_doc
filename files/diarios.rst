Diarios
=======

Los diarios de venta se describen en la configuración de los puntos de emisión, y el de liquidaciones de
compra, en su propia página.

Diario para retenciones
-----------------------

Para emitir retenciones debe existir un diario de retenciones. Vaya a :menuselection:`Contabilidad -->
Configuración --> Diarios` y configure la siguiente información:

- :guilabel:`Nombre del diario`: en el formato `[Entidad emisora]-[Punto de emisión] [Tipo de documento]`, por
  ejemplo `001-001 Retenciones`.
- :guilabel:`Tipo`: seleccione `Misceláneo`.
- :guilabel:`Tipo de retención`: seleccione `Retención de compra`.
- :guilabel:`Entidad emisora`: número del establecimiento.
- :guilabel:`Punto de emisión`: número del punto de emisión.
- :guilabel:`Dirección de emisiones`: dirección del establecimiento.
- :guilabel:`Prefijo de secuencia`: código único para la secuencia de los asientos contables, por ejemplo
  `RCMPR`.

En la pestaña :guilabel:`Ajustes avanzados`, marque `Ecuadorian Edi Format` en :guilabel:`Facturación
electrónica` para habilitar el envío de las retenciones al SRI.

.. image:: ecuador/withhold.png
   :align: center
   :alt: Diario de retenciones de compra.
