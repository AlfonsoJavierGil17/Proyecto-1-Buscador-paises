# Proyecto-1-Buscador-paises

Alfonso Javier Gil Vázquez

proyecto sobre crear una pagina a traves de la informacion de una api

## Ficha descriptiva de la API

Consiste en escribir un texto breve respondiendo a estas preguntas sobre la API que hemos elegido (REST Countries):

    Nombre de la API: REST Countries

    Categoría en Public APIs: Content / Geography (o World)

    Quién la mantiene: Proyecto Open Source mantenido por la comunidad.

    Dónde está su documentación: [https://restcountries.com/](https://restcountries.com/)

    Condiciones de uso y licencia: Es gratuita, no requiere clave (Auth: No), usa HTTPS: Yes y sus datos son de acceso libre (Open Data / Licencia MIT).

    Peticiones realizadas al siguiente endpoint https://api.restcountries.com/countries/v5.

## Tabla de los campos

| Campo del JSON| Tipo | Qué es para el lector |
| --- | --- | --- |
| names.common | texto | El nombre de cada país |
| flag | lista de objetos | Es una lista donde dentro tiene diferente informacion sobre la bandera como una url, el emoji...|
| flag.url_png | url | es la url de cada bandera que tiene |
| population | numero | el numero de habitantes |
| borders | lista | ees una lista de los paiases con los que tiene frontera |

## Paginas

### Index
Index es la pagina de inicio de la web donde te cuenta un poco sobree que va la web y te muestra los sitios destacados el paln seria en como ir cambiando esos sitios destacados cada semana o algo asi. Y dude sobre si en pj, en capital poner con strong o no pq despues se va a poder modelar con html pero al final lo deje.

### Catalogo
El catalogo es una pagina dedicada a poner contenido de ciertos paises de cada region.

### Comparativa
comparativa es sobre coger ciertos paises y compararlos con una tabla, hay lo unico que dude un poco fue sobre el diseño de la tabla.

### Propuesta
propuesta es sobre hacer un formulario de donde el usuario quiera viajar para añadirlo al catalogo y te pide diferentes campos como datos personales, la planificacion, datos del destinos y que ponga una url/foto del destino y que escriba un texto sobre el destino.

### Sobre los datos
sobre los datos es basicamente informar de que api he sacado los datos y como los he utilizado.

## CSS

### Paleta de colores y tipografias

colores del background (fondo), del header: rgb(233, 228, 228), 
del body(main y footer): rgb(219, 212, 212).

Y en el modo oscuro el background color; header: rgb(22, 20, 20), y del body (main y footer): rgb(59, 57, 57).

colores de las letras: black y para el modo oscuro: rgb(233, 228, 228).

colores del hover: rgb(110, 45, 20) y en oscuro: rgb(245, 165, 115).

Tipografia: "Montserrat", serif

### Diseño para el responsive

El primero es a 1200px que baja el tamaño de las letras y el tamaño de la bola del mundo

El segundo a 890px que baja aun mas el tamaño de las letras y hace que pone el header en column y centrado para que se quede el titulo y abajo el nav. Y pone los espacios, los margin y las fotos mas pequeñas.

y el ultimo a 480px que lo que hace es reducir el tamaño de las palabras tambien y de alguna imagen

### Validacion

css: https://jigsaw.w3.org/css-validator/validator$link

El cambio fue la estructura de el header ya que es el mismo para todos los html 

### foto de la web:
![modo claro](./assets/img/blanco.png)
![modo oscuro](./assets/img/oscuro.png)

Esta con html5 que mejora al html 4.01/XHTML 1.0 ya que no solo usa contenedores genericos (div) acompañado de atributos clases si no que tiene una semantica definida que ayuda a la web a saber mejor que es cada cosa.

En mi web utilizo html 5 para crear la web, CSS 3 para el stylo y json para la api