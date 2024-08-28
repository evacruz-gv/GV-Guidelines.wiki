Bienvenido, conoce las guidelines que usamos en Go Virtual para generar páginas web de fácil lectura y mantenimiento. Por favor respeta los siguientes puntos al hacer desarrollo de páginas web. 

## Bootstrap 3.4.1

DealerOn utiliza [Boostrap 3.4.1](https://getbootstrap.com/docs/3.4/) como framework con el que se construyen sus sitios web. 
Bootstrap es un framework HTML, CSS y JS para desarrollar proyectos responsivos mobile-first. Ayuda en el proceso de desarrollo front-end ya que esta hecho para que lo usen usuarios de diferentes niveles de habilidades así como dispositivos de diferentes tamaños.

Por favor consulta [la documentación de Bootstrap 3.4.1](https://getbootstrap.com/docs/3.4/css/) para conocer a fondo el [grid system](https://getbootstrap.com/docs/3.4/css/#grid) y los componentes que tiene disponibles. Puedes ver ejemplos de su uso en la sección de [ejemplos](https://getbootstrap.com/docs/3.4/getting-started/#examples). 

## Grid System Bootstrap 3.4.1

Se le da prioridad al uso del grid system de Bootstrap 3.4.1 para crear contenedores responsivos. 

Por ejemplo, para crear un contenedor que tenga un ancho de 50% en pantalla igual o menor que 768px y un ancho del 100% en pantalla igual o mayor que 992px.  

Es preferible usar ```<div class="col-sm-6 col-md-12" id="col-ex">```

Si bien podrían usarse otros metodos como:

```
@media (min-width: 992px) { #col-ex: width: 100%; }
@media (max-width: 768px) { #col-ex: width: 50%; }
```

Se prioriza el uso de las [clases del Bootstrap grid system](https://getbootstrap.com/docs/3.4/css/#grid-options) para facilitar la creación y mantenimiento colaborativo de las páginas.


## Media queries

Al usar media queries en el proceso de crear tus propios estilos CSS da prioridad a las cuatro media queries que define [Bootstrap 3.4.1](https://getbootstrap.com/docs/3.4/css/#grid-media-queries) Extra small devices Phones (<768px), Small devices Tablets (≥768px), Medium devices Desktops (≥992px), Large devices Desktops (≥1200px). Usa solo las que necesites, no es necesario que uses las cuatro si no las necesitas. 

Para casos especificos que lo requieran pueden usarse breakpoints adicionales para pantallas extra extra chicas 567px y extra grandes 1800px, esto basado en breakpoints que se han observado en código de DealerOn. 

Favor de mantener ordenadas las media queries, es decir no repetir innecesariamente varias veces una misma media querie, que sean legibles y diferenciables.


## Flexbox y CSS Grid

Ya que Boostrap 3 se lanzó en el 2013, hace más de 10 años, hay actualizaciones de HTML5 que no existen en las clases de Boostrap 3. Las más importantes son [Flexbox](https://developer.mozilla.org/es/docs/Web/CSS/CSS_flexible_box_layout/Basic_concepts_of_flexbox) y [CSS grid](https://developer.mozilla.org/es/docs/Web/CSS/CSS_grid_layout), usando estos metodos se pueden crear diseños más dinámicos y visualmente complejos.

Para usar este metodo debe crearse un contenedor padre con la clase ```container``` que otorga un ancho fijo o bien ```container-fluid``` que otorga un ancho de 100vw, dentro de este debe colocarse el codigo que use Flexbox o CSS grid. 

```
<style>
    .grid-container {
      display: grid;
      grid-template-columns: repeat(3, 1fr);
      grid-gap: 10px; 
      background-color: #f0f0f0;
      padding: 20px;
    }
  
    .grid-item {
      background-color: #ccc; 
      padding: 20px; 
      text-align: center; 
    }
  </style>

<!--Quick Links-->
<section>
    <div class="container-fluid">
        <div class="grid-container">
            <div class="grid-item">1</div>
            <div class="grid-item">2</div>
            <div class="grid-item">3</div>
            <div class="grid-item">4</div>
            <div class="grid-item">5</div>
            <div class="grid-item">6</div>
        </div>
    </div>
</section>
```
# Buenas prácticas en DealerOn

## Probar código directamente en el CMS

Es imperativo probar el código generado directamente en el CMS ya que por el momento no contamos con ninguna manera de replicar exactamente la manera en que DealerOn compila el código de manera local. 

Al crear una página, utiliza el link generado en el CMS para ver tu trabajo y verificar que está funcionando y visualizandose de manera correcta en diferentes tamaños de pantalla.

## Botones

En DealerOn la creación de botones se hace mediante un anchor al que se le agregan las clases de [botón de Bootstrap](https://getbootstrap.com/docs/3.4/css/#buttons) ademas de esas clases la clase principal para botones call to action usados en DO se llama ```btn-cta```.

No usar la etiqueta ```<button>``` ya que suele visualizarse de manera diferente. 

```
<a class="btn btn-cta" href="#" role="button">Boton</a>
```

## Imágenes responsivas

En todas las imágenes que se desean usar de manera resposiva es necesario añadir la clase ```img-responsive``` como se menciona en la [documentación de Bootsrap](https://getbootstrap.com/docs/3.4/css/#images-responsive), ya que de lo contrario las imágenes no se adaptaran al ancho de pantalla en el que se están visualizando. 

```
<img src="..." class="img-responsive" alt="Nissan March">

```

## Texto

Usa las diferentes [clases proporcionadas por Boostrap](https://getbootstrap.com/docs/3.4/css/#type) para dar estilo a tu texto. 

Se prefiere el uso de ```font-size: small;``` ```font-size: medium;``` ```font-size: large;``` para crear diferentes tamaños de texto o bien px en lugar de otras unidades de medidas.

## Especificidad en el uso de selectores CSS

Al crear una página Custom HTML, el código que se está creando se encuentra dentro de la etiqueta ```<body>```. 
Las clases y funciones generadas afectan también al nav, al footer y otros elementos siempre visibles en el sitio como los floating links. 

Es por eso que se tiene que ser muy especifico con los selectores que se usan al crear estilos CSS, ya que unicamente deben aplicarse a los elementos deseados y no al resto del sitio. 

A continuación se muestra la forma adecuada de usar selectores css. En este ejemplo se aplica el estilo creado unicamente a la lista desordenada con la clase  ```nissan-modelos```.

```
<style>
ul.nissan-modelos {
  background: #3399ff;
  padding: 20px;
}
ul.nissan-modelos li {
  background: #cce5ff;
  color: darkblue;
  margin: 5px;
}
</style>
<ul class="nissan-modelos">
  <li>Versa</li>
  <li>March</li>
  <li>Kicks</li>
</ul>
```

Por otro lado, si se hiciera de la siguiente manera todas las etiquetas ```<ul>``` serian afectadas por el estilo creado, incluyendo el nav, footer y floating links, ya que estos elementos utilizan la etiqueta ```<ul>```. 

```
<style>
ul {
  background: #3399ff;
  padding: 20px;
}
ul li {
  background: #cce5ff;
  color: darkblue;
  margin: 5px;
}
</style>
<ul>
  <li>Versa</li>
  <li>March</li>
  <li>Kicks</li>
</ul>
```


# Buenas prácticas en general
## Estructura y semántica
Utiliza la etiqueta ```<section class="row">``` para separar las secciones principales de tu código. No omitir la clase ```row``` ya que puede a veces producir errores. 

Otras etiquetas como ```<header>, <nav>, <main>, <footer>``` las usan elementos que no podemos editar dentro del CMS. 

Todo el código que se escribe en Custom HTML Code en el CMS de DealerOn, se compila dentro de la etiqueta ```<body>```

Las etiquetas deben estar correctamente anidadas y cerradas.

El atributo ```alt``` y title ```title``` en imágenes debe tener texto descriptivo de la página que se esta trabajando, ya que mejora el SEO de la página. 

```<img src="/static/dealer-21723/GWM-PORTADA-POER-PAGINA-WEB-AUTOCAPITAL.png" alt="GWM POER" title="GWM POER">```

## Código limpio y legible

### Indentación consistente
```
    <div class="desktop container pad-x hidden-xxs hidden-xs hidden-sm">
        <div id="leftBlockInfo" class="pull-left" data-dotagging-product-name="Website|Header" data-dotagging-element-type="header">
            <ul class="list-inline vert-middle margin-x">
                <li class="manuLogo margin-right_5x">
                    <a href="/" data-dotagging-element-color="#00" data-dotagging-link-url="/" data-dotagging-event="cta_interaction" data-dotagging-event-action-result="open" data-dotagging-element-text="#DEALERMAKE#" data-dotagging-element-order="0" data-dotagging-element-subtype="image">
                        <img class="img-responsive" src="#LOGOPATH#transparent/chevrolet.png" title="#DEALERMAKE#" alt="#DEALERMAKE#">
                    </a>
                </li>
                <li class="dealerLogo">
                    <a href="/" data-dotagging-element-color="#00" data-dotagging-link-url="/" data-dotagging-event="cta_interaction" data-dotagging-event-action-result="open" data-dotagging-element-text="#NAME#" data-dotagging-element-order="1" data-dotagging-element-subtype="image">
                        <img class="img-responsive" src="#MISCPATH#logo.png" title="#NAME#" alt="#NAME# #CITY#, #STATE#">
                    </a>
                </li>
                <li class="dealerName">
                    <h3 class="h2 margin-x">#NAME#</h3>
                </li>
            </ul>
        </div>
```
### Nomenclatura

Para nombrar clases, ID's y funciones:

Usar nombres descriptivos que esten relacionados con el elemento y su función. Evitar uso de nombres que no están relacionados con la función del elemento. 

Ejemplos de buen uso:

```.contenedor-iconos``` ```.slider-tecnología``` ```.modal-legales```

Ejemplos de mal uso:

```.hola``` ```.carrito``` ```.mg-500```

Para facilitar lectura en DealerOn y los sitios Go Virtual se usan [convenciones de nomenclatura](https://www.aluracursos.com/blog/convenciones-de-nomenclatura-camel-pascal-kebab-snake-case) comunmente encontraras camelCase y Kebab case, por lo que se les da prioridad al uso de estas dos convenciones.



### Comentarios
Deja comentarios en el HTML y CSS que ayuden a identificar secciones, para explicar partes del código que no son obvias, para escribir fechas de actualización u otra información importante.

### Evita uso de JS y CSS in-line
Para mejorar la velocidad de carga y mantener el código limpio.

No usar:
```
<div class="background-color: #ccc; color: #000;">
```
Usar:

```
<style>
 .gris {
  background-color: #ccc; 
  color: #000;
 }
</style>
<div class="gris">
```

