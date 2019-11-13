## Crear una clase con el nombre del archivo .java o .class 
### Pull Request 
[Pull request con Funcionalidad](https://github.com/JavierRozas/Trabajo-Ingenieria-de-Software/pull/7)

### Descripción de la funcionalidad  
El programa debera permitir subir un archivo y verificar que es valido .java o .class y luego creara una clase vacía con el nombre del archivo.

### Principales clases afectadas
* `AddNodeCommand.java`: Se agrego la variable classParent para almacenar las clases a medida que se van creando en el diagrama.
* `CreationHandler.java`: Se agrego a la función mousePressed() la variable classParent para luego ser enviada como parámetro a la función AddNodeCommand()
* `DiagramEditor.java`: Classparent se crea para almacenar las clases en una lista. Se creo la función getClassParent() que retorna esta variable.
* `ClassElement.java`: Se agregaron dos métodos getAttributes() y getMethods() para poder retornar los atributos y metodos en una clase
* `MenuManager.java`: Se agrega la opción en el menu para poder crear estos archivos.
* `AppFrame.java`: Se agrego el metodo createJava() para permitir crear un .java desde una clase existente. No maneja errores solo asume que esta en el fomato correcto. Tabien se modifico initSelectorMap() para que se muestre en el menu la opción de crear este archivo.

**Archivo modificado**
* `tinyuml-captions.properties`: Se agrega el texto que se mostrara en el menu

### Muestra de la implementación 
Resuelto por fixed #7 
*Ejemplo de uso*
<br />Se selecciona la opción de crear una clase desde un archivo de java
<br />![Captura de Pantalla 2019-11-13 a la(s) 17 47 36](https://user-images.githubusercontent.com/38121350/68810832-2ca4f000-063d-11ea-928e-a59ced3a2449.png)
<br />Se abre el selector de archivo y da la opción de ser tipo .java o tipo .class
<br />![Captura de Pantalla 2019-11-13 a la(s) 17 48 05](https://user-images.githubusercontent.com/38121350/68810835-2f9fe080-063d-11ea-9332-1e82a5c152bb.png)
<br />Se crea la clase en la parte superior del diagrama con el nombre del archivo
<br />![Captura de Pantalla 2019-11-13 a la(s) 17 48 15](https://user-images.githubusercontent.com/38121350/68810839-32023a80-063d-11ea-8de5-81d2582f8e8b.png)

_Caso especial_<br />
Si el nombre del archivo tiene espacios, se colocaran "_" en lugar de los espacios
</br>
![Captura de Pantalla 2019-11-13 a la(s) 17 50 35](https://user-images.githubusercontent.com/38121350/68810906-6544c980-063d-11ea-9a69-0741c4e2c03c.png)
![Captura de Pantalla 2019-11-13 a la(s) 17 50 53](https://user-images.githubusercontent.com/38121350/68810928-6e359b00-063d-11ea-9696-a111c9562231.png)

### Algunas limitaciones conocidas en la funcionalidad
- No se validan los archivos completamente, solo subir .java y .class
- La posición por defecto aparece en la parte superior fuera del cuadro del diagrama
- Se ignora el contenido del archivo.

## Conclusión