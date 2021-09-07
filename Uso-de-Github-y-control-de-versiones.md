En esta página se listan los requerimientos del proyecto para un buen uso de Github.

# Generales
* Todo lo relacionado a Git y Github (mensajes de commit, discusiones en issues y en pull requests, etc.) es preferible que se hagan en inglés.
    * Excepción: La wiki será en español.

# Protección de la calidad de la rama `master`:
* Se requieren siempre revisiones de pull requests antes de hacer merge.
* Desechar las aprobaciones de los pull requests cuando se agreguen nuevos commits a la rama.

# Pautas para añadir nuevas funcionalidades
## Ramas
* Cada nueva característica debe tener su propia rama con el patrón `dev_<funcionalidad>`. Por ejemplo, `dev_add_review_class`.
    * Esto es preferible a hacer fork del repositorio, ya que no se hace necesario buscar en otros repos para comprobar el progreso actual de cada funcionalidad (sólo habría que comprobar las ramas `dev_`).

## Commits
* **Siempre usar la herramienta de formateo de código antes de hacer commit**. Detalles en [la Guía de estilo](https://github.com/jandrovins/idea/wiki/Gu%C3%ADa-de-estilo-de-programaci%C3%B3n) del proyecto.
* Mensajes de commit en inglés.
* Hacer commits linealmente de cada cambio funcional.
    * Un ejemplo de cambio funcional podría ser "Añadir ruta a `routes/web.php`", incluso si el controlador al que dirige la ruta todavía no existe (la ruta es funcional, pero el controlador no). De esta manera, si el controlador está mal implementado, podemos volver exactamente al punto en el que todo estaba bien.
    * Se requieren hacer commits a cada cambio funcional tan pronto como se implemente y se debe evitar hacer commit de todo el trabajo sólo cuando hayas terminado la nueva funcionalidad. 
    * "Linealmente" significa que si implementaste el cambio funcional *A* antes del cambio funcional *B*, deberías hacer commit en el orden en que fueron implementados. No debe haber un commit de *B* antes del commit de *A*.
    * El propósito de esta regla en particular es mantener limpio el historial de Git y estar preparado para revertir cambios cuando sea necesario.