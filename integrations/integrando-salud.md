# Integración con Integrando Salud

Cómo el laboratorio toma los pedidos médicos que los prescriptores cargan en
**Integrando Salud**, cómo les avisa en qué estado está cada pedido, y cómo
Integrando (o cualquier otro partner) consulta resultados e informes desde
**bitra care**, sin guardarlos. Diseño del 2026-11-19, propuesto por nosotros:
Integrando nos dio libertad para definir la integración, así que este
documento es a la vez el diseño interno y la base del brief que se les manda.

Integrando Salud **no es un financiador**: no pasa por el broker gateway. Es
un sistema externo más, como Labcore o bitra, y vive bajo el orquestador con
su propio adapter.

La versión para el equipo de Integrando Salud, sin nada interno, es
[integrando-salud-brief.md](./integrando-salud-brief.md): si cambia un
contrato acá, cambia allá.

Documentos relacionados: [event-driven-integrations.md](./event-driven-integrations.md)
(el circuito de eventos y la cara sincrónica de los adapters),
[medical-orders-sync.md](./medical-orders-sync.md) (la orden médica, su `uuid`
y su `origin`) y el README de `lis-healthbook-back` (la API de integración de
bitra, sus clientes y scopes).

## Qué se necesita

| # | Necesidad | Patrón | Quién la resuelve |
| --- | --- | --- | --- |
| 1 | Consultar los pedidos médicos de un paciente por DNI, y un pedido por su número | Sincrónico: alguien espera en el mostrador | lis-backend → adapter → Integrando |
| 2 | Avisar los cambios de estado del pedido: admitido, en proceso, fecha de promesa, finalizado parcial, finalizado, cancelado | Event-driven: el LIS emite, el orquestador rutea, el adapter avisa | lis-backend → orchestrator → adapter → Integrando |
| 3 | Que Integrando consulte resultados e informes PDF | API de servicio en la nube | bitra care, API de partners |

Se asume que el LIS tiene el circuito completo de estados de la orden
(muestra tomada, estudios validados, informe emitido). Este documento no lo
diseña: lo consume.

## Decisiones

- **Los pedidos se consultan al momento, no se replican.** No hay pull
  periódico de pedidos de Integrando. El paciente llega, la admisión consulta
  por DNI, y el pedido elegido se importa como una **orden médica** del LIS con
  `origin = integrando_salud` y su número de pedido como referencia. Así el
  LIS no se llena de pedidos de gente que nunca viene, y lo que sí viene entra
  por el camino que ya existe (orden médica → admisión → orden de laboratorio).
- **El pedido llega estructurado.** Integrando sabe qué estudios pidió el
  médico. No hay OCR ni IA: los códigos se traducen con las equivalencias por
  proveedor que ya tiene el LIS (`integration_code_mappings`, entidad
  `study_type`), igual que la traducción inversa de la búsqueda de pacientes
  en Labcore.
- **Un solo evento de estado, con la foto completa.** `order.status_changed`
  lleva la orden entera tal como quedó más el motivo del cambio. El adapter
  deriva el estado externo. Es la misma regla que los demás eventos: foto, no
  delta, así un aviso perdido se corrige con el siguiente.
- **El aviso es una señal, la API es la verdad.** Si un aviso no llega,
  Integrando puede consultar el estado y los resultados por la API en
  cualquier momento. Eso saca presión de garantizar entrega exacta de los
  avisos y hace que un reenvío manual sea inocuo.
- **Los resultados no viajan en el aviso.** El aviso dice "el pedido 4471 está
  finalizado"; los resultados y el PDF se leen de bitra care con credenciales
  propias. Integrando no guarda datos clínicos nuestros.
- **La API de partners vive en bitra care, no en el LIS.** El LIS es
  on-premise y no recibe conexiones de afuera. bitra es la nube del
  laboratorio, ya tiene órdenes, resultados y documentos, TLS, clientes de
  integración con token, scopes, IPs permitidas y log de requests.
- **Integrando sólo ve lo suyo.** Una orden es visible para un partner sólo si
  nació de un pedido de ese partner. La referencia viaja del LIS a bitra con la
  orden; bitra la guarda y la usa como regla de alcance.

## Piezas

| Pieza | Repo | Qué suma |
| --- | --- | --- |
| Backend | `lis-backend` | Origen `integrando_salud` en órdenes médicas, referencia externa del pedido, búsqueda de pedidos para la admisión, importación, evento `order.status_changed`, proveedor `integrando_salud` con sus mapeos y reglas. |
| Orchestrator | `lis-orchestrator` | El bloque de variables del proveedor nuevo. Nada más: rutea por nombre de evento y ya soporta `event_type` nuevos. |
| Adapter | `lis-adapters/lis-adapter-integrando-salud` (NestJS, puerto **3023**, mismo molde que el de Healthbook) | Cara sincrónica: pedidos por DNI y por número, traducidos al canónico del LIS. Cara de eventos: `notify-status`, que traduce la orden al aviso de Integrando. Modo `stub` y `http`. Stateless. |
| bitra care | `lis-healthbook/lis-healthbook-back` | Referencias de partner en la orden, tipo de cliente `partner`, scopes `results.read` y `documents.read`, endpoints de la API de partners por número de pedido. |
| Integrando Salud | de ellos | API de pedidos (consulta) y endpoint para recibir avisos. Lo que les proponemos está en "Contrato con Integrando". |

## Parte 1: consultar pedidos

### Qué ve admisión

En *Admisión por pasos*, *Admisión rápida* y el alta de *Órdenes médicas*, al
identificar al paciente por documento, aparecen debajo de sus órdenes médicas
del LIS las de Integrando que todavía no se importaron, con el rótulo "En
Integrando Salud". Elegir una la importa como orden médica y sigue el flujo de
siempre. También se puede pegar un número de pedido (el que trae impreso o en
el QR) y traer ese pedido directo.

Si Integrando no contesta, la admisión sigue con lo local y avisa que la
consulta externa no estuvo disponible, como hace el lookup de pacientes.

### lis-backend

| Método y ruta | Auth | Para qué |
| --- | --- | --- |
| `GET /api/v1/medical-orders/lookup?document_type=&document_number=` | usuario, `medical_orders.view` | `data.local` (órdenes médicas del LIS del paciente, forma de `GET /medical-orders`) y `data.external` (pedidos de Integrando no importados, ya traducidos). `meta.external_unavailable` si el adapter o Integrando no contestaron. Timeout corto, la búsqueda local no depende de la externa. |
| `GET /api/v1/medical-orders/lookup/{provider}/{external_number}` | ídem | Un pedido por número, traducido. `404` si Integrando no lo tiene; `409 AlreadyImported` con la orden médica del LIS si ya se importó. |
| `POST /api/v1/medical-orders/import` | `medical_orders.create` | `{ provider, external_number, patient_id }`: vuelve a pedir el pedido, lo importa como orden médica y devuelve la orden. Idempotente por `(provider, external_number)`. |

Cómo se importa:

- Se crea `medical_orders` con `origin = integrando_salud`, `channel =
  integrando`, `status = new`, `issued_at` la fecha del pedido, `diagnosis`,
  `notes`, el médico tal como viene (`physician_name`, `physician_license`,
  `physician_specialty`) y, si la matrícula casa con el catálogo, el
  `physician_id`.
- Los estudios entran con `source = integrando`. Los que se tradujeron van con
  su `study_type_id`; los que no, quedan con el código y el nombre de origen
  para que admisión los resuelva a mano, igual que un estudio que la IA no
  casó.
- Se guarda la referencia en `medical_order_external_references` (ver "Datos
  nuevos"). Un pedido ya importado no se ofrece de nuevo en `external`.
- El paciente lo elige admisión. Si el pedido trae un DNI que no está en el
  LIS, el alta del paciente va primero, como siempre; el pedido trae nombre,
  apellido, fecha de nacimiento y sexo para prellenar.
- La importación **sí** emite `medical_order.created`: si el paciente usa
  bitra, la ve en la app como cualquier otra.

### Contrato pedido → orden médica

El adapter devuelve el pedido en la forma del LIS:

```json
{
  "external_number": "IS-2026-004471",
  "issued_at": "2026-11-18",
  "valid_until": "2026-12-18",
  "patient": {
    "document": { "type_code": "DNI", "number": "30463017" },
    "first_name": "Ana", "last_name": "Pérez", "birth_date": "1979-02-03", "gender": "female",
    "coverage": { "code": "OSDE", "plan": "210", "affiliate_number": "61234567801" }
  },
  "physician": { "name": "GÓMEZ, Gustavo", "license_type": "MN", "license": "4227", "specialty": "Clínica médica" },
  "diagnosis": "Control anual",
  "notes": "Ayuno de 8 horas",
  "studies": [
    { "code": "660105", "name": "HEMOGRAMA COMPLETO", "quantity": 1 }
  ]
}
```

Los códigos (`document.type_code`, `coverage.code`, `studies[].code`) viajan
tal como los usa Integrando. El backend los traduce con
`IntegrationCodeReverseResolver` sobre el proveedor `integrando_salud`; lo que
no tiene equivalencia viaja `null` y el formulario lo pide. Qué nomenclador
usa Integrando para los estudios es una de las preguntas abiertas: si es NBU,
el mapeo arranca casi vacío con `passthrough`.

### lis-adapter-integrando-salud (cara sincrónica)

Con `X-Internal-Token`:

| Método y ruta | Para qué |
| --- | --- |
| `GET /api/v1/medical-orders?document_type=&document_number=` | Los pedidos vigentes del paciente, traducidos. `meta.truncated` si Integrando devolvió el máximo. |
| `GET /api/v1/medical-orders/{external_number}` | Un pedido. `404` con `{ error: { code: "MedicalOrderNotFound" } }`. |

Errores como en los otros adapters: `503 SERVICE_UNAVAILABLE` si Integrando
no contesta o da 5xx, `504 TIMEOUT`, `422 PROVIDER_AUTH_ERROR` si rechaza las
credenciales. El backend convierte cualquiera en `meta.external_unavailable`.

## Parte 2: avisar cambios de estado

### El evento `order.status_changed`

Lo emite el backend después del commit, cada vez que cambia el estado de la
orden o de alguno de sus estudios, o la fecha de promesa. Entra en el catálogo
`IntegrationEvents`:

| Campo | Valor |
| --- | --- |
| `event_name` | `order.status_changed` |
| `event_type` | `notify-status` |
| filtros de regla | `origin_codes`, `service_codes` |
| payload | la orden completa (`OrderIntegrationPayloadBuilder`, el mismo de `order.created`) más `change` |

```json
"change": {
  "reason": "study_validated",
  "previous_status": "in_progress",
  "status": "in_progress",
  "previous_promised_for": "2026-11-21T00:00:00-03:00",
  "promised_for": "2026-11-21T00:00:00-03:00",
  "study_id": 812,
  "occurred_at": "2026-11-19T15:02:11-03:00"
}
```

`reason` vale `admitted`, `samples_registered`, `promised_for_changed`,
`study_validated`, `report_issued`, `completed`, `cancelled`. El adapter no
necesita `reason` para calcular el estado externo (lo saca de la foto), pero
sirve para el texto del aviso y para la trazabilidad.

El payload de la orden ya lleva `order.status`, `order.promised_for` y, por
estudio, `status` y `promised_for`. Se le agrega lo que un partner necesita
para reconocer la orden como suya y para que bitra la alcance:

```json
"order": {
  "…": "…",
  "medical_order": { "id": 310, "uuid": "…", "origin": "integrando_salud", "number": "OM-20260310" },
  "external_references": [
    { "provider": "integrando_salud", "external_number": "IS-2026-004471" }
  ]
},
"documents": [
  { "type": "report", "scope": "final", "issued_at": "2026-11-21T10:40:00-03:00", "storage": { "driver": "s3", "bucket": "…", "key": "…" } }
]
```

`external_references` sale también en `order.created` y `order.updated`: es lo
que bitra guarda para el alcance de la API de partners (Parte 3). `documents`
lista los informes emitidos (parciales y final) con su ubicación; a Integrando
no le viaja la ubicación, sólo le sirve a bitra.

### Estado externo

El adapter lo deriva de la foto. Un solo vocabulario hacia afuera:

| Estado externo | Cuándo |
| --- | --- |
| `admitted` | La orden existe y ninguna muestra fue tomada. |
| `in_progress` | Al menos una muestra tomada y ningún estudio validado. |
| `partially_completed` | Al menos un estudio validado y al menos uno pendiente. |
| `completed` | Todos los estudios validados y el informe final emitido. |
| `cancelled` | La orden cancelada, o todos sus estudios dados de baja. |

`promised_for` viaja siempre: el de la orden y el de cada estudio. Un cambio
de fecha de promesa sin cambio de estado es un aviso igual, con
`reason = promised_for_changed`.

### Ruteo

- Regla `order.status_changed → integrando_salud`, sin filtros (o con filtro
  de origen si el laboratorio quiere acotarla).
- **El adapter decide si el aviso aplica.** Si la orden no tiene una referencia
  a `integrando_salud`, contesta `200 { status: "skipped", reason:
  "NotAnIntegrandoOrder" }`: en `integration_logs` queda `received` con esa
  respuesta, como los `PatientNotRegistered` de bitra. No es error ni se
  reintenta. Es más barato que un filtro nuevo en las reglas, y el día que
  haya dos partners cada adapter filtra lo suyo.
- También conviene rutear `order.created`, `order.updated` y
  `order.patient_reassigned` a Integrando con el mismo `notify-status`: el alta
  es el primer "admitido", y un cambio de estudios cambia qué se va a informar.
  El adapter trata los cuatro eventos igual: traduce la foto y avisa.

### lis-adapter-integrando-salud (cara de eventos)

`POST /api/v1/orders/status` con `X-Internal-Token` y el payload del evento.
Respuestas: `200 { status: "sent", external_id }` cuando Integrando aceptó,
`200 { status: "skipped", reason }`, o los errores tipados de siempre. El
`external_id` es el id del aviso que devuelve Integrando, para la
trazabilidad.

Idempotencia: el aviso lleva el `event_id` del LIS como `notification_id`.
Integrando debe tratar dos avisos con el mismo id como uno. Y como cada aviso
lleva el estado completo, procesar el último siempre deja el estado correcto
aunque uno anterior se haya perdido o llegado tarde: Integrando compara
`occurred_at` y descarta lo más viejo.

## Parte 3: resultados e informes desde bitra care

### Cliente de partner

Un cliente de integración más en bitra, con `provider = integrando_salud` y
un tipo nuevo, `partner`: a diferencia de `labcore` y `arenco`, un partner
**lee**, no escribe, y sólo lo que le pertenece. Se crea con
`integration:client-create integrando-salud integrando_salud --scopes
results.read,documents.read`, con IPs permitidas. Un cliente por laboratorio:
bitra es por cliente (`cebac.bitra-care.com`), así que la credencial ya
identifica al laboratorio.

Scopes nuevos en `IntegrationScope`:

| Scope | Qué permite |
| --- | --- |
| `results.read` | Estado y resultados de las órdenes que nacieron de un pedido del partner. |
| `documents.read` | Descargar los informes PDF de esas órdenes. |

### Alcance

bitra guarda, por orden, sus referencias de partner (tabla
`order_partner_references`: `order_id`, `provider`, `external_number`), que
llegan en `external_references` del `PUT /integration/orders/{number}` que el
LIS ya manda. Cada endpoint de la API de partners filtra por el `provider` del
cliente autenticado: una orden sin referencia a ese provider es `404`, nunca
`403`, para no confirmar que existe.

### Endpoints

Base `/api/v1/partner`, `X-Internal-Token`, `throttle:integration`,
`integration.log` (ya registra método, ruta, recurso, status y
`correlation_id` por cliente):

| Método y ruta | Scope | Respuesta |
| --- | --- | --- |
| `GET /medical-orders/{external_number}` | `results.read` | El pedido tal como lo ve el laboratorio: `status` (el vocabulario externo de la Parte 2), `promised_for`, la orden del LIS (`number`, `admitted_at`), los estudios con su `status` y `promised_for`, y la lista de informes disponibles (`documents[].{id, scope, issued_at}`). `404` si no es suyo o no está. |
| `GET /medical-orders/{external_number}/results` | `results.read` | Los resultados validados: por estudio, cada análisis con `value`, `unit`, `reference_range`, `flag`, `method`, `validated_at`. Sólo lo validado; lo pendiente va con `status` y sin valor. Misma forma que `GET /orders/{order}/results` del portal, sin el historial del paciente. |
| `GET /medical-orders/{external_number}/documents/{document}` | `documents.read` | El PDF. Por defecto, una **URL firmada de S3 de vida corta** en `{ url, expires_at }`; con `Accept: application/pdf`, el stream directo. |
| `GET /medical-orders/changes?after=` | `results.read` | Feed de cambios de los pedidos del partner, con cursor opaco, como el que bitra ya expone para órdenes médicas y fila virtual. Es el camino para un partner que prefiere leer en vez de recibir avisos, y el de resincronización para el que recibe avisos y perdió alguno. |

Cada lectura queda en la auditoría de bitra (`AuditAction::ResultsViewed`,
`DocumentDownloaded`) con el cliente como actor y el paciente como sujeto,
igual que las lecturas del portal: el paciente podría ver en su app quién
accedió a sus resultados.

### De dónde salen los datos

Hoy órdenes, resultados y documentos los escribe en la base de bitra el worker
de Labcore por la API `custom/*` de v1, y las órdenes también llegan del LIS
por `PUT /integration/orders/{number}`. La API de partners lee lo que hay,
venga de donde venga. Cuando el circuito de resultados LIS → bitra reemplace
al worker, la API no cambia.

## Contrato con Integrando

Lo que les pedimos, o lo que definimos juntos si no lo tienen:

**Consulta de pedidos** (ellos exponen, nosotros consumimos desde el adapter):

| | Para qué |
| --- | --- |
| `GET /pedidos?tipo_documento=&documento=&estado=vigente` | Pedidos vigentes del paciente destinados a laboratorio. |
| `GET /pedidos/{numero}` | Un pedido. |

Campos mínimos por pedido: número, fecha de emisión, vigencia, paciente
(documento, nombre, apellido, nacimiento, sexo, cobertura y afiliado),
prescriptor (nombre, tipo y número de matrícula, especialidad), diagnóstico,
indicaciones, y los estudios con código, nomenclador y cantidad. Autenticación
con credenciales por laboratorio (API key o OAuth2 client credentials; lo
que tengan).

**Avisos de estado** (ellos reciben, el adapter envía):

```
POST {su_url}/laboratorios/avisos
{
  "notification_id": "evt_01m270yjmbqj79k796805ag8bm",
  "occurred_at": "2026-11-19T15:02:11-03:00",
  "laboratory": { "code": "cebac", "name": "CEBAC" },
  "medical_order": { "number": "IS-2026-004471" },
  "order": { "number": "20260310", "admitted_at": "2026-11-19T09:12:00-03:00" },
  "status": "partially_completed",
  "promised_for": "2026-11-21",
  "studies": [
    { "code": "660105", "name": "HEMOGRAMA COMPLETO", "status": "completed", "promised_for": "2026-11-20" },
    { "code": "660245", "name": "GLUCEMIA", "status": "in_progress", "promised_for": "2026-11-21" }
  ],
  "results": {
    "api": "https://cebac.bitra-care.com/api/v1/partner/medical-orders/IS-2026-004471",
    "documents": [ { "id": 9912, "scope": "partial", "issued_at": "2026-11-19T15:00:00-03:00" } ]
  }
}
```

Respuesta esperada: `200` o `202` con `{ "id": "…" }`. Un `4xx` es rechazo
(no se reintenta; queda `error` en el LIS para revisar), un `5xx` o timeout se
reintenta con el backoff del orquestador. Idempotente por `notification_id`.
Firmamos el cuerpo con HMAC en un header (`X-Signature`, secreto por
laboratorio) para que verifiquen el origen.

## Datos nuevos

**lis-backend**

- `medical_orders.origin` admite `integrando_salud`; `channel` admite
  `integrando`.
- `medical_order_external_references`: `medical_order_id`, `provider_id`,
  `external_number`, `imported_at`, `payload` (el pedido tal como vino, para
  auditoría). Únicos `(provider_id, external_number)` y `(medical_order_id,
  provider_id)`. Es el espejo de `patient_external_references`; no se reusa
  `medical_order_imports`, que es el cursor de bitra con otra semántica.
- `medical_order_studies.source` admite `integrando`; `external_code` y
  `external_name` para los que no se tradujeron.
- Proveedor `integrando_salud` en `IntegrationProvidersSeeder`, con
  `passthrough` en `study_type`, `identification_type` e `insurance_type`;
  reglas `order.created`, `order.updated`, `order.patient_reassigned` y
  `order.status_changed → integrando_salud` (`notify-status`), inactivas en el
  seed de CEBAC hasta tener credenciales.
- `order.external_references` y `order.medical_order` en
  `OrderIntegrationPayloadBuilder`; `documents` con los informes emitidos.

**lis-healthbook-back**

- `order_partner_references` (`order_id`, `provider`, `external_number`),
  cargada desde `external_references` del `PUT /integration/orders/{number}`.
- `IntegrationProvider::IntegrandoSalud`, `IntegrationClient.kind`
  (`system` | `partner`), scopes `results.read` y `documents.read`.
- Rutas `/api/v1/partner/*`.

## Configuración

| lis-backend | lis-orchestrator | lis-adapter-integrando-salud |
| --- | --- | --- |
| `LIS_ADAPTER_INTEGRANDO_BASE_URL`, `LIS_ADAPTER_INTEGRANDO_INTERNAL_TOKEN`, `LIS_ADAPTER_INTEGRANDO_TIMEOUT_SECONDS`, `LIS_ADAPTER_INTEGRANDO_MEDICAL_ORDER_LOOKUP` (flag) | `INTEGRANDO_ADAPTER_URL`, `INTEGRANDO_ADAPTER_INTERNAL_TOKEN` | `PORT` (3023), `INTERNAL_TOKEN`, `INTEGRANDO_MODE` (`stub` \| `http`), `INTEGRANDO_API_URL`, `INTEGRANDO_API_KEY`, `INTEGRANDO_NOTIFY_URL`, `INTEGRANDO_SIGNING_SECRET`, `LABORATORY_CODE`, `BITRA_PARTNER_API_URL` (la URL que va en `results.api`) |

En bitra, `BITRA_PARTNER_API_URL` no existe: es la propia URL pública del
cliente. El adapter la necesita sólo para armar el link del aviso.

## Preguntas para Integrando

1. ¿Tienen API de pedidos para laboratorios? Si sí, su documentación y un
   entorno de prueba; si no, ¿les sirve el contrato de arriba?
2. ¿Qué nomenclador usan para los estudios (NBU, propio)? Define cuánto mapeo
   hay que cargar.
3. ¿Cómo autentican a cada laboratorio y cómo lo identifican en los avisos?
4. ¿Reciben avisos por webhook o prefieren leer el feed de cambios de bitra?
   Podemos dar las dos cosas.
5. ¿Qué consentimiento del paciente tienen para que el laboratorio les
   devuelva resultados? Define si la API de partners necesita una marca de
   consentimiento por pedido.
6. Volúmenes esperados y límites de tasa, de los dos lados.

## Orden de implementación

1. **Pedidos** (Parte 1): adapter con stub, lookup e importación en el
   backend, pantalla en admisión. No depende de Integrando: el stub alcanza
   para probar punta a punta, y el contrato se ajusta cuando contesten.
2. **Avisos** (Parte 2): `order.status_changed` y `notify-status`. Depende de
   que el circuito de estados emita; el adapter se prueba contra un receptor
   de juguete.
3. **API de partners en bitra** (Parte 3): referencias, cliente `partner`,
   scopes, endpoints. Independiente de 1 y 2; la hace el equipo de bitra con
   este documento como brief.
4. Homologación con Integrando con el cliente de QA de bitra
   ([bitra-qa](../infra/cebac-bitra-aws.md)) y el adapter en `http`.
