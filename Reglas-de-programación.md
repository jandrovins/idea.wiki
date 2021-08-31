EN PROGRESO...

* Validaciones no en controlador. Validaciones en modelo
    * Así siempre valido desde un mismo lugar
    * Cuando tengo distintos controladores que necesitan validar una misma clase, es mejor que las validaciones estén solo en el modelo
* Problema de performance con N+1
* Cargar modelos dinámicamente (en runtime) cuando no es necesario
    * En la vista se necesita una instancia de un modelo A, y también se necesita sus instancias de otro modelo asocioado B.
    * Desde el controlador solo se cargan todas las instancias del modelo A pero no los de B
    * Esto hace que la vista tenga que hacer transacciones con la BD para cargar las instancias de B asociadas a las instancias de B.
* Siempre usar getters y setters
    * Porque permiten añadir comportamiento
    * Único punto de acceso
    * Atributos siempre privados
* Nombres de archivos de migraciones con fechas correctas
* Nombres de tablas en bases de datos siempre en singular
* Usar todos los métodos disponibles en la vista. No recaer siempre en el controlador
* Coloque la información del autor del código de cada archivo en la parte de arriba de cada archivo (como un comentario).