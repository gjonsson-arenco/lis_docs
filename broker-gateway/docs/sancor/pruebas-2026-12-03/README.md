# Sancor Salud · prueba del formulario 4 (2026-12-03)

La pidió Mariano Betta el 20/11/2026: cargar dos veces `660938 VITAMINA B 12 x 1`
al asociado de prueba, la segunda debería rechazar, y entonces informar el
formulario 4 **139232932** que él generó (vence 19/01/2027). Corrida desde el
gateway local (`adapters/sancor/`) contra la URL de producción con `D` en
MSH-11, prestador y efector `30672372697^CU`, prescriptor `86359^MN`, asociado
`121297/00`, token `9999`.

| # | Método | MSH-10 | Respuesta | Nº Sancor |
| --- | --- | --- | --- | --- |
| 1 | ZQA^Z02 660938 x1, sin F4 | 26120318442624840897 | B000 AUTORIZADA | 139712951 |
| 2 | ZQA^Z02 660938 x1, sin F4, repetida | 26120318442810013667 | B000 AUTORIZADA (no rechazó) | 139712953 |
| 3 | ZQA^Z02 660938 x1 con F4 139232932 en AUT-9 | 26120318443011619621 | B000 AUTORIZADA | 308204756 |
| 4 | ZQA^Z04 de 139712951 | 26120318451615629964 | M050 LA AUTORIZACION FUE ANULADA | 139712951 |
| 5 | ZQA^Z04 de 139712953 | 26120318451777783316 | M050 LA AUTORIZACION FUE ANULADA | 139712953 |
| 6 | ZQA^Z04 de 308204756 | 26120318451853657033 | M117 "No coincide N° de credencial ingresado con el de la autorización" | — |

Lo que se vio:

- La segunda carga **no rechazó**: Sancor dio una segunda autorización. O la
  regla de consumo no aplica al asociado de prueba, o se aplica por otro
  criterio. Se le pregunta a Mariano.
- El F4 sí se aceptó: la autorización salió en otra serie (308…), el PL vino
  como `C.E.B.A.C SRL` (en las otras dos `UNKNOWN`) y el prescriptor resuelto
  (`TROCCOLI WENK, ANGEL ENRIQUE`).
- **La autorización con F4 no se pudo anular** por su número: M117 con el PID
  en `UNKNOWN`, como si 308204756 no fuera una autorización del asociado.
  Queda abierta; se le pregunta a Mariano cómo se anula una autorización
  hecha con formulario (¿por el número del F4?).
- Los archivos `4-*`, `4b-*` y `5-*` son rechazos del propio adapter, sin
  llamar a Sancor: el script mandó `items` y Sancor anula la autorización
  entera. Las anulaciones reales son los `6-*`.

Archivos:

- `mensajes-hl7.txt`: cada mensaje enviado y su respuesta, legibles.
- `sancor-adapter.log`: la traza cruda del adapter de ese día.
- `N-*.req.json` / `N-*.json`: lo que el LIS mandaría al gateway y lo que el
  gateway devolvió en cada paso.
- `ZQA_Z02-enviado-2026-11-20-tal-cual.hl7`: el ZQA^Z02 del 20/11 byte a
  byte, con LF (0x0A) entre segmentos, para la consulta de Mariano sobre los
  separadores.

Pendiente con Sancor después de esta prueba: por qué no rechazó la repetida,
cómo se anula una autorización con F4, LF o CR, y la fecha de pase a `P`.
Para producción, vaciar `SANCOR_TOKEN_WILDCARD` en el on-prem: el comodín
9999 sólo vale para el asociado de prueba.
