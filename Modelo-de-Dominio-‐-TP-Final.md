# Diagrama de Clases
[(Abrir imagen)](https://github.com/user-attachments/assets/8e6ef91f-221d-4506-8080-4fcc6e1eed05)
<img width="1776" height="907" alt="Captura de pantalla 2025-09-05 230210" src="https://github.com/user-attachments/assets/8e6ef91f-221d-4506-8080-4fcc6e1eed05" />

# Consideraciones Generales de Estereotipos DDD
- **\<\<entity\>\>**: Objetos con identidad propia y lógica de negócio.
- **\<\<value\>\>**: Objetos sin identidad propia, inmutables y definidos por sus atributos.
- **\<\<aggregate\>\>**: Conjunto de **entities** y **value objects** relacionados y con operaciones coherentes.
    - **\<\<agg root\>\>**: **entity** que se expone al exterior y determina el ciclo de vida de sus **aggregates**.
- **\<\<repository\>\>**: Abstraen la persistencia y búsqueda de **entities** (*y aggregates*) en la base de datos.
    - Métodos generales:
        - save(*entidad*); 
        - update(*entidad*); 
        - delete(*entidad*); 
        - findByID(id);
        - find(filter);
- **\<\<factory\>\>**: Abstraen la creación de objetos complejos.
- **\<\<service\>\>**: No poseen estado interno, encapsulan lógica de negócio.
    - Métodos generales:
        - create(*entidad*);
        - read(*entidad*);
        - update(*entidad*);
        - delete(*entidad*);
- **\<\<event\>\>**: Sucesos significativos del *dominio* que debe notificarse a otras partes interesadas.

# Explicación de Cada Clase
## User Aggregate
- **User**: Representa al usuario del sistema, incluyendo nombre, correo, rol y preferencias.
    - **ProfilePhoto**: Imagen de perfil del usuario, opcional.
    - **NotificationPreference**: Configuración para recibir notificaciones (tipo y frecuencia).
    - **Role**: Define el tipo de usuario (Administrador o Usuario común).
        - **Permission**: Acciones permitidas según el rol.
- **AuthService**: Servicio de autenticación y autorización.

## Destination Aggregate
- **Destination**: Ciudad o lugar turístico con nombre, país, población y coordenadas.
    - **DestinationPhoto**: Imagen representativa del destino.
    - **Coordinate**: Latitud y longitud de la ubicación.

## Event Aggregate
- **Event**: Eventos relevantes asociados a un destino.

## Watchlist Aggregate
- **Watchlist**: Lista personalizada de destinos que el usuario desea seguir.

## Review Aggregate
- **Review**: Valoración privada de un destino.
    - **Rating**: Puntuación de 1 a 5 estrellas (opcional).
    - **Comment**: Comentario (opcional).

## Notification Aggregate
- **Notification**: Mensajes generados por el sistema ante cambios relevantes en los destinos, de interés para los usuarios.

## Log Aggregate
- **AppLog**: Registro de errores y eventos del sistema.
- **AdminDashBoardService**: Servicio que provee métricas y acceso a logs para el administrador.

## Audit Aggregate
- **Audit**: Registro de acciones críticas realizadas por los usuarios.
- **AuditService**: Servicio para consultar el historial de auditoría.

# Justificación de Decisiones de Diseño