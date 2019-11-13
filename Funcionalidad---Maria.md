## Crear un archivo .java por cada clase en el diagrama  
### Pull Request 
[Pull request con Funcionalidad](https://github.com/JavierRozas/Trabajo-Ingenieria-de-Software/pull/6)

### Descripción de la funcionalidad  
Luego de indicar que se desea crear el código partiendo desde el diagrama. Generar un archivo por cada clase en el diagrama y guardarlo en una carpeta con el nombre del Diagrama de clases. Cada archivo tendrá el formato siguiente formato mostrando sus atributos y métodos.

    public class _nombre de clase_ {
        private tipo atributo;
        private tipo atributo;

        public tipo metodo(parametros...){

        }
        private tipo metodo(parametros...){

        }
    }

Los atributos siempre serán privados y los métodos serán públicos o privados dependiendo si cuentan con un + o - al principio en el diagrama.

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
Se han creado las siguiente clases:
<br />
![Captura de Pantalla 2019-11-13 a la(s) 13 33 13](https://user-images.githubusercontent.com/16924758/68792502-71b72b00-0619-11ea-8ed6-a001f66bf85f.png)
<br />
El botón que se agrego para crear las clases es el siguiente:
<br />
![Captura de Pantalla 2019-11-13 a la(s) 13 33 28](https://user-images.githubusercontent.com/16924758/68792518-7845a280-0619-11ea-8711-85bcae4184af.png)
<br />
Al hacer clic se crean los archivos .java en la misma carpeta donde se ejecuta el código. Estos 5 archivos se han creado 
<br />
![Captura de Pantalla 2019-11-13 a la(s) 13 33 00](https://user-images.githubusercontent.com/16924758/68792484-695ef000-0619-11ea-9420-69394b77b6d8.png)

***
Los códigos creados son los siguientes:</br>
**Book.java**
```
public class Book{
	private String name ;
	private double price ;

	public String getName() {

	}
	public void setName(String name) {

	}
	public void setPrice(double price) {

	}
	public double getPrice() {

	}

};
```

**Example.java**
```
public class Example{
	private Type attribute ;

	private void privado() {

	}
	public int publico() {

	}

};
```

**Shape.java**
```
public class Shape{
	private String color ;

	public double getArea() {

	}
	public String toString() {

	}

};
```
**Person.java**
```
public class Person{
	private String name ;
	private int edad ;

	public String getName() {

	}
	public int getEdad() {

	}
	private void getOlder() {

	}

};
```
**My Class.java**
```
public class My_Class{
	private Type attribute ;

	public int method(int n) {

	}
	public void example(Shape s) {

	}

};
```

### Algunas limitaciones en la funcionalidad
- Solo funciona con nuevas clases creadas no con archivos creados anteriormente.
- No se a probado cuando se eliminan las clases, no se maneja ese caso.
- No se validan casos de archivos previamente existentes.
- Si no se sigue el formato en la creación del diagrama pueden ocurrir errores.