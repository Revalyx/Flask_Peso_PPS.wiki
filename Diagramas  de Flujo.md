```mermaid
flowchart TB

%% ================================================
%% SECCIÓN 1 — INICIO GENERAL
%% ================================================
Start((Inicio<br>de la Aplicación)):::inicio --> CheckSession{¿Sesión activa?}:::decision


%% ================================================
%% SECCIÓN 2 — AUTENTICACIÓN
%% ================================================
subgraph Autenticacion [Módulo de Autenticación / Seguridad]
direction TB

    CheckSession -- No --> Login[Pantalla de Login<br>(email + contrasena)]:::proceso

    Login --> AskNewUser{¿Aún no tiene cuenta?<br>¿Nuevo usuario?}:::decision

    AskNewUser -- Sí --> Registro[Formulario de Registro<br>(email, password, altura)]:::proceso

    Registro --> CheckUser{¿Usuario único<br>en la BD?}:::decision
    CheckUser -- Sí --> CreateUser[Crear cuenta en BD<br>(hash de contrasena)]:::proceso --> Login
    CheckUser -- No --> ErrorReg[Error:<br>El usuario ya existe]:::error --> Registro

    AskNewUser -- No --> ValidateLogin[Procesar intento de login]:::proceso
    ValidateLogin --> ValidateCreds{¿Credenciales correctas?}:::decision

    ValidateCreds -- No --> ErrorLogin[Error Acceso:<br>Credenciales inválidas]:::error --> Login
end


%% Cuando pasa el login correctamente → dashboard
ValidateCreds -- Sí --> Dashboard


%% ================================================
%% SECCIÓN 3 — PANEL PRINCIPAL
%% ================================================
subgraph DashboardMain [Panel Principal / Dashboard del Usuario]
direction TB

    CheckSession -- Sí --> Dashboard[Dashboard<br>(historial + acciones)]:::inicio

    %% HISTORIAL
    Dashboard --> Historial[Ver Historial Completo<br>(listar registros)]:::proceso

    %% AÑADIR PESO
    Dashboard --> AddPeso[Añadir nuevo registro<br>de Peso]:::proceso
    AddPeso --> FormNew[Formulario de nuevo peso<br>(peso, fecha)]:::proceso
    FormNew --> SaveNew[Guardar registro<br>en la base de datos]:::proceso --> Dashboard

    %% ACCIONES SOBRE REGISTROS
    Dashboard --> SelectAction{Seleccionar registro<br>para acción}:::decision

    SelectAction -- Editar --> EditarRegistro[Formulario de edición<br>del registro existente]:::proceso
    EditarRegistro --> UpdateDB[Actualizar registro<br>en BD]:::proceso --> Dashboard

    SelectAction -- Eliminar --> ConfirmDelete{¿Confirmar eliminación?}:::decision
    ConfirmDelete -- Sí --> DeleteDB[Borrar registro<br>de la BD]:::proceso --> Dashboard
    ConfirmDelete -- No --> Dashboard
end


%% ================================================
%% ESTILOS
%% ================================================
classDef inicio fill:#2196F3,stroke:#0D47A1,stroke-width:2px,color:white;
classDef proceso fill:#E3F2FD,stroke:#1565C0,stroke-width:2px,color:#0D47A1;
classDef decision fill:#FFF59D,stroke:#F9A825,stroke-width:2px,color:#4E342E;
classDef error fill:#FFCDD2,stroke:#C62828,stroke-width:2px,color:#B71C1C;

```