# Taller 09
###### Nombre: Rommel Alexander Ojeda Riera
###### Tema: Clasificación frameworks de ambiente web según los lenguajes de programación

## ¿Qué es un Framework?
A framework, o software frameworkes una plataforma que proporciona una base para el **desarrollo de aplicaciones de software**. Utiliza recursos compartidos, como bibliotecas, archivos de imágenes y documentos de referencia, y los reúne en un solo paquete. Ese paquete se puede modificar para adaptarse a las necesidades específicas del proyecto. Con un marco, el desarrollador puede agregar o reemplazar funciones para dar una nueva funcionalidad a la aplicación.

![Texto alternativo opcional si no se carga la imagen](https://static.wixstatic.com/media/96edd2_7724b185c486497eac2694520001fbc7~mv2.png/v1/fill/w_512,h_301,al_c/96edd2_7724b185c486497eac2694520001fbc7~mv2.png)

> Los Frameworks permiten entregar un proyecto en menos tiempo y con un código más limpio, cuya eficacia ya ha sido comprobada.

### Características de los Frameworks

*La mayoría de las aplicaciones de software, incluidas las aplicaciones basadas en la web, tienen una serie de características o funcionalidades muy similares.*

1. Enrutamiento de URL
2. Plantillas / vistas
3. Interacción de la base de datos
4. Controles de formulario
5. Manipulación DOM
6. Solicitudes asíncronas
7. Validación de entrada
8. Gestión de usuarios
9. Gestión de sesiones

## Clasificación de los Frameworks

### Ruby
Es un lenguaje de programación de alto nivel, desarrollado por Yukihiro Matsumoto a mediados de los años noventa. Este sencillo lenguaje de programación orientado a objetos tiene una gran acojida por ofrecer una escritura dinámica y permitir reflexión sobre los objetos y las listas, sino también gracias a su recolector de basura automático.

![texto_alternativo](https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcTJillpAYPESGbhKzVWF6edfLioGahiQeIP46YwRQVCmindvrwmafI2MzG0MRj2Qe67rg&usqp=CAU)

#### Frameworks para Ruby
- Ruby on Rails

    - Es considerado como uno de los mejores frameworks ruby. Fue el lenguaje principal en el desarrollo de grandes proyectos como Twitter y ayudó a que el idioma impulsara a la comunidad. A menudo denominado Rails, Ruby on Rails es un marco de desarrollo web con una estructura de control MVC.

- Sinatra

     - Es el mejor framework ruby ​​disponible en el mercado para el desarrollo web. Sinatra es un DSL simple y fácil de usar escrito en Ruby y a menudo se usa popularmente en lugar de Ruby on Rails como marco de desarrollo web.

- Camping

     - El código fuente del marco para acampar tiene un tamaño de solo 4 KB, lo que lo convierte en el marco Ruby más ligero de Internet. Aparte de su tamaño, acampar también ha sido popular desde que fue escrito por un programador no identificado que desapareció en agosto de 2009.

#### Ventajas
- Cuenta con código libre.
- Tiene una extensa comunidad detrás de él que la respalda.
- Favorece en el ahorro de líneas de código.
- Tiene una forma más fácil de interactuar con
#### Desventajas
- No es un lenguaje muy conocido.
- Primero se tiene que aprender el lenguaje Ruby.
#### ORM
Sequel

- Sequel proporciona seguridad de subprocesos, agrupación de conexiones y un DSL conciso para la construcción de consultas SQL y esquemas de tabla.
- Sequel incluye una capa completa de ORM para mapeos de tablas a objetos Ruby.
- Sequel es compatible con funciones de base de datos avanzadas como sentencias, variables enlazadas, procedimientos almacenados, confirmación de dos fases, aislamiento de transacciones y fragmentación de bases de datos.
- Actualmente, Sequel tiene adaptadores para ADO, Amalgalite, IBM_DB, JDBC, MySQL, Mysql2, ODBC, Oracle, PostgreSQL, SQLAnywhere, SQLite3 y TinyTDS.

#### Documentación
[Documentacion Oficial](https://sequel.jeremyevans.net/)

### Python
Python es un lenguaje de programación web de alto nivel basado en un código compacto, pero con una sintaxis fácil de entender.

![texto_alternativo](https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcSaDfjwKjTxEQuFE8Nbho_LcWMczugGjCDL4XGJtGS-vRRn6xENU0N1FdRN0RLAh4u-3A&usqp=CAU)

#### Frameworks para Python
- DJANGO

     - Está creado para que su manejo sea fácil y rápido, y consta de un sistema de templates y una interfaz de administración muy potentes. Ofrece formularios model-based, utiliza un ORM para asignar objetos a tablas de bases de datos y su código facilita la portabilidad entre diferentes tipos de bases de datos.

- PYRAMID

     - Las características principales de este framework de Python son la sencillez, la rapidez y la flexibilidad. En su instalación se pueden elegir los módulos que estarán activos dentro del framework, lo cual nos permite personalizarlo según de las necesidades que tengamos en cada proyecto.

- FLASK

     - Flask se ha convertido en un framework simple y ágil. Es un micro-framework, un único archivo, un grupo de módulos. En vez de partir de un esqueleto o estructura, se parte de una página en blanco y está formado por componentes que se pueden intercambiar. Aunque no

#### Ventajas
- Es lenguaje open source, lo que quiere decir que es de software libre. Podrás usarlo gratuitamente en todo momento.
- Es multiplataforma, válido para todo tipo de sistemas y dispositivos.
- Es entendible para todos los programadores. La forma de escribir código Python es ordenada y limpia, por lo que cualquiera sabrá entender y trabajar sobre tu estructura creada.
- Tiene un estilo flexible. Con Python web podrás crear multitud de elementos, desde listas hasta funciones más complejas.
- Estilo sano de programación. Python web está pensado para que funcione siguiendo unas reglas concretas, de forma que todo el mundo siga las mismas directrices.
#### Desventajas
- Problemas con hosting: existen muchos servidores que no soportan Python y en caso de hacerlo, su configuración suele ser compleja.
- Librerías incorporadas :a pesar de incluir un compendio de librerías populares, algunas de esas no son necesarias o se usan muy poco. Respecto a estas últimas, te menciono como ejemplo aquellas que sirven para trabajar con HTTP. En este caso puedes optar por usar librerías de terceros.
- Lentitud al ejecutar múltiples hilos: a pesar de que no necesita compilarse, si quieres ejecutar múltiples hilos de programación puede que no aproveches toda la potencia de tu PC.

#### ORM
SQLAlchemy

- El ORM SQLAlchemy es un sólido kit de herramientas SQL para Python. Este ORM ofrece flexibilidad y todo el potencial de SQL a los desarrolladores de Python de forma optimizada. Este ORM está diseñado para accesos a bases de datos eficientes y de alto rendimiento utilizando Python.
- El ORM SQLAlchemy es uno de los mejores ORM para aplicaciones a gran escala. Organizaciones como Yelp!, DropBox, reddit, Survey Monkey y The OpenStack Project utilizan el ORM SQLAlchemy en su pila tecnológica.
- Generalmente, el ORM SQLAlchemy se usa junto con el marco web Flask en la comunidad. Las grandes bases de datos traen problemas de rendimiento. Este ORM ayuda a realizar consultas CRUD (crear, leer, actualizar y eliminar) complejas en bases de datos gigantes con facilidad y eficiencia.

#### Instalacion
> Instalar SQLAlchemy mediante consola con el siguiente comando: **pip install SQLAlchemy**

#### Documentación
[Documentacion Oficial](https://docs.sqlalchemy.org/en/14/)

## Bibliografía

- Most Popular Programming Languages and Frameworks for 2022. (s. f.). Softermii. Recuperado 24 de junio de 2022, de https://www.softermii.com/blog/top-programming-languages-and-frameworks-for-software-development
- Languages and Frameworks For Programming in 2022. (2022, 11 junio). Digital.Com. Recuperado 24 de junio de 2022, de https://digital.com/best-web-hosting/languages-and-frameworks/
- Los 4 mejores frameworks para Python. (s. f.). Profile Software Services. Recuperado 24 de junio de 2022, de https://profile.es/blog/mejores-frameworks-python/