# Pruebas exploratorias RedReader

## Descripción de la aplicación
RedReader es una aplicación de código abierto, sin publicidad, para Reddit. Creado por Redditor / u / QuantumBadger en / r / redreader. Reddit es una red de comunidades basadas en los intereses de las personas. . Para estas pruebas se va a utilizar la apk original y una apk modificada.

RedReader está construido con Gradle. Se requieren varias dependencias (y se enumeran en build.gradle), pero se manejan automáticamente si usa Gradle. Sus caraterísticas son las siguientes:

* Software gratuito y de código abierto: sin anuncios / seguimiento.
* Ligero y rápido
* Las descargas se comprimen para ahorrar ancho de banda.
* Soporte para múltiples cuentas.
* Varios temas como el modo nocturno (es decir, tema oscuro) y Holo
* Deslice las publicaciones hacia la izquierda y hacia la derecha para realizar acciones personalizables, como 
  upvote / downvote o save / hide.
* Administración avanzada de caché: almacena automáticamente versiones anteriores de publicaciones y 
  comentarios.
* Modo tableta de dos columnas (se puede usar en su teléfono, si es lo suficientemente grande)
* Preinstalación de imagen y comentarios (opcional: siempre, nunca o solo Wi-Fi).
* Visor de imágenes incorporado, visor de álbumes imgur, reproductor GIF y reproductor webm / mp4 / gifv.


## Funcionalidades 
Para comenzar con las prueba vamos a crear una cuenta y descubrir las funcionalidades de esta. A continuación, se enuncian caraterísticas exploradas en la aplicación.
 
* Creación de cuenta
* Temas
* Preferencias
* Apariencia
* Sureddits suscritos
* Buscar publicación
* Comentar publicación
* Editar subtarea
* Versiones anteriores
* Tipos de subreddit
* Enviar publicación
* Todos los subreddits

A partir de estas pruebas exploratorias fue posible encontrar los siguientes errores en comparaciones de APK:

* La opción tema de la aplicación esta cambiada con la opción cuentas.
* Se encontraron diferencias visuales en los textos de la página de bienvenida (Subreddits suscritos y color del panel superior)
* El botón de cuentas no sirve.
* El botón de novedades en preferencias no funciona.
* Las funciones que se encuentran dentro de apariencia en preferencias fallan cuando se setean nuevos valores, la aplicación se reinicia.
* Al cambiar de idioma la aplicación esta falla facilmente y se reinicia.
* Hay muchos textos que al setearse otro idioma siempre quedan en ingles.
* La aplicación muestra excepciones de conexión cuando la red es cortada, pero es un texto ilegible para el usuario.

## Funcionalidades Core:
* Creación de cuenta
* Temas de la aplicacion
* Preferencias
* página principal
* Busqueda de publicaciones
* Contestar publicaciones
* Fijar publicaciones en menu principal
* Subredits suscritos

## Flujo de pantallas principales para pruebas

![jpg-exploratorias-apk1](https://github.com/jprietouniandes/parcial1_practico/blob/master/imagenes/apkExploratorias/8.jpg)

![jpg-exploratorias-apk12](https://github.com/jprietouniandes/parcial1_practico/blob/master/imagenes/apkExploratorias/11.jpg)

![jpg-exploratorias-apk2](https://github.com/jprietouniandes/parcial1_practico/blob/master/imagenes/apkExploratorias/2.jpg)

![jpg-exploratorias-apk7](https://github.com/jprietouniandes/parcial1_practico/blob/master/imagenes/apkExploratorias/6.jpg)

![jpg-exploratorias-apk8](https://github.com/jprietouniandes/parcial1_practico/blob/master/imagenes/apkExploratorias/7.jpg)

![jpg-exploratorias-apk11](https://github.com/jprietouniandes/parcial1_practico/blob/master/imagenes/apkExploratorias/10.jpg)

![jpg-exploratorias-apk5](https://github.com/jprietouniandes/parcial1_practico/blob/master/imagenes/apkExploratorias/4.jpg)

![jpg-exploratorias-apk10](https://github.com/jprietouniandes/parcial1_practico/blob/master/imagenes/apkExploratorias/9.jpg)

![jpg-exploratorias-apk6](https://github.com/jprietouniandes/parcial1_practico/blob/master/imagenes/apkExploratorias/5.jpg)

![jpg-exploratorias-apk3](https://github.com/jprietouniandes/parcial1_practico/blob/master/imagenes/apkExploratorias/3.jpg)

