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

Para ambos modelos físicos, tanto la ecuación de transporte como el análisis estructural, la interfaz es la misma.

![Ver Resultados (interfaz)][results-main]

A la _izquierda_ aparece la malla de elementos finitos que representa al dominio físico del problema. A la _derecha_, una simulación de cómo se vería la relación: **K** · **&phi;** = **f**.

En el video a continuación se puede ver un ejemplo del efecto que el _mouse_ produce al recorrer cada elemento/nodo del dominio de trabajo.

[Ver Video (mp4).][results-video-main]

> Nótese que éste efecto se produce también a la inversa. Posar el _mouse_ sobre una celda en los tensores de la derecha resaltará al elemento(s) y nodo(s) asociados.


![Ver Resultados (preview)][results-info]
![Ver Resultados (preview)][results-summary]

### Modelo de Elasticidad

PAn pan pan

### Modelo de Transporte de Calor

PAn pan pan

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