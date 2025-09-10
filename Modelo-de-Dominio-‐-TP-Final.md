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
## User aggregate
- **User**:
    - ProfilePhoto:
    - NotificationPreference: 
    - Role: 
        - Permission: 
    - AuthService: 

## Destination aggregate
- **Destination**: 
    - DestinationPhoto:
    - Coordinate: 

## Event aggregate
- **Event**:

## Watchlist aggregate
- **Watchlist**: 

## Review aggregate
- **Review**:
    - Rating: 
    - Comment: 

## Notification aggregate
- **Notification**: 

## Log aggregate
- **AppLog**: 
- **AdminDashBoardService**:

## Audit aggregate
- **Audit**: 
- **AuditService**: 

# Justificación de Decisiones de Diseño