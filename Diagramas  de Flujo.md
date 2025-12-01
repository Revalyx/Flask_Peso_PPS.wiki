flowchart LR
    %% ================================
    %% CONFIGURACIÓN DEL FLUJO
    %% ================================
    %% Layout fluido de izquierda a derecha
    flowchart LR

    %% ================================
    %% NODO DE INICIO
    %% ================================
    Start((Inicio<br>de la App)):::inicio --> CheckSession{¿Sesión<br>activa?}:::decision

    %% ================================
    %% BLOQUE DE AUTENTICACIÓN
    %% ================================
    subgraph Auth [Autenticación y Acceso]
        direction TB
        
        CheckSession -- No --> Login[Pantalla Login]:::proceso
        
        Login -- "¿Nuevo usuario?" --> Registro[Formulario de<br>Registro]:::proceso
        
        Registro --> CheckUser{¿Usuario<br>único?}:::decision
        CheckUser -- Sí --> CreateUser[Crear Cuenta]:::proceso --> Login
        CheckUser -- No --> ErrorReg[Error:<br>Usuario ya existe]:::error --> Registro
        
        Login -- "Ingresar datos" --> Validate{¿Credenciales<br>correctas?}:::decision
        Validate -- No --> ErrorLog[Error:<br>Acceso denegado]:::error --> Login
    end

    %% Conexión al dashboard si login OK
    Validate -- Sí --> Dashboard

    %% ================================
    %% BLOQUE PRINCIPAL DE LA APP
    %% ================================
    subgraph Main [Gestión de Peso y Panel Principal]
        direction TB

        CheckSession -- Sí --> Dashboard[Dashboard /<br>Panel Principal]:::inicio

        %% Ver historial
        Dashboard --> VerHist[Ver Historial]:::proceso

        %% Añadir nuevo registro
        Dashboard --> AddWeight["Añadir Registro<br>de Peso"]:::proceso
        AddWeight --> FormNew[Formulario Nuevo]:::proceso
        FormNew --> SaveNew[Guardar en BD]:::proceso --> Dashboard

        %% Seleccionar acción en un registro
        Dashboard --> ActionMenu{Seleccionar<br>Acción}:::decision
        
        ActionMenu -- Editar --> FormEdit[Editar Datos]:::proceso
        FormEdit --> UpdateDB[Actualizar BD]:::proceso --> Dashboard

        ActionMenu -- Eliminar --> Confirm{¿Confirmar<br>eliminación?}:::decision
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
