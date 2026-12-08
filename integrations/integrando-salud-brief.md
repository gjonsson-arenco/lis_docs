# Integración Integrando Salud ↔ ankra lis / bitra care

Propuesta técnica para el equipo de Integrando Salud. Versión 1, 2026-11-19.

## Objetivo

Que un paciente con un pedido médico cargado en Integrando Salud pueda
presentarse en un laboratorio que usa **ankra lis**, que el laboratorio tome
ese pedido sin volver a cargarlo, que Integrando Salud sepa en todo momento en
qué estado está, y que pueda consultar los resultados y el informe cuando
estén listos, sin tener que guardarlos.

## Quiénes intervienen

| Sistema | Qué es | Dónde corre |
| --- | --- | --- |
| **Integrando Salud** | La plataforma donde el prescriptor carga el pedido médico. | Su nube. |
| **ankra lis** | El sistema de gestión del laboratorio: admisión, toma de muestras, validación de resultados, emisión de informes. | En la infraestructura de cada laboratorio. **No recibe conexiones desde internet**: todo lo que sale hacia Integrando lo inicia el laboratorio. |
| **bitra care** | La nube del laboratorio: portal y app del paciente, y la API pública del laboratorio. Cada laboratorio tiene su instancia con dominio propio, por ejemplo `https://<laboratorio>.bitra-care.com`. | AWS. |

Por eso la integración tiene tres patas, cada una con un dueño claro:

| Pata | Sentido | Quién expone | Quién consume |
| --- | --- | --- | --- |
| 1. Consulta de pedidos | Integrando → laboratorio | **Integrando Salud** (API de pedidos) | ankra lis, al momento de la admisión |
| 2. Avisos de estado | laboratorio → Integrando | **Integrando Salud** (endpoint receptor) | ankra lis, cada vez que cambia el estado |
| 3. Resultados e informes | Integrando → laboratorio | **bitra care** (API de partners) | Integrando Salud, cuando quiera |

## El flujo, de punta a punta

1. El prescriptor carga el pedido en Integrando Salud. El paciente va al
   laboratorio con su DNI, y opcionalmente con el número de pedido o un QR.
2. En la admisión, ankra lis consulta a Integrando los pedidos vigentes de ese
   DNI (o el pedido por número) y los muestra al operador junto con lo que el
   laboratorio ya tenía.
3. El operador elige el pedido. ankra lis lo importa, lo convierte en una orden
   de laboratorio y la admite. Ahí sale el **primer aviso**: `admitted`, con la
   fecha de promesa.
4. A medida que la orden avanza (muestra tomada, estudios validados, informe
   parcial, informe final, cancelación, cambio de fecha de promesa), ankra lis
   manda un aviso por cada cambio, siempre con el estado completo del pedido.
5. Cuando Integrando quiere mostrar resultados, los lee de la API de partners
   de bitra care con sus credenciales, usando el número de pedido. El informe
   PDF se obtiene por una URL firmada de vida corta. Integrando no necesita
   guardar resultados ni PDFs.

```
 Prescriptor      Integrando Salud          ankra lis (laboratorio)        bitra care
     │  carga pedido     │                           │                           │
     ├──────────────────►│                           │                           │
     │                   │   GET /pedidos?documento  │  paciente en admisión     │
     │                   │◄──────────────────────────┤                           │
     │                   ├── pedidos vigentes ──────►│                           │
     │                   │                           │  importa, admite          │
     │                   │◄─ POST aviso: admitted ───┤                           │
     │                   │◄─ POST aviso: in_progress ┤  (muestra tomada)         │
     │                   │◄─ POST aviso: partially…  ┤  (estudios validados)     │
     │                   │◄─ POST aviso: completed ──┤  (informe final)          │
     │                   │                           │  resultados y PDF ───────►│
     │                   ├── GET /partner/medical-orders/{numero}/results ──────►│
     │                   │◄── resultados validados ─────────────────────────────┤
     │                   ├── GET …/documents/{id} ──────────────────────────────►│
     │                   │◄── URL firmada del PDF ──────────────────────────────┤
```

Dos principios que atraviesan todo:

- **Cada aviso lleva el estado completo**, no la diferencia con el anterior.
  Procesar el último aviso siempre deja el estado correcto, aunque uno
  anterior se haya perdido o llegado fuera de orden.
- **El aviso es una señal; la API de bitra care es la fuente de verdad.** Si un
  aviso no llega, el estado y los resultados se pueden consultar igual en
  cualquier momento, y hay un feed de cambios para resincronizar.

## Pata 1: la API de pedidos de Integrando Salud

Lo que ankra lis necesita consumir. Si ya tienen una API equivalente, nos
adaptamos a ella; si no, proponemos esta.

### Endpoints

| Método y ruta | Para qué |
| --- | --- |
| `GET /pedidos?tipo_documento=DNI&documento=30463017&estado=vigente` | Los pedidos vigentes del paciente destinados a laboratorio de análisis clínicos. Lista, posiblemente vacía. |
| `GET /pedidos/{numero}` | Un pedido por su número. `404` si no existe. |

Tiempo de respuesta esperado: menos de 2 segundos. Hay un operador esperando
con el paciente enfrente; si la consulta tarda más, la admisión sigue sin
Integrando y el pedido se carga a mano.

### El pedido

```json
{
  "numero": "IS-2026-004471",
  "fecha_emision": "2026-11-18",
  "vigencia_hasta": "2026-12-18",
  "estado": "vigente",
  "paciente": {
    "tipo_documento": "DNI",
    "documento": "30463017",
    "apellido": "Pérez",
    "nombre": "Ana",
    "fecha_nacimiento": "1979-02-03",
    "sexo": "F",
    "cobertura": { "codigo": "OSDE", "nombre": "OSDE", "plan": "210", "afiliado": "61234567801" }
  },
  "prescriptor": {
    "apellido_nombre": "GÓMEZ, Gustavo",
    "tipo_matricula": "MN",
    "matricula": "4227",
    "especialidad": "Clínica médica"
  },
  "diagnostico": "Control anual",
  "indicaciones": "Ayuno de 8 horas",
  "estudios": [
    { "codigo": "660105", "nomenclador": "NBU", "descripcion": "HEMOGRAMA COMPLETO", "cantidad": 1 },
    { "codigo": "660245", "nomenclador": "NBU", "descripcion": "GLUCEMIA", "cantidad": 1 }
  ]
}
```

Campos mínimos: número, fecha de emisión, vigencia, paciente (documento,
nombre, apellido, nacimiento, sexo, cobertura y afiliado si los hay),
prescriptor (nombre, tipo y número de matrícula), y los estudios con código,
nomenclador y descripción. El resto es bienvenido pero opcional.

Sobre los **códigos de estudio**: el laboratorio traduce los códigos de
Integrando a su propio catálogo con una tabla de equivalencias que administra
él. Si usan NBU, la equivalencia es casi directa. Si usan un nomenclador
propio, necesitamos el listado completo para precargar la tabla. Un estudio
sin equivalencia no bloquea la importación: el operador lo resuelve a mano.

### Autenticación

Credenciales **por laboratorio**: cada laboratorio que use ankra lis tiene las
suyas, así Integrando sabe quién consultó qué. Nos sirve API key en header o
OAuth2 client credentials; lo que ya tengan.

## Pata 2: avisos de estado

Lo que ankra lis le manda a Integrando cada vez que cambia el estado de un
pedido que el laboratorio tomó. Integrando expone un endpoint receptor; la URL
la define Integrando.

### El aviso

```
POST https://<integrando>/laboratorios/avisos
Content-Type: application/json
X-Laboratory: cebac
X-Signature: sha256=<HMAC-SHA256 del cuerpo con el secreto del laboratorio>
```

```json
{
  "notification_id": "evt_01m270yjmbqj79k796805ag8bm",
  "occurred_at": "2026-11-19T15:02:11-03:00",
  "laboratory": { "code": "cebac", "name": "CEBAC" },
  "medical_order": { "number": "IS-2026-004471" },
  "order": { "number": "20260310", "admitted_at": "2026-11-19T09:12:00-03:00" },
  "status": "partially_completed",
  "promised_for": "2026-11-21",
  "reason": "study_validated",
  "studies": [
    { "code": "660105", "name": "HEMOGRAMA COMPLETO", "status": "completed", "promised_for": "2026-11-20" },
    { "code": "660245", "name": "GLUCEMIA", "status": "in_progress", "promised_for": "2026-11-21" }
  ],
  "results": {
    "api": "https://cebac.bitra-care.com/api/v1/partner/medical-orders/IS-2026-004471",
    "documents": [
      { "id": 9912, "scope": "partial", "issued_at": "2026-11-19T15:00:00-03:00" }
    ]
  }
}
```

| Campo | Qué es |
| --- | --- |
| `notification_id` | Identificador único del aviso. Dos avisos con el mismo id son el mismo: procesar uno solo. |
| `occurred_at` | Cuándo ocurrió el cambio en el laboratorio. Si llega un aviso con `occurred_at` anterior al último procesado para ese pedido, descartarlo. |
| `medical_order.number` | El número de pedido de Integrando. Es la clave de todo. |
| `order` | La orden del laboratorio en la que se tomó el pedido. Sólo informativa. |
| `status` | El estado del pedido en el laboratorio (tabla de abajo). |
| `promised_for` | Fecha prometida de entrega del informe completo. Puede cambiar; un cambio genera un aviso. |
| `reason` | Qué disparó el aviso: `admitted`, `samples_registered`, `promised_for_changed`, `study_validated`, `report_issued`, `completed`, `cancelled`, `updated`. Para texto y trazabilidad; el estado se lee de `status`. |
| `studies[]` | Cada estudio del pedido con su estado y su fecha prometida. Con el código de Integrando cuando hay equivalencia; si no, el del laboratorio. |
| `results.api` | La URL de este pedido en la API de partners del laboratorio (pata 3). |
| `results.documents[]` | Los informes ya emitidos (`scope`: `partial` o `final`), para pedirlos por la API. |

### Estados

| `status` | Significa |
| --- | --- |
| `admitted` | El laboratorio tomó el pedido. Todavía no hay muestra. |
| `in_progress` | Hay al menos una muestra tomada y ningún resultado validado. |
| `partially_completed` | Hay al menos un estudio con resultado validado y al menos uno pendiente. Puede haber informe parcial. |
| `completed` | Todos los estudios validados y el informe final emitido. |
| `cancelled` | La orden se canceló, o todos sus estudios se dieron de baja. |

Por estudio, `status` vale `pending`, `in_progress`, `completed` o `cancelled`.

### Qué esperamos del receptor

- Responder `200` o `202` con `{ "id": "<id del aviso en Integrando>" }`.
- Un `4xx` lo tomamos como rechazo definitivo: no reintentamos, y queda
  visible para el laboratorio como error a revisar.
- Un `5xx`, un timeout o una conexión caída se reintentan con espera
  creciente durante varias horas. Por eso la idempotencia por
  `notification_id` importa.
- Verificar `X-Signature` con el secreto que acordemos por laboratorio.
- Si prefieren no recibir avisos, la alternativa es **leer el feed de cambios**
  de la pata 3 cada cierto tiempo. Podemos dar las dos cosas.

## Pata 3: la API de partners de bitra care

Lo que Integrando consume para mostrar estado, resultados e informes. La
expone bitra care, en el dominio de cada laboratorio.

### Acceso

- Base: `https://<laboratorio>.bitra-care.com/api/v1/partner`.
- Header `X-Internal-Token` con el token que el laboratorio le entrega a
  Integrando. Un token por laboratorio. Se puede restringir a una lista de IPs
  de origen.
- Permisos del token: `results.read` (estado y resultados) y `documents.read`
  (descarga de informes).
- Límite de tasa razonable por token (a acordar; pensamos en el orden de
  cientos de requests por minuto).
- Todo acceso queda auditado con fecha, cliente, pedido y paciente. El
  paciente puede ver en su app quién accedió a sus resultados.

### Alcance

Integrando ve **únicamente los pedidos que nacieron en Integrando** y que el
laboratorio tomó. Un pedido que no es de Integrando, o que el laboratorio no
tomó, responde `404`. Nunca se expone el resto de la actividad del paciente.

### Endpoints

| Método y ruta | Permiso | Devuelve |
| --- | --- | --- |
| `GET /medical-orders/{numero}` | `results.read` | Estado del pedido: `status`, `promised_for`, la orden del laboratorio, los estudios con su estado y los informes disponibles. La misma forma que el aviso, sin `notification_id` ni `reason`. |
| `GET /medical-orders/{numero}/results` | `results.read` | Los resultados **validados**, por estudio y por análisis: valor, unidad, rango de referencia, marca fuera de rango, método, fecha de validación. Lo no validado va con su estado y sin valor. |
| `GET /medical-orders/{numero}/documents/{id}` | `documents.read` | El informe PDF. Por defecto `{ "url": "…", "expires_at": "…" }` con una URL firmada que vence en minutos. Con `Accept: application/pdf`, el archivo directo. |
| `GET /medical-orders/changes?after={cursor}&limit=100` | `results.read` | Los pedidos de Integrando que cambiaron, en orden, con un cursor opaco para seguir leyendo. Es la alternativa a los avisos y el mecanismo para resincronizar. |

Ejemplo de `GET /medical-orders/IS-2026-004471/results`:

```json
{
  "medical_order": { "number": "IS-2026-004471" },
  "order": { "number": "20260310", "admitted_at": "2026-11-19T09:12:00-03:00" },
  "status": "partially_completed",
  "studies": [
    {
      "code": "660105", "name": "HEMOGRAMA COMPLETO", "status": "completed",
      "validated_at": "2026-11-19T15:00:00-03:00",
      "tests": [
        { "code": "HB", "name": "Hemoglobina", "value": "13.8", "unit": "g/dL", "reference_range": "12.0 - 16.0", "flag": null, "method": "Impedancia" },
        { "code": "GB", "name": "Glóbulos blancos", "value": "11.2", "unit": "x10³/µL", "reference_range": "4.0 - 10.0", "flag": "high", "method": "Impedancia" }
      ]
    },
    { "code": "660245", "name": "GLUCEMIA", "status": "in_progress", "validated_at": null, "tests": [] }
  ],
  "documents": [
    { "id": 9912, "scope": "partial", "issued_at": "2026-11-19T15:00:00-03:00" }
  ]
}
```

### Errores

Sobre común `{ "error": { "code": "…", "message": "…" } }`.

| Status | `code` | Cuándo |
| --- | --- | --- |
| 401 | `Unauthenticated` | Token inválido o revocado. |
| 403 | `Forbidden` | El token no tiene el permiso del endpoint. |
| 404 | `MedicalOrderNotFound` | El pedido no es de Integrando, el laboratorio no lo tomó, o no existe. |
| 404 | `DocumentNotFound` | El informe no existe o no pertenece a ese pedido. |
| 429 | `TooManyRequests` | Límite de tasa. Respetar `Retry-After`. |

## Seguridad y datos

- TLS en todo. Las credenciales y los secretos de firma se intercambian por un
  canal seguro, nunca por mail en claro.
- Credenciales por laboratorio en las tres patas: cada laboratorio es un
  cliente distinto de Integrando y viceversa.
- Minimización: en la consulta de pedidos viaja sólo lo necesario para admitir
  (identidad, cobertura, estudios). En los avisos no viajan resultados. Los
  resultados sólo se leen de bitra care, bajo demanda, auditados.
- Integrando no necesita persistir resultados ni PDFs. Si decide cachear, las
  URLs firmadas vencen y hay que volver a pedirlas.
- El consentimiento del paciente para que el laboratorio devuelva resultados a
  Integrando es un punto a cerrar entre ambas partes.

## Entornos y homologación

| Entorno | Qué hay |
| --- | --- |
| Pruebas | Una instancia de bitra care de QA con un laboratorio de prueba y datos ficticios, y un ankra lis conectado a ella. Necesitamos de Integrando un entorno de pruebas con pedidos de pacientes ficticios y un receptor de avisos de prueba. |
| Producción | Un laboratorio a la vez, con sus credenciales. |

Plan de homologación propuesto:

1. Integrando nos da acceso a su API de pedidos de prueba (o validamos juntos
   el contrato de la pata 1). Probamos la consulta por DNI y por número.
2. Acordamos la URL del receptor y el secreto. Probamos los avisos con un
   pedido que recorre todos los estados, incluyendo un cambio de fecha de
   promesa, una cancelación y un reenvío duplicado.
3. Entregamos el token de la API de partners de QA. Prueban los cuatro
   endpoints, incluida la descarga del PDF y el feed de cambios.
4. Prueba integral con un pedido real de pruebas, de punta a punta.

## Glosario

| Término | Significado |
| --- | --- |
| Pedido médico | La prescripción cargada en Integrando Salud. Se identifica por su número de Integrando. |
| Orden | La orden de laboratorio que ankra lis crea al admitir el pedido. Tiene número propio; es informativa para Integrando. |
| Estudio | Cada práctica pedida (por ejemplo, hemograma). Un estudio tiene uno o más análisis con resultado. |
| Fecha de promesa | La fecha en que el laboratorio se compromete a tener el informe. |
| Informe parcial / final | El PDF con los resultados validados hasta el momento, y el PDF con todos los resultados. |
| Partner | Un sistema externo autorizado a leer datos de un laboratorio en bitra care. Integrando Salud es el primero. |
