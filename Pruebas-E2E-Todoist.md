Para la parte web hemos decidido utilizar Cypress para la ejecución de pruebas E2E a nivel de sistema. Para este propósito se tomo el siguiente camino: 

1. Descarga de cypress para pc MAC.
2. Crear un conjunto de pruebas con escenarios contemplados después de realizar las pruebas exploratorias.
Los escenarios que se van a correr son 10 los cuales se enuncian a continuación:

* Login
* Registro
* Crear tarea
* Editar tarea
* Eliminar tarea
* Completar tarea
* Crear subtarea
* Editar subtarea
* Eliminar subtarea
* Completar subtarea

3. Ejecutar el script y obtener los resultados.
A continuación relaciono unas imágenes y videos que demuestran la ejecución de los escenarios ejecutados:

[Click video login.](https://drive.google.com/file/d/14ies3geKMYomGvFZK6RfdT5CuE9klMEp/view?usp=sharing)

![gif-E2E-TODOIST](https://github.com/jprietouniandes/parcial1_practico/blob/master/imagenes/loginTestTodoist.gif)

[Click aqui video funcionalidades core.](https://drive.google.com/file/d/1R1BevSLIgQGnD6DbGyCoKqoStMlef25N/view?usp=sharing)

![gif-E2E-TODOIST2](https://github.com/jprietouniandes/parcial1_practico/blob/master/imagenes/coresTasksTodoist.gif)

4. El script desarrollado para funcionalidades core es el que esta a continuación, los demas scripts estan en el repositorio (createuserTodoist.js y loginTodoist.js):

   
       `describe('todoist E2E testing', function () {

        before(() => {
          cy.visit('https://todoist.com/')
        });`

       it('Login successful', function () {
         login()
        })

       it('addTask successful', function () {
         addTask()
        })

       it('editTask successful', function () {
         editTask()
       })

       it('addsubtask successful', function () {
         addSubTask()
       })

       it('edit subtask successful', function () {
         editSubTask()
       })

       it('delete subtask successful', function () {
        deleteSubTask()
       })

       it('Complete subtask successful', function () {
       completeSubTask()
       })

       it('Complete task successful', function () {
       completeTask()
       })

       })

       function login() {
        cy.wait(3000)
        cy.contains('Login').click()
        cy.wait(2000)
        //Lineas nuevas  
        cy.get('#email').click().type("am.espinosa11@uniandes.edu.co")
        cy.wait(2000)
        cy.get('#password').click().type("test123*")
        cy.wait(2000)
        cy.get('button').contains('Log in').click()
       }
       function addTask() {
        cy.wait(4000)
        cy.get('.agenda_add_task > .action').click()
        cy.get('.DraftEditor-root').click().type("Leer")
        cy.contains('Añadir tarea').click()
       }
       function editTask() {
        cy.wait(3000)
        cy.get('.task_item_content_text').eq(0).click()
        cy.get('.public-DraftStyleDefault-block').click().clear()
        cy.get('.DraftEditor-root').click().type("Escribir")
        cy.contains('Guardar').click()
       }
       function addSubTask() {
        cy.wait(2000)
        cy.get('.task_item_actions > .task_info > .form_action_icon').eq(0).click()
        cy.wait(2000)
        cy.get('.plus_add_button').click()
        cy.get('.DraftEditor-root').click().type("Escribir en ingles")
        cy.get('.item_editor_submit').click()
       }
       function editSubTask() {
        cy.wait(2000)
        cy.get('.task_list_item__content').eq(0).click()
        cy.get('.public-DraftStyleDefault-block').click().clear()
        cy.wait(2000)
        cy.get('.DraftEditor-root').click().type("Escribir en frances")
        cy.wait(2000)
        cy.contains('Guardar').click()
       }
       function deleteSubTask() {
        cy.wait(2000)
        cy.get('.task_list_item__actions > [data-testid=more_menu]').eq(0).click()
        cy.get('.danger_menu').click()
        cy.wait(2000)
        cy.get('.ist_button_red').click()
       }
       function completeSubTask() {
        cy.wait(2000)
        cy.get('.task_list_item > .item_checkbox').eq(0).click()
        cy.get('.icon_close').click()
       }
       function completeTask() {
        cy.wait(2000)
        cy.get('.ist_checkbox').eq(0).click()
       }

**Resultados**

Las pruebas E2E sobre la aplicación web nos han dado resultados interesantes aunque bastante anormales en cuanto al tema de la creación de usuario. Para la prueba de login ocasionalmente sale **CSRF tokens mismatch**, lo que nos indica que no es un error controlado cuando falta alguno de los campos para el login, lo cual se evidencia en el video del apartado 3 de esta página. Con respecto al cambio de estado de finalizado de una subtarea/ tarea y volver al estado de no finalizada, se duplica la subtarea/ tarea y no deja modificar una de las dos copias, lo anterior visto desde las pruebas exploratorias. Finalmente para el tema de la creación de usuario experimentamos problemas de primera mano en el chrome del MAC, el reporte nos dice que hay excepciones no controladas que son evidentes en la consola del navegador trabajando de manera normal, por lo cual el script creado no funciono para el google chrome del MAC, a continuación se encuentran unas imágenes que describen el comportamiento inesperado de la página web al ejecutar el script de creación de usuario. 

### Error en script

![png-createUser-error](https://github.com/jprietouniandes/parcial1_practico/blob/master/imagenes/createUserError1.png)

### Consola en condiciones normales de la página web en creación de usuario

![png-createuser-error](https://github.com/jprietouniandes/parcial1_practico/blob/master/imagenes/createuserError2.png)

La tarea de montaje de scripts ha sido exitosa y efectiva para nuestro proceso con la página web, pero para llevar a cabo unas pruebas mas elaboradas como pruebas de aceptación se necesita mucho mas tiempo y elaboración acertada de scripts, en nuestro caso al hacer pruebas de sistema, el objetivo se cumplió probando funcionalidades core.

