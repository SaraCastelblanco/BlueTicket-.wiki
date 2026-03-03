Un usuario frecuente de eventos como conciertos, obras de teatro y espectáculos ha tenido dificultades para llevar el control de las boletas que compra y para conocer la disponibilidad de entradas antes de asistir a un evento. Debido a esto, surge la necesidad de desarrollar un sistema que permita gestionar la información de los eventos y la venta de boletas de manera organizada y centralizada.

El usuario desea contar con un listado de eventos donde se pueda almacenar por cada uno el nombre del evento, la fecha, la hora, el lugar, el patrocinador y la cantidad de boletas disponibles por cada zona (Zona A, Zona B y Zona C). El sistema debe permitir adicionar nuevos eventos en cualquier momento y mantener actualizada la información de disponibilidad.

Cuando el usuario selecciona un evento, debe poder visualizar su información general y la cantidad de boletas disponibles por zona. A partir de esta información, podrá realizar una reserva seleccionando la cantidad de boletas por cada zona, con un máximo de 10 boletas por transacción.

Para completar la reserva, el sistema debe solicitar el nombre y la cédula del comprador, así como el método de pago (tarjeta de crédito, tarjeta débito o PSE). Una vez realizada la reserva, las boletas deben descontarse automáticamente del inventario y la compra debe registrarse con estado "Reservada".

Posteriormente, el usuario debe poder reportar el pago ingresando su número de identificación y el número de comprobante. El sistema debe validar que exista una reserva asociada y que el valor pagado corresponda exactamente al valor total de la compra. Si la validación es correcta, el estado de la compra debe cambiar a "Pagada".

En caso de que el pago no se realice dentro de un período máximo de 24 horas, la reserva debe cancelarse automáticamente y las boletas deben volver a estar disponibles para otros usuarios.

Con toda esta información, el sistema debe permitir realizar las siguientes búsquedas y consultas:

- Buscar eventos utilizando una parte del nombre.
- Visualizar la cartelera completa con la disponibilidad por zona.
- Consultar las compras realizadas mediante el número de identificación.
- Ver el estado de cada compra (Reservada, Pagada o Cancelada).