Bienvenido, conoce las guidelines que usamos en Go Virtual para generar páginas web de fácil lectura y mantenimiento. Por favor respeta los siguientes puntos al hacer desarrollo de páginas web. 

## Bootstrap 3.4.1

DealerOn utiliza Bootstrap 3.4.1 como framework con el que se construyen sus sitios web. 

Por favor consulta la documentación de [Bootstrap 3.4.1](https://getbootstrap.com/docs/3.4/css/) para conocer a fondo el [grid system](https://getbootstrap.com/docs/3.4/css/#grid) y los componentes que tiene disponibles. Puedes ver ejemplos de su uso en la sección de [ejemplos](https://getbootstrap.com/docs/3.4/getting-started/#examples). 

## Nomenclatura

Para nombrar clases, ID's y funciones:

Usar una [convención de nomeclatura](https://www.aluracursos.com/blog/convenciones-de-nomenclatura-camel-pascal-kebab-snake-case) para nombrar clases, funciones, id, etc. En DealerOn y los sitios GV comunmente encontraras camelCase y Kebab case.

Usar nombres descriptivos que esten relacionados con el elemento y su función, tales como "contenedor-iconos", "slider-tecnología", "modal-legales".

## Media queries

Al usar media queries da prioridad a las cuatro media queries que define [Bootstrap 3.4.1](https://getbootstrap.com/docs/3.4/css/#grid-media-queries) Extra small devices Phones (<768px), Small devices Tablets (≥768px), Medium devices Desktops (≥992px), Large devices Desktops (≥1200px). Usa solo las que necesites, no es necesario que uses las cuatro si no las necesitas. 

Para casos especificos que lo requieran pueden usarse breakpoints adicionales para pantallas extra extra chicas 567px y extra grandes 1800px, esto basado en breakpoints que se han observado en código de DealerOn. 

No repetir las media queries, integrar dentro de ellas todas las clases necesarias. 





