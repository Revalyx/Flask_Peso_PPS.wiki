<h1>Manual de Usuario: Flask Peso PPS</h1>

<h2>1. Introducción</h2>
<p>Bienvenido al manual de usuario de <strong>Flask Peso PPS</strong>. Esta guía ha sido elaborada para explicar el funcionamiento general de la aplicación de manera descriptiva y sencilla.</p>
<p>El propósito principal del sistema es brindar un entorno privado y seguro donde cada usuario pueda registrar su evolución de peso corporal, consultar su historial acumulado y mantener el control sobre sus objetivos personales. A continuación, se detallan las características y los comportamientos esperados al interactuar con las diferentes pantallas.</p>

<hr>

<h2>2. Características Principales</h2>
<p>La aplicación ha sido diseñada priorizando la privacidad y la facilidad de uso. Sus funciones centrales se dividen en cuatro pilares:</p>

<ul>
    <li><strong>Autenticación Segura:</strong> El sistema cuenta con un módulo de seguridad que garantiza que cada usuario tenga una cuenta única. Esto asegura que la información de cada persona sea totalmente privada e inaccesible para otros.</li>
    <li><strong>Registro de Peso:</strong> Se dispone de una interfaz intuitiva diseñada específicamente para la introducción rápida de nuevos datos, asociando cada medida de peso (en kilogramos) a una fecha concreta.</li>
    <li><strong>Historial Completo:</strong> La aplicación almacena y organiza cronológicamente todas las entradas, permitiendo al usuario visualizar su progreso a lo largo del tiempo desde el panel principal.</li>
    <li><strong>Gestión Flexible de Datos:</strong> Conscientes de que pueden ocurrir errores humanos, el sistema permite la modificación de registros existentes (para corregir cifras o fechas) y la eliminación definitiva de datos que el usuario ya no desee conservar.</li>
</ul>

<hr>

<h2>3. Flujos de Usuario y Comportamiento del Sistema</h2>
<p>A continuación, se describe qué debe ocurrir en la aplicación durante las interacciones principales.</p>

<h3>3.1 Acceso y Seguridad (Login y Registro)</h3>
<p>El objetivo de este flujo es asegurar que solo las personas autorizadas accedan a la gestión de datos.</p>
<p>Cuando un usuario intenta ingresar a la aplicación, el sistema verifica automáticamente si existe una sesión activa. Si no es así, redirige inmediatamente a la pantalla de identificación (Login). En el caso de los nuevos usuarios, el sistema ofrece la opción de registro. Durante este proceso, se valida que el nombre de usuario elegido no exista previamente en la base de datos para garantizar la unicidad.</p>
<p>Una vez que el usuario introduce sus credenciales, el sistema las valida. Si son correctas, se concede el acceso y se redirige al usuario al Panel Principal (Dashboard). De lo contrario, se notifica el error y se impide el acceso.</p>

<h3>3.2 Gestión de Registros de Peso</h3>
<p>Una vez dentro del sistema, el usuario tiene control total sobre su información mediante las siguientes acciones:</p>

<ul>
    <li><strong>Visualización:</strong> Al cargar el Panel Principal, el sistema muestra automáticamente un resumen o listado de los registros anteriores, ordenados por fecha para facilitar la lectura del progreso.</li>
    <li><strong>Creación de Registros:</strong> El usuario puede acceder a la opción de añadir un nuevo peso. El sistema presentará un formulario solicitando la cantidad y la fecha. Tras confirmar, este dato se guarda y se refleja inmediatamente en el historial.</li>
    <li><strong>Modificación y Corrección:</strong> Si el usuario detecta un error en un registro pasado, puede seleccionar dicho elemento. El sistema cargará los datos actuales y permitirá sobrescribirlos con la información corregida.</li>
    <li><strong>Eliminación:</strong> El usuario tiene la potestad de borrar registros. Al solicitar esta acción, el sistema eliminará permanentemente la entrada seleccionada de la base de datos, actualizando el historial para reflejar el cambio.</li>
</ul>

<hr>

<h2>4. Conclusión</h2>
<p><strong>Flask Peso PPS</strong> ofrece una experiencia de usuario fluida, centrada en la integridad de los datos y la simplicidad. Siguiendo los flujos descritos, el usuario puede gestionar su evolución física de manera autónoma, confiando en que el sistema protegerá su información y mantendrá su historial organizado y accesible en todo momento.</p>


```mermaid
flowchart TD
    %% Nodos de Inicio
    Start((Inicio App)) --> CheckSession{¿Sesión\nActiva?}

    %% Subgrafo de Autenticación
    subgraph Seguridad [Autenticación]
        CheckSession -- No --> Login[Pantalla Login]
        Login -- "¿Nuevo Usuario?" --> Registro[Formulario Registro]
        Registro --> CheckUser{¿Usuario\nÚnico?}
        CheckUser -- Sí --> CreateUser[Crear Cuenta] --> Login
        CheckUser -- No --> ErrorReg[Error: Usuario Existe] --> Registro
        Login -- "Ingresar Datos" --> Validate{¿Datos\nCorrectos?}
        Validate -- No --> ErrorLog[Error Acceso] --> Login
    end

    %% Subgrafo de la Aplicación Principal
    subgraph Gestion [Gestión de Peso]
        CheckSession -- Sí --> Dashboard[Dashboard / Panel Principal]
        Validate -- Sí --> Dashboard

        %% Flujo Visualización
        Dashboard --> Ver[Ver Historial]

        %% Flujo Crear
        Dashboard -- "Añadir Peso" --> FormNew[Formulario Nuevo]
        FormNew --> SaveNew[Guardar en DB] --> Dashboard

        %% Flujo Editar/Borrar
        Dashboard -- "Seleccionar Registro" --> Actions{Acción}
        Actions -- "Editar" --> FormEdit[Editar Datos]
        FormEdit --> UpdateDB[Actualizar DB] --> Dashboard
        
        Actions -- "Eliminar" --> Confirm{¿Confirmar?}
        Confirm -- Sí --> DeleteDB[Borrar de DB] --> Dashboard
        Confirm -- No --> Dashboard
    end

    %% Estilos para que quede fino
    classDef inicio fill:#2196F3,stroke:#0D47A1,stroke-width:2px,color:white;
    classDef proceso fill:#E3F2FD,stroke:#1565C0,stroke-width:2px;
    classDef decision fill:#FFF9C4,stroke:#FBC02D,stroke-width:2px;
    classDef error fill:#FFCDD2,stroke:#C62828,stroke-width:2px;

    class Start,Dashboard inicio;
    class Login,Registro,CreateUser,FormNew,SaveNew,Ver,FormEdit,UpdateDB,DeleteDB proceso;
    class CheckSession,CheckUser,Validate,Actions,Confirm decision;
    class ErrorReg,ErrorLog error;
```