# Ejecución y resultado

Las pruebas se han ejecutado con el monkey de android, para llevar estas a cabo se han manejado 3 semillas distintas y se ha corrido por mas de 2 horas igualmente con mas de 100000 eventos. Hemos tenido un inconveniente porque encontro 3 errores pero para su replica era mas complejo, ya que android guarda el estado de la aplicación y en ese orden de ideas no era posible llegar al mismo punto ya que siempre arrancaba de forma diferente la aplicación por ello se resto importancia a la semilla, ya que no cumplio su cometido en base a este contexto. Por otra parte considero que estas pruebas son muy cuestionables de nuestra parte porque entra a escenarios que carecen de sentido en muchos casos, lo que nos da a entender que este tipo de pruebas deben ser mucho mas exhaustivas a la hora de crear las pruebas, cercar los posibles eventos y tratar de diseñarlo con data autogenerada, ya que en las pruebas que hicimos no se cercaron muchos eventos por falta de conocimiento para cercar solo los movimientos a la aplicación y a ciertos tipo de activity, el tiempo no fue suficiente para poder implementarlo. A continuación la imagen que da una muestra del proceso de pruebas:

[Click aqui para descargar directamente el video.](https://drive.google.com/file/d/14zNCPj9CeyozmmwVI5QgdVVmkIBno_SM/view?usp=sharing)

![gif-E2E-randomRedReader](https://github.com/jprietouniandes/parcial1_practico/blob/master/imagenes/monkeyParcial.gif)

Finalmente concluimos que este tipo de prueba no es la adecuada para escenarios predefinidos o de regresión.