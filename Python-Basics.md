 :octocat: 
 :earth_americas:
![](1.png)

# Welcome to the DataSciencePython wiki!

![](https://www.google.com.co/url?sa=i&source=images&cd=&ved=2ahUKEwjH49-l3aDjAhVFmlkKHV3wDUIQjRx6BAgBEAU&url=https%3A%2F%2Fwww.facebook.com%2Ffreyathefox%2F&psig=AOvVaw3nKt_j9grP1nkIwrRCBGbG&ust=1562517458853135)

# Python Basics

## ¿Que es python?
Es un lenguaje de programación que tiene como filosofía que su sintaxis sea sencilla y cercana al lenguaje natural. 

## Algunos datos sobre Python
 * Python fue creado a finales de los ochenta por Guido van Rossum
 * Posee una licencia de codigo abierto denominada Python Software Foundation License.
 * sistema operativo; es multiplataforma.
 * su nombre proviene Los Monty Python, un grupo británico de humoristas de los años 1960 y 1970 en Inglaterra.
 * la extensión de un archivo en python es .py

##  Generalidades.
* estas notas de python son especificas para ciencia de datos.

**¿Que aprenderá?**
* Almacenamiento de datos (Store Data).
* Manipulación de datos   (Manipulate data).
* Herramientas para Análisis de datos. (tools data analysis)

**Ipython Shell**

**Concepto de shell**: 
  En informática un Shell es una pantalla(interfaz) que interpreta comandos.
  Dependiendo del tipo de interfaz que empleen, los shells pueden ser:

 * >De líneas texto (CLI, Command-Line Interface, interfaz de línea de comandos).
 * >Gráficos (GUI, Graphical User Interface, interfaz gráfica de usuario).

**IPython** 

* es un shell interactivo que añade funcionalidades extra al modo interactivo incluido con Python, como resaltado de líneas y errores mediante colores


## Operaciones Matemàticas
* Addition: + 
* Substraction: -
* Multiplication: * 
* Division: / 
* Exponents: ** 
* Modulo: % modulo es lo que queda de la division 
`example`

Comments: # 

## Resumen de variables.
**Variables:** Una variable es un nombre que se refiere a un valor.

* _Asignación de variable:_ se hace con el símbolo #
```css
# Este es un ejemplo de un comentario
```                       
* _Case sensitive:_ Significa que Python Distingue mayúsculas y minúsculas para el nombre de una variable.
 > lo anterior significa que x es diferente de X 
 > Si asumimos un valor para x (x minúscula) y luego llamamos X (x mayúscula), veremos el siguiente mensaje de error:

```css
>>>x=2
>>>X
Traceback (most recent call last):
       File "<pyshell#1>", line 1, in <module>
           X
       NameError: name 'X' is not defined 
```   

* Para saber el tipo de variable: type() 

## Tipos de datos.

* Strings: es texto que va entre " " ó ' '  
  El simbolo + une dos strings

* int: Número entero con precisión fija. ejemplo: 42

* float: Los números con un punto decimal ejemplo: 3.1416
 
* Boolean: True o False  

## Type Conversion.
   Se usan funciones

* convertir a string: Str() 
* Convertir a int:    int() 
* Convertir a float:  float() 
* Convertir a bool:   bool() 
 
