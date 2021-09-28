# Reglas generales
* Siempre usar getters y setters:
    * Porque permiten añadir comportamiento.
    * Así solo existe un único punto de acceso.
    * Atributos siempre privados.
* Coloque la información del autor del código de cada archivo en la parte de arriba de cada archivo (como un comentario).

# Modelos
* Siempre definir setters y getters.
* Poner siempre comentario que indique los atributos de la clase.
* Siempre heredar de Model.
* Nombre de modelo siempre en singular.
* Agregar método de validación de campos que se debe llamar antes de crear cada modelo.

# Controladores
* Nunca hacer `echo` desde los controladores.
* Siempre heredar de `Controller`.
* Validaciones no en controlador. Validaciones en modelo:
    * Así siempre valido desde un mismo lugar.
    * Cuando tengo distintos controladores que necesitan validar una misma clase, es mejor que las validaciones estén solo en el modelo.

# Vistas
* Siempre archivos `.blade.php`.
* Nunca mezclar PHP con HTML.
* Siempre heredar de `layouts/master.blade.php`.
* Usar todos los métodos disponibles en la vista. No recaer siempre en el controlador, a menos que afecte de manera significativa el performance.
* No cargar instancias de modelos dinámicamente (en runtime) cuando no es necesario:
    * En la vista se necesitan varias instancias de un modelo A, y también se necesitan sus instancias de otro modelo asocioado B.
    * Desde el controlador solo se cargan todas las instancias del modelo A pero no los de B.
    * Esto hace que la vista tenga que hacer transacciones con la BD para cargar las instancias de B asociadas a las instancias de B.
    * Esto se soluciona cargando las instances de B junto con las de A desde el controlador para enviarse a la vista.


# Migraciones
* Nombres de archivos de migraciones con fechas siempre correctas.
* Nombres de tablas en bases de datos siempre en plural (modelos siempre en singular).

# Rutas
* Toda ruta debe estar asociada a un método de algún controlador.
* Siempre seguir el mismo formato de las primeras rutas. Mantener la uniformidad.