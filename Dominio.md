![Selección de Dominio (preview)][domain-image]

***

| Parte de la interfaz | Para qué se utiliza |
| -------------------- | ------------------- |
| Propiedades | Parámetros para configurar del actual _Caso de Estudio_. Cuando se coloree el _campo de edición_ con un borde **verde** es porque el contenido del mismo fue verificado.
| Barra de menús | Use la barra de menús para realizar tareas de gestión de _Casos de Estudio_, para acceder a opciones de configuración y para trasladarse entre las pantallas principales de la aplicación.
| Visor Central | Contiene los posibles dominios seleccionables como así también las condiciones que serán aplicadas al mismo.
| Botón Ayuda Online | Reedirige a esta guía.
| Botón Repasar Funciones de Forma | Abre el contenido que muestra la interfaz para repasar las **funciones de forma** en el navegador web por defecto del usuario.
| Botón Vista General | Retorna a la pantalla de [[Selección de Etapa]].
| Botón Guardar y Continuar | Abre un _modal_ y llama al interprete para ejecutar _MATfem_.
| Barra de estado | Muestra mensajes que emite **FEMRIS** relacionados a una acción en particular o un evento de algo que acaba ocurrir. Se utiliza principalmente para retroalimentación en ciertos contextos.

# Modal

> En el diseño de interfaces de usuario, un **_modal_** es un elemento de control gráfico subordinado a la ventana principal de la aplicación, el cual crea un modo en el cual la ventana principal no puede ser usada ([Wikipedia](http://en.wikipedia.org/wiki/Modal_window))

Luego de presionar **Guardar y Continuar**, este _modal_ hace su aparición. En él se muestran los resultados de haber ejecutado al interprete (sea _MATLAB_ o _GNU Octave_), como así también da paso para avanzar a la siguiente etapa: [[Resultados]].

![Modal de Ejecución del Interpreter (preview)][domain-modal]

***

| Parte de la interfaz | Para qué se utiliza |
| -------------------- | ------------------- |
| Salida del Interprete | Aquí se va anexando todas las salidas que va arrojando el interprete durante la ejecución de _MATfem_. La excepción aquí es cuando se utiliza _MATLAB_ en _Windows_ ya que, en este caso, la salida se presenta en el mismo _MATLAB_ (que es ejecutado como una aplicación de consola).
| Barra de Progreso | Esta barra, que se ubica entre la _Salida del Interprete_ y los botones inferiores del _modal_, indica el progreso de la ejecución.
| Botón Cancelar | Cancela la ejecución del interprete. Útil cuando ha surgido un fallo desconocido y debes forzar la finalización del interprete.
| Botón Cerrar | Cierra el _modal_ y retorna a la vista del [[Dominio]].
| Botón Exportar | Exporta el actual _Caso de Estudio_ a un formato apto para el procesado con **GiD**.
| Botón Repasar Funciones de Forma | Cierra el _modal_ y pasa a la etapa de [[Funciones de Forma]] dentro de **FEMRIS**.
| Botón Resultados | Cierra el _modal_ y pasa a la etapa de [[Resultados]].
| Barra de estado | Muestra mensajes que emite **FEMRIS** relacionados a una acción en particular o un evento de algo que acaba ocurrir. Se utiliza principalmente para retroalimentación en ciertos contextos.

<!-- - - - - - - - - - - - - - - REFERENCIAS - - - - - - - - - - - - - - -->
<!-- Images -->
[domain-image]: https://raw.githubusercontent.com/wiki/escudero89/femris/guide/ce_domain.png
[domain-modal]: https://raw.githubusercontent.com/wiki/escudero89/femris/guide/elements/domain_modal.png