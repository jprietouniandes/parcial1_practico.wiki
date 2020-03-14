Para la parte móvil hemos decidido utilizar Calabash para la ejecución de pruebas BDT. Para este propósito se tomo el siguiente camino: 

1. Instalar Ruby y las gemas necesarias para la ejecución de Calabash en el PC MAC.
2. Crear un conjunto de pruebas con escenarios contemplados después de comparar manualmente las aplicaciones.
Los escenarios que se van a correr son 11 dentro de los cuales se contemplan los **10 defectos** que se buscaban detectar dentro de la aplicación modificada, adicionalmente vimos detalles que pueden ser detectados con **VRT** pero la implementación tomaría mas tiempo del estimado para poder entregar todo automatizado, por lo cual vamos a enumerar los escenarios que se probaron en la aplicación para encontrar los defectos en su comportamiento con respecto a la aplicación base.
* Cambiar tema de la aplicación.
* Encontrar las diferencias visuales en los textos de la página de bienvenida (Subredits suscritos)
* Verificar flujo del botón de cuentas.
* Verificar funcionamiento del botón novedades en la funcionalidad de preferencias.
* Verificar funcionamiento del botón de cambia la apariencia en preferencias.
* Verificar funcionamiento del botón que cambia el color de la barra de navegación.
* Verificar funcionamiento del botón que cambia el idioma de la aplicación.
* Verificar funcionamiento del botón que oculta barra de estado de Android.
* Verificar funcionamiento del botón que muestra la barra de herramientas al fondo de la aplicación y no al inicio como esta por defecto.
* Restablecer funcionamiento del botón que oculta barra de estado de Android.
* Restablecer aplicación a español.
3. Ejecutar el script y obtener los resultados.
A continuación relaciono unas imágenes y videos que demuestran la ejecución de los escenarios ejecutados:

Escenarios en APK base:

[Click aqui para descargar directamente el video.](https://github.com/NATHA1096/titans/blob/master/images/habiticaAndroid/monkeytest-habiticaMovil.mp4)

![gif-E2E-redreaderBase](https://github.com/NATHA1096/titans/blob/master/images/habiticaAndroid/monkeyTest-habiticaMovil.gif)

Escenarios en APK modificada:

[Click aqui para descargar directamente el video.](https://github.com/NATHA1096/titans/blob/master/images/habiticaAndroid/monkeytest-habiticaMovil.mp4)

![gif-randomtest-redreaderModificado](https://github.com/NATHA1096/titans/blob/master/images/habiticaAndroid/monkeyTest-habiticaMovil.gif)

4. El script desarrollado es el siguiente:

`Feature: Encontrar 10 errores en ReadReader` 

    Scenario: Encontar los temas de la aplicación

     Given I wait to see "RedReader"
     When I click on screen 95% from the left and 10% from the top
     When I click on screen 95% from the left and 10% from the top
     And I press "Temas"
     Then I should see "Rojo"

    Scenario: Encontar Subreddits suscritos en página de bienvenida

     Given I wait to see "RedReader"
     And I press "Cerrar"
     Then I should see "Subreddits suscritos"

    Scenario: Verificar funcionamiento del boton cuentas

     Given I wait to see "RedReader"
     When I click on screen 95% from the left and 10% from the top
     And I press "Cuentas"
     Then I should see "Cuentas de Reddit"

    Scenario: Verificar funcionamiento del boton novedades en la funcionalidad de preferencias

     Given I wait to see "RedReader"
     When I click on screen 95% from the left and 10% from the top
     And I press "Preferencias"
     And I press "Acerca de"
     And I press "Novedades"
     Then I should see "Fix"

    Scenario: Verificar funcionamiento del boton de cambio de apariencia en preferencias

     Given I wait to see "RedReader"
     When I click on screen 95% from the left and 10% from the top
     And I press "Preferencias"
     And I press "Apariencia"
     And I click on screen 10% from the left and 35% from the top
     And I press "Verde"
     And I click on screen 10% from the left and 10% from the top
     And I click on screen 10% from the left and 10% from the top
     Then I should see "Página principal"

    Scenario: Verificar funcionamiento del boton que cambia el color de la barra de navegacion

     Given I wait to see "RedReader"
     When I click on screen 95% from the left and 10% from the top
     And I press "Preferencias"
     And I press "Apariencia"
     And I press "Color de la barra de navegación"
     And I press "Primario (claro)"
     And I click on screen 10% from the left and 10% from the top
     And I click on screen 10% from the left and 10% from the top
     Then I should see "Página principal"

    Scenario: Verificar funcionamiento del boton que cambia el idioma de la aplicacion

      Given I wait to see "RedReader"
      When I click on screen 95% from the left and 10% from the top
      And I press "Preferencias"
      And I press "Apariencia"
      And I press "Idioma"
      And I press "English"
      And I click on screen 10% from the left and 10% from the top
      And I click on screen 10% from the left and 10% from the top
      Then I should see "Front Page"

    Scenario: Restablecer aplicación a español

       Given I wait to see "RedReader"
       When I click on screen 95% from the left and 5% from the top
       And I press "Settings"
       And I press "Appearance"
       And I press "Language"
       And I press "Español"
       And I click on screen 10% from the left and 10% from the top
       And I click on screen 10% from the left and 10% from the top
       Then I should see "Página principal"

    Scenario: Verificar funcionamiento del boton que oculta barra de estado de Android

       Given I wait to see "RedReader"
       When I click on screen 95% from the left and 10% from the top
       And I press "Preferencias"
       And I press "Apariencia"
       And I press "Ocultar la barra de estado de Android"
       And I click on screen 10% from the left and 10% from the top
       And I click on screen 10% from the left and 10% from the top
       Then I should see "Página principal"

    Scenario: Restablecer funcionamiento del boton que oculta barra de estado de Android

       Given I wait to see "RedReader"
       When I click on screen 95% from the left and 5% from the top
       And I press "Preferencias"
       And I press "Apariencia"
       And I press "Ocultar la barra de estado de Android"
       And I click on screen 10% from the left and 10% from the top
       And I click on screen 10% from the left and 10% from the top
       Then I should see "Página principal"

    Scenario: Verificar funcionamiento del boton que muestra la barra de herramientas al fondo de la aplicacion y no al inicio como esta por defecto

       Given I wait to see "RedReader"
       When I click on screen 95% from the left and 10% from the top
       And I press "Preferencias"
       And I press "Apariencia"
       And I press "Show Toolbar at Bottom"
       And I click on screen 10% from the left and 10% from the top
       And I click on screen 10% from the left and 10% from the top
       Then I should see "Página principal"

**Resultados**

Se ejecutaron las pruebas aleatorias durante un periodo de apróximadamente 18 horas. Durante este periodo se encontraron 526 errores en los mutantes. Los reportes individuales que indican el mutante que falló, la semilla que generó el error de ejecución y el log de error de la ejecución pueden encontrarse en el archivo reports.zip de la carpeta random.

Las pruebas BDD y el VRT sobre los screenshots de los mutantes que habían sido ejecutados se llevaron a cabo durante un periodo de aproximadamente 5 horas. Durante este periodo de tiempo se pudieron ejecutar las pruebas BDD hasta el mutante 412. Durante este tiempo 34 mutantes reportaron errores, estos reportes que incluyen la descripción del fallo de la prueba según Calabash, pueden encontrarse en el archivo bdt-reports.zip. También durante este periodo de tiempo, pocos mutantes reportaron errores de VRT con las pruebas realizadas. Los screenshots que reportaron una diferencia mayor al 10% con VRT pueden encontrarse en la carpeta bdt/vrt-errors.

