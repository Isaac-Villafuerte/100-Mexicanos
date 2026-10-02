# Pendientes desde el playbook

> Dirección **playbook/operación → este proyecto**. Se marca [x] en el mismo commit que lo aplica y no se borran los aplicados.

## Desde operaciones del VPS (2026-10-02)

> Encontrado al diagnosticar los 500 intermitentes del VPS (bitácora `~/Documents/XidoTec/VPS/mantenimiento/2026-10-02-diagnostico-500-passenger/`).
> Este piloto se va a retirar y lo sustituye **jueguntas**; lo más simple puede ser darlo de baja.

- [ ] Decidir la **baja** de la app `100Mexicanos` (`100mexicanos.xido.app`, cuenta `xido`, Application Manager): hoy ocupa un lugar del pool de Passenger, compartido por las 24 apps del servidor — verificar: ya no aparece en `uapi PassengerApps list_applications`.
- [ ] Si sigue viva: rechaza peticiones por CORS (`Error: No permitido por CORS`, 13 veces, la última 28/09) y por tamaño (`PayloadTooLargeError: request entity too large`). Revisar la lista de orígenes permitidos y el límite del body parser.
