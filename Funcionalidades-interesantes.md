# Página personalizada de error 404
Cuando una página no se encuentre, se despliega nuestra página personalizada de error 404. Su implementación solo implica crear la vista que se muestra cuando ocurre un error HTTP 404. La vista fue implementada en [`resources/views/errors/404.blade.php`](https://github.com/jandrovins/idea/blob/master/resources/views/errors/404.blade.php) (desde línea 0). También se crearon los textos usando el sistema `lang` para usar en la vista.
          
[Imagen:](https://drive.google.com/file/d/1HCdySH4i0IWRulSzWZUC_G77EU_5hcXB/view?usp=sharing)
<p align="center"><img src="https://drive.google.com/uc?export=view&id=1HCdySH4i0IWRulSzWZUC_G77EU_5hcXB" width="800"></p>


***
# Top 3 de cursos con mejor puntuación por usuarios
Nuestros cursos permiten tener reseñas dejadas por usuarios que incluyen una puntuación de 0 a 10. Hay una sección de nuestra aplicación web que permite ver los cursos mejor puntuados. El controlador asociado es `userspace/CourseController` y su método inicia alrededor de la línea 74; el siguiente texto resaltado es un [link al código del controlador](https://github.com/jandrovins/idea/blob/master/app/Http/Controllers/userspace/CourseController.php#L74-L85):
```php
    public function listTop()
    {
        // Select courses that have one or more reviews ; calculate their rating avg ; sort them by rating avg ; take top 3
        $courses = Course::has('reviews')->withAvg('reviews', 'rating')->orderBy('reviews_avg_rating', 'desc')->take(3)->get();

        $data = [
            'title' => __('messages.course.listTop.cardTitle'),
            'courses' => $courses,
        ];

        return view('courses.listTop')->with('data', $data);
    }
```
Su vista asociada es [`resources/views/courses/listTop.blade.php`](https://github.com/jandrovins/idea/blob/master/resources/views/courses/listTop.blade.php). Una [imagen](https://drive.google.com/file/d/1TPRNyASZRsf79_YUr8PYY1Zdu_VZXG4m/view?usp=sharing) de la página funcional que muestra el top 3 de cursos:
<p align="center"><img src="https://drive.google.com/uc?export=view&id=1TPRNyASZRsf79_YUr8PYY1Zdu_VZXG4m" width="800"></p>

***
# Descarga de lecciones como PDF
Las lecciones dentro de nuestros cursos permiten descargar cada una individualmente en formato PDF. Esto, a través de un botón de descarga en la parte superior. Su controlador asociado es `userspace/LessonController`, en el que la descarga es realizada por la funcion createPDF(). Puede encontrar el código implementado en el siguiente [enlace](https://github.com/jandrovins/idea/blob/master/app/Http/Controllers/userspace/LessonController.php).

Podemos ver el botón de descarga en la vista [`resources/views/lesson/show.blade.php`](https://github.com/jandrovins/idea/blob/master/resources/views/courses/listTop.blade.php). El usuario lo vería tal y como se observa en la siguiente [imagen](https://drive.google.com/uc?export=view&id=1Y3aLthR3k73qksgjMUmQ8zY8ILknmM9N)
<p align="center"><img src="https://drive.google.com/uc?export=view&id=1Y3aLthR3k73qksgjMUmQ8zY8ILknmM9N" width="800"></p>

El código puede encontrarse entre las lineas 22 y 32 de LessonController.
```php
// LessonController.php
// ...
public function createPDF($id)
    {
        //retrieve same data as show
        $data['lesson'] = Lesson::findOrFail($id);
        // share data to view
        view()->share('data', $data);
        $pdf = PDF::loadView('lesson.showpdf', $data);

        // download PDF file with download method
        return $pdf->download('lesson.pdf');
    } 
// ...
```

Una vez descargado el [archivo PDF](https://drive.google.com/uc?export=view&id=1WDNc0m7NbcI2RLVBUGZTy0hMO3lTDk66), puede verse la lección de manera local. 
<p align="center"><img src="https://drive.google.com/uc?export=view&id=1WDNc0m7NbcI2RLVBUGZTy0hMO3lTDk66" width="800"></p>

***
# Paginación de lista de cursos
Por comodidad del usuario y minimizar las consultas a base de datos, nuestros cursos son divididos en listas de 10 cursos por página. Esto es posible gracias a botones de navegación al final de cada página. Su controlador asociado es `userspace/CourseController`, en el que se paginan los cursos al realizar la consulta a base de datos. Para el usuario, esto puede verse como la siguiente [imagen](https://drive.google.com/uc?export=view&id=1BZguTbdahdF0neFEDqmtsgODTgLCye7n). El código asociado a esta funcionalidad se encuentra en [CourseController.php](https://github.com/jandrovins/idea/blob/master/app/Http/Controllers/userspace/CourseController.php) en las líneas 21, 35 y 47, y en [CourseAdminController.php](https://github.com/jandrovins/idea/blob/master/app/Http/Controllers/admin/CourseAdminController.php) en la linea 17.
```php
// CourseAdminController.php
// ...
    public function list()
    {
        $data = [
            'title' => __('messages.course.list.admin.cardTitle'),
            'courses' => Course::with('lessons')->paginate(10),
        ];

        return view('admin.courses.list')->with('data', $data);
    }
// ...
```
Y en las vistas `admin.courses.list` y `courses.list` como:
```blade
<!-- admin/courses/list.blade.php -->
                <div class="card-footer">
                    <div class="d-flex flex-row justify-content-center">{{ $data["courses"]->links() }}</div>
                </div>
```

<p align="center"><img src="https://drive.google.com/uc?export=view&id=1BZguTbdahdF0neFEDqmtsgODTgLCye7n" width="800"></p>
