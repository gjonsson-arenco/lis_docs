# Pase a producción: del ambiente de configuración al LIS operativo

Cómo se arma la instancia de producción a partir de la que se usó para
configurar y probar (QA), y cómo se la deja sin datos de prueba para empezar a
operar. Escrito para el pase de CEBAC (QA `qa.cebac.ankra-lis.com`,
producción `cebac.ankra-lis.com`); vale para cualquier cliente que configure
en una instancia y opere en otra.

## 1. Idea

La configuración se arma una sola vez, en QA, mientras se prueba: coberturas,
convenios, mapeos de sets, usuarios, sedes, puestos, filas, dispositivos,
reglas, integraciones. Producción no se vuelve a cargar a mano: se **restaura
la base de QA** y después se **borra lo operativo** que esa base trae (órdenes,
turnos, pacientes de prueba, autorizaciones, comprobantes, documentos, logs).

Las dos piezas:

| Paso | Herramienta | Dónde vive |
| --- | --- | --- |
| Restaurar QA en producción | `scripts/db-restore.sh` | lis-infra (runbook en [backups.md](./backups.md) §6) |
| Borrar lo operativo | `scripts/reset-operational-data.sh` → `php artisan lis:reset-operational-data` | lis-infra → lis-backend |

## 2. Qué borra y qué conserva el reset

La lista está en el código, en
`app/Services/Maintenance/OperationalDataReset.php`, en tres constantes:

- `OPERATIONAL`: se vacía siempre. Órdenes y requerimientos, muestras, el
  contador de numeración, turnos y sus eventos, pedidos de fila virtual,
  órdenes médicas y su circuito con el portal, documentos (tabla y archivos
  del disco), autorizaciones de broker, facturas, pagos, bitácoras
  (operación, integraciones, tareas, respaldos, lecturas de guías), y las
  tablas de Laravel (cola, cache, sesiones).
- `PATIENTS`: pacientes y su ficha (identificaciones, domicilios, perfiles de
  facturación, referencias externas, tutores, coberturas del paciente). Se
  vacía salvo `--keep-patients`.
- `CONFIGURATION`: todo lo demás, incluidas las `integration_inbound_cursors`
  (el cursor del feed de órdenes médicas: si se borrara, producción
  reimportaría todo el histórico del portal).

**Toda tabla de la base tiene que estar en una de las tres listas.** Si una
migración agrega una tabla y nadie la clasifica, el comando se niega a correr
y la nombra. Es a propósito: una tabla nueva se decide, no se adivina.

Aparte, el script de lis-infra vacía los **mensajes del chat** (`lis_chat`,
las conversaciones y canales quedan) y lo **enviado por la mensajería**
(`lis_messaging`), que el backend no administra.

No toca: Redis (locks y el ticket de acceso de ARCA), los adjuntos salientes
de la mensajería, la biblioteca de medios de los displays, los PDF de
indicaciones ni las importaciones de catálogo.

## 3. Secuencia del corte

Todo en el server de producción, salvo donde dice QA.

1. **En QA**: cerrar lo que no deba viajar. Anular autorizaciones de prueba
   que sigan vivas contra financiadores (`POST
   /api/v1/broker-transactions/{id}/cancel`); el reset borra la fila local,
   no la autorización en el financiador.
2. **En QA**: un respaldo a mano (Administración > Respaldos > Respaldar
   ahora) y copiar la carpeta al server de producción, por ejemplo a
   `/tmp/qa-backup/<fecha_hora>`. Verificar los SHA-256 contra `manifest.json`.
3. Parar la aplicación y restaurar las tres bases y los archivos
   (backups.md §6):

   ```bash
   cd /opt/lis/lis-infra
   docker compose -f docker-compose.yml -f docker-compose.prod.yml stop backend scheduler worker reverb chat-service messaging-service
   ./scripts/db-restore.sh /tmp/qa-backup/<fecha_hora> lis_production
   ./scripts/db-restore.sh /tmp/qa-backup/<fecha_hora> lis_chat
   ./scripts/db-restore.sh /tmp/qa-backup/<fecha_hora> lis_messaging
   docker run --rm -v lis-infra_backend-storage:/var/www/storage -v /tmp/qa-backup/<fecha_hora>:/b:ro alpine \
     sh -c 'cd /var/www/storage/app && tar -xzf /b/files.tar.gz && chown -R 82:82 /var/www/storage/app'
   docker compose -f docker-compose.yml -f docker-compose.prod.yml up -d backend scheduler worker reverb chat-service messaging-service
   docker compose -f docker-compose.yml -f docker-compose.prod.yml exec -T backend php artisan migrate --force
   docker compose -f docker-compose.yml -f docker-compose.prod.yml restart backend-proxy nginx
   ```

   El `restart` de nginx es obligatorio: resuelve la IP del backend al
   arrancar y, recreado el contenedor, sigue apuntando a la vieja (502).
4. **Reset**:

   ```bash
   ./scripts/reset-operational-data.sh
   ```

   Muestra el plan con las filas por tabla y pide escribir el nombre de la
   base. Con `--keep-patients` conserva los pacientes; con `--yes` no pregunta.
5. Lo que la copia de QA trae y producción necesita distinto:
   - **Dispositivos**: si la `APP_KEY` de producción es otra, las claves de
     acceso de displays y tótems (campo cifrado) quedan ilegibles. Regenerar
     cada una en Configuración > Dispositivos y reapuntar los equipos
     (`raspberry/set-url.sh`).
   - **Interruptores** en `lis-infra/.env`: `HEALTHBOOK_ENABLED`,
     `MEDICAL_ORDER_PULL_ENABLED`, `VIRTUAL_QUEUE_SYNC_ENABLED`,
     `LABCORE_ENABLED`, `MESSAGING_EVENTS_ENABLED`, `BILLING_AUTHORITY`. Se
     apagan durante el armado y se prenden para operar; después `up -d` de los
     contenedores que los leen.
   - **Broker gateway** (`lis-broker-gateway/.env.prod`): credenciales y modo
     de producción de cada financiador (p. ej. Sancor `D` → `P`).
   - **Emisor de la factura** (`lis-backend/.env.prod`, `BILLING_ISSUER_*`) y el
     certificado de ARCA de producción en `/opt/lis/secrets/arca`.
6. Un respaldo desde el panel y "Verificar", y dejar prendidos el respaldo
   programado y la verificación semanal.
7. Borrar `/tmp/qa-backup`.

## 4. Volver atrás

El reset no se deshace: se restaura el respaldo del paso 2 (o el que el LIS
hizo antes del corte) con `db-restore.sh`. Por eso el script insiste en el
respaldo previo.
