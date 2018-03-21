
FUNDAMENTOS DE INGENIERÍA DE SOFTWARE
Integrantes: Renzo Jaramillo, José Guarnizo
Docente: Ing. Daniel Guamán
Fecha: 22 – 03 – 2018

PROYECTO FINAL

ANEXO 1
DOCUMENTO DE REQUISITOS
SISTEMA DE REGISTRO PARA CURSOS EN LÍNEA
ESPECIFICACIÓN DE REQUISITOS DE SOFTWARE
VERSIÓN 1.0
 
1. Introducción
La especificación de requisitos de software se realiza con el fin de extraer todas las funcionalidades que el cliente requiera para satisfacer sus necesidades, mismas que son de vital de importancia dados que de estas depende que la solución de software cumpla con el objetivo inicialmente planteado.
1.1 Propósito
El presente documento tiene como propósito definir las especificaciones funcionales, especificaciones no funcionales y su relación con atributos de calidad para el desarrollo de sistema de registro para cursos en línea, el cual será utilizado por los estudiantes de la UTPL.
1.2 Alcance
La especificación de requisitos está dirigida al estudiante UTPL, para llevar el control de registro,  para automatizar y mejorar  el registro en línea.



2. Requisitos Específicos

2.1 Requisitos Funcionales

Tabla 1. Requisito Funcional RF01
Identificación de requisito
RF01
Nombre de requisito
Registrar 
Características
Podrá realizar el ingreso de datos personales.
Descripción del requisito
El sistema permitirá al usuario(Estudiante) registrarse al sistema, el estudiante deben suministrar los siguientes datos:
Nombres, apellidos, cédula, usuario y password.
Requisito No Funcional
RNF01, RNF02.
Prioridad del requisito
Alta
Elaboración: José Guarnizo
 

2.2 Requisitos no Funcionales

Tabla 1. Requisito no funcional RNF01
Identificación del requisito
RNF01
Nombre del requisito
Tiempo de Respuesta
Características
El tiempo de respuesta de comunicación (Base de Datos) para el almacenamiento de los datos no sobre pase un tiempo de 3s.
Descripción del requisito
Comunicación con Base de datos será de forma correcta y guardará todos los parámetros (nombre, apellido, cedula, usuario y password).
Prioridad del requisito
Alta
Elaboración: Renzo Jaramillo


Tabla 2. Requisito no funcional RNF02
Identificación del requisito
RNF02
Nombre del requisito
Interfaz del sistema
Características
El sistema presentará una interfaz para que el estudiante le sea de fácil manejo, al momento de registrar sus datos personales.
Descripción del requisito
El sistema debe tener una interfaz de uso intuitiva y sencilla para que el usuario tenga la impresión de que está tratando con una interfaz de agrado y de fácil manejo, en el cual pueda realizar la funcionalidad de registro de sus datos personales.
Prioridad del requisito
Media
Elaboración: José Guarnizo
 














Tabla 3. Requisito no funcional RNF03
Identificación del requisito
RNF03
Nombre del requisito
Persistencia Datos
Características
El sistema garantiza que los datos ingresado por el  estudiante se almacenan correctamente  a la DB.
Descripción del requisito
Garantizar que los datos  almacenados sean correctos como los ingresa el usuario.
Prioridad del requisito
Alta
Elaboración: Renzo Jaramillo


3. Atributos de Calidad

3.1 Seguridad: Que las respectivos passwords se almacenan de manera encriptada en la BD utilizando MD5 lo cual es para encriptar contraseñas. Se encuentra asociado con RNF03.

3.2 Fiabilidad: Que lo que se envía desde la UI a una base de datos, al momento de recuperar corresponda a lo ingresado. Se encuentra asociado con RNF03.
 
3.3 Eficiencia: Toda la funcionalidad del sistema debe responder en menos de 5 segundos. Se encuentra asociado con RNF01.

3.4 Usabilidad: El sistema debe tener interfaces amigables para que el usuario pueda utilizarla de manera más fácil y correcta. Se encuentra asociado con RFN02.

3.5 Mantenibilidad El sistema incluirá documentación en el código de las funcionalidades del sistema realizado.










ANEXO 2
 
DOCUMENTO  CASOS DE USO
 
SISTEMA DE GESTIÓN “XYZ”
ESPECIFICACIÓN DE CASOS DE USO
VERSIÓN 1.0
 
1. Modelado de actores

1.1. Tabla de actores

 Tabla 01. Modelado de actores
ACTOR
ATRIBUTOS Y RESPONSABILIDADES
Cargo
Estudiante
Realizar el ingreso de sus datos personales
Estudiante
  Elaboración: José Guarnizo
 
2.  Modelado de casos de uso
 
2.1  Lista de casos de uso
 
Tabla 01.Modelado de casos de uso
ID
Nombre
Propósito
Actor
ID Requisito
UC01
Registrar
Registrar datos personales como Nombre, Apellido, Cédula.
Estudiante
RF01
	Elaboración: Renzo Jaramillo
 




2.2.  Diagrama de casos de uso 

![](https://github.com/JoseGuarnizo/Codacy/blob/master/General.PNG)

2.2.1 Diagrama de Caso de Uso Específico


![](https://github.com/JoseGuarnizo/Codacy/blob/master/uso.PNG)

Anexo 3

3. ESPECIFICACIONES DE CASOS DE USO 

UC01
Especificación del caso de uso –  Registrar

Tabla #. Caso de uso -  Registrar Estudiante
Nombre:
Registrar Estudiante
Actor:
Estudiante
Descripción:
Su función es Registrar sus datos personales como nombre, apellido y cédula
Precondiciones:
N.A.
Actor
Sistema
Flujo normal
El estudiante abre la aplicación
 
 
 
 
 
El estudiante selecciona el módulo  de Registro
 
 
 
 
 
El estudiante envía los datos a guardar.
La aplicación de escritorio presenta el módulo:
Registrarse
 
Presenta el formulario  con las siguientes opciones :
Agregar Nombre
Agregar Apellido
Agregar Cédula
 


El sistema guarda los datos y emite un mensaje de éxito de datos guardados.

Fin del caso de uso
 
Flujo alternativo
FA 1: Datos requeridos no han sido ingresados
El siguiente flujo alternativo surge cuando el estudiante no ha ingresado todo los campos obligatorios, los mismos que dará un mensaje de alerta indicando  que tipo de dato se debe ingresar.
FA 2: Datos ingresados incorrectamente
El siguiente flujo alternativo surge cuando el estudiante ha ingresado en los campos de registro errónea,  los mismos que dará un mensaje de alerta indicando  que tipo de dato se debe ingresar.






ANEXO 4
 
Posible solución del caso de Matriculación en Línea, utilizando para ello formatos para identificar usuarios, necesidades, requisitos, actores y los casos de uso.
 
USUARIOS
Usuario
Descripción
US1.
 Estudiante
 
NECESIDADES 
Necesidad
Descripción
Usuario
NEC1.
 Registro de cursos en Línea.
US1
NEC2.
La interfaz sea amigable al usuario.
US1
NEC3.
El tiempo de respuesta del sistema sea rápido.
US1
NEC4.
Los datos almacenados  sean persistentes
US1
 
REQUISITOS 
Requisito
Descripción
Necesidad
REQ1.
 Registrar Datos Personales
NEC1
REQ2.
 La interfaz de usuario amigable 
NEC2
REQ3.
Tiempo de respuesta  se ha rápido en la comunicación de los componentes de GUI  y la  Base Datos
NEC3
REQ4.
 Los datos se mantengan correctos
NEC41
 
ACTORES 
Actor
Descripción
ACT1.
 Estudiante
 
CASOS DE USO
Caso
Descripción
Actor
Requisito
UC1.
 Registro
ACT1
REQ1
 













Anexo 5

5.1  Diagrama de Procesos



![](https://github.com/JoseGuarnizo/Codacy/blob/master/proceso.PNG)


5.2 Diagrama de Actividad


![](https://github.com/JoseGuarnizo/Codacy/blob/master/actividad.PNG)







5.3 Diagrama de Secuencia

![](https://github.com/JoseGuarnizo/Codacy/blob/master/secuencia.PNG)

5.4 Diagrama Clases



![](https://github.com/JoseGuarnizo/Codacy/blob/master/ClasesM.PNG)


5.4 Diagrama de Paquetes



![](https://github.com/JoseGuarnizo/Codacy/blob/master/Paquetes.PNG)
















5.6 Diagrama de Componentes

![](https://github.com/JoseGuarnizo/Codacy/blob/master/componentes.PNG)



5.7 Diagrama de Despliegue


![](https://github.com/JoseGuarnizo/Codacy/blob/master/despligue.PNG)

