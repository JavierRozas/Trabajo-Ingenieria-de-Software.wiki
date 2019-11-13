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
●	Agregar un botón que permita la inserción de una clase.
●	Reconocer nombres de funciones y variables de la clase insertada y transcribirlas estructuradas en forma de diagrama.
●	Reconocer conexiones que tengan las diferentes clases entre sí para representar la estructura jerárquica del diagrama.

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
