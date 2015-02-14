![Ver Resultados (preview)][results-image]

***

| Parte de la interfaz | Para qué se utiliza |
| -------------------- | ------------------- |
| Barra de menús | Use la barra de menús para realizar tareas de gestión de _Casos de Estudio_, para acceder a opciones de configuración y para trasladarse entre las pantallas principales de la aplicación.
| Botón BROWSER  | Abre el contenido que muestra la interfaz actualmente en el navegador web por defecto del usuario.
| Botón Vista General | Retorna a la pantalla de [[Selección de Etapa]].
| Botón Exportar | Exporta el actual _Caso de Estudio_ a un formato apto para el procesado con **GiD**.
| Barra de estado| Muestra mensajes que emite **FEMRIS** relacionados a una acción en particular o un evento de algo que acaba ocurrir. Se utiliza principalmente para retroalimentación en ciertos contextos.

## Interfaz

Para ambos modelos físicos, tanto la ecuación de transporte como el análisis estructural, la interfaz es la misma. Mientras que en la figura que encabeza ésta sección se puede ver la interfaz típica para un caso de **elasticidad**, en la figura a continuación tenemos la interfaz para un modelo de **transporte de calor**.

![Ver Resultados (interfaz)][results-main]

### Barra de herramientas superior

Arriba a la izquierda, en ambos casos, se puede apreciar una serie de opciones. Éstas son, que tipo de valores han de aparecer en cada uno de los nodos del dominio físico.

> Nota: Cada elemento de la malla es coloreado ponderando los valores de los nodos que lo componen.

#### Elasticidad

En este caso tenemos para elegir los valores:

+ **Desplazamientos**. Valores de _desplazamientos_ de los nodos en el eje x, y, u ambos (_sumatoria vectorial_ de ambos desplazamientos: `sqrt(x^2 + y^2)`).
+ **Reacciones**. Valores de _reacciones_ en los nodos R<sub>x</sub>, R<sub>y</sub>, u ambos.
+ **Tensiones**. Valores de _tensiones_ en los nodos. Los posibles valores a visualizar son: 
    * S<sub>x</sub>, S<sub>y</sub>, S<sub>z</sub>, S<sub>xy</sub>, S<sub>yz</sub>, S<sub>zx</sub>.

Además, hay un **Factor de Escala**, que sirve para poder visualizar los efectos del desplazamiento mejor. Esto es porque los desplazamientos suelen ser muy pequeños para ser apreciados a simple vista, por lo que al agregar un factor de escala, podemos exagerar los mismos para poder apreciar mejor hacia dónde se mueven los nodos.

#### Transporte de calor

Para el transporte de calor, no hay un **Factor de Escala** dado a que todos los resultados de temperatura son **escalares** (en vez de _vectoriales_). Los valores son:

+ **Temperaturas**. Valores de _temperaturas_ en los nodos.
+ **Flujos**. Valores de _flujos_ en los nodos en los ejes x e y, u ambos.

#### Opciones Extras

En la parte superior derecha, en la barra de herramientas, se pueden apreciar una serie de botones. El funcionamiento de cada uno es como sigue.

| Botón          | Para qué se utiliza |
| -------------- | ------------------- |
| Ver matriz de rigidez global | Muestra un _modal_ con los valores correspondientes a la _matriz de rigidez global_ del problema.
| Alternar entre vistas elementales  | Cambia entre la vista _tensorial_ y la vista _informativa_.
| Mostrar u ocultar grilla | Muestra u oculta el panel derecho, para visualizar mejor el dominio físico.
| Ver ayuda online | Reedirige a esta guía.

### Barra inferior

En la barra inferior hay tres valores, que corresponden al tipo de visualización elegida en la _barra superior_. Éstos son:

 + **Valor actual**: valor en el nodo dónde el _mouse_ hizo enfoque por última vez. 
 + **Mín**: valor más pequeño presente en el dominio físico.
 + **Max**: valor más grande presente en el dominio físico.

> La malla de elementos finitos es coloreada siguiendo como base un color

### Interfaz central

A la _izquierda_ aparece la malla de elementos finitos que representa al dominio físico del problema. A la _derecha_, una simulación de cómo se vería la relación: **K** · **&phi;** = **f** (a esto lo llamaremos la _vista tensorial_).

En el video a continuación se puede ver un ejemplo del efecto que el _mouse_ produce al recorrer cada elemento o nodo del dominio de trabajo.

[Ver Video (mp4).][results-video-main]

> Nótese que éste efecto se produce también a la inversa. Posar el _mouse_ sobre una celda en los tensores de la derecha resaltará al elemento(s) y nodo(s) asociados.

#### Vista _informativa_

Esta vista hace referencia a la que se activa cuando, al hacer click en un elemento, el panel derecho cambia acordemente para mostrar esta "_vista informativa_". A continuación una imagen para mostrar dicha vista:

![Sumario | Vista Informativa (preview)][results-summary]

La _vista informativa_ posee tres pestañas: **sumario**, **información extra** y **MATfem**. Cada uno de ellas muestra información diferente, pero su comportamiento es igual en ambos casos, tanto el de _elasticidad_ como el de _transporte de calor_.

##### Sumario

Aquí se muestra la **matriz de rigidez elemental** asociada al elemento al cual se ha hecho click. La numeración es siempre en sentido antihorario, siguiendo el orden de los nodos en que se resalta en el primer párrafo.

> En el caso del ejemplo de la imagen anterior, el orden sería 1, 3 y luego 4. Es decir, el nodo central, luego el derecho, y finalmente el superior.

##### Información Extra

Esta pestaña muestra información general relacionada al problema. Puede verse un caso de ejemplo a continuación:

![Información Extra | Vista Informativa (preview)][results-info]

Aquí se puede ver la **matriz constitutiva**, como fue armada, y los valores de las propiedades físicas del dominio (como el _coeficiente de Poisson_, el valor _Q_ del _calor uniformemente distribuído_, etc).

##### MATfem

En esta última pestaña se puede visualizar información sobre los _scripts_ de **MATfem** utilizados para resolver el problema. Vea la imagen a continuación para más detalles:

![MATfem | Vista Informativa (preview)][results-matfem]

En esta imagen se pueden apreciar los bloques o subrutinas en las que se encuentra dividido el proceso de resolución de problemas mediante el _Método de Elementos Finitos_. Al hacer _click_ en uno de ellos, se expande la sección de código del _script_ principal (`MATfem.m`) relacionado al bloque. A continuación, un ejemplo mostrando el caso en el que se expande el bloque "_solución_".

![MATfem | Vista Informativa (preview)][results-matfem-extra]

Además, como puede apreciarse en la imagen a continuación, se pueden ver los _scripts_ más esenciales para la resolución del problema, al hacer _click_ en las "pastillas" con los nombres respectivos de cada archivo. Un ejemplo donde se visualiza el archivo `consttCal.m` utilizado como parte del `MATfemCal` para resolver la _matriz constitutiva_ de un problema de calor:

![MATfem | Vista Informativa (preview)][results-matfem-extra2]

> Para los problemas de _elasticidad_, el panel informativo es prácticamente el mismo, pero cambia acordemente para reflejar las sutiles diferencias entre ambos problemas, como así también en los _scripts_ utilizados.

<!-- - - - - - - - - - - - - - - REFERENCIAS - - - - - - - - - - - - - - -->
<!-- Images -->
[results-image]: https://raw.githubusercontent.com/wiki/escudero89/femris/guide/ce_results.png
[results-main]: https://raw.githubusercontent.com/wiki/escudero89/femris/guide/elements/results_main.png
[results-info]: https://raw.githubusercontent.com/wiki/escudero89/femris/guide/elements/results_info.png
[results-summary]: https://raw.githubusercontent.com/wiki/escudero89/femris/guide/elements/results_summary.png
[results-matfem]: https://raw.githubusercontent.com/wiki/escudero89/femris/guide/elements/results_matfem.png
[results-matfem-extra]: https://raw.githubusercontent.com/wiki/escudero89/femris/guide/elements/results_matfem_extra.png
[results-matfem-extra2]: https://raw.githubusercontent.com/wiki/escudero89/femris/guide/elements/results_matfem_extra2.png

[results-video-main]: https://raw.githubusercontent.com/wiki/escudero89/femris/guide/videos/results_main.mp4