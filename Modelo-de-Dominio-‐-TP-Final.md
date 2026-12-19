# Modelo de Dominio ‐ TP Final

Diagrama de clases del TP, en [Mermaid](https://mermaid.js.org/). Las fuentes están en [`design/`](https://github.com/Franco-y-la-Banda/App/tree/main/design).

## Vista de agregados

![Vista de agregados](https://raw.githubusercontent.com/Franco-y-la-Banda/App/main/design/modelo-de-dominio-agregados.png)

## Usuarios y aportes

![Usuarios y aportes](https://raw.githubusercontent.com/Franco-y-la-Banda/App/main/design/modelo-de-dominio-usuarios.png)

- **User**: extiende `IdentityUser` (ABP). Tiene `NotificationPreference` (`OnScreen`, `Email`, `Frequency`) y `ProfilePhoto` opcional. Roles y permisos son los de ABP.
- **Watchlist**: 1—1 con `User`; contiene `WatchlistItem` (`DestinationId`, `DateAdded`). Cubre 6.1–6.3.
- **Review**: clave (`DestinationId`, `UserId`); compone `Rating` (1–5) y `Comment` opcional. Público: promedio (5.4) y listado (5.5). Publica `ReviewCreatedEvent`.
- **Experience**: `DestinationId`, `UserId`, `Title`, `Description`, `Valuation` (`Positive`/`Neutral`/`Negative`) y `Keywords`. Cubre 4.1–4.6.

## Destinos y notificaciones

![Destinos y notificaciones](https://raw.githubusercontent.com/Franco-y-la-Banda/App/main/design/modelo-de-dominio-destinos.png)

- **Destination**: `WikiDataId`, `Name`, `Country`, `Region`, `Population`, `Coordinate` y `DestinationPhoto`. Publica `DestinationUpdatedEvent`; `DestinationFactory` lo crea desde GeoDB.
- **Notification**: `DestinationId`, `Type` (`DestinationUpdated`/`NewReview`), `Title`, `Message` y `CreatedAt`. `UserNotification` (`UserId`, `NotificationId`, `IsRead`, `ReadAt`) guarda la lectura por usuario.
- **NotificationDispatcher**: reacciona a `DestinationUpdatedEvent` y `ReviewCreatedEvent`, crea notificaciones y las asigna a los usuarios interesados. Cubre 7.1–7.4.

## Monitoreo y auditoría

![Monitoreo y auditoría](https://raw.githubusercontent.com/Franco-y-la-Banda/App/main/design/modelo-de-dominio-monitoreo.png)

- **SearchLog**: `UserId`, `DestinationId`, `Query`, `Country`, `Region`, `ResultCount` y `CreatedAt`. Cubre 8.3.
- **ApiCallLog**: `Provider`, `Endpoint`, `DurationMs`, `Success`, `Error` y `CreatedAt`. Cubre 8.1.
- **DashboardAppService** consulta logs y agregados para las métricas; **AuditQueryService** consulta `AuditLog`/`IdentitySecurityLog` de ABP (8.2/8.4).

## Decisiones de diseño

- Cada agregado agrupa lo que debe cambiar junto y expone una única raíz (`User`, `Destination`, `Watchlist`, `Review`, `Experience`, `Notification`); `SearchLog` y `ApiCallLog` son raíces independientes.
- Los atributos sin identidad ni ciclo de vida propio son value objects (`Coordinate`, `Rating`, `Comment`, `NotificationPreference`, `ProfilePhoto`).
- `Notification` y `UserNotification` se separan porque el estado de lectura es por usuario.
- Identity, roles, permisos y auditoría los provee ABP (`<<external>>`); el modelo no los duplica.
- Los servicios de aplicación no se dibujan: orquestan los casos de uso sobre los agregados.