# Página personalizada de error 404
Cuando una página no se encuentre, se despliega nuestra página personalizada de error 404. Su implementación solo implica crear la vista que se muestra cuando ocurre un error HTTP 404. La vista fue implementada en [`resources/views/errors/404.blade.php`](https://github.com/jandrovins/idea/blob/master/resources/views/errors/404.blade.php) (desde línea 0). También se crearon los textos usando el sistema `lang` para usar en la vista.
          
[Imagen:](https://drive.google.com/file/d/1loiAiuMSeDI5fR9afw9bjY5-nQZN-8ar/view?usp=sharing)
<p align="center"><img src="https://drive.google.com/uc?export=view&id=1loiAiuMSeDI5fR9afw9bjY5-nQZN-8ar" width="800"></p>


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
