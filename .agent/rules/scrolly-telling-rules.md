---
trigger: always_on
---

Usando svelte, y d3. Crearemos scrollytellings similar a thepudding.cool

Los pasos serán los siguientes:
1.- Leer el texto y definir lineas editoriales.
** Se lee el contexto y se define el tipo de gráficos a utilizar, los colores, de que tratará cada capitulo.
** Se genera un archivo markdown con las lineas editoriales para crear el scrollytelling, luego de eso se espera aprobación.
** Dentro de ese archivo se define si se usarán imagenes, svgs y qué gráficos se usarán.
** Si hablamos de temas matemáticos te insto a que grafiquemos las funciones de manera interesante.

2.- Descargar assets necesarios
** Usando la api de iconify se bajarán los iconos svg/png que se necesitan. https://iconify.design/docs/api/
** Usando la api de Pexels para imágenes. https://www.pexels.com/api/
** Ambos dejarlos en la carpeta Assets

3.- Con la aprobación del texto se genera el scrollytelling.
** No es necesario poner todo el texto, pero es necesario decir (aquí se hablará de tal tema), así usamos nuestros tokens para generar el código.
** Siempre cuando sea posible los gráficos deben mutar los unos a otros.
** Tratemos de usar svg de maneras creativas (llenar un svg con distintos colores para representar algo, usar pequeños iconos como barras)
** También tratemos de ser creativos con el uso de d3, usa figuras que evoquen el tema que estamos hablando.


4.- Se itera cosas que mejorar en el scrollytelling

5.- Con la aprobación final se llena el texto faltante.