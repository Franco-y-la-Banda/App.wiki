# Diagrama de Clases
[(Abrir imagen)](https://github.com/user-attachments/assets/8e6ef91f-221d-4506-8080-4fcc6e1eed05)
<img width="1776" height="907" alt="Captura de pantalla 2025-09-05 230210" src="https://github.com/user-attachments/assets/8e6ef91f-221d-4506-8080-4fcc6e1eed05" />

# Consideraciones Generales de Estereotipos DDD
- `<<entity>>`: Objetos con identidad propia y lógica de negócio.
- `<<value object>>`: Objetos sin identidad propia, inmutables y definidos por sus atributos.
- `<<aggregate>>`: Conjunto de **entities** y **value objects** relacionados y con operaciones coherentes.
    - `<<agg root>>`: **entity** que se expone al exterior y determina el ciclo de vida de sus **aggregates**.
- `<<repository>>`: Abstraen la persistencia y búsqueda de **entities** (*y aggregates*) en la base de datos.
    - Métodos generales:
        - save(*entidad*); 
        - update(*entidad*); 
        - delete(*entidad*); 
        - findByID(id);
        - find(filter);
- `<<factory>>`: Abstraen la creación de objetos complejos.
- `<<service>>`: No poseen estado interno, encapsulan lógica de negócio.
    - Métodos generales:
        - create(*entidad*);
        - read(*entidad*);
        - update(*entidad*);
        - delete(*entidad*);
- `<<event>>`: Sucesos significativos del *dominio* que debe notificarse a otras partes interesadas.

# Explicación de cada Clase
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
- Todas las clases relacionadas a un mismo requisito funcional se encuentran encapsuladas en un **aggregate root** para garantizar la consistencia de los datos dentro de cada agregado.
- Solamente se seleccionaron como **entity** (*agg root*) aquellas clases que *se ajustan a la definición de **entity***, con los mínimos atributos.
    - El resto de los atributos se particionan en uno o más **value object** para simplificar el diseño.

# Relación entre Clases
- **User**
    - Puede realizar múltiples *Review*.
    - Puede agregar o quitar varios destinos de su *Watchlist*.
    - Lleva registro de *NotificationHistory*.
    - Utiliza *AuthService* para autenticación y autorización.
- **Destination**
    - Puede ser seguido por múltiples *Wathlist* de diferentes usuarios.
    - Puede recibir múltiples *Review*.
    - Puede estar vinculado a múltiples *Event*.
    - *No me termina de cerrar la relación con Notification >\_\<*
- **Event**
    - Es de una sola *Destination*.
    - *No me termina de cerrar la relación con Notification >\_\<*
- **Watchlist**
    - Relaciona un *User* con una *Destination*.
- **Review**
    - Pertenece a una *Destination*.
    - Es realizada por un *User*.
- **Notification**
    - **----HAY QUE CAMBIARLO----**
    - *Por ahora*, siempre corresponde con *Event* y una *Destination* a la vez, pero el cambio en los datos de una Destination no deberían corresponderse a ningún Event y, sin embargo, la Notification debe generarse igual.
- **NotificationHistory**
    - Estado de una *Notification* para un *User*.