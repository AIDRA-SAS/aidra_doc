==========================================
TEMA 1: PRIMEROS PASOS Y PUESTA EN MARCHA
==========================================

Creación del entorno inicial
============================

Para acceder a las prácticas siga las indicaciones del profesorado e introduzca
sus credenciales.

<<<<<<< HEAD
Tras iniciar sesión se muestra el **selector de aplicaciones**, accesible en todo
momento desde el icono de cuadrícula situado en el extremo superior izquierdo de
la pantalla. Desde él se abren las distintas aplicaciones instaladas: Ventas,
Compra, Inventario, Fabricación, Contabilidad o CRM, entre otras.
=======
Introducción de datos de la empresa
-----------------------------------
>>>>>>> 4d509c06c7c391205b0a90500402d9176a75b819

La interfaz de Odoo 19 se compone de tres zonas:

* La **barra superior**, que contiene el selector de aplicaciones, el menú
  principal de la aplicación activa y, a la derecha, los accesos a
  conversaciones, actividades y al menú de usuario.
* La **barra de navegación** —o migas de pan—, situada justo debajo, que muestra
  la ruta del registro abierto y sus botones de acción. Cuando existen cambios
  sin guardar aparecen en ella el icono de **nube**, que los almacena, y el de
  **flecha circular**, que los descarta.
* El **área de trabajo**, donde se despliegan las vistas de lista, kanban,
  formulario o informe.

.. note::
   En Odoo 19 no existe el botón **EDITAR** de versiones anteriores. Para
   modificar un registro basta con hacer clic sobre el campo deseado y escribir.
   Los cambios no se almacenan hasta pulsar el icono de nube o utilizar el atajo
   ``Alt`` + ``S``.

Introducción de los datos de la empresa
=======================================

Para introducir o modificar los datos básicos de su compañía, abra el selector de
aplicaciones y seleccione **AJUSTES**. Después, en el menú superior, elija
**USUARIOS Y COMPAÑÍAS** y, dentro del desplegable, la opción **COMPAÑÍAS**.

A continuación pulse sobre **MY COMPANY**, la compañía que el sistema crea por
defecto. El formulario se abre ya en modo editable, tal y como muestra la figura
1.

Conviene cumplimentar la razón social, la dirección completa, el NIF, el sitio
web, el teléfono, el correo electrónico y la moneda. El logotipo se modifica
situando el cursor sobre el marcador de imagen y pulsando el icono con forma de
lápiz que aparece sobre él, lo que permite cargar el archivo deseado.

Una vez ajustados los apartados necesarios, pulse el icono de **nube** de la
barra de navegación para almacenar los cambios.

.. figure:: figura_001.png
   :alt: Formulario de edición de empresas

   Figura 1. Formulario de edición de empresas. Fuente: elaboración propia a
   partir de Odoo 19 Enterprise.

.. important::
   La configuración fiscal de la compañía —plan contable, impuestos y modelos
   tributarios— se establece instalando el **paquete de localización fiscal**
   correspondiente al país desde **CONTABILIDAD ‣ CONFIGURACIÓN ‣ AJUSTES**. En
   el caso español debe seleccionarse el Plan General Contable que corresponda a
   la empresa, ya sea el de pymes o el completo. Este paso solo puede realizarse
   mientras no exista ningún asiento contabilizado, por lo que debe abordarse al
   principio.
