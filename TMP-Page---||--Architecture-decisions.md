# Protección de la calidad de la rama `master`:
* Requerir revisiones de solicitudes de extracción antes de la fusión
* Desechar las aprobaciones de solicitudes de extracción obsoletas cuando se envían nuevas confirmaciones
# Administradores incluidos

# Pautas para añadir nuevas funcionalidades
## Ramas
* Cada nueva característica debe tener su propia rama con el patrón `dev_<función>`. Por ejemplo, `dev_implementar_revisiones_funcionales`.
    * Esto es preferible a bifurcar el repositorio, ya que no es necesario buscar en otros repos para comprobar los desarrollos actuales (sólo habría que comprobar las ramas `dev_`).
## Commits
* Confirmar linealmente cada cambio funcional.
    * Un ejemplo de cambio funcional podría ser "Añadir ruta a `routes/web.php`", incluso si el controlador al que dirige no existe (la ruta es funcional, pero el controlador no). De esta manera, si el controlador está mal implementado, podemos volver exactamente al punto en el que todo estaba bien.
    * Es decir, confirmar cada cambio funcional tan pronto como lo implementes y evitar confirmar todo tu trabajo sólo cuando hayas terminado la nueva función. 
    * "Linealmente" significa que si implementaste el cambio funcional *A* antes del cambio funcional *B*, deberías confirmarlo en el orden en que fueron implementados. *B* no debe ser confirmado antes de *A*.
    * El propósito de esta regla en particular es mantener limpio el historial de Git y estar preparado para revertir los cambios cuando sea necesario.

Traducción realizada con la versión gratuita del traductor www.DeepL.com/Translator