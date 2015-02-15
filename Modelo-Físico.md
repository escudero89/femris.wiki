![Selección del Modelo Físico (preview)][model-image]

***

| Parte de la interfaz | Para qué se utiliza |
| -------------------- | ------------------- |
| Modelo Físico  | Ofrece las opciones de selección del modelo físico a utilizar. Entre ellas, "_transporte de calor_", "_tensión plana_" y "_deformación plana_".
| Etapa Actual | Este recuadro muestra cual es la etapa en la que se encuentra actualmente el usuario en la interfaz (señalizado en <span style="color:#5cb85c;"><strong>verde</strong></span>), y en cual es la que se encuentra actualmente el _Caso de Estudio_ (con una marca <span style="color:#5bc0de;"><strong>celeste</strong></span> en su parte superior).
| Ayuda Rápida | Una breve descripción de ayuda sobre la pantalla en la que se encuentra actualmente el usuario.
| Botón Ayuda Online | Reedirige a esta guía.
| Botón BROWSER  | Abre el contenido que muestra la interfaz actualmente en el navegador web por defecto del usuario.
| Botón Vista General | Retorna a la pantalla de [[Selección de Etapa]].
| Botón Guardar y Continuar | Guarda la selección elegida y pasa a la siguiente etapa, [[Dominio]].
| Barra de menús | Use la barra de menús para realizar tareas de gestión de _Casos de Estudio_, para acceder a opciones de configuración y para trasladarse entre las pantallas principales de la aplicación.
| Barra de estado | Muestra mensajes que emite **FEMRIS** relacionados a una acción en particular o un evento de algo que acaba ocurrir. Se utiliza principalmente para retroalimentación en ciertos contextos.

# Modelos Disponibles

En esta primera etapa está la selección de un modelo físico. Entre los disponibles tenemos:

## Transporte de Calor

En el transporte o transferencia de calor existe el paso de energía térmica desde un cuerpo de mayor temperatura a otro de menor temperatura.

Se plantea entonces la resolución de la ecuación de Poisson, que expresa el comportamiento de numerosos problemas físicos, entre ellos la conducción del calor a través de un cuerpo.

## Problemas de Elasticidad

`MATfem` permite la aplicación práctica del FEM en el análisis estructural donde se cumple las hipótesis de elásticidad tales como _deformación plana_ o _tensión plana_.

<!-- - - - - - - - - - - - - - - REFERENCIAS - - - - - - - - - - - - - - -->
<!-- Images -->
[model-image]: https://raw.githubusercontent.com/wiki/escudero89/femris/guide/ce_model.png