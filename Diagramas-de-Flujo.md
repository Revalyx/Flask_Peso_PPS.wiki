```mermaid
flowchart TB

    %% Inicio
    Start((Inicio App)):::inicio --> CheckSession{Sesion activa?}:::decision

    %% -----------------------
    %% Autenticacion
    %% -----------------------
    subgraph Auth [Modulo Autenticacion]
    direction TB

        CheckSession -- No --> Login[Pantalla Login]:::proceso

        Login --> AskNew{Nuevo usuario?}:::decision

        AskNew -- Yes --> Registro[Formulario Registro]:::proceso
        Registro --> CheckUser{Usuario unico?}:::decision
        CheckUser -- Yes --> CreateUser[Crear usuario BD]:::proceso --> Login
        CheckUser -- No --> ErrorReg[Error: Usuario existe]:::error --> Registro

        AskNew -- No --> ValidateLogin[Intento Login]:::proceso
        ValidateLogin --> ValidateCreds{Credenciales validas?}:::decision
        ValidateCreds -- No --> ErrorLogin[Error Acceso]:::error --> Login
    end

    ValidateCreds -- Yes --> Dashboard

    %% -----------------------
    %% Dashboard / Gestion Peso
    %% -----------------------
    subgraph Main [Dashboard y Gestion Peso]
    direction TB

        CheckSession -- Yes --> Dashboard[Dashboard Principal]:::inicio

        Dashboard --> VerHist[Ver Historial]:::proceso

        Dashboard --> AddPeso[Anadir Peso]:::proceso
        AddPeso --> FormNew[Formulario Nuevo Peso]:::proceso
        FormNew --> SaveNew[Guardar en BD]:::proceso --> Dashboard

        Dashboard --> ChooseAction{Accion sobre registro}:::decision

        ChooseAction -- Editar --> FormEdit[Editar Registro]:::proceso
        FormEdit --> UpdateDB[Actualizar BD]:::proceso --> Dashboard

        ChooseAction -- Eliminar --> ConfirmDel{Confirmar borrado?}:::decision
        ConfirmDel -- Yes --> DeleteDB[Borrar Registro BD]:::proceso --> Dashboard
        ConfirmDel -- No --> Dashboard
    end


    %% Estilos
    classDef inicio fill:#2196F3,stroke:#0D47A1,stroke-width:2px,color:white;
    classDef proceso fill:#E3F2FD,stroke:#1565C0,stroke-width:2px,color:#0D47A1;
    classDef decision fill:#FFF59D,stroke:#F9A825,stroke-width:2px,color:#4E342E;
    classDef error fill:#FFCDD2,stroke:#C62828,stroke-width:2px,color:#B71C1C;


```