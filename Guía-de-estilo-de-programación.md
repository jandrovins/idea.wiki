# Estilo de código
* Utilizaremos una guía de estilo de calidad industrial creada y mantenida por Matt Allan: [Laravel Code Style](https://github.com/matt-allan/laravel-code-style). Cubre tanto la definción de la guía de estilo como una herramienta para formatear el código automáticamente.
* **Siempre se debe usar la herramienta de formateo de código antes de hacer commit**.

# Cómo usar el formatter en nuestro proyecto
* Se añadieron 2 comandos para usar el formatter desde composer:
    * `composer check-style`: Imprime en pantalla los cambios necesarios para cumplir con la guía de estilo.
    * `composer fix-style`: Hace los cambios necesarios en el código para cumplir con la guía de estilo.