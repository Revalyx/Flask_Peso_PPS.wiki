```mermaid
flowchart LR

    %% ================================
    %% NODO DE INICIO
    %% ================================
    Start((Inicio de la App)):::inicio --> CheckSession{¿Sesión activa?}:::decision

    %% ================================
    %% AUTENTICACIÓN
    %% ================================
    subgraph Auth [Autenticación y Acceso]
        direction TB

        CheckSession -- No --> Login[Pantalla Login]:::proceso

        Login --> AskNew{¿Nuevo usuario?}:::decision
        AskNew -- Sí --> Registro[Formulario de Registro]:::proceso
        AskNew -- No --> TryLogin[Ingresar credenciales]:::proceso

        Registro --> CheckUser{¿Usuario único?}:::decision
        CheckUser -- Sí --> CreateUser[Crear Cuenta]:::proceso --> Login
        CheckUser -- No --> ErrorReg[Error: Usuario existente]:::error --> Registro

        TryLogin --> Validate{¿Credenciales correctas?}:::decision
        Validate -- No --> ErrorLog[Error acceso]:::error --> Login
    end

    Validate -- Sí --> Dashboard

    %% ================================
    %% APLICACIÓN PRINCIPAL
    %% ================================
    subgraph Main [Panel Principal & Gestión de Peso]
        direction TB

        CheckSession -- Sí --> Dashboard[Dashboard / Panel Principal]:::inicio

        Dashboard --> VerHist[Ver Historial]:::proceso

        Dashboard --> AddWeight[Añadir Peso]:::proceso
        AddWeight --> FormNew[Formulario Nuevo]:::proceso
        FormNew --> SaveNew[Guardar en BD]:::proceso --> Dashboard

        Dashboard --> MenuAction{Seleccionar Acción}:::decision

        MenuAction -- Editar --> FormEdit[Editar Datos]:::proceso
        FormEdit --> UpdateDB[Actualizar BD]:::proceso --> Dashboard

        MenuAction -- Eliminar --> Confirm{¿Confirmar?}:::decision
        Confirm -- Sí --> DeleteDB[Borrar de BD]:::proceso --> Dashboard
        Confirm -- No --> Dashboard
    end

    %% ================================
    %% ESTILOS
    %% ================================
    classDef inicio fill:#2196F3,stroke:#0D47A1,stroke-width:2px,color:white;
    classDef proceso fill:#E3F2FD,stroke:#1565C0,stroke-width:2px,color:#0D47A1;
    classDef decision fill:#FFF59D,stroke:#F9A825,stroke-width:2px,color:#4E342E;
    classDef error fill:#FFCDD2,stroke:#C62828,stroke-width:2px,color:#B71C1C;
```