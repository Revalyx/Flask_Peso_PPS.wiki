Manual de Usuario: Flask Peso PPS
1. Introducción
Bienvenido al manual de usuario de Flask Peso PPS. Esta guía ha sido elaborada para explicar el funcionamiento general de la aplicación de manera descriptiva y sencilla.

El propósito principal del sistema es brindar un entorno privado y seguro donde cada usuario pueda registrar su evolución de peso corporal, consultar su historial acumulado y mantener el control sobre sus objetivos personales. A continuación, se detallan las características y los comportamientos esperados al interactuar con las diferentes pantallas.

2. Características Principales
La aplicación ha sido diseñada priorizando la privacidad y la facilidad de uso. Sus funciones centrales se dividen en cuatro pilares:

Autenticación Segura: El sistema cuenta con un módulo de seguridad que garantiza que cada usuario tenga una cuenta única. Esto asegura que la información de cada persona sea totalmente privada e inaccesible para otros.

Registro de Peso: Se dispone de una interfaz intuitiva diseñada específicamente para la introducción rápida de nuevos datos, asociando cada medida de peso (en kilogramos) a una fecha concreta.

Historial Completo: La aplicación almacena y organiza cronológicamente todas las entradas, permitiendo al usuario visualizar su progreso a lo largo del tiempo desde el panel principal.

Gestión Flexible de Datos: Conscientes de que pueden ocurrir errores humanos, el sistema permite la modificación de registros existentes (para corregir cifras o fechas) y la eliminación definitiva de datos que el usuario ya no desee conservar.

3. Flujos de Usuario y Comportamiento del Sistema
A continuación, se describe qué debe ocurrir en la aplicación durante las interacciones principales.

3.1 Acceso y Seguridad (Login y Registro)
El objetivo de este flujo es asegurar que solo las personas autorizadas accedan a la gestión de datos.

Cuando un usuario intenta ingresar a la aplicación, el sistema verifica automáticamente si existe una sesión activa. Si no es así, redirige inmediatamente a la pantalla de identificación (Login). En el caso de los nuevos usuarios, el sistema ofrece la opción de registro. Durante este proceso, se valida que el nombre de usuario elegido no exista previamente en la base de datos para garantizar la unicidad.

Una vez que el usuario introduce sus credenciales, el sistema las valida. Si son correctas, se concede el acceso y se redirige al usuario al Panel Principal (Dashboard). De lo contrario, se notifica el error y se impide el acceso.

3.2 Gestión de Registros de Peso
Una vez dentro del sistema, el usuario tiene control total sobre su información mediante las siguientes acciones:

Visualización: Al cargar el Panel Principal, el sistema muestra automáticamente un resumen o listado de los registros anteriores, ordenados por fecha para facilitar la lectura del progreso.

Creación de Registros: El usuario puede acceder a la opción de añadir un nuevo peso. El sistema presentará un formulario solicitando la cantidad y la fecha. Tras confirmar, este dato se guarda y se refleja inmediatamente en el historial.

Modificación y Corrección: Si el usuario detecta un error en un registro pasado, puede seleccionar dicho elemento. El sistema cargará los datos actuales y permitirá sobrescribirlos con la información corregida.

Eliminación: El usuario tiene la potestad de borrar registros. Al solicitar esta acción, el sistema eliminará permanentemente la entrada seleccionada de la base de datos, actualizando el historial para reflejar el cambio.

4. Conclusión
Flask Peso PPS ofrece una experiencia de usuario fluida, centrada en la integridad de los datos y la simplicidad. Siguiendo los flujos descritos, el usuario puede gestionar su evolución física de manera autónoma, confiando en que el sistema protegerá su información y mantendrá su historial organizado y accesible en todo momento.