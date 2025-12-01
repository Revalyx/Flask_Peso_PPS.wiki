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
