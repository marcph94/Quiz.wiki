# Rest Controller
* /api/v1/quiz Se encarga de enviar las preguntas de una en una a medida que el usuario responde.
* /api/v1/addQuiz Permite al "ADMIN" a traves de post guardar en mongodb nuevos cuestionarios.
* /api/v1/results Envia las respuestas seleccionadas por el usuario a mongodb para poder accceder a sus resultado posteriormente.
# Web Controller
 Se encarga de devolver la vista pedida por el usuario.
* /quizzes
* /quiz
* /addQuiz
* /login
* /results
# Service
Se conecta entre los controladores y los repositorios, en este caso disponemos de dos QuizService.java y ResultService.java
# Repository 
Esta capa se conecta con una base de datos documental mongoDB obteniendo la configuraccion a traves de application.properties
# Model
Define la estructura de datos llamada en este proyecto data, contiene las clases Question, Quiz y Results