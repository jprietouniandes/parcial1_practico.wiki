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

[Click aqui para descargar directamente el video.](https://drive.google.com/file/d/1ew-x9c_BE8UcWPWqd87Vb8NKqqaFRju-/view?usp=sharing)

![gif-E2E-redreaderBase](https://github.com/jprietouniandes/parcial1_practico/blob/master/imagenes/apk_original.gif)

Escenarios en APK modificada:

[Click aqui para descargar directamente el video.](https://drive.google.com/file/d/1hnuZBGTqbqjJKSDbVEuagjUbkb_rNI3m/view?usp=sharing)

![gif-randomtest-redreaderModificado](https://github.com/jprietouniandes/parcial1_practico/blob/master/imagenes/apk_modificada.gif)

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

    Scenario: Restablecer funcionamiento del botón que oculta barra de estado de Android

       Given I wait to see "RedReader"
       When I click on screen 95% from the left and 5% from the top
       And I press "Preferencias"
       And I press "Apariencia"
       And I press "Ocultar la barra de estado de Android"
       And I click on screen 10% from the left and 10% from the top
       And I click on screen 10% from the left and 10% from the top
       Then I should see "Página principal"

    Scenario: Verificar funcionamiento del botón que muestra la barra de herramientas al fondo de la aplicación y no al inicio como esta por defecto

       Given I wait to see "RedReader"
       When I click on screen 95% from the left and 10% from the top
       And I press "Preferencias"
       And I press "Apariencia"
       And I press "Show Toolbar at Bottom"
       And I click on screen 10% from the left and 10% from the top
       And I click on screen 10% from the left and 10% from the top
       Then I should see "Página principal"

**Resultados**

Las pruebas E2E sobre la aplicación nos han dado resultados bastante efectivos ya que nos simplifica la lógica de pruebas teniendo en cuenta que hay casos que se deben cumplir con respecto al comportamientos que no estan presentes teniendo en cuenta la aplicación base, estas pruebas se han tomado como pruebas de regresión en las cuales también encontramos detalles de colores en la pantalla como lo muestra la siguiente foto. 

![pbg-vrt-redreader](https://github.com/jprietouniandes/parcial1_practico/blob/master/imagenes/vrtApk.png)

El proceso de montaje de scripts ha sido exitoso y efectivo para nuestro proceso con la aplicación, pero debe quedar mas abierto para poder reutilizarlo en casos similares.

