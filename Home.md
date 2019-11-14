# Informe Tarea 3

Nombre: Abraham Alvarez Crespo
TIU: U201712106

Nombre: Arian Manuel Yturrizaga Aguirre
TIU: U201716372

Nombre: Javier Rozas Acurio
TIU: U201711814

Lopez Gonzalez, Maria Isabel		
TIU: u201724423

Pereira Jacobs, Diego Andre
TIU: u201723546


Proyecto: Mantenimiento y Extensión de TinyUML
Fecha: 27/10/2019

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



## 8. Conclusión

## 9. Fuentes
Se utilizó la última versión de la documentación de:
* Java 
* TinyUML