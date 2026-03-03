| Concepto | Descripción | Observaciones |
|----------|------------|---------------|
| Evento | Representa los eventos disponibles en el sistema de boletería. | Contiene información como nombre, fecha, hora, lugar, patrocinador y disponibilidad por zonas (A, B, C). |
| Compra | Representa la reserva o compra realizada por un usuario para un evento. | Incluye datos del comprador, zonas seleccionadas, número de boletas, valor total y estado (Reservada, Pagada o Cancelada). |
| Usuario | Representa la persona que realiza la compra de boletas. | Se identifica mediante nombre y número de identificación. |
| Zona | Representa las localidades disponibles dentro de un evento (Zona A, B y C). | Cada zona tiene una cantidad limitada de boletas disponibles. |
| Evento-Compra | Relaciona las compras realizadas para un evento específico. | Un evento puede tener muchas compras, pero cada compra pertenece a un solo evento. |
| Compra-Usuario | Relaciona las compras con el usuario que las realiza. | Un usuario puede realizar varias compras, pero cada compra pertenece a un solo usuario. |
| Evento-Zona | Relaciona cada evento con sus zonas y la disponibilidad de boletas. | Cada evento tiene tres zonas predefinidas con capacidad fija inicial. |