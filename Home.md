# Proyecto
El proyecto es una aplicación web que funciona para la creación y resolución de cuestionarios, siendo "Quiz" y "Results" los dominios principales.
Estos son guardados en una base de datos mongoDB que permite la lectura y escritura de estos a través de una APIs RESTful.

El dominio "Quiz" permite obtenerlos para mostrárselos al usuario y crearlos para ampliar la cantidad de estos, siendo esto lo posible para la persona con el rol de "ADMIN", desarrollado a traves de spring security.
El dominio Results permite enviar las respuestas por el método post y guardarlos para consultarlos mas tarde con el id asignando.

[Model](https://github.com/marcph94/Quiz/wiki/Model)
[Dominios](https://github.com/marcph94/Quiz/wiki/Dominios)