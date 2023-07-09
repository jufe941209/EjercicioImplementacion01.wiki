# SERIES DE TELEVISIÓN

### Se desarrolló una aplicación que permitirá consultar información sobre series de televisión, donde podremos consultar diferentes detalles, como por ejemplo: la plataforma en donde se encuentra, las personas que trabajan en determinada serie y los episodios que tienen.

![image](https://github.com/jufe941209/EjercicioImplementacion01/assets/128336195/5641263e-b8d0-462d-9ba4-119e207969cb)

https://app.genmymodel.com/api/projects/_nbMqAB1eEe6XB7IKjUVJvw/diagrams/_nbMqAx1eEe6XB7IKjUVJvw/svg

***

## Glosario de Términos

***

### * Plataforma: Consta de una plataforma, la cual se encargara de mostrarnos en donde se encuentra la serie, cuál es el sitio de la plataforma y cuáles son los planes y los precios.

### Atributos: 

1. Nombre.
2. Sitio Web.
3. Planes y precios.

***

### * Serie: Consta de una Serie de televisión la cual tiene un nombre y una imagen representativa 

### Atributos: 

1. Nombre.
2. Imagen.


***

### * Episodios: Representa uno o varios episodios de la serie, de los cuales podremos consultar su nombre, su duración y un resumen corto de que trata cada uno.

### Atributos: 

1. Nombre.
2. Resumen.
3. Duración.

***

### * Planes: Representa uno o varios planes de las diferentes plataformas, donde podremos observar el nombre del plan y su determinado precio.

### Atributos: 

1. Nombre.
2. Precio.

***

### * Persona: Representa la persona, la cual trabaja en la serie, esta persona puede ser o un director o un actor, de los cuales podemos observar su nombre, una fotografía representativa, su descripción, en cuanto al actor podemos ver sus años de experiencia y en cuanto al director su edad.

### Atributos: 

1. Nombre.
2. Fotografía.
3. Descripción

* Actor: experiencia.
* Director: edad.


***

### * Categoría: Representa la categoría a la que pertenece la serie, una serie puede o no puede tener una categoría y puede también tener muchas de ellas.

### Atributos: 

1. Nombre.

***

### Asociaciones

***

1. Asociación entre Clase “Serie” y Clase “Plataforma”:

La clase “Serie” tiene una asociación con la clase “Plataforma”. Esto significa que cada instancia de la clase "Serie" está relacionada con una instancia de la clase “Plataforma”. La asociación permite que una serie esté asociada con la plataforma en la que se encuentra disponible. Esta relación facilita la organización y la búsqueda de series según la plataforma de transmisión correspondiente.

2. Agregación entre Clase “Plataforma” y Clase “Plan”:

La clase “Plataforma” tiene una agregación con la clase “Plan”. Esto significa que la clase “Plataforma” está compuesta por instancias de la clase “Plan”. La agregación indica que una plataforma puede tener uno o más planes asociados. Esta relación permite que una plataforma ofrezca diferentes planes de suscripción con características y precios específicos.

3. Asociación entre Clase “Serie” y Clase “Director/Actor” (herencia con Clase “Persona”):

La clase “Serie” tiene una asociación con las clases “Director” y “Actor”. Además, tanto la clase “Director” como la clase “Actor” tienen una herencia con la clase “Persona”. Esto significa que cada instancia de la clase “Serie” está relacionada con instancias de las clases “Director” y “Actor”, las cuales a su vez son subclases de la clase “Persona”.

Esta asociación permite que una serie esté asociada con uno o más directores y actores que participan en ella. Al heredar de la clase “Persona”, los directores y actores comparten atributos y comportamientos comunes a las personas en general, como nombre, edad, nacionalidad, etc.

4. Composición entre Clase “Serie” y Clase “Episodio”:

La clase “Serie” tiene una composición con la clase “Episodio”. Esto significa que una serie está compuesta por instancias de la clase “Episodio”. La composición indica que un episodio solo existe en el contexto de una serie. Si se elimina una serie, todos sus episodios asociados también se eliminan. Esta relación permite organizar los episodios de una serie en una estructura jerárquica y facilita la gestión y reproducción de los episodios relacionados.

5. Asociación entre Clase “Serie” y Clase “Categoría”:

La clase “Serie” tiene una asociación con la clase “Categoría”. Esto significa que cada instancia de la clase “Serie” está relacionada con una instancia de la clase “Categoría”. La asociación permite que una serie sea categorizada y etiquetada según su género, temática o cualquier otro criterio relevante. Esta relación facilita la búsqueda y clasificación de series según diferentes categorías, mejorando la organización y la experiencia del usuario en la plataforma.