<img width="619" height="595" alt="Captura de pantalla 2026-03-04 212719" src="https://github.com/user-attachments/assets/2c618b5d-302e-44d4-b856-0deb2d620d1f" />

| Concepto | Descripción | Observaciones |
|----------|------------|---------------|
| Evento | Representa los eventos disponibles en el sistema de boletería. | Contiene nombre, fecha, hora, lugar, patrocinador y disponibilidad por zonas. |
| Zona | Representa las localidades dentro de un evento (Zona A, B y C). | Cada zona tiene una cantidad limitada de boletas disponibles. |
| Compra | Representa la reserva o compra realizada por un usuario. | Contiene información del comprador, cantidad de boletas, zonas seleccionadas, valor total y estado. |
| Usuario | Representa la persona que realiza la compra de boletas. | Se identifica por nombre y número de identificación. |
| Evento-Zona | Relaciona un evento con sus zonas disponibles. | Un evento tiene tres zonas predefinidas (A, B, C). |
| Evento-Compra | Relaciona las compras realizadas para un evento. | Un evento puede tener muchas compras, pero cada compra pertenece a un solo evento. |
| Usuario-Compra | Relaciona las compras con el usuario que las realiza. | Un usuario puede realizar varias compras, pero cada compra pertenece a un solo usuario. |

