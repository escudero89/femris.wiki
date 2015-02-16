Este material está directamente apuntado a aquellos docentes y profesores que utilicen FEMRIS como medio complementario al cursado de su materia. El software está orientado al aprendizaje del _Método de los Elementos Finitos_ principalmente, por lo que no sería fácil su ajuste en cursados que no cubran dicho tema.

Sin embargo, dado a la relativa simplicidad de modificación del contenido del tutorial, información sobre otros aspectos puede ser agregada fácilmente.

En síntesis, el objetivo de esta sección es la de presentar medios para la **modificación** del materia **didáctico** contenido en FEMRIS.

| Tabla de Contenidos |
----------------------
| [[Tutorial|Guía del Profesor#tutorial]] |
| [[Contenido Multimedia|Guía del Profesor#contenido-multimedia]] |
| [[Editando el Contenido|Guía del Profesor#editando-el-contenido]] |
| [[Modificando Ejemplos|Guía del Profesor#modificando-ejemplos]] |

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

> ![Imagen de la visualización web de MathJax][inline-mathjax]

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

# Modificando Ejemplos

Los _ejemplos_ hacen referencia a aquellas mallas de elementos finitos que el usuario puede optar por en la etapa de [[Dominio]]. Para agregar nuevos, basta con seguir un simple procedimiento, que explicitaremos aquí mediante un ejemplo.

Supongamos que el resultado final que se desea alcanzar es el que muestra la figura siguiente:

![Imagen de ejemplo para el dominio: rombo de 5 nodos y 4 elementos][example-image]

## Paso 1. Diseño del nuevo ejemplo.

Primero de todo, hay que plasmar el nuevo ejemplo en papel u otro medio. Siempre hay que considerar que el origen de coordenadas `(0,0)` se encuentra en la esquina inferior izquierda. 

> Nota: la malla siempre se va a normalizar al momento de hacer cálculos. Sí se desea una malla en forma de rectángulo de `20x10[m]`,  lo apropiado sería realizar un ejemplo de un cuadrado de `1x1`, y luego en **FEMRIS** definir el alto y el ancho adecuados.

Una vez obtenidos los valores de ubicación para cada nodo, y establecido una numeración para éstos (como así también una numeración para los elementos), pasamos al siguiente paso.

## Paso 2. Redactar el archivo exampleXX.json

Sí revisas el directorio [`core/qml/docs/examples`][example-url], puedes visualizar allí todos los ejemplos disponibles. Al crear un nuevo ejemplo, revisa cual fue el último ejemplo creado, y crea uno nuevo con el número que le sigue.

> Por ejemplo, en este momento, el último caso fue `example8`. Nuestro nuevo ejemplo debería llamarse `example9`. El siguiente `example10`, y así sucesivamente.

El archivo [`example4.json`][example-json] que estamos usando como base posee el siguiente contenido:

```json
{
  "_comment" : "This file is used to generate the example4 in FEMRIS. You shouldn't try to edit it.",

  "_sideloadNodes" : "These nodes are used to determine in which nodes apply the sideload",
  "sideloadNodes" : [
    [  2,  3  ],
    [  3,  4  ],
    [  4,  5  ],
    [  2,  5  ]
  ],

  "_coordinates" : "The values are [ x-coord y-coord ]",
  "coordinates" : [
    [  0,  0  ],
    [  0, -1  ],
    [  1,  0  ],
    [  0,  1  ],
    [ -1,  0  ]
  ],

  "_elements" : "The values are [ indx-node1 ... indx-nodeN ]",
  "elements" : [
    [   1,  2,  3  ],
    [   1,  3,  4  ],
    [   1,  4,  5  ],
    [   1,  5,  2  ]
  ]
}
```

Como se puede observar, es un archivo `.json` que posee tres miembros que destacan del resto.

### `coordinates`

Comenzemos con este bloque, que es el más sencillo de entender. Cada una de las filas de `coordinates` simboliza la ubicación espacial `x,y` de cada nodo presente en el elemento.

Siguiendo el ejemplo, tenemos que:

| Índice del Nodo | Ubicación en `x` | Ubicación en `y` | Nota
| --------------- | ---------------- | ---------------- | ----
| 1               | 0                | 0                | Nodo central
| 2               | 0                |-1                | Nodo inferior
| 3               | 1                | 0                | Nodo derecho
| 4               | 0                | 1                | Nodo superior
| 5               |-1                | 0                | Nodo izquierdo

> El índice de cada nodo se obtiene implicitamente de la localización dentro de cada fila del _array_ con la posición del nodo. Es decir, sí tuvieramos en su lugar los siguientes valores en `coordinates`:
> ```json
>   "coordinates" : [
>     [  0, -1  ],
>     [  1,  0  ],
>     [  0,  1  ],
>     [ -1,  0  ],
>     [  0,  0  ]
>   ],
> ```
> El _nodo central_ sería el que estaría al final (con el índice `5`), y el _nodo inferior_ ubicaría la primera ubicación (con el índice `1`).

Eso es todo lo referido a la ubicación de los nodos.

### `elements`

En `elements` se hayan definidos todos los elementos que componen la malla, en base a los nodos que lo componen. Veamos el caso del ejemplo:

```js
  "elements" : [        // nd1     - nd2 - nd3
    [   1,  2,  3  ],   // central - inf - der
    [   1,  3,  4  ],   // central - der - sup
    [   1,  4,  5  ],   // central - sup - izq
    [   1,  5,  2  ]    // central - izq - inf
  ]
```

Se ha comentado a la derecha de cada _array_ a que nodos hace referencia cada uno de los valores en las filas de `elements`. Por ejemplo, el primer elemento `[ 1 , 2 , 3 ]` está compuesto por el nodo _central_, que le sigue el nodo _inferior_ y finalmente el _derecho_.

> Nota: siempre se ha seguido aquí la creación de elementos siguiendo un orden antihorario de numeración. Esta es la forma correcta de definirlos, aunque lo realmente importante es la **consistencia** en la numeración.

Al ver que hay tres valores por cada fila, se puede conocer a simple vista que el elemento resultante es un triángulo. En caso de que se desease usar elementos rectángulares, solo se debería agregar una nueva columna a `elements`.

> Nota: `MATfem` maneja automáticamente la detección de elementos triangulares o rectangulares. Sin embargo, estos dos son los únicos tipos de elementos con los que trabaja.

### `sideloadNodes`

Finalmente, el bloque `sideloadNodes` indica cuales son los lados de frontera de la malla. Ésta detección no puede realizarse de forma automática sin recurrir a complejos algoritmos de detección, por lo que se pide al usuario definirlos.

Veamos la siguiente imagen a continuación, para reconocer los lados de frontera de nuestro ejemplo elegido:

![Imagen de ejemplo para el dominio, con los lados coloreados.][example-color]

Como se puede observar, los lados reconocidos son los siguientes:

| Lado    | Nodos que lo componen | Índice de los nodos
| ------- | --------------------- | -------------------
| _rojo_  | Inferior y derecho    | `(2, 3)`
| _verde_ | Derecho y superior    | `(3, 4)`
| _azul_  | Superior e izquierdo  | `(4, 5)`
| _cyan_  | Inferior e izquierdo  | `(2, 5)`

Sí hubiesen más nodos correspondientes a los diferentes lados, sólo se deberían de agregar estos a la fila correspondiente.

> Los nodos en los lados se han de colocar siguiendo su orden de apareción. Por ejemplo, supongamos un lado con cuatro nodos, de la forma `(1)--(2)--(3)--(4)`. En este caso, la numeración final sería:
> 
> ```js
>   "sideloadNodes" : [
>     [ 1, 2, 3, 4  ],  // o [4, 3, 2, 1]
>     ...
>   ],
> ```
> La ubicación de los nodos en este _array_ es fundamental, ya que es preciso conocer cuales son los nodos en los extremos en algunos casos.

## Paso 3. Obtención de la imagen.

La imagen que necesita **FEMRIS** para visualizar el ejemplo no es generada de forma completamente automáticamente.

El procedimiento para realizarla es el siguiente:

+ Ir a `core\qml\docs\examples\viz`, abrir el archivo `current.femris.js`, y pegar el contenido de `exampleXX.json`. Anteponer el _string_ `var G_CURRENT_DOMAIN = ` en la primera línea del archivo, para indicar que guarde el objeto `json` que pegamos en una variable llamada `G_CURRENT_DOMAIN`.
+ Guardar el archivo, y abrir `viz.html` en tu navegador web preferido.
+ Sacar una _captura_ del dominio generado allí (sí se visualiza correctamente, sino, puede que haya problemas en el `.json` que has creado).
+ Editalo siguiendo los otros ejemplos en `core\qml\docs\examples` como referencia (es decir, recortando la imagen principalmente).
+ Guarda el archivo en formato **PNG** con el nombre ``exampleXX.png``.
+ Copia tanto el nuevo `exampleXX.json` y el archivo ``exampleXX.png`` (reemplazando `XX` por el valor adecuado) en `core\qml\docs\examples`.

Sí todo ha funcionado correctamente, abre **FEMRIS** y verifica que se encuentre allí. Debería no solo aparecer, sino ser además seleccionable para la resolución.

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

[example-image]:https://raw.githubusercontent.com/escudero89/femris/master/core/qml/docs/examples/example4.png
[example-url]:https://github.com/escudero89/femris/tree/master/core/qml/docs/examples
[example-json]:https://raw.githubusercontent.com/escudero89/femris/master/core/qml/docs/examples/example4.json
[example-color]:https://raw.githubusercontent.com/wiki/escudero89/femris/guide/elements/teachersGuide-example4.png