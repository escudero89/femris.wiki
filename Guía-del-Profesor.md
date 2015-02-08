Este material está directamente apuntado a aquellos docentes y profesores que utilicen FEMRIS como medio complementario al cursado de su materia. El software está orientado al aprendizaje del _Método de los Elementos Finitos_ principalmente, por lo que no sería fácil su ajuste en cursados que no cubran dicho tema.

Sin embargo, dado a la relativa simplicidad de modificación del contenido del tutorial, información sobre otros aspectos puede ser agregada fácilmente.

En síntesis, el objetivo de esta sección es la de presentar medios para la **modificación** del materia **didáctico** contenido en FEMRIS.

# Tutorial

Todo el material presente en el **tutorial** incluido en FEMRIS se encuentra ubicado en `core/qml/docs/view`. Todo cambio que se realice en materia de agregar o quitar archivos en dicha localización debe reflejarse en el archivo `core/qml/docs/index.xml`.

Antes de proseguir, le aconsejo que lea el apartado de [[Tutorial]] -_dirigido a usuarios_- para familiarizarse con cada elemento que lo conforma.

## Estructura de `index.xml`

El archivo `index.xml` posee, al día 7 de Febrero de 2015, el siguiente contenido:

```xml
<?xml version="1.0" encoding="utf-8"?>
<body>

<header>
    <item title="Índice General" page="docs/view/femris_inicio_tutorial.html" />
    <item title="Método de los Elementos Finitos" source="fem" />
    <item title="FEMRIS - Documentación" page="https://github.com/escudero89/femris/wiki" external="true" />
    <item title="F.A.Q." page="docs/view/faq.html" />
</header>

<fem>
    <item title="Introducción" page="docs/view/fem/inicio.html" />
    <item title="Problema de Ejemplo" page="docs/view/fem/problema_ejemplo.html" />
    <item title="Descripción General" page="docs/view/fem/descripcion_general.html" />
    <item title="Un Poco de Historia" page="docs/view/fem/historia.html" />
    <item title="Funciones de Forma" page="$docs/ce_shapefunction.html" />
</fem>

</body>
```

A primera vista, es un claro caso de un archivo `XML`. No se explicará aquí que tipo de archivo es este, pero documentación asociada al mismo puede ser encontrada en diversos lugares. [Rediríjase aquí para más información][xml-info].

Analicemos a continuación cada uno de los _tags_ de forma separada.

#### `<header></header>`

El `header` contiene varios elementos `item` en su interior. Cada uno de estos _items_ hace referencia a elementos en el **Índice Principal** del tutorial.

#### `<item />`

Los _items_ son los elementos que establecen un elemento del tutorial, y a dónde este apunta cuando el usuario hace click en él. Hay básicamente cuatro tipo de items distintos:

##### Redirección a contenido interno:

Este tipo de elemento tiene la forma:
```xml
<item title="{Nombre del Elemento}" page="{URL relativa}" />
```

El _Nombre del Elemento_ es simplemente el título que contendrá el elemento en el índice. La _URL relativa_ hace referencia a un archivo HTML ubicado dentro de la aplicación de FEMRIS. Por ejemplo, `docs/view/faq.html`.

Nótese que hay dos tipos de _URL relativas_, una que conlleva el prefijo `$` y otra que no. Este prefijo lo que hace es indicar sí la página a cargar mediante la _URL relativa_ debe ser envuelta por el archivo `docs/layout.html` o no.

> La pregunta es entonces, ¿cuándo debería anteponer el prefijo `$`?
> 
> Para conocer la respuesta, simplemente pregúntese: ¿lo que estoy agregando es sólo información o lo que deseo es colocar una página web ya existente dentro del tutorial?
> 
> Para el primer caso, no uses el prefijo. Para el segundo, sí.

Para clarificar un poco más, he aquí dos archivos que muestran la misma información, pero uno con la _URL relativa_ de `docs/view/example.html` y el otro con `$docs/view/example.html`.

```html
<!-- docs/view/example.html -->
<p>Esto es un ejemplo.</p>
```

```html
<!-- $docs/view/example.html -->
<HTML>
    <head>
        <title>FEMRIS - Tutorial</title>
    </head>
    <body>
        <p>Esto es un ejemplo.</p>
    </body>
</HTML>
```

Notese la cantidad de contenido _mínimo_ que ha de colocarse en ambos para que presenten similares resultados.

Sí el archivo que deseas agregar posee ya una estructura como el segundo caso, agreguelo en `docs/view` anteponiendo el prefijo `$`. De otra forma, no lo anteponga.

> Nótese que el `layout` que rodea al primer ejemplo posee características extras, que sobrepasan en gran medida el segundo ejemplo. Esto es, la posibilidad de agregar sintaxis del tipo LaTeX (usando [MathJax][mathjax]), y componentes de [Bootstrap][bootstrap] (como _modals_).
> 
> Para conocer más le invito que revise el [layout.html][layout] de por sí.


##### Redirección a contenido externo:

Este tipo de _item_ posee un enlace a contenido externo. Es decir, cuando el usuario haga click sobre el título del elemento, este va a ser rederigido a una página web abierta directamente en su _navegador web_ por defecto.

El formato de este tipo de _item_ es similar al anterior, con una ligera diferencia:

```xml
<item title="{Nombre del Elemento}" page="{URL}" external="true" />
```

Acá aparece un nuevo atributo, `external="true"`, que indica la naturaleza de enlace **externo** a FEMRIS.

El valor de _URL_ ha de ser el de un sitio web, tal como http://who-is-awesome.com/, incluyendo el protocolo (`http` en este caso).


##### Padre de otros elementos:

Este puede ser uno de los _items_ que puede verse como el más complejo, pero realmente no es tan así. Su forma es la siguiente:

```xml
<item title="{Nombre del Elemento}" source="{TAG}" />
```

El _Nombre del Elemento_ sigue siendo lo mismo que antes: el nombre que va a poseer en el Índice. El atributo `source` y el _TAG_ indican que éste elemento es padre de otro bloque de _items_ bajo la etiqueta de `TAG`.

Vamos a un ejemplo para comprenderlo mejor:

```xml
<header>
    <item title="Padre1" source="hijo1" />
    <item title="Padre2" source="hijo2" />
    <item title="Padre3" source="hijo1" />

    <item title="SinHijos1" page="docs/view/fem/mi_url_relativa.html" />
    <item title="SinHijos2" page="http://url.externa" external="true" />
</header>

<hijo1>
    <item title="Hijo1" page="docs/view/fem/mi_otra_url_relativa.html" />
    <item title="Hijo2" page="http://url.otra.externa" external="true" />
    <item title="Hijo_y_Padre" source="nieto" />
</hijo1>

<hijo2>
    <item title="Primo1" page="docs/view/fem/mi_otra_otra_url_relativa.html" />
    <item title="Primo2" page="http://url.otra.otra.externa" external="true" />
</hijo2>

<nieto>
    <item title="Nieto" page="$docs/view/fem/url_relativa_sin_layout.html" />
</nieto>
```

Vamos por partes. El primer bloque (`header`), contiene tres "_padres_" y dos elementos _sin hijos_.

> Nótese que `Padre3` apunta al mismo hijo que `Padre1`. Esto realmente sería redundante más que otra cosa, pero la posibilidad de hacerlo está.

El `Padre1` posee un `source` que indica que es **padre** del bloque `<hijo1></hijo1>`, y `Padre2/Padre3` que son **padres** del bloque `<hijo2></hijo2>`.

Esto a la vez puede crearse de forma recursiva. Vease que el elemento `Hijo_y_Padre` del bloque `<hijo1></hijo1>` apunta a otro bloque: `<nieto></nieto>`. De esta manera, se pueden tener múltiples ramas de hijos y padres en todo el tutorial.

#### `<fem></fem>`

Ahora que se ha establecido la relación entre padres e hijos (ver sección anterior) en los bloques, es fácil deducir que el tag `<fem></fem>` hace referencia a un bloque que es hijo del elemento:

```xml
<item title="Método de los Elementos Finitos" source="fem" />
```

***

Con lo todo lo anterior ya hemos cubierto todo lo necesario para saber editar el **Índice General** del Tutorial de FEMRIS. A continuación veremos algunos elementos y sintaxis disponibles para editar el **contenido** de los elementos dentro del Tutorial.

## Contenido Multimedia

Con lo que se habló en el apartado anterior, se puede suponer que existen basicamente dos tipos de contenidos: aquellos sin un _layout_ que los rodea, y aquellos que sí lo poseen.

Para esos archivos en los que se ha decidido por colocarle el _layout_ se tienen a disposición diferentes elementos HTML. Los mismos ayudarían a mejorar la capacidad de **interacción** de estos.

Dado a que la cantidad es muy superior a la que se pretende cubrir con este documento, sólo se describirán aquellos elementos más básicos ha incluir. Para un rango más grande de posibilidades, visite [Bootstrap][bootstrap] o [MathJax][mathjax].

### Sintaxis en LaTeX

Para agregar ecuaciones matemáticas o similar utilizando la sintaxis de LaTeX, puede usar como archivo base al [Problema de Ejemplo][problema-de-ejemplo] incluido en el tutorial.

Básicamente, para ecuaciones y elementos de LaTeX _inline_, se puede convocar haciendo uso de los apóstrofes invertidos (`). Por ejemplo:

```html
<p>Este es un ejemplo de una ecuación `f(x) = a * x + b` que será <em>renderizada</em> como LaTeX por <strong>MathJax</strong></p>
```

Esto se visualizará en el tutorial como:

> ![][inline-mathjax]

También puedes escribir bloques de código LaTeX, de la misma forma que harías en dicho lenguaje. Por ejemplo:

```html
<div class="output">
\[ 
\mathbf{u}^e = \mathbf{C} \cdot \mathbf{\alpha}^e
\]
</div>
```

Como se puede observar, para ecuaciones que no son _inlines_, la sintaxis es igual a la de LaTeX. Incluso se utiliza los `\[`, `\]` como indicadores de la ecuación.

> El bloque de `<div class="output"></div>` solamente se utiliza para darle un estilo especial a las ecuaciones, para resaltarlas del resto del HTML. No es obligatorio para visualizar correctamente el código en LaTeX.


### Videos e Imágenes

Las imágenes y los videos se colocan de la misma forma que se colocarían en cualquier código HTML. Por ejemplo, una imagen podría ser:

```html
<img class="img-responsive img-thumbnail" src="img/imagen.png">
```

Nótese que la ubicación es en `img/nombre_imagen`. Cuando coloques imágenes nuevas, ten en cuenta ese detalle. Es decir, en vez de colocarlas en `core/qml/docs/view/img` o similar, usar `core/qml/docs/img` o una carpeta en esa misma posición.

Esto se debe a que el archivo generado para utilizar en el tutorial es `current.html`, y se ubica en `core/qml/docs`, por lo que todas las direcciones relativas deben ser tomadas en base a esta ubicación, y no otra.

# Editando el Contenido

Existe una separación entre el FEMRIS compilado y el resto del contenido editable. Sí deseas editar cualquier archivo de las carpetas a continuación, puedes hacerlo sin necesidad de que FEMRIS se vuelva a compilar. Estas son:

+ Todos los archivos y carpetas que se encuentran dentro de `core/qml/docs`.
+ Todos los archivos y carpetas que se encuentran dentro de `core/scripts`.

Para que los cambios se reflejen en la aplicación, las carpetas `docs` y `scripts` han de ser reemplazadas con la nueva versión modificada. Para que los cambios que hagas puedan ser compartidos, deberás [crear un _pull-request_][pull-request] con ellos, e indicar a los usuarios de FEMRIS que:

+ Descargen desde [GitHub/escudero89/femris][github-femris] todo el [contenido en formato ZIP][github-femris-zip] (o _click_ en el link anterior, que está siempre actualizado).
+ Reemplacen las carpetas `docs` y `scripts` en la ubicación de la aplicación FEMRIS.

> Claro que antes de ello, deberás esperar a que el _pull-request_ sea aceptado.

## Editando el Contenido

Como se ha establecido antes, todo el material referido al tutorial se encuentra en [`core/qml/docs`](https://github.com/escudero89/femris/tree/master/core/qml/docs). 

Allí también se encuentra todo el contenido en general del software, por lo que puedes editar casi todo el contenido multimedia de FEMRIS.

<!-- REFERENCES -->
[xml-info]:http://www.w3schools.com/xml/xml_whatis.asp
[indice-image]:https://raw.githubusercontent.com/wiki/escudero89/femris/guide/elements/indice.jpg

[mathjax]:http://www.mathjax.org/
[bootstrap]:http://getbootstrap.com/components/

[layout]:https://github.com/escudero89/femris/blob/master/core/qml/docs/layout.html

[inline-mathjax]:https://raw.githubusercontent.com/wiki/escudero89/femris/guide/elements/teachersGuide-inlineMathJax.png

[pull-request]:https://github.com/escudero89/femris/pulls?q=is%3Aopen+is%3Apr
[github-femris]:https://github.com/escudero89/femris
[github-femris-zip]:https://github.com/escudero89/femris/archive/master.zip