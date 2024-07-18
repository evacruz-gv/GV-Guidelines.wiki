Bienvenido, conoce las guidelines que usamos en Go Virtual para generar páginas web de fácil lectura y mantenimiento. Por favor respeta los siguientes puntos al hacer desarrollo de páginas web. 

## Bootstrap 3.4.1

DealerOn utiliza [Boostrap 3.4.1](https://getbootstrap.com/docs/3.4/) como framework con el que se construyen sus sitios web. 
Bootstrap es un framework HTML, CSS y JS para desarrollar proyectos responsivos mobile-first. Ayuda en el proceso de desarrollo front-end ya que esta hecho para que lo usen usuarios de diferentes niveles de habilidades así como dispositivos de diferentes tamaños.

Por favor consulta la documentación de [Bootstrap 3.4.1](https://getbootstrap.com/docs/3.4/css/) para conocer a fondo el [grid system](https://getbootstrap.com/docs/3.4/css/#grid) y los componentes que tiene disponibles. Puedes ver ejemplos de su uso en la sección de [ejemplos](https://getbootstrap.com/docs/3.4/getting-started/#examples). 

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

No repetir las media queries, integrar dentro de ellas todas las clases necesarias. 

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

# Buenas prácticas
## Estructura y semántica
Utiliza la etiqueta ```<section>``` para separar las secciones principales de tu código.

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

Para facilitar lectura en DealerOn y los sitios Go Virtual se usan [convenciones de nomenclatura](https://www.aluracursos.com/blog/convenciones-de-nomenclatura-camel-pascal-kebab-snake-case) comunmente encontraras camelCase y Kebab case, por lo que se les da prioridad al uso de estas dos convenciones.

Usar nombres descriptivos que esten relacionados con el elemento y su función, tales como "contenedor-iconos", "slider-tecnología", "modal-legales".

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

