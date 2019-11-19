# Informe Tarea 3

Nombre: Abraham Alvarez Crespo
TIU: U201712106
**@AbrahamG20**

Nombre: Arian Manuel Yturrizaga Aguirre
TIU: U201716372
**@arian10y**

Nombre: Javier Rozas Acurio
TIU: U201711814
**@JavierRozas**

Lopez Gonzalez, Maria Isabel		
TIU: u201724423
**@milg15**

Pereira Jacobs, Diego Andre
TIU: u201723546
**@notFrost**


**Proyecto: Mantenimiento y Extensión de TinyUML**
**Fecha: 27/10/2019**

## 1. Solicitud de cambio
Se requiere instaurar una nueva funcionalidad al software TinyUML, el software debe ser capaz de componer un diagrama a partir de una clase que se le brinde. Para ello se deberá:
* A partir de un diagrama crear las clases presentadas en el programa con sus métodos y atributos.
* Agregar un botón que permita la inserción de una clase.
* Reconocer nombres de funciones y variables de la clase insertada y transcribirlas estructuradas en forma de diagrama.
* Reconocer conexiones que tengan las diferentes clases entre sí para representar la estructura jerárquica del diagrama.

## 2. Ubicación de concepto
Tras investigar el proyecto, se decidió emplear primero el método de invocación a la función “Jerarquía”, a su vez se depuró en Spring Tools Suite, esto se hizo para poder localizar las clases trascendentales y tras esto incorporar un diagrama en el software, el cual es de suma importancia para la funcionalidad que se implementará. JRipples fue una herramienta útil para estudiar la relación que las clases tenían entre sí dándonos la habilidad de manualmente explorar el proyecto.

![](https://github.com/JavierRozas/Trabajo-Ingenieria-de-Software/blob/master/1.png)

## 3. Análisis de Impacto
Dado que la solicitud es puntualmente la adición de una función específica, se predijo una creación puntual, es decir, una implementación localizada con lo que se espera que tenga un impacto moderado.

![](https://github.com/JavierRozas/Trabajo-Ingenieria-de-Software/blob/master/2.png)

## 4. Prefactoring
Para la implementación del requerimiento solicitado se debe, en primer lugar, localizar los archivos que controlen conceptos claves relacionados. En este caso, se indaga en el programa por el código encargado de:  
* Administrar los botones que se muestran en la interfaz
* Implementar funcionalidad a los botones creados.

Las características antes mencionadas están parcialmente identificadas tras el proceso de búsqueda del concepto. 
Para poder implementar la solución, se requiere de la inserción de un nuevo botón al toolbar de la aplicación, este tendrá la funcionalidad de poder analizar cualquier objeto y relaciones que estén presente en el área de trabajo de la aplicación, tras este análisis se nos retornará un archivo de formato “.txt” que contenga el código del elemento de diagrama previamente analizado; esto nos será útil para poder exportar nuestro diagrama en cualquier aplicación que sea de UML.

## 5. El proceso de aprendizaje
En el siguiente diagrama se ilustran las clases revisadas y relacionadas a la solicitud en estudio. Se ha seguido la siguiente nomenclatura: Negro para clases no revisadas pero importantes, Azul para clases identificadas y estudiadas, Rojo para clases modificadas y Verde para las clases que se proyectan a agregar.

![](https://github.com/JavierRozas/Trabajo-Ingenieria-de-Software/blob/master/3.png)

El diagrama anterior representa el modelo predicho para las modificaciones e incluye relaciones reales entre clases del sistema.

## 6. Actualización
La adición de la nueva funcionalidad se tiene, por lo menos, tres partes: la declaración de un nuevo tipo de botón el cual se mostrará en la interfaz de la aplicación, la implementación de la funcionalidad que se requiere y finalmente la generación de un archivo de texto que contenga el código del diagrama para que este pueda ser exportado; para la declaración del nuevo botón se necesitará la creación de un nuevo ícono y brindar la ruta en el que este se encuentre, además de habilitarlo para que pueda ser llamado por las funciones previamente declaradas.

* Para permitir que el botón se muestre y se le puedan implementar funciones se modificó la clase EditorCommandDispatcher en la cual se insertó dentro de la clase initSelectorMap un nuevo SelectorMap con la función put, este SelectorMap fue nombrado como “CODE”, tras esto se podrá trabajar con nuestro nuevo botón.
![](https://github.com/JavierRozas/Trabajo-Ingenieria-de-Software/blob/master/4.png)

* Para la declaración de un nuevo botón dentro de la gama de botones que presentaba el proyecto se intervino en la clase ItemLoader; en primer lugar declaramos el tipo de ícono “CODE” dentro de la clase IconType, posteriormente se suministró la ruta en dónde se encuentra el ícono del nuevo botón con la función “put” para que se pueda trabajar con este ícono en la clase StaticStructureEditorToolbarManager, tras este paso nuestro botón creado en el paso anterior ya puede ser mostrado mediante su propio ícono.
![](https://github.com/JavierRozas/Trabajo-Ingenieria-de-Software/blob/master/5.png)

* Para la adición de un nuevo botón en la interfaz de nuestra aplicación se intervino en la clase StaticStructureEditorToolbarManager y por medio de la función createToggleButton se creó el botón que ejecutará la funcionalidad que posteriormente se implementará; luego de esto se hizo un llamado a la función add para que el botón pueda ser mostrado en el toolbar de la interfaz.
![](https://github.com/JavierRozas/Trabajo-Ingenieria-de-Software/blob/master/6.png)

## 7. Postfactoring
Descripción de la funcionalidad
Luego de indicar que se desea crear el código partiendo desde el diagrama. Generar un archivo por cada clase en el diagrama y guardarlo en una carpeta con el nombre del Diagrama de clases. Cada archivo tendrá el formato siguiente formato mostrando sus atributos y métodos.

_public class _nombre de clase_ {_
    _private tipo atributo;_
    _private tipo atributo;_
    _public tipo metodo(parametros...){_
    _}_
    _private tipo metodo(parametros...){_
    _}_
_}_

Los atributos siempre serán privados y los métodos serán públicos o privados dependiendo si cuentan con un + o - al principio en el diagrama.

Principales clases afectadas
* AddNodeCommand.java: Se agregó la variable classParent para almacenar las clases a medida que se van creando en el diagrama.
* CreationHandler.java: Se agrego a la función mousePressed() la variable classParent para luego ser enviada como parámetro a la función AddNodeCommand()
* DiagramEditor.java: Classparent se crea para almacenar las clases en una lista. Se creo la función getClassParent() que retorna esta variable.
* ClassElement.java: Se agregaron dos métodos getAttributes() y getMethods() para poder retornar los atributos y métodos en una clase
* MenuManager.java: Se agrega la opción en el menú para poder crear estos archivos.
* AppFrame.java: Se agrego el metodo createJava() para permitir crear un .java desde una clase existente. No maneja errores solo asume que está en el formato correcto. También se modificó initSelectorMap() para que se muestre en el menú la opción de crear este archivo.

Archivo modificado
* tinyuml-captions.properties: Se agrega el texto que se mostrará en el menú

Muestra de la implementación

Se han creado las siguiente clases:
![](https://github.com/JavierRozas/Trabajo-Ingenieria-de-Software/blob/master/07.png)

El botón que se agregó para crear las clases es el siguiente:
![](https://github.com/JavierRozas/Trabajo-Ingenieria-de-Software/blob/master/08.png)

Al hacer clic se crean los archivos .java en la misma carpeta donde se ejecuta el código. Estos 5 archivos se han creado

![](https://github.com/JavierRozas/Trabajo-Ingenieria-de-Software/blob/master/09.png)



Los códigos creados son los siguientes: Book.java

_public class Book{_
	_private String name ;_
	_private double price ;_
	_public String getName() { }_
	_public void setName(String name) { }_
	_public void setPrice(double price) { }_
	_public double getPrice() { }_
_};_

Example.java

_public class Example{_
	_private Type attribute ;_
	_private void privado() { }_
	_public int publico() { }_
_};_

Shape.java

_public class Shape{_
	_private String color ;_
	_public double getArea() { }_
	_public String toString() { }_
_};_

Person.java

_public class Person{_
	_private String name ;_
	_private int edad ;_
        _public String getName() { }_
	_public int getEdad() { }_
	_private void getOlder() { }_
_};_

My Class.java

_public class My_Class{_
	_private Type attribute ;_
	_public int method(int n) { }_
	_public void example(Shape s) { }_
_};_

Algunas limitaciones en la funcionalidad
* Solo funciona con nuevas clases creadas no con archivos creados anteriormente.
* No se a probado cuando se eliminan las clases, no se maneja ese caso.
* No se validan casos de archivos previamente existentes.
* Si no se sigue el formato en la creación del diagrama pueden ocurrir errores.

## 8. Conclusión
Para implementar esta funcionalidad nos enfocamos en agregar cuatro partes importantes al programa: El botón que permite que ocurra la funcionalidad, la solicitud del archivo, la creación de archivos y la creación de clases. Para ello se modificaron las clases encargadas de en diseñar el menú y se le agregaron nuevas características que permiten realizar estas nuevas funcionalidades. 
Primero, la implementación de las funciones que permiten crear el archivo .java a partir de un diagrama se logró completar exitosamente. Esto gracias a la evaluación y uso de distintas clases preexistentes en el sistema (AppFrame, MenuManager, AddNodeCommmand, entre otras). Dentro de estas clases se agregaron pequeñas funciones que permiten almacenar cada una de las clases creadas y luego de llamar al trigger en el programa crear un archivo .java siguiendo una plantilla para cada una de las clases.
Segundo, se logró implementar, de manera básica, la creación de una clase, en el diagrama, a partir de un archivo .java o .class. No se cuenta con la funcionalidad completa, pues, no se evalúa el contenido del archivo ya que debido a la limitante del tiempo no se logró evaluar y validar cada caso posible al momento de extraer los atributos y métodos de la clase.

## 9. Fuentes
Se utilizó la última versión de la documentación de:
* Java 
* TinyUML
